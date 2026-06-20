# R5-T3 — Implement Agent Loop (MAX_TURNS=4) + Forced Final emit_verdict

**Requirement:** R5 — Verdict Agent  
**Status:** Pending  
**Estimated hours:** 2.0  
**File(s):** `code\verdict_agent.py` (`run_verdict_agent` function)  
**Depends on:** R5-T1 (tool declarations), R5-T2 (system prompt), R5-T4 (tool dispatcher + logging)

---

## Objective

Implement the main agent loop: `run_verdict_agent(artifact_bundle, context) -> Verdict`.

This is the most complex function in the codebase. It must:
- Send the initial user message (artifact bundle JSON) to the Gemini chat session
- Loop up to MAX_TURNS=4 times, dispatching non-terminal tool calls and feeding results back
- Exit early on `emit_verdict`
- Send a forced final emit_verdict **outside** the loop (not inside) after MAX_TURNS exhaustion
- Handle Gemini's multi-function-call response (the missing `parallel_tool_calls=False` mitigation)
- Return a validated `Verdict` object

---

## Background

The critical design fix in this task is the **forced termination outside the loop**. The pre-plan bug (WBC-2 from critique-a) was:

```python
# BUG: force message appended but loop exits before sending it
for turn in range(MAX_TURNS):
    ...
    if turn == MAX_TURNS - 1:
        messages.append(force_message)  # ← this message is NEVER SENT
```

The fix is architecturally simple: the forced emit is a separate API call AFTER the loop, not inside it.

```python
# CORRECT
for turn in range(MAX_TURNS):
    ...  # no force logic here

# After loop — always reached if no early return
response = chat.send_message(FORCE_EMIT_MSG)
```

This guarantees the model always receives and responds to the forced instruction.

---

## Implementation specification

### Constants

```python
MAX_TURNS = 4       # main loop turns (0-indexed: turns 0, 1, 2, 3)
                    # + 1 forced final turn outside loop = 5 total API calls max

FORCE_EMIT_MSG = (
    "You have used all available tool turns. "
    "You MUST call emit_verdict NOW with your best assessment of the claim. "
    "If visual evidence is insufficient, use claim_status=not_enough_information "
    "and add manual_review_required to risk_flags."
)

FALLBACK_VERDICT = {
    "claim_status": "not_enough_information",
    "evidence_standard_met": False,
    "evidence_standard_met_reason": "Agent loop exhausted without verdict; fallback applied.",
    "risk_flags": "manual_review_required",
    "issue_type": "unknown",
    "object_part": "unknown",
    "claim_status_justification": "Agent did not emit a verdict within the allowed turns.",
    "supporting_image_ids": "none",
    "valid_image": False,
    "severity": "unknown"
}
```

### Main function signature

```python
async def run_verdict_agent(
    artifact_bundle: dict,
    context: dict,
    config: VerdictAgentConfig
) -> dict:
    """
    Run the verdict agent loop for one claim.

    Args:
        artifact_bundle: Pre-assembled dict from DAG orchestrator. Contains:
            claim_id, user_id, claim_object, intent, images, history, requirements.
        context: Runtime context for tool dispatch. Contains:
            image_path_map: {image_id: absolute_path},
            history_lookup: callable(user_id) -> dict,
            requirements_lookup: callable(claim_object, issue_family) -> dict
        config: VerdictAgentConfig (max_turns, variant, log_dir)

    Returns:
        Raw verdict dict (10 keys). Caller (R6) validates and coerces enums.
    """
```

### Full implementation

