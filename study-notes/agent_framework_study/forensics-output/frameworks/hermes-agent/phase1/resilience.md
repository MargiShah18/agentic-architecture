# Hermes Agent — Phase 1: Resilience Analysis

## Summary

Hermes implements resilience as **layered policies inside the conversation loop**: **structured API error classification** (`classify_api_error` / `FailoverReason`), **credential pool rotation**, **provider fallback chains**, **context compression** for overflow and payload limits, **jittered backoff** retries, and **Unicode / thinking-signature** special-case recoveries. **Tool errors** are generally **contained** as JSON error strings or user-visible tool messages rather than crashing the process. **`execute_code`** uses a **subprocess sandbox** with **filtered environment variables** and **RPC to parent** for tool access. **Session persistence** runs on many exit paths to reduce data loss. **Interrupts** are polled inside waits and the main loop.

---

## Detailed analysis

### Error propagation map

| Source | Typical behavior | Where |
|--------|------------------|--------|
| **Tool registry** | Exceptions → `json.dumps({"error": ...})` string returned to model | `tools/registry.py` `dispatch` |
| **`handle_function_call`** | Outer try/except → JSON error; inner hook failures swallowed | `model_tools.py` |
| **Agent-loop tools** | Try/except around memory/context tools → JSON error | `run_agent.py` sequential path |
| **Concurrent tools** | Worker catches exception → string `"Error executing tool..."` | `_run_tool` in `_execute_tool_calls_concurrent` |
| **LLM / transport** | Classified → retry, compress, rotate, fallback, or return partial/failed dict | `run_agent.py` API try/retry region |
| **Malformed tool arguments** | JSON parse failure in parallel batch → **sequential path forced** via `_should_parallelize_tool_batch` returning False; per-call parse may yield `{}` | `_should_parallelize_tool_batch`, `_execute_tool_calls_concurrent` |
| **Invalid API response shape** | Retries with extended jitter; may activate fallback after max retries | same region as `jittered_backoff` for invalid responses |

### Sandboxing for code execution

- **`execute_code`** spawns a **child Python process** with `subprocess.Popen`, optional **new session** (`os.setsid` on POSIX).
- **Environment stripping**: removes vars with secret-like substrings; allows only safe prefixes unless passthrough registry permits.
- **No direct API keys in child**: tools are invoked via **UDS or file RPC** back to parent (`HERMES_RPC_SOCKET`).
- **Allowed tool surface**: `SANDBOX_ALLOWED_TOOLS` caps which stubs are generated; schema rebuilt from enabled tools in `get_tool_definitions`.

### Retry and fallback patterns

- **`agent/retry_utils.jittered_backoff`**: decorrelated exponential delay with per-process counter seeding.
- **API retry loop**: combines classifier hints, `Retry-After`, compression passes, thinking-block stripping, long-context tier handling, and **eager fallback** on rate-limit/billing classes when credential pool cannot recover.
- **Invalid-response path**: separate backoff parameters (e.g. 5s base / 120s max) vs other failures (2s base / 60s max in another branch).

### Recovery mechanisms

- **Checkpoints**: optional snapshot before `write_file` / `patch` / destructive `terminal` commands (wired in concurrent and sequential paths).
- **Context compression**: preflight and reactive on `FailoverReason.context_overflow` / payload too large / long-context tier.
- **Credential refresh**: provider-specific 401 handling (Codex, Nous, Anthropic) before generic retry logic.
- **Session persistence**: `_persist_session` on interrupt during waits and many error returns.
- **stdio safety**: `_SafeWriter` prevents broken-pipe crashes from tearing down the agent.

---

## Code references

**Tool dispatch containment:**

```149:166:hermes-agent/tools/registry.py
    def dispatch(self, name: str, args: dict, **kwargs) -> str:
        ...
        except Exception as e:
            logger.exception("Tool %s dispatch error: %s", name, e)
            return json.dumps({"error": f"Tool execution failed: {type(e).__name__}: {e}"})
```

**`handle_function_call` outer error envelope:**

```543:548:hermes-agent/model_tools.py
    except Exception as e:
        error_msg = f"Error executing {function_name}: {str(e)}"
        logger.error(error_msg)
        return json.dumps({"error": error_msg}, ensure_ascii=False)
```

**Concurrent tool worker containment:**

