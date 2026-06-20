# R7-T2 — Variant A/B Runner

**Parent requirement:** R7 — Evaluation Harness + A/B Comparison  
**Status:** Planning  
**Estimated effort:** 2 h  
**Depends on:** R7-T1 (scorer), R1 (LLM client + cache), R5 (pipeline runner / `process_claims`)

---

## Goal

Invoke the production pipeline **twice** against `dataset/sample_claims.csv` — once with the Variant A tool palette (full tools) and once with Variant B (emit_verdict only) — and write both prediction CSVs. The runner must be rate-limit-aware and structured so that Variant B benefits from Variant A's cache warm-up, making the combined eval run complete in roughly the time of a single cold run.

This task also captures per-claim tool-call logs from each variant and passes them downstream to R7-T3. Getting the instrumentation contract right here is the key coordination point with R4/R5.

---

## Files to Create / Modify

| File | Action |
|---|---|
| `code/evaluation/runner.py` | **Create** — variant runner module |
| `code/evaluation/main.py` | **Modify** — call `run_variants()` from runner module |

---

## Runner API

```python
# code/evaluation/runner.py

from dataclasses import dataclass, field
from typing import Literal

VariantName = Literal["A", "B"]


@dataclass
class VariantResult:
    variant: VariantName
    predictions: list[dict[str, str]]          # one dict per claim row
    tool_call_log: list[dict]                  # one entry per claim (see schema below)
    elapsed_seconds: float
    token_usage: dict                          # see token usage schema below


def run_variants(
    sample_csv: str,
    output_dir: str,
    config_base,                               # PipelineConfig from R5
    semaphore: int = 2,
) -> tuple[VariantResult, VariantResult]:
    """
    Runs the pipeline for Variant A then Variant B.
    Writes:
      - {output_dir}/eval_predictions_variant_a.csv
      - {output_dir}/eval_predictions_variant_b.csv
    Returns (result_a, result_b).
    """
    ...
```

---

## Variant Configuration

Variant A and Variant B differ **only** in the tool list passed to the verdict agent. Everything else — DAG phase, rate limits, output column order — is identical.

```python
def _make_config(base_config, variant: VariantName):
    cfg = base_config.copy()        # shallow copy or dataclass replace
    if variant == "A":
        cfg.verdict_tools = ["re_inspect_image", "get_user_history_details",
                             "get_evidence_rule", "emit_verdict"]
    else:  # Variant B
        cfg.verdict_tools = ["emit_verdict"]
    return cfg
```

The `verdict_tools` field must be added to `PipelineConfig` in R5 (coordinate with R5 owner). Confirm that the DAG phase ignores `verdict_tools` entirely so cache keys are not polluted.

---

## Execution Order and Cache Strategy

```
1. Run Variant A (cold):
   - semaphore=2 (rate-limit safe at 10 RPM)
   - All DAG phase calls are cache-MISS on first run → populate R1 cache
   - Verdict agent calls (Variant A tool palette) are also cache-MISS

2. Run Variant B (warm):
   - semaphore=10 (DAG phase is all cache-HIT, verdict calls are new but cheap)
   - DAG phase cache-HIT rate should be ~100%
   - Only 20 new verdict agent calls (~200 tokens each)
   - Expected elapsed: < 10 seconds
```

The runner must run Variant A **to completion and cache flush** before starting Variant B. Do not use `asyncio.gather` across variants.

---

## Tool-Call Log Schema

R7-T3 needs to know, per claim, which tools Variant A called and what the verdict was before and after `re_inspect_image`. The pipeline (R5) must expose this. Preferred contract:

```python
# Returned from process_claims() alongside predictions
tool_call_log_entry = {
    "claim_id": "case_001",           # derived from image_paths or row index
    "variant": "A",
    "tools_called": [
        {
            "tool_name": "re_inspect_image",
            "args": {"image_id": "img_1", "question": "Is the dent on the rear bumper?"},
            "turn_index": 2
        },
        ...
    ],
    "verdict_turn_index": 3,          # which turn emitted emit_verdict
    "final_verdict": "supported"
}
```

If R5 cannot return this as a structured return value, fall back to reading a JSONL sidecar file written by the pipeline (e.g., `code/evaluation/tool_calls_variant_a.jsonl`). Document the chosen contract in a comment at the top of `runner.py`.

---

## Token Usage Schema

```python
token_usage = {
    "total_input_tokens": int,
    "total_output_tokens": int,
    "cached_input_tokens": int,         # from R1 cache hit instrumentation
    "cache_hit_rate": float,            # cached_input_tokens / total_input_tokens
    "per_claim": [
        {"claim_id": str, "input_tokens": int, "output_tokens": int, "cached": bool}
    ]
}
```

Token counts must be read from R1's `llm_client` instrumentation, not estimated. If R1 does not expose these yet, log a warning and populate with zeros.

---

## Output CSV Requirements

Both prediction CSVs must have **exactly** the 14-column order specified in `OUTPUT_COLUMNS` (from `code/schemas.py`):
```
user_id, image_paths, user_claim, claim_object, evidence_standard_met,
evidence_standard_met_reason, risk_flags, issue_type, object_part,
claim_status, claim_status_justification, supporting_image_ids,
valid_image, severity
```

Pass-through columns (`user_id`, `image_paths`, `user_claim`, `claim_object`) must be copied from the input CSV verbatim.

---

## Acceptance Criteria

- Both CSVs written to `code/evaluation/` with correct 14-column order
- Variant B run starts only after Variant A completes
- Variant B elapsed time < 10 seconds on a warm cache (verified by assertion or printed timing)
- Tool-call log is returned (or written to sidecar) with at least `claim_id`, `tools_called`, `final_verdict` per row
- Token usage dict is returned with at least `total_input_tokens`, `cached_input_tokens`, `cache_hit_rate`
- Semaphore of 2 used for Variant A cold run; no `429` errors under normal conditions

---

## Open Questions

- **R5 instrumentation contract:** Does `process_claims()` return tool-call logs, or must they be captured via a sidecar file? This is the highest-risk coordination point. R7-T2 owner should align with R5 owner before implementation starts.
- **Config copy mechanism:** Is `PipelineConfig` a dataclass (use `dataclasses.replace`) or a plain dict? Clarify with R5 before writing `_make_config`.
- **Claim ID derivation:** The input CSV has no explicit `claim_id` column. Options: use row index, derive from `image_paths` (e.g., `case_001` from `images/sample/case_001/img_1.jpg`), or use `user_id`. Suggest: derive from `image_paths` directory name for human readability.