```python
async def run_verdict_agent(
    artifact_bundle: dict,
    context: dict,
    config: VerdictAgentConfig
) -> dict:
    claim_id = artifact_bundle.get("claim_id", "unknown")
    user_id = artifact_bundle.get("user_id", "unknown")

    # Select tool palette based on variant
    tool = VERDICT_AGENT_TOOL if config.variant == "A" else VERDICT_AGENT_TOOL_EMIT_ONLY

    model = genai.GenerativeModel(
        "gemini-2.5-flash",
        tools=[tool],
        tool_config={"function_calling_config": {"mode": "ANY"}},
        system_instruction=SYSTEM_PROMPT
    )
    chat = model.start_chat()

    initial_message = json.dumps(artifact_bundle, ensure_ascii=False)

    try:
        response = await asyncio.to_thread(chat.send_message, initial_message)
    except Exception as exc:
        _log_tool_call(0, "ERROR", {}, f"Initial call failed: {exc}", user_id, claim_id, config)
        return FALLBACK_VERDICT

    # ── MAIN LOOP ──────────────────────────────────────────────────────────────
    for turn in range(config.max_turns):
        verdict_or_none = _handle_response(response, turn, context, config, user_id, claim_id)

        if verdict_or_none is not None:
            # emit_verdict was called — return immediately
            return verdict_or_none

        if response is None:
            # _handle_response returned None because it dispatched a tool
            # The chat history was updated inside _handle_response
            # Get the next response
            pass

        # _handle_response updates chat history and returns the next response
        # to send on the next iteration. We use the chat object's internal
        # history — just send the next message.
        # (See _handle_response for the re-prompt logic)
        try:
            # _handle_response sends the tool result back via chat; retrieve
            # the new response that was stored in a side-channel variable.
            # Implementation detail: _handle_response returns a tuple
            # (verdict_dict_or_None, next_response_or_None).
            # Refactor the loop accordingly — see note below.
            pass
        except Exception as exc:
            _log_tool_call(turn, "ERROR", {}, str(exc), user_id, claim_id, config)
            break
    # ── END LOOP ───────────────────────────────────────────────────────────────

    # Forced final emit — OUTSIDE the loop (the off-by-one fix)
    try:
        final_response = await asyncio.to_thread(chat.send_message, FORCE_EMIT_MSG)
        verdict_or_none = _extract_emit_verdict(final_response, config.max_turns, user_id, claim_id, config)
        if verdict_or_none is not None:
            return verdict_or_none
    except Exception as exc:
        _log_tool_call(config.max_turns, "FORCE_EMIT_ERROR", {}, str(exc), user_id, claim_id, config)

    return FALLBACK_VERDICT
```

### Refactored loop with explicit response threading

The pseudocode above has a control-flow gap. The authoritative implementation pattern:

```python
async def run_verdict_agent(...) -> dict:
    ...
    chat = model.start_chat()
    response = await asyncio.to_thread(chat.send_message, initial_message)

    for turn in range(config.max_turns):
        # 1. Inspect all function_call parts in this response
        parts = response.candidates[0].content.parts if response.candidates else []
        fn_calls = [p.function_call for p in parts if hasattr(p, "function_call") and p.function_call.name]

        if not fn_calls:
            # Model returned text instead of tool call (shouldn't happen with mode=ANY)
            _log_tool_call(turn, "NO_TOOL_CALL", {}, "Model returned text", user_id, claim_id, config)
            # Re-prompt: tool use is mandatory
            response = await asyncio.to_thread(
                chat.send_message,
                "You must call one of the available tools. Call emit_verdict when ready."
            )
            continue

        # 2. Check for emit_verdict in ANY part (handles multi-call race)
        emit_call = next((fc for fc in fn_calls if fc.name == "emit_verdict"), None)
        if emit_call:
            _log_tool_call(turn, "emit_verdict", dict(emit_call.args), "terminal", user_id, claim_id, config)
            if len(fn_calls) > 1:
                _log_tool_call(turn, "MULTI_TOOL_DISCARD", {}, 
                               f"Discarded {len(fn_calls)-1} other tool calls", user_id, claim_id, config)
            return dict(emit_call.args)

        # 3. Multiple non-terminal tool calls: execute only the first, re-prompt
        if len(fn_calls) > 1:
            _log_tool_call(turn, "MULTI_TOOL_DISCARD", {}, 
                           f"Received {len(fn_calls)} tool calls, executing only first: {fn_calls[0].name}",
                           user_id, claim_id, config)

        # 4. Execute first (or only) tool call
        fc = fn_calls[0]
        try:
            result = await _dispatch_tool(fc.name, dict(fc.args), context)
        except Exception as exc:
            result = {"error": str(exc)}
        
        result_summary = str(result)[:200]
        _log_tool_call(turn, fc.name, dict(fc.args), result_summary, user_id, claim_id, config)

        # 5. Send tool result back to Gemini
        from google.generativeai.types import content_types
        tool_response_part = content_types.to_function_response_part(fc.name, result)
        
        try:
            response = await asyncio.to_thread(chat.send_message, tool_response_part)
        except Exception as exc:
            _log_tool_call(turn, "SEND_RESULT_ERROR", {}, str(exc), user_id, claim_id, config)
            break

        # 6. If multiple non-terminal tools were returned, re-prompt for single-tool behavior
        if len(fn_calls) > 1:
            response = await asyncio.to_thread(
                chat.send_message,
                "Process one tool at a time. I have responded to your first tool call. "
                "Continue reasoning, or call emit_verdict when done."
            )

    # ── FORCED FINAL EMIT (outside loop) ──────────────────────────────────────
    try:
        final_response = await asyncio.to_thread(chat.send_message, FORCE_EMIT_MSG)
        parts = final_response.candidates[0].content.parts if final_response.candidates else []
        fn_calls = [p.function_call for p in parts if hasattr(p, "function_call") and p.function_call.name]
        emit_call = next((fc for fc in fn_calls if fc.name == "emit_verdict"), None)
        if emit_call:
            _log_tool_call(config.max_turns, "emit_verdict", dict(emit_call.args),
                           "forced terminal", user_id, claim_id, config)
            return dict(emit_call.args)
    except Exception as exc:
        _log_tool_call(config.max_turns, "FORCE_EMIT_FAILED", {}, str(exc), user_id, claim_id, config)

    _log_tool_call(config.max_turns, "FALLBACK_VERDICT", {}, "All turns exhausted", user_id, claim_id, config)
    return FALLBACK_VERDICT
```

