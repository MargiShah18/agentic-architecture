# Hermes Agent — Phase 1: Execution Engine Analysis

## Summary

The **primary execution engine is synchronous**: `AIAgent.run_conversation` runs a **single-threaded `while` loop** bounded by `max_iterations` and a **thread-safe `IterationBudget`**, alternating **LLM calls** and **tool execution**. **Concurrency is hybrid**: the gateway/ACP/API layers are often **async**, but they typically **`run_in_executor`** (or a background thread) to call the sync agent core; **async tool handlers** are bridged via dedicated event loops in `model_tools._run_async`. **Execution topology** is a **linear tool-calling loop** with **branching retry/recovery** inside the same loop (not a DAG scheduler or explicit FSM type). **Events** are expressed as **optional callbacks** on `AIAgent`, **plugin hooks** (`invoke_hook`), and **logging / step_callback** for observability.

---

## Detailed analysis

### Concurrency model

- **Core**: Blocking Python in `run_conversation`; tool batches may use `ThreadPoolExecutor` when parallelization heuristics pass.
- **Async boundaries**: `model_tools._run_async` detects a **running event loop** and, if present, runs `asyncio.run(coro)` inside a **one-off `ThreadPoolExecutor`** worker to avoid loop conflicts; otherwise it uses a **persistent** loop on the main thread or **per-worker-thread** loops for parallel tools.
- **Interfaces**: e.g. gateway HTTP handlers schedule `_run_sync` via `asyncio.get_running_loop().run_in_executor` — async outside, sync agent inside.

Verdict: **native async at the network/UI shell**, **sync agent core** with **targeted thread pools** for tools and async bridging.

### Execution topology

- **Not a DAG**: No general task graph; ordering is implicit in **message history** and model-produced `tool_calls`.
- **Not a formal FSM**: Control flow is an **imperative loop** with many flags (`retry_count`, compression attempts, fallback activation, interrupt checks).
- **Parallelism gate**: `_should_parallelize_tool_batch` requires parseable JSON args, disallows certain tools (`clarify`), and checks path overlap for file tools before using the concurrent executor.

### Event architecture

- **Callbacks** (constructor-injected on `AIAgent`): `tool_progress_callback`, `step_callback`, `stream_delta_callback`, `status_callback`, `clarify_callback`, etc. — classic observer-style extension without a central bus.
- **Plugin hooks**: `invoke_hook("pre_llm_call", ...)`, `pre_tool_call` / `post_tool_call` in `handle_function_call`, session lifecycle hooks in `hermes_cli/plugins.py`.
- **Generators**: Not the dominant pattern for the main loop; streaming uses provider/SDK streaming with callback delivery (architecture docs describe this; core loop remains imperative).

### Observability hooks

- **`step_callback`**: Invoked each iteration with API index and summarized prior tool results for gateway-style “agent:step” telemetry.
- **Logging**: `logger` throughout; `set_session_context` ties logs to `session_id` at conversation start.
- **Activity fields**: `AIAgent` tracks `_last_activity_ts` / `_last_activity_desc` for gateway timeout UX (see `__init__` in `run_agent.py`).

---

## Code references

**Main loop guard (linear iteration with budget + grace):**

```7849:7874:hermes-agent/run_agent.py
        while (api_call_count < self.max_iterations and self.iteration_budget.remaining > 0) or self._budget_grace_call:
            ...
            if self._budget_grace_call:
                self._budget_grace_call = False
            elif not self.iteration_budget.consume():
                _turn_exit_reason = "budget_exhausted"
                ...
                break
```

**Per-iteration step callback (observability hook):**

```7876:7901:hermes-agent/run_agent.py
            if self.step_callback is not None:
                try:
                    prev_tools = []
                    ...
                    self.step_callback(api_call_count, prev_tools)
                except Exception as _step_err:
                    logger.debug("step_callback error (iteration %s): %s", api_call_count, _step_err)
```

**Sequential vs concurrent tool execution (topology decision):**

