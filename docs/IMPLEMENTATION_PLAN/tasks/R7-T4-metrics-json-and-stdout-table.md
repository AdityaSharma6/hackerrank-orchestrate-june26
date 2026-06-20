# R7-T4 — metrics.json Dump + Stdout Table Formatting

**Parent requirement:** R7 — Evaluation Harness + A/B Comparison  
**Status:** Planning  
**Estimated effort:** 1 h  
**Depends on:** R7-T1 (scorer), R7-T2 (runner), R7-T3 (confusion matrix + diff)

---

## Goal

Assemble all scorer, matrix, diff, and token-usage outputs into a single `metrics.json` file that R8 (evaluation report) can consume without re-running the pipeline. Also owns the final stdout table rendering so the live review experience is clean and legible.

This task is the "plumbing and polish" task — it does not compute anything new, but it is what determines whether the evaluation harness looks professional in a demo and whether R8 can be written without manual copy-paste.

---

## Files to Create / Modify

| File | Action |
|---|---|
| `code/evaluation/report.py` | **Create** — metrics.json writer + stdout table formatter |
| `code/evaluation/main.py` | **Modify** — call `write_metrics_json()` and `print_summary_table()` at the end of `main()` |

---

## metrics.json Schema

```json
{
  "schema_version": "1.0",
  "generated_at": "<ISO-8601 timestamp>",
  "sample_csv": "dataset/sample_claims.csv",
  "gold_row_count": 20,

  "variant_a": {
    "predictions_csv": "code/evaluation/eval_predictions_variant_a.csv",
    "elapsed_seconds": 118.4,
    "per_field": {
      "evidence_standard_met": {"correct": 18, "total": 20, "accuracy": 0.90},
      "risk_flags":            {"correct": 14, "total": 20, "accuracy": 0.70},
      "issue_type":            {"correct": 17, "total": 20, "accuracy": 0.85},
      "object_part":           {"correct": 16, "total": 20, "accuracy": 0.80},
      "claim_status":          {"correct": 17, "total": 20, "accuracy": 0.85},
      "supporting_image_ids":  {"correct": 15, "total": 20, "accuracy": 0.75},
      "valid_image":           {"correct": 19, "total": 20, "accuracy": 0.95},
      "severity":              {"correct": 14, "total": 20, "accuracy": 0.70}
    },
    "set_metrics": {
      "risk_flags":           {"tp": 9, "pred": 12, "gold": 11, "precision": 0.75, "recall": 0.82, "f1": 0.78},
      "supporting_image_ids": {"tp": 17, "pred": 18, "gold": 18, "precision": 0.94, "recall": 0.94, "f1": 0.94}
    },
    "confusion_matrix": {
      "supported_supported": 14,
      "supported_contradicted": 0,
      "supported_not_enough_information": 1,
      "contradicted_supported": 0,
      "contradicted_contradicted": 3,
      "contradicted_not_enough_information": 0,
      "not_enough_information_supported": 1,
      "not_enough_information_contradicted": 0,
      "not_enough_information_not_enough_information": 1
    },
    "overall_macro_accuracy": 0.825,
    "token_usage": {
      "total_input_tokens": 48200,
      "total_output_tokens": 6100,
      "cached_input_tokens": 0,
      "cache_hit_rate": 0.0
    }
  },

  "variant_b": {
    "predictions_csv": "code/evaluation/eval_predictions_variant_b.csv",
    "elapsed_seconds": 6.2,
    "per_field": { "...": "same shape as variant_a.per_field" },
    "set_metrics": { "...": "same shape" },
    "confusion_matrix": { "...": "same shape" },
    "overall_macro_accuracy": 0.787,
    "token_usage": {
      "total_input_tokens": 4100,
      "total_output_tokens": 2050,
      "cached_input_tokens": 3900,
      "cache_hit_rate": 0.95
    }
  },

  "ab_diff": {
    "re_inspect_call_count": 4,
    "verdict_change_count": 2,
    "no_change_warning": false,
    "verdict_changes": [
      {
        "claim_id": "case_007",
        "variant_b_verdict": "not_enough_information",
        "variant_a_verdict": "supported",
        "re_inspect_calls": [
          {"image_id": "img_2", "question": "Is the crack visible on the windshield?"}
        ]
      }
    ],
    "re_inspect_only_no_change": [
      {
        "claim_id": "case_003",
        "variant_b_verdict": "supported",
        "variant_a_verdict": "supported",
        "re_inspect_calls": [
          {"image_id": "img_1", "question": "Is the scratch on the front bumper or the door?"}
        ]
      }
    ]
  },

  "total_elapsed_seconds": 124.6
}
```

