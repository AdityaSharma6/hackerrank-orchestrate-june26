# R5 — Verdict Agent (Tool-Using LLM)

**Status:** Draft  
**Owner:** aditya  
**Depends on:** R2 (intent parser output), R3 (VLM extractor output), R4 (history + evidence lookups), R6 (Verdict schema)  
**Provider:** Google AI Studio — `gemini-2.5-flash` via `google-generativeai>=0.8`  
**File:** `code\verdict_agent.py`

---

## Goal

The Verdict Agent is the **centerpiece of the entire architecture**. Every other component — intent parsing, image extraction, history lookup, evidence lookup — exists to feed this agent a clean, structured artifact bundle. The agent's job is the one task that cannot be reduced to a table lookup or a JSON extraction: **exercising judgment under uncertainty** to determine whether submitted image evidence supports, contradicts, or insufficiently addresses a damage claim.

This is not a wrapper around `emit_verdict`. It is a real tool-using agent loop that can:
- Ask the VLM targeted follow-up questions about a flagged image (`re_inspect_image`)
- Pull raw user history counts when the bundle summary is insufficient (`get_user_history_details`)
- Verify the exact wording of an evidence rule before judging compliance (`get_evidence_rule`)
- Terminate decisively with a structured, validated verdict (`emit_verdict`)

**The interview demo depends on this component.** Tool call logs must be visible in the terminal and in per-claim JSONL files under `code\.logs\verdict\`. The A/B comparison (Variant A with full tool palette vs. Variant B emit-only) provides measurable evidence that agentic tool use changes verdicts. At least one named example — ideally from the blurry-image cases in the sample set — must show `re_inspect_image` leading to a different `claim_status` than the initial extraction alone would have produced.

Tool call visibility is a first-class requirement, not an afterthought.

---

## Scope

**In scope (this requirement):**

- `code\verdict_agent.py` — complete implementation:
  - `FunctionDeclaration` definitions for all 4 tools (Gemini SDK format)
  - System prompt with role, enum constraints, injection defense, mandatory re_inspect rule
  - `build_initial_message(artifact_bundle: dict) -> str` — JSON serialization of the bundle
  - `run_verdict_agent(artifact_bundle: dict, context: dict) -> Verdict` — the agent loop
  - `_dispatch_tool(name: str, args: dict, context: dict) -> dict` — tool executor
  - `_log_tool_call(turn: int, name: str, args: dict, result_summary: str, user_id: str, case_id: str) -> None`
  - `VerdictAgentConfig` dataclass — `max_turns`, `variant` (`"A"` | `"B"`), `log_dir`
  - Forced final emit_verdict **outside** the main loop (see Architecture context)
  - Variant A/B toggle

**Out of scope (owned by other requirements):**

| Concern | Owner |
|---|---|
| Intent parsing from raw transcript | R2 |
| Per-image VLM extraction | R3 |
| History CSV lookup | R4 |
| Evidence requirements lookup | R4 |
| Enum coercion + `Verdict` schema | R6 |
| CSV writer | R6 |
| Evaluation harness | R7 |
| Evaluation report | R8 |

---

## Architecture context

### Input: the artifact bundle

The agent receives one Python dict assembled by the DAG orchestrator (`code\dag_orchestrator.py`, R1/R6). Shape:

```python
{
    "claim_id": "case_007",         # for logging
    "user_id": "user_023",
    "claim_object": "car",          # "car" | "laptop" | "package"
    "intent": {
        "issue_type": "scratch",    # what USER claims (unified name — no damage_type)
        "object_part": "hood",
        "severity_hint": "low",
        "confidence": 0.82,
        "injection_flags": [],
        "raw_claim_text": "...",    # populated when confidence < 0.6
        "intent_low_confidence": false,
        "is_multi_part_claim": false,
        "secondary_issue_type": null,
        "secondary_object_part": null
    },
    "images": [
        {
            "image_id": "img_1",
            "valid_for_review": true,
            "damage_visible": true,
            "issue_type": "dent",           # what VLM OBSERVED
            "object_part": "hood",
            "severity": "medium",
            "image_quality_flags": ["blurry_image"],
            "grounding_description": "...",
            "wrong_object": false,
            "claimed_part_visible": true    # computed by DAG post-processor, not VLM
        }
    ],
    "history": {
        "past_claim_count": 7,
        "last_90_days_claim_count": 4,
        "history_flags": ["user_history_risk"],
        "history_summary": "..."
    },
    "requirements": [
        {
            "requirement_id": "REQ_CAR_BODY_PANEL",
            "minimum_image_evidence": "..."
        }
    ]
}
```

Note the unified `issue_type` naming: both `intent.issue_type` (claimed) and `images[*].issue_type` (observed) use the same field name. The system prompt explains this explicitly to prevent the agent from confusing them.

### Tool palette

| Tool | Purpose | When to call |
|---|---|---|
| `re_inspect_image(image_id, question)` | Focused VLM re-query on a single image | MANDATORY if any image has non-empty `image_quality_flags`; also use when extraction seems ambiguous |
| `get_user_history_details(user_id)` | Raw user history row | Only if history summary is insufficient for risk judgment |
| `get_evidence_rule(claim_object, issue_family)` | Full evidence rule text | Only if rule text is needed to determine `evidence_standard_met` |
| `emit_verdict(...)` | **TERMINAL** — emits all 10 verdict fields | Final action; called exactly once |

### Loop topology

```
Initial turn (turn=0):
  → send system_prompt + artifact_bundle JSON
  ← model responds with a tool_call