```6686:6705:hermes-agent/run_agent.py
    def _execute_tool_calls(self, assistant_message, messages: list, effective_task_id: str, api_call_count: int = 0) -> None:
        ...
        try:
            if not _should_parallelize_tool_batch(tool_calls):
                return self._execute_tool_calls_sequential(
                    assistant_message, messages, effective_task_id, api_call_count
                )

            return self._execute_tool_calls_concurrent(
                assistant_message, messages, effective_task_id, api_call_count
            )
```

**Parallelism safety predicate (heuristic graph over a batch, not global DAG):**

```267:308:hermes-agent/run_agent.py
def _should_parallelize_tool_batch(tool_calls) -> bool:
    """Return True when a tool-call batch is safe to run concurrently."""
    if len(tool_calls) <= 1:
        return False

    tool_names = [tc.function.name for tc in tool_calls]
    if any(name in _NEVER_PARALLEL_TOOLS for name in tool_names):
        return False
    ...
        if tool_name not in _PARALLEL_SAFE_TOOLS:
            return False

    return True
```

**Concurrent tool workers:**

```6900:6909:hermes-agent/run_agent.py
            max_workers = min(num_tools, _MAX_TOOL_WORKERS)
            with concurrent.futures.ThreadPoolExecutor(max_workers=max_workers) as executor:
                futures = []
                for i, (tc, name, args) in enumerate(parsed_calls):
                    f = executor.submit(_run_tool, i, tc, name, args)
                    futures.append(f)

                concurrent.futures.wait(futures)
```

**Async bridging for tools (hybrid model):**

```81:125:hermes-agent/model_tools.py
def _run_async(coro):
    """Run an async coroutine from a sync context.
    ...
    """
    try:
        loop = asyncio.get_running_loop()
    except RuntimeError:
        loop = None

    if loop and loop.is_running():
        import concurrent.futures
        with concurrent.futures.ThreadPoolExecutor(max_workers=1) as pool:
            future = pool.submit(asyncio.run, coro)
            return future.result(timeout=300)
    ...
    if threading.current_thread() is not threading.main_thread():
        worker_loop = _get_worker_loop()
        return worker_loop.run_until_complete(coro)

    tool_loop = _get_tool_loop()
    return tool_loop.run_until_complete(coro)
```

**Gateway: async handler wrapping sync agent:**

```1600:1621:hermes-agent/gateway/platforms/api_server.py
        async def _run_and_close():
            try:
                agent = self._create_agent(
                    ...
                )
                def _run_sync():
                    r = agent.run_conversation(
                        user_message=user_message,
                        conversation_history=conversation_history,
                        task_id="default",
                    )
                    ...
                    return r, u

                result, usage = await asyncio.get_running_loop().run_in_executor(None, _run_sync)
```

**Plugin `pre_llm_call` hook (event injection point):**

```7781:7815:hermes-agent/run_agent.py
        _plugin_user_context = ""
        try:
            from hermes_cli.plugins import invoke_hook as _invoke_hook
            _pre_results = _invoke_hook(
                "pre_llm_call",
                session_id=self.session_id,
                user_message=original_user_message,
                conversation_history=list(messages),
                ...
            )
            ...
        except Exception as exc:
            logger.warning("pre_llm_call hook failed: %s", exc)
```

---

## Implications

1. **Predictable core**: A single sync loop simplifies reasoning about ordering, checkpoints, and message mutation — at the cost of **blocking** the thread that runs it.
2. **Composition with async services**: The `_run_async` design acknowledges **httpx/OpenAI async clients** and parallel tools; it is **complex** (multiple loop strategies) but avoids the classic “closed loop” GC errors documented in code comments.
3. **Scaling pattern**: Throughput is improved by **parallelizing independent tool calls**, not by parallelizing the LLM turn itself (still one model response per iteration).
4. **Observability is opt-in**: Platforms must wire callbacks/hooks; there is no mandatory event stream inside the core class beyond logging.