Flatten the confusion matrix to `gold_pred` string keys (e.g., `"supported_contradicted"`) so R8 can index it without nested dict traversal.

---

## Stdout Table

`print_summary_table()` must produce a single consolidated view covering all key metrics. Target width: ≤ 120 columns.

### Required sections (in order)

1. **Header** — gold row count, sample CSV path, timestamp
2. **Per-field accuracy — side-by-side** (Variant A vs B)
3. **Set-valued metrics** (risk_flags and supporting_image_ids, one block each)
4. **claim_status confusion matrix** (Variant A then Variant B, stacked)
5. **A/B diff summary** (re-inspect call count, verdict change count, one line per changed claim)
6. **Token usage + cache hit rate** (Variant A and Variant B)
7. **Overall timing**

### Example per-field accuracy block

```
=== Per-field accuracy (Variant A vs Variant B) — 20 gold rows ===
Field                         Variant A         Variant B         Delta
evidence_standard_met         18/20  (90%)      17/20  (85%)       +5pp
risk_flags                    14/20  (70%)      12/20  (60%)      +10pp
issue_type                    17/20  (85%)      17/20  (85%)        0pp
object_part                   16/20  (80%)      15/20  (75%)       +5pp
claim_status                  17/20  (85%)      15/20  (75%)      +10pp
supporting_image_ids          15/20  (75%)      15/20  (75%)        0pp
valid_image                   19/20  (95%)      19/20  (95%)        0pp
severity                      14/20  (70%)      13/20  (65%)       +5pp
─────────────────────────────────────────────────────────────────────
Overall macro                          82.5%             78.7%      +3.8pp
```

The `Delta` column (A − B) is the clearest signal of how much the tool palette helps. Make it visible.

---

## Writer Function

```python
# code/evaluation/report.py

import json
from pathlib import Path


def write_metrics_json(
    metrics: dict,
    output_path: str = "code/evaluation/metrics.json",
) -> None:
    """Writes metrics dict to JSON with indent=2. Overwrites if exists."""
    Path(output_path).parent.mkdir(parents=True, exist_ok=True)
    with open(output_path, "w", encoding="utf-8") as f:
        json.dump(metrics, f, indent=2, ensure_ascii=False)
    print(f"\nMetrics written to {output_path}")


def build_metrics_dict(
    result_a,           # VariantResult
    result_b,           # VariantResult
    scores_a: dict,     # from scorer.score_predictions()
    scores_b: dict,
    matrix_a: dict,
    matrix_b: dict,
    diff: dict,
    sample_csv: str,
    gold_row_count: int,
) -> dict:
    """Assembles the canonical metrics dict from all analysis outputs."""
    ...


def print_summary_table(metrics: dict) -> None:
    """Renders all metrics sections to stdout. No external dependencies."""
    ...
```

---

## Acceptance Criteria

- `metrics.json` written to `code/evaluation/metrics.json`
- All top-level keys present: `schema_version`, `generated_at`, `sample_csv`, `gold_row_count`, `variant_a`, `variant_b`, `ab_diff`, `total_elapsed_seconds`
- Confusion matrix keys use `gold_pred` flat naming (e.g., `"supported_not_enough_information"`)
- `print_summary_table()` output fits within 120 columns without wrapping
- Delta column in per-field table shows A − B in percentage points with sign
- `write_metrics_json()` does not raise if `code/evaluation/` dir doesn't exist (creates it)
- `metrics.json` is valid JSON (parse-able by `json.loads()` with no errors)

---

## Open Questions

- **metrics.json location:** Should it be `code/evaluation/metrics.json` or repo root `evaluation/metrics.json`? Current plan: `code/evaluation/metrics.json` (keeps all eval artefacts together). R8 owner should confirm this path before finalising.
- **Overwrite behaviour:** If `metrics.json` already exists from a prior run, overwrite silently or prompt? Suggest: overwrite silently (evaluation runs are idempotent by design).
- **Colour output:** Should Delta column use ANSI colour codes (green for positive deltas)? Suggest: opt-in via `EVAL_COLOR=1` env var, default off (log-file-friendly output).
