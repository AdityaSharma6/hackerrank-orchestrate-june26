# R5-T4 — Tool Dispatcher + `_log_tool_call()` Instrumentation

**Requirement:** R5 — Verdict Agent  
**Status:** Pending  
**Estimated hours:** 1.5  
**File(s):** `code\verdict_agent.py` (`_dispatch_tool`, `_log_tool_call`, log directory setup)  
**Depends on:** R4 (history + evidence lookup interfaces), R3 (re_inspect VLM call interface)

---

## Objective

Implement two things that make the verdict agent observable and debuggable:

1. **`_dispatch_tool`** — the function that executes each non-terminal tool call by routing to R3 (re_inspect), R4 (history lookup, evidence lookup), or raising an error for unknown tool names.
2. **`_log_tool_call`** — writes one JSON line to a per-claim JSONL file in `code\.logs\verdict\`. These logs are the evidence for the interview demo and the A/B comparison.

The logs serve three audiences:
- **Demo:** Show `[AGENT_TOOL] re_inspect_image` calls in the terminal to prove real agentic behavior
- **Evaluation (R7):** Count tool calls per variant, find claims where tool calls changed the verdict
- **Debugging:** Full args + result summary per turn for fast root-cause analysis

---

## Background

Tool dispatch is the seam between the agent loop (pure Gemini SDK logic) and the rest of the system (VLM extractor, history lookup, evidence lookup). It must be a thin routing layer — no business logic, just call the right function and return the result.

Logging at this layer captures the ground truth of what the agent actually did on each claim. The log file is the only reliable record because Gemini's response objects are not serializable as-is.

---

## Implementation specification

### Log directory setup

```python
import os
import json
import logging
from pathlib import Path
from datetime import datetime, timezone

logger = logging.getLogger(__name__)


def _ensure_log_dir(log_dir: str) -> Path:
    """Create log directory (including parents) if it doesn't exist."""
    path = Path(log_dir)
    path.mkdir(parents=True, exist_ok=True)
    return path
```

Call `_ensure_log_dir` once in `VerdictAgentConfig.__post_init__`:

```python
@dataclass
class VerdictAgentConfig:
    max_turns: int = 4
    variant: str = "A"         # "A" = full tool palette; "B" = emit_verdict only
    log_dir: str = r"code\.logs\verdict"

    def __post_init__(self):
        _ensure_log_dir(self.log_dir)
```

### `_log_tool_call` — per-claim JSONL writer

```python
def _log_tool_call(
    turn: int,
    name: str,
    args: dict,
    result_summary: str,
    user_id: str,
    claim_id: str,
    config: VerdictAgentConfig
) -> None:
    """
    Append one JSON line to the per-claim log file.

    Log file path: <log_dir>/<user_id>_<claim_id>.jsonl
    Each line is a JSON object. The file grows one line per tool call per claim.

    Args:
        turn: Zero-indexed turn number within the agent loop (MAX_TURNS for forced turn).
        name: Tool name, e.g. "re_inspect_image", "emit_verdict", "MULTI_TOOL_DISCARD".
        args: Tool arguments dict (from function_call.args). Truncated to 500 chars total.
        result_summary: Short string summary of the tool result (≤200 chars).
        user_id: From artifact_bundle["user_id"].
        claim_id: From artifact_bundle["claim_id"].
        config: VerdictAgentConfig (for log_dir and variant).
    """
    log_path = Path(config.log_dir) / f"{user_id}_{claim_id}.jsonl"
    entry = {
        "ts": datetime.now(timezone.utc).isoformat(),
        "claim_id": claim_id,
        "user_id": user_id,
        "variant": config.variant,
        "turn": turn,
        "tool": name,
        "args": _truncate_args(args, max_chars=500),
        "result_summary": result_summary[:200]
    }
    try:
        with open(log_path, "a", encoding="utf-8") as f:
            f.write(json.dumps(entry, ensure_ascii=False) + "\n")
    except OSError as exc:
        # Never let logging failure crash the agent
        logger.error("[LOG_WRITE_FAILED] %s: %s", log_path, exc)

    # Also emit to structured logger for terminal visibility (demo-friendly)
    logger.info(
        "[AGENT_TOOL] claim=%s variant=%s turn=%d tool=%s args=%s",
        claim_id, config.variant, turn, name,
        json.dumps(_truncate_args(args, max_chars=150), ensure_ascii=False)
    )


def _truncate_args(args: dict, max_chars: int) -> dict:
    """Truncate string values in args dict to avoid bloated log lines."""
    result = {}
    for k, v in args.items():
        if isinstance(v, str) and len(v) > max_chars:
            result[k] = v[:max_chars] + f"...[truncated, total={len(v)}]"
        else:
            result[k] = v
    return result
