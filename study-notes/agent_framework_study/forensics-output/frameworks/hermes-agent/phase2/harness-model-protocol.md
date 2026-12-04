# Hermes Agent — Phase 2: Harness–Model Protocol

## Summary

Hermes is a **harness around multiple provider wire formats** with a **single internal representation** close to **OpenAI chat completions** (`role` / `content` / `tool_calls` / `tool`). At the boundary, **`api_mode`** selects **`chat_completions`** (default OpenAI-compatible), **`anthropic_messages`**, **`codex_responses`**, plus special-case message shaping (Qwen portal list content, GPT-5 **`developer`** role swap). **Tool calls** are standard OpenAI-style **parallel function calls** on the primary path; **Codex Responses** uses **`input`** + converted function-tool schemas. **Streaming** is preferred for health/timeouts even without UI consumers. **Agentic primitives** include system/developer instructions, **reasoning** fields, **ephemeral system** and **prefill** messages, **synthetic user continuations**, and **interrupt**-driven cancellation.

---

## Detailed analysis

### Message wire format

- **Internal**: Dict messages aligned with OpenAI chat patterns; tool results as `{"role":"tool","tool_call_id", "content"}`.
- **`chat_completions`**: `_build_api_kwargs` builds `model`, `messages`, `timeout`, optional `tools`, `tool_choice`, `parallel_tool_calls`, OpenRouter **`extra_body`** / provider routing preferences.
- **`anthropic_messages`**: Delegates to `agent.anthropic_adapter.build_anthropic_kwargs` after `_prepare_anthropic_messages_for_api`.
- **`codex_responses`**: Splits first system message into `instructions`; remaining messages converted via `_chat_messages_to_responses_input`; tools from `_responses_tools()` (chat schemas → Responses function-tool shape).

### Tool call encoding / decoding

- **Encoding to model**: OpenAI `tools` list with JSON Schema parameters; arguments serialized with sorted keys for cache stability before send.  
- **Decoding from model**: Parses `response.choices[0].message.tool_calls`; **Codex** path builds `tool_calls` from structured output items; **Anthropic** uses content blocks via adapter.  
- **Repairs**: `_repair_tool_call` (lowercase, normalize, `difflib` fuzzy match).  
- **Strict APIs**: `_sanitize_tool_calls_for_strict_api` strips provider-specific fields from replay state.

### Streaming protocol

- **`_interruptible_streaming_api_call`** preferred over non-streaming so the harness can detect **stale streams** and honor **interrupts** without blocking the full HTTP round-trip (see comments in `run_agent.py` ~8107–8117).  
- **Stream deltas** surfaced through `stream_delta_callback` / display hooks; normalization still yields a final `assistant_message` for tool dispatch.

### Multi-provider abstraction strategy

- **Single client surface** with **`api_mode`** branching in `_build_api_kwargs` rather than a small composable strategy-per-provider class hierarchy.  
- **Fallback chain**: `_try_activate_fallback` swaps model/provider/client on failures (rate limit, empty responses, etc.).  
- **Credential pool**: optional rotation for auth-related failures (`_recover_with_credential_pool`).  
- **Usage normalization**: `normalize_usage` abstracts provider-specific usage fields for accounting and compression.

### Agentic primitives

- **System prompt**: Cached per session; layers in `_build_system_prompt`.  
- **Ephemeral system / prefill**: Injected only into outbound `api_messages`.  
- **Scratchpad**: No dedicated channel; reasoning stored on assistant messages (`reasoning`, `reasoning_details`) with API-specific projection.  
- **Interrupts**: Thread-scoped interrupt flag + interruptible API wrapper.  
- **Synthetic user messages**: Budget exhaustion grace, Codex “Continue now…” nudge — **harness-authored** `role: user` lines.

---

## Code references

Multi-mode `_build_api_kwargs` entry (Anthropic vs Codex vs chat):

```5914:6083:hermes-agent/run_agent.py
    def _build_api_kwargs(self, api_messages: list) -> dict:
        """Build the keyword arguments dict for the active API mode."""
        if self.api_mode == "anthropic_messages":
            from agent.anthropic_adapter import build_anthropic_kwargs
            ...
            return build_anthropic_kwargs(...)

        if self.api_mode == "codex_responses":
            ...
            kwargs = {
                "model": self.model,
                "instructions": instructions,
                "input": self._chat_messages_to_responses_input(payload_messages),
                "tools": self._responses_tools(),
                "tool_choice": "auto",
                "parallel_tool_calls": True,
                ...
            }
            ...
            return kwargs
        ...
        api_kwargs = {
            "model": self.model,
            "messages": sanitized_messages,
            "timeout": float(os.getenv("HERMES_API_TIMEOUT", 1800.0)),
        }
```

GPT-5 / Codex **developer** role swap at API boundary:

```6052:6063:hermes-agent/run_agent.py
        # GPT-5 and Codex models respond better to 'developer' than 'system'
        ...
        if (
            sanitized_messages
            and sanitized_messages[0].get("role") == "system"
            and any(p in _model_lower for p in DEVELOPER_ROLE_MODELS)
        ):
            sanitized_messages = list(sanitized_messages)
            sanitized_messages[0] = {**sanitized_messages[0], "role": "developer"}
```

Responses tool schema conversion:

```3379:3397:hermes-agent/run_agent.py
    def _responses_tools(self, tools: Optional[List[Dict[str, Any]]] = None) -> Optional[List[Dict[str, Any]]]:
        """Convert chat-completions tool schemas to Responses function-tool schemas."""
        ...
            converted.append({
                "type": "function",
                "name": name,
                ...
                "parameters": fn.get("parameters", {"type": "object", "properties": {}}),
            })
```

Streaming preference rationale:

```8107:8117:hermes-agent/run_agent.py
                    # Always prefer the streaming path — even without stream
                    # consumers.  Streaming gives us fine-grained health
                    # checking (90s stale-stream detection, 60s read timeout)
                    # that the non-streaming path lacks.
```

Environment loop uses raw OpenAI **`tools=`** + `message.tool_calls` (`environments/agent_loop.py` ~214–216, 262–290).

---

## Implications

- **Strength**: One internal transcript format with **explicit adapters** reduces duplication versus N per-provider agents.  
- **Complexity cost**: `run_agent.py` concentrates **mode-specific edge cases** (sanitization, reasoning signatures, Codex ack continuation).  
- **Interop**: OpenAI-compatible servers (vLLM, local gateways) work through the same path; Anthropic native and Codex are **first-class alternate wire formats**.