### Post-hoc mandatory re_inspect validator

After receiving any `emit_verdict` result (early exit or forced), call this validator before returning:

```python
def _validate_mandatory_reinspect(
    verdict: dict,
    artifact_bundle: dict,
    turn_log: list[dict],   # list of logged tool calls for this claim
    config: VerdictAgentConfig
) -> dict:
    """
    For Variant A only: if any image had quality flags and no re_inspect_image
    was called, log a warning. The verdict is returned as-is — this is an
    observability validator, not a blocking gate (the system prompt handles enforcement).
    """
    if config.variant != "A":
        return verdict

    quality_flagged_images = [
        img["image_id"] for img in artifact_bundle.get("images", [])
        if img.get("image_quality_flags")
    ]
    if not quality_flagged_images:
        return verdict

    reinspect_calls = [t for t in turn_log if t["tool"] == "re_inspect_image"]
    if not reinspect_calls:
        logger.warning(
            "[MANDATORY_REINSPECT_SKIPPED] claim=%s quality_flagged=%s "
            "re_inspect_calls=0 — system prompt rule was not followed",
            artifact_bundle.get("claim_id"), quality_flagged_images
        )

    return verdict
```

---

## Acceptance criteria

- [ ] `run_verdict_agent` is an async function that returns a dict with all 10 verdict keys
- [ ] The forced final emit_verdict is sent OUTSIDE the `for turn in range(MAX_TURNS)` loop
- [ ] The main loop body does NOT contain any forced-emit message logic
- [ ] When `emit_verdict` appears alongside other tool calls in the same response, `emit_verdict` wins and other calls are discarded + logged as `[MULTI_TOOL_DISCARD]`
- [ ] `asyncio.to_thread` is used for all `chat.send_message` calls (non-blocking async)
- [ ] `FALLBACK_VERDICT` is returned if both the main loop and forced turn fail
- [ ] A test with a simulated 5-turn sequence (3 tool calls + emit_verdict on forced turn) terminates correctly
- [ ] `_validate_mandatory_reinspect` logs a warning when quality-flagged images exist but no re_inspect was called
- [ ] No claim in the 20 sample claims produces a JSONL log with main-loop `turn > 3`

---

## Notes

- `asyncio.to_thread` is used because the Gemini SDK's `chat.send_message` is synchronous. This wraps it for use in the async DAG orchestrator.
- The Gemini `chat` object maintains conversation history internally. Do NOT manually track a `messages` list alongside `chat` — they will diverge. Let the chat object own the history.
- The `content_types.to_function_response_part` helper may change across SDK versions. If it is unavailable, construct the response part manually using `glm.Content` and `glm.Part.from_function_response`.
- `response.candidates[0].content.parts` can be empty if the response was blocked by Gemini's safety filters. Add a defensive check: if `candidates` is empty or `finish_reason == "SAFETY"`, log and return `FALLBACK_VERDICT`.