```

### Example log file content

`code\.logs\verdict\user_023_case_007.jsonl`:

```jsonl
{"ts": "2026-06-19T21:30:01Z", "claim_id": "case_007", "user_id": "user_023", "variant": "A", "turn": 0, "tool": "re_inspect_image", "args": {"image_id": "img_1", "question": "Is the scratch on the hood surface-level or does it expose bare metal?"}, "result_summary": "Surface-level scratch, approx 8cm, no metal exposure visible. Paint intact."}
{"ts": "2026-06-19T21:30:03Z", "claim_id": "case_007", "user_id": "user_023", "variant": "A", "turn": 1, "tool": "emit_verdict", "args": {"claim_status": "supported", "severity": "low", ...}, "result_summary": "terminal"}
```

Terminal output (demo-visible):

```
INFO [AGENT_TOOL] claim=case_007 variant=A turn=0 tool=re_inspect_image args={"image_id": "img_1", "question": "Is the scratch..."}
INFO [AGENT_TOOL] claim=case_007 variant=A turn=1 tool=emit_verdict args={"claim_status": "supported", "severity": "low", ...}
```

### `_dispatch_tool` — routing function

```python
async def _dispatch_tool(
    name: str,
    args: dict,
    context: dict
) -> dict:
    """
    Execute a non-terminal tool call and return the result dict.

    context must contain:
        image_path_map: dict[str, str] — image_id -> absolute file path
        claim_object: str — for re_inspect context
        history_lookup: callable(user_id: str) -> dict
        requirements_lookup: callable(claim_object: str, issue_family: str) -> dict
        re_inspect_fn: callable(image_path: str, claim_object: str, question: str) -> dict

    Raises:
        ValueError: if tool name is unknown
        KeyError: if required args are missing
    """
    if name == "re_inspect_image":
        image_id = args["image_id"]
        question = args["question"]
        image_path = context["image_path_map"].get(image_id)
        if not image_path:
            return {"error": f"image_id '{image_id}' not found in context.image_path_map"}
        result = await context["re_inspect_fn"](
            image_path=image_path,
            claim_object=context["claim_object"],
            question=question
        )
        return result

    elif name == "get_user_history_details":
        user_id = args["user_id"]
        result = context["history_lookup"](user_id)
        if result is None:
            return {"error": f"No history found for user_id '{user_id}'"}
        return result

    elif name == "get_evidence_rule":
        claim_object = args.get("claim_object", context.get("claim_object", ""))
        issue_family = args["issue_family"]
        result = context["requirements_lookup"](claim_object, issue_family)
        if not result:
            return {"error": f"No evidence rule found for ({claim_object}, {issue_family})"}
        return result if isinstance(result, dict) else {"rules": result}

    else:
        raise ValueError(f"Unknown tool name: '{name}'")
```

### `re_inspect_fn` interface (what R3 must provide)

The `context["re_inspect_fn"]` is a callable provided by the orchestrator that wraps R3's VLM extractor with a focused question parameter:

```python
# Expected interface (defined in R3, called here)
async def re_inspect_image(
    image_path: str,
    claim_object: str,
    question: str
) -> dict:
    """
    Re-run a VLM call on the image with a specific question.
    Returns a dict with keys: answer (str), confidence (float), relevant_observations (str)
    """
```

The result dict is passed directly as the FunctionResponse back to Gemini.

---

## Log file conventions

| Field | Type | Notes |
|---|---|---|
| `ts` | ISO-8601 UTC string | Always UTC |
| `claim_id` | string | e.g. `"case_007"` |
| `user_id` | string | e.g. `"user_023"` |
| `variant` | `"A"` or `"B"` | For A/B filtering |
| `turn` | int | 0-indexed; `config.max_turns` = forced final turn |
| `tool` | string | Tool name, or sentinel like `"MULTI_TOOL_DISCARD"`, `"FALLBACK_VERDICT"`, `"ERROR"` |
| `args` | dict | Truncated to ≤500 chars total across all string values |
| `result_summary` | string | ≤200 chars |

**Sentinel `tool` values used by the loop (R5-T3):**

| Sentinel | Meaning |
|---|---|
| `NO_TOOL_CALL` | Model returned text instead of a function call |
| `MULTI_TOOL_DISCARD` | Multiple tool calls returned; non-first discarded |
| `FORCE_EMIT_ERROR` | Forced final emit failed with exception |
| `FALLBACK_VERDICT` | Fallback applied because all attempts failed |
| `MANDATORY_REINSPECT_SKIPPED` | Quality flags present but no re_inspect called |
| `ERROR` | Unhandled exception in any part of the loop |

---

## Acceptance criteria

- [ ] `_log_tool_call` writes one valid JSON line per call to `<log_dir>/<user_id>_<claim_id>.jsonl`
- [ ] `_log_tool_call` never raises — all file I/O errors are caught and logged via `logger.error`
- [ ] `_log_tool_call` also emits a line to the Python logger at INFO level (for terminal visibility)
- [ ] `_dispatch_tool` correctly routes to `re_inspect_fn`, `history_lookup`, and `requirements_lookup`
- [ ] `_dispatch_tool` returns `{"error": "..."}` (not raises) for missing image IDs or unknown user IDs
- [ ] `_dispatch_tool` raises `ValueError` for unknown tool names (so R5-T3 loop can log and fallback)
- [ ] Log directory is created in `VerdictAgentConfig.__post_init__`, not in the hot path
- [ ] `_truncate_args` truncates string values longer than 500 chars and appends `...[truncated, total=N]`
- [ ] Log files from a 20-claim sample run are present in `code\.logs\verdict\` with ≥5 `re_inspect_image` entries
- [ ] Variant B runs produce log files with only `emit_verdict` and no `re_inspect_image` entries

---

## Notes

- JSONL (one JSON object per line) is preferred over a JSON array file because it is append-safe — concurrent writes from multiple claims don't corrupt the file. Each claim writes to its own named file, further eliminating write conflicts.
- The log file naming convention `<user_id>_<claim_id>.jsonl` ensures one file per claim per run. If re-runs happen, lines append — the evaluator should group lines by `ts` to distinguish runs, or clear the log dir before each evaluation run.
- Never log raw `SYSTEM_PROMPT` or raw `initial_message` (the full artifact bundle JSON) in the JSONL. These are too large and may contain PII. Log only tool call args and result summaries.
- The `re_inspect_fn` callable in context is the integration point with R3. R3 must expose a function matching the interface above. If R3's interface changes, only `_dispatch_tool` needs to be updated.