Loop (turns 0..MAX_TURNS-1 = 0..3):
  if tool_call == emit_verdict → return verdict (early exit)
  else → dispatch tool, append FunctionResponse, continue

After loop exhausted (turn MAX_TURNS, outside loop):
  → send forced message: "Call emit_verdict NOW with best assessment"
  ← model responds (expected: emit_verdict)
  if emit_verdict → return verdict
  else → return FALLBACK_VERDICT (not_enough_information + manual_review_required)
```

**MAX_TURNS = 4** (the main loop body runs at most 4 times). The forced final emit is an *additional* call outside the loop — 5 total API calls maximum per claim. This is the "off-by-one fix" (see Defenses section).

**`tool_config={"function_calling_config": {"mode": "ANY"}}`** is set globally so the model always responds with a function call, never plain text. This eliminates the "text instead of tool call" fallback branch, but a defensive text-response handler is still included for resilience.

### Variant A/B toggle

```python
@dataclass
class VerdictAgentConfig:
    max_turns: int = 4
    variant: str = "A"   # "A" = full tool palette; "B" = emit_verdict only
    log_dir: str = r"code\.logs\verdict"
```

**Variant A:** All 4 tools registered. Agent may call `re_inspect_image`, `get_user_history_details`, `get_evidence_rule` before emitting verdict.

**Variant B:** Only `emit_verdict` registered. Agent must emit on turn 0. This is the direct-to-verdict baseline with no intermediate tool use.

The evaluation harness (R7) runs both variants on the 20 `sample_claims.csv` rows and records accuracy, tool call counts, and per-claim verdict diffs. This produces the A/B comparison table required for the evaluation report and interview demo.

### Termination conditions

| Condition | Action |
|---|---|
| `emit_verdict` received in loop | Return verdict immediately |
| Loop exhausted (turn == MAX_TURNS) | Send forced emit message outside loop |
| Forced emit returns `emit_verdict` | Return verdict |
| Forced emit returns non-tool or wrong tool | Return `FALLBACK_VERDICT` |
| Any unhandled exception | Catch, log, return `FALLBACK_VERDICT` |

---

## Provider notes

### Gemini function-calling syntax

This project is **locked to `gemini-2.5-flash` via `google-generativeai>=0.8`**. The SDK uses `FunctionDeclaration` + `Tool`, NOT OpenAI's `tools=[{"type": "function", ...}]` format.

```python
import google.generativeai as genai
from google.generativeai.types import FunctionDeclaration, Tool

