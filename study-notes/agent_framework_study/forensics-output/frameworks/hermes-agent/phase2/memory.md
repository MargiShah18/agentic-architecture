# Hermes Agent — Phase 2: Memory Orchestration

## Summary

Hermes separates **stable session prefix** (cached system prompt + on-disk session continuity) from **ephemeral per-call context** (memory prefetch, plugin hints, ephemeral system strings). **Context window pressure** is handled by a pluggable **`ContextEngine`** (default **`ContextCompressor`**: prune old tool output → protect head/tail → **LLM summarization** of the middle). **Memory tiers** include frozen **system-prompt memory**, **per-turn prefetched recall** (not persisted in the message store), **session DB / logs**, and optional **external memory providers** orchestrated by **`MemoryManager`**.

---

## Detailed analysis

### Context assembly order

**System prompt (`_build_system_prompt`)** — built once per session and cached; explicit layer order in code comments:

1. Identity (`SOUL.md` or default)  
2. Tool guidance (memory, session_search, skills, Nous prompts, tool-use enforcement)  
3. User/gateway `system_message` when provided  
4. **Persistent** blocks from `_memory_store` (`memory`, `user` / USER.md)  
5. **External** provider blocks via `MemoryManager.build_system_prompt()`  
6. Skills manifest (when skill tools enabled)  
7. Context files (`AGENTS.md`, `.hermes.md`, …)  
8. Timestamp, session id, model/provider lines, env hints, platform hints  

Ephemeral layers documented as **not** in the cached build: `ephemeral_system_prompt` is merged at **API-call time** only.

**Per API call (`api_messages`)** construction:

- Start from internal `messages` (history + current turn).  
- For the **current user message index**: append **memory prefetch** (`build_memory_context_block`) and **plugin `pre_llm_call`** context — **API-call-time only**, originals not mutated.  
- Map assistant `reasoning` → `reasoning_content` for APIs; strip internal fields.  
- Prepend **`[system]`** = cached prompt + `ephemeral_system_prompt`.  
- Insert **`prefill_messages`** immediately after system.  
- Apply prompt caching, sanitizers, tool-arg JSON normalization.

This ordering optimizes **provider prompt caching** (stable system prefix; volatile content on user turn).

### Eviction / compaction policies

| Policy | Where / how |
|--------|-------------|
| **Summarization** | `ContextCompressor.compress`: middle turns summarized with structured prefix; iterative update via `_previous_summary` |
| **Sliding / tail protection** | Token-budget tail + `protect_first_n` / `protect_last_n` message counts |
| **Tool output pruning** | Placeholder replacement for old `role: tool` bodies beyond protected tail (`_prune_old_tool_results`) |
| **FIFO** | Not a classic queue eviction; history is **merged into summary** instead of strict FIFO drops |
| **Vector store** | Not intrinsic to core loop; external memory **plugins** may implement retrieval (bounded by `MemoryManager` single external provider) |
| **Importance scoring** | Not a first-class global scorer; guidance text steers what to save in memory vs session_search |

### Memory tiers

- **Working**: In-memory `messages` list for the active turn; `api_messages` copies with transient injections.  
- **Session**: SQLite session row (e.g. stored system prompt snapshot), JSON logs, token accounting — continuity across gateway turns.  
- **Persistent**: `MEMORY.md` / user profile via `_memory_store` in system prompt; **Honcho** or other providers via `MemoryManager` (+ tool schemas).  
- **Scratchpad**: No separate scratchpad channel; **todo tool** and **assistant content** between tool calls function as session-local working state.

### Token management and budget allocation

- **`ContextEngine`**: tracks `last_prompt_tokens`, thresholds (`threshold_percent` of `context_length`), `should_compress`, `compress`.  
- **Per-call**: `estimate_messages_tokens_rough` / `estimate_request_tokens_rough` for logging and preflight; usage from API normalized into `usage_dict` → `context_compressor.update_from_response`.  
- **Compression trigger**: compares real prompt+completion tokens (or rough fallback if usage stale) to `should_compress`.  
- **Preflight**: Up to **3** compression passes before the main loop if loaded history already exceeds threshold (includes tool schema token estimate).  
- **`max_tokens`**: Passed through API kwargs; Anthropic path can clamp via adapter when context/output window tight.  
- **User-facing pressure warnings**: Tiered at 85% / 95% of compaction threshold (`_emit_context_pressure`) — does not alter model input.

---

## Code references

System prompt layer order (comment block + memory blocks):

```3041:3141:hermes-agent/run_agent.py
    def _build_system_prompt(self, system_message: str = None) -> str:
        """
        Assemble the full system prompt from all layers.
        ...
        # Layers (in order):
        #   1. Agent identity — SOUL.md ...
        ...
        #   3. Persistent memory (frozen snapshot)
        ...
        if self._memory_store:
            if self._memory_enabled:
                mem_block = self._memory_store.format_for_system_prompt("memory")
        ...
        if self._memory_manager:
            try:
                _ext_mem_block = self._memory_manager.build_system_prompt()
```

API-time user-message injection (prefetch + plugin; system + ephemeral system separate):

```7914:7982:hermes-agent/run_agent.py
            api_messages = []
            for idx, msg in enumerate(messages):
                api_msg = msg.copy()
                ...
                if idx == current_turn_user_idx and msg.get("role") == "user":
                    _injections = []
                    if _ext_prefetch_cache:
                        _fenced = build_memory_context_block(_ext_prefetch_cache)
                    ...
            effective_system = active_system_prompt or ""
            if self.ephemeral_system_prompt:
                effective_system = (effective_system + "\n\n" + self.ephemeral_system_prompt).strip()
            ...
            if self.prefill_messages:
                sys_offset = 1 if effective_system else 0
                for idx, pfm in enumerate(self.prefill_messages):
                    api_messages.insert(sys_offset + idx, pfm.copy())
```

`MemoryManager`: prefetch is API-only fencing (docstring at top of file):

```1:26:hermes-agent/agent/memory_manager.py
"""MemoryManager — orchestrates the built-in memory provider plus at most
ONE external plugin memory provider.
...
    # System prompt
    prompt_parts.append(self._memory_manager.build_system_prompt())
    # Pre-turn
    context = self._memory_manager.prefetch_all(user_message)
```

`ContextCompressor` algorithm header:

```60:69:hermes-agent/agent/context_compressor.py
class ContextCompressor(ContextEngine):
    """Default context engine — compresses conversation context via lossy summarization.

    Algorithm:
      1. Prune old tool results (cheap, no LLM call)
      2. Protect head messages (system prompt + first exchange)
      3. Protect tail messages by token budget (most recent ~20K tokens)
      4. Summarize middle turns with structured LLM prompt
      5. On subsequent compactions, iteratively update the previous summary
```

Abstract engine contract (`agent/context_engine.py`).

---

## Implications

- **Cache-friendly design** trades **live memory edits in system prompt** for **stability** — memory writes mid-session do not rebuild the cached system prompt until invalidation (e.g. compression). Recall leans on **prefetch into user message** for freshness without breaking prefix cache.  
- **Compaction is lossy** by design; the summary prefix explicitly warns the model not to treat summarized content as new instructions (`SUMMARY_PREFIX` in `context_compressor.py`).  
- **Single external memory provider** avoids schema explosion and conflicting backends (`MemoryManager.add_provider`).