```6877:6884:hermes-agent/run_agent.py
        def _run_tool(index, tool_call, function_name, function_args):
            """Worker function executed in a thread."""
            start = time.time()
            try:
                result = self._invoke_tool(function_name, function_args, effective_task_id, tool_call.id)
            except Exception as tool_error:
                result = f"Error executing tool '{function_name}': {tool_error}"
                logger.error("_invoke_tool raised for %s: %s", function_name, tool_error, exc_info=True)
```

**Error taxonomy (LLM/API recovery decisions):**

```25:79:hermes-agent/agent/error_classifier.py
class FailoverReason(enum.Enum):
    """Why an API call failed — determines recovery strategy."""
    ...
@dataclass
class ClassifiedError:
    """Structured classification of an API error with recovery hints."""
    reason: FailoverReason
    ...
    retryable: bool = True
    should_compress: bool = False
    should_rotate_credential: bool = False
    should_fallback: bool = False
```

**Classification consult in main retry path:**

```8679:8695:hermes-agent/run_agent.py
                    classified = classify_api_error(
                        api_error,
                        provider=getattr(self, "provider", "") or "",
                        model=getattr(self, "model", "") or "",
                        approx_tokens=approx_tokens,
                        context_length=_ctx_len,
                        num_messages=len(api_messages) if api_messages else 0,
                    )
                    logger.debug(
                        "Error classified: reason=%s status=%s retryable=%s compress=%s rotate=%s fallback=%s",
                        ...
                    )
```

**Jittered backoff for malformed/empty API responses:**

```8288:8309:hermes-agent/run_agent.py
                        wait_time = jittered_backoff(retry_count, base_delay=5.0, max_delay=120.0)
                        self._vprint(f"{self.log_prefix}⏳ Retrying in {wait_time}s (extended backoff for possible rate limit)...", force=True)
                        ...
                        sleep_end = time.time() + wait_time
                        while time.time() < sleep_end:
                            if self._interrupt_requested:
                                ...
                                return {
                                    ...
                                    "interrupted": True,
                                }
                            time.sleep(0.2)
                        continue  # Retry the API call
```

**Jitter implementation:**

```19:57:hermes-agent/agent/retry_utils.py
def jittered_backoff(
    attempt: int,
    *,
    base_delay: float = 5.0,
    max_delay: float = 120.0,
    jitter_ratio: float = 0.5,
) -> float:
    """Compute a jittered exponential backoff delay.
    ...
    """
```

**Subprocess sandbox + stripped child environment:**

```982:1037:hermes-agent/tools/code_execution_tool.py
        # --- Spawn child process ---
        # Build a minimal environment for the child. We intentionally exclude
        # API keys and tokens to prevent credential exfiltration from LLM-
        # generated scripts. The child accesses tools via RPC, not direct API.
        ...
        child_env = {}
        for k, v in os.environ.items():
            ...
            if any(s in k.upper() for s in _SECRET_SUBSTRINGS):
                continue
            if any(k.startswith(p) for p in _SAFE_ENV_PREFIXES):
                child_env[k] = v
        child_env["HERMES_RPC_SOCKET"] = sock_path
        ...
        proc = subprocess.Popen(
            [sys.executable, "script.py"],
            cwd=tmpdir,
            env=child_env,
            stdout=subprocess.PIPE,
            stderr=subprocess.PIPE,
            stdin=subprocess.DEVNULL,
            preexec_fn=None if _IS_WINDOWS else os.setsid,
        )
```

**Session persistence on exit paths:**

```2208:2219:hermes-agent/run_agent.py
    def _persist_session(self, messages: List[Dict], conversation_history: List[Dict] = None):
        """Save session state to both JSON log and SQLite on any exit path.

        Ensures conversations are never lost, even on errors or early returns.
        Skipped when ``persist_session=False`` (ephemeral helper flows).
        """
        if not self.persist_session:
            return
        self._apply_persist_user_message_override(messages)
        self._session_messages = messages
        self._save_session_log(messages)
        self._flush_messages_to_session_db(messages, conversation_history)
```

---

## Implications

1. **Defense in depth for LLM failures**: The combination of classifier + compression + credential rotation + fallback is **powerful** but **complex** — overlapping branches increase maintenance and test burden.
2. **Tool errors as data**: Returning errors as JSON/text keeps the loop alive but can **train** the model on bad habits if errors are too generic; the codebase mitigates somewhat with structured tool failure detection in display layers.
3. **Sandbox limits**: RPC whitelisting reduces blast radius but **terminal inside sandbox** can still be dangerous — resilience depends on outer approval policies (not fully covered here).
4. **User-visible robustness**: Interruptible sleeps and `_persist_session` improve **UX and data safety** under flaky networks and provider rate limits.