re_inspect_decl = FunctionDeclaration(
    name="re_inspect_image",
    description="Re-examine a specific image with a targeted question...",
    parameters={
        "type": "object",
        "properties": {
            "image_id": {"type": "string", "description": "Image ID to re-inspect, e.g. 'img_1'"},
            "question": {"type": "string", "description": "Specific yes/no or short-answer question about the image"}
        },
        "required": ["image_id", "question"]
    }
)

tool = Tool(function_declarations=[
    re_inspect_decl,
    get_user_history_details_decl,
    get_evidence_rule_decl,
    emit_verdict_decl
])

model = genai.GenerativeModel(
    "gemini-2.5-flash",
    tools=[tool],
    tool_config={"function_calling_config": {"mode": "ANY"}}  # force tool use on every turn
)

chat = model.start_chat()
response = chat.send_message(initial_message)

# Inspect tool call:
part = response.candidates[0].content.parts[0]
fn_call = part.function_call   # has .name and .args (dict-like)

# Send tool result back:
from google.generativeai.types import content_types
tool_response_part = content_types.to_function_response_part(
    fn_call.name,
    result_dict
)
response2 = chat.send_message(tool_response_part)
```

### The missing `parallel_tool_calls=False` flag

**Gemini does not have an equivalent of OpenAI's `parallel_tool_calls=False`.**  

In the OpenAI plan this flag prevented the model from returning `[re_inspect_image, emit_verdict]` in the same turn (which would leave one tool call unacknowledged). Gemini can also return multiple `function_call` parts in a single response.

**Mitigation (Gemini-specific deviation):**

After each `chat.send_message()`, iterate over ALL parts in `response.candidates[0].content.parts`:

1. If **any** part has `function_call.name == "emit_verdict"`, extract and return that verdict immediately. Other function calls in the same response are discarded (logged as `[MULTI_TOOL_DISCARD]`).
2. If **no** `emit_verdict` is present but multiple `function_call` parts exist, execute **only the first one** (index 0) and re-prompt with: `"Process one tool at a time. I have responded to your first tool call. Continue reasoning, or call emit_verdict when done."`
3. If only one `function_call` part: normal path.

This approach preserves conversation state (every tool call that is executed gets a response) while preventing the silent-drop race condition. **Document this deviation explicitly in code comments** and in the evaluation report.

### Rate limits (free tier)

Gemini free tier: ~10 RPM. With MAX_TURNS=4, worst case is 5 API calls per claim (4 loop turns + 1 forced final). Plan for effective throughput of ~2 claims/minute at concurrency=1. Use `asyncio.Semaphore(2)` for across-claim parallelism on the free tier. Adjust if using a paid tier.

---

## Defenses against critique findings

### FM-1 / `focus_region` removed (critique-a)

**Issue:** The pre-plan defined `re_inspect_image(image_id, focus_region, question)` but the implementation had no spatial zoom capability. The `focus_region` parameter was accepted by the LLM and silently dropped, making the tool vestigially identical to the initial extraction.

**Fix applied in design:** `focus_region` is **not** in the `FunctionDeclaration` for `re_inspect_image`. The tool's description explicitly states: *"This tool asks the VLM a different question about the same full image — it does not zoom in spatially. Use a precise question to elicit focused reasoning."* The tool's value is cognitive focus (targeted question → different reasoning path), not spatial zoom. This is honest and still produces demonstrably different results on quality-flagged images.

### Off-by-one loop termination fix (critique-a WBC-2 / critique-b §4)

**Issue:** The original loop appended the forced emit message at `turn == MAX_TURNS - 1` as a `messages.append()` but then immediately exited the loop without ever calling `call_llm` with that message. The model never saw the forced instruction.

**Fix applied in design:** The forced emit message is sent as an **additional API call outside the main loop**. The loop runs `for turn in range(MAX_TURNS)` with no force-message logic inside it. After the loop exits (due to turn exhaustion, not early return), a separate `chat.send_message(FORCE_EMIT_MSG)` is made. This is unambiguously correct — the model always receives and responds to the forced instruction.

### Unified `issue_type` naming (critique-a FM-3)

**Issue:** The pre-plan intent parser returned `damage_type` while the VLM extractor and `emit_verdict` both used `issue_type`. The bundle delivered to the agent had `intent.damage_type` vs. `images[*].issue_type` — two names for semantically equivalent fields, with no disambiguation in the system prompt.

**Fix applied in design:** The intent parser (R2) is specified to output `issue_type` in its JSON schema. The artifact bundle has `intent.issue_type` and `images[*].issue_type` — the same field name throughout. The system prompt reinforces this: *"intent.issue_type = what the USER CLAIMS; images[*].issue_type = what the VLM OBSERVED. Your job is to compare them."*

### Parallel-tool race mitigation (Gemini-specific)

**Issue:** Gemini has no `parallel_tool_calls=False` flag. The model may return `[re_inspect_image(...), emit_verdict(...)]` in one response, causing one tool call to be unacknowledged.

**Fix applied in design:** See Provider notes §"The missing `parallel_tool_calls=False` flag". The dispatch loop checks for `emit_verdict` first across all parts; if present, it wins immediately. If multiple non-terminal tools are returned, only the first is executed and a re-prompt constrains the model to one tool at a time. All discards are logged as `[MULTI_TOOL_DISCARD]`.

### Mandatory `re_inspect_image` rule wired in system prompt + post-hoc validator

**Issue (critique-b V3):** If the agent never calls `re_inspect_image` in the demo, the "hybrid agentic" claim collapses to "a DAG with an LLM at the end."

**Fix applied in design:**  
1. **System prompt rule:** *"If ANY image in the bundle has a non-empty `image_quality_flags` list, you MUST call `re_inspect_image` on that image before calling `emit_verdict`. This is not optional."*  
2. **Post-hoc validator in `run_verdict_agent`:** After receiving `emit_verdict`, check the tool call log for the current claim. If any image had non-empty `image_quality_flags` and no `re_inspect_image` call appears in the log, log a `[MANDATORY_REINSPECT_SKIPPED]` warning and — for Variant A only — inject one synthetic `re_inspect_image` result into the conversation and re-request `emit_verdict`. This ensures the demo always has visible re-inspection calls on quality-flagged images.

### `supports_claimed_part` removed (FM-2 — R3's concern, noted here for completeness)

The `supports_claimed_part` field is not in the VLM extractor output (R3 owns this fix). The artifact bundle instead carries `claimed_part_visible` per image, computed deterministically by the DAG post-processor. The agent receives a reliable boolean rather than a biased VLM guess.

### A/B comparison built in (critique-b §1)

The demo story requires *measured* A/B results, not a planned A/B test. The Variant A/B toggle is a constructor parameter on `VerdictAgentConfig` — the evaluation harness (R7) runs both variants, records accuracy per field, per-claim verdict diffs, tool call counts, and cost/latency. The evaluation report must include the actual numbers before submission. If Variant A does not outperform Variant B on `claim_status` accuracy, the evaluation report must honestly acknowledge this and reframe the tool layer as a safety net / coverage mechanism.

---

## Acceptance criteria

| # | Criterion | How verified |
|---|---|---|
| AC-1 | ≥ 15/20 `claim_status` exact match on `dataset/sample_claims.csv` (Variant A) | R7 evaluation harness output |
| AC-2 | ≥ 5 `re_inspect_image` calls logged across the 20 sample claims | Count `[AGENT_TOOL]` lines with `tool=re_inspect_image` in `code\.logs\verdict\` |
| AC-3 | At least 1 claim where `re_inspect_image` demonstrably changes verdict vs. initial extraction (logged, named in eval report) | Compare Variant A log verdict vs. Variant B verdict for same claim; diff must show `claim_status` or `severity` change |
| AC-4 | All 5 injection cases (008, 036, 040, 048, 055) have `text_instruction_present` in `risk_flags` | Row-level check in R7 harness |
| AC-5 | Variant B (emit_verdict only) runs end-to-end without errors on all 20 sample claims | R7 harness Variant B pass |
| AC-6 | No claim log shows > 4 turns in the main loop (MAX_TURNS=4 enforced) | Check `turn` field in JSONL logs; max loop turn must be ≤ 3 (0-indexed) |
| AC-7 | **Demo criterion:** Running `python code\verdict_agent.py --demo --case case_007` (or equivalent) prints tool call log to stdout and writes a per-claim JSONL to `code\.logs\verdict\` within 30 seconds | Manual verification before submission |
| AC-8 | Forced final emit_verdict outside the loop is triggered at least once across the 20 sample claims (verifiable in logs) | Look for `turn=4` (MAX_TURNS) in JSONL logs |

---

## Child tasks

| ID | Slug | Title | Est. hours |
|---|---|---|---|
| R5-T1 | `define-tool-declarations` | Define all 4 `FunctionDeclaration` objects with Gemini-correct parameter schemas | 1.0 |
| R5-T2 | `system-prompt` | Write system prompt — enum constraints, injection defense, mandatory re_inspect rule | 1.5 |
| R5-T3 | `agent-loop` | Implement agent loop (MAX_TURNS=4) + forced final emit_verdict outside loop | 2.0 |
| R5-T4 | `tool-dispatcher-logging` | Tool dispatcher + `_log_tool_call()` instrumentation writing per-claim JSONL | 1.5 |
| R5-T5 | `ab-toggle-smoke-test` | Variant A/B toggle + integration smoke test on 3 sample claims | 1.5 |

**Total estimated implementation:** 7.5 hours

---

## Open questions

1. **Multi-tool response ordering:** When Gemini returns multiple `function_call` parts, is the `emit_verdict` always the last part, or can it appear first? The dispatch logic must handle both orderings — verify against Gemini SDK behavior with a unit test.

2. **Forced emit compliance:** If `tool_config={"mode": "ANY"}` is set, can the forced turn ask for `emit_verdict` specifically via `tool_config={"mode": "ANY", "allowed_function_names": ["emit_verdict"]}`? If the SDK supports per-message `tool_config` override, use it on the forced turn to guarantee compliance.

3. **Gemini `chat.send_message` vs. `generate_content`:** The `start_chat()` API maintains history internally. For the forced final emit (outside the loop), confirm the chat history state is still valid after MAX_TURNS turns. If history becomes too long, implement a trim-to-last-N-turns fallback.

4. **Log directory creation:** `code\.logs\verdict\` must be created if missing (including intermediate directories). Confirm this is handled in `VerdictAgentConfig.__post_init__` or module-level init, not in the hot path.

5. **Injection case IDs:** Cases 008, 036, 040, 048, 055 are identified as injection cases in the sample set. Verify these IDs against `dataset\sample_claims.csv` before hard-coding them in the acceptance criteria test.

---

## References

- `C:\Users\aditysharma\.copilot\session-state\9447765a-7e91-4b14-9426-c2da918e17ef\files\plans\05-hybrid-dag-agent\post.md` — Winning architecture (§5 Verdict Agent, §Hours 3.5–5.5)
- `C:\Users\aditysharma\.copilot\session-state\9447765a-7e91-4b14-9426-c2da918e17ef\files\plans\05-hybrid-dag-agent\critique-a.md` — FM-1 (focus_region), FM-3 (naming), WBC-2 (off-by-one)
- `C:\Users\aditysharma\.copilot\session-state\9447765a-7e91-4b14-9426-c2da918e17ef\files\plans\05-hybrid-dag-agent\critique-b.md` — §1 (A/B evidence), §4 (race condition), V3 (re_inspect demo)
- `C:\Repos\hackerrank-orchestrate-aditya\problem_statement.md` — enum values, output schema
- `C:\Repos\hackerrank-orchestrate-aditya\dataset\sample_claims.csv` — 20 labeled examples
- R2 requirement doc — intent parser output schema (source of `intent.issue_type`)
- R3 requirement doc — VLM extractor output schema (source of `images[*].issue_type`, `image_quality_flags`)
- R4 requirement doc — history + evidence lookup interfaces
- R6 requirement doc — `Verdict` dataclass schema (return type of `run_verdict_agent`)
