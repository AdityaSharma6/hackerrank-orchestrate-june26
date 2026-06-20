# R7-T1 — Per-Field Accuracy Scorer

**Parent requirement:** R7 — Evaluation Harness + A/B Comparison  
**Status:** Planning  
**Estimated effort:** 1.5 h  
**Depends on:** nothing (pure scorer logic, no pipeline calls)

---

## Goal

Implement the accuracy scorer module that the rest of the evaluation harness calls. The existing uncommitted scaffolding in `code/evaluation/main.py` already has the right shape — this task formalises and extends it into a reusable module with unit tests.

Set-valued fields (`risk_flags`, `supporting_image_ids`) require special handling: order is irrelevant, the separator is `;`, and `none` is the empty sentinel. A naive string comparison will produce misleadingly low accuracy for these fields. This task gets the math right before any variant runners are wired in.

---

## Files to Create / Modify

| File | Action |
|---|---|
| `code/evaluation/scorer.py` | **Create** — scorer module extracted from `main.py` scaffolding |
| `code/evaluation/main.py` | **Modify** — import from `scorer.py`; remove duplicated scorer logic |
| `code/evaluation/tests/test_scorer.py` | **Create** — unit tests |

---

## Scorer API

```python
# code/evaluation/scorer.py

SCORED_COLUMNS = [
    "evidence_standard_met",
    "risk_flags",
    "issue_type",
    "object_part",
    "claim_status",
    "supporting_image_ids",
    "valid_image",
    "severity",
]

SET_VALUED = {"risk_flags", "supporting_image_ids"}


def score_predictions(
    predictions: list[dict[str, str]],
    gold_rows: list[dict[str, str]],
) -> dict:
    """
    Returns a metrics dict:
    {
      "per_field": {col: {"correct": int, "total": int, "accuracy": float}},
      "set_metrics": {col: {"tp": int, "pred": int, "gold": int,
                            "precision": float, "recall": float, "f1": float}},
      "overall_macro": float,
    }
    """
    ...
```

The returned dict is the canonical shape consumed by R7-T3 and R7-T4.

---

## Implementation Notes

### Exact-match helper

```python
def _norm(v: str) -> str:
    return (v or "").strip().lower()

def _as_set(v: str) -> set[str]:
    return {x.strip().lower() for x in (v or "").split(";") if x.strip()}

def _match(col: str, pred: str, gold: str) -> bool:
    if col in SET_VALUED:
        return _as_set(pred) == _as_set(gold)
    return _norm(pred) == _norm(gold)
```

### Set-valued micro precision / recall / F1

```python
def _set_metrics(pred: str, gold: str) -> tuple[int, int, int]:
    """Returns (true_positives, len(pred_set), len(gold_set)).
    Excludes 'none' sentinel from both sides before counting."""
    p = _as_set(pred) - {"none"}
    g = _as_set(gold) - {"none"}
    return len(p & g), len(p), len(g)
```

Micro aggregation: sum `tp`, `pred_count`, `gold_count` across all rows, then compute global P/R/F1 once. Do **not** average per-row F1 (macro averaging is misleading when most rows have `none`).

### Edge cases to handle

- `gold` or `pred` is empty string → treat as `"none"` for set fields, `""` for scalar fields
- `gold` is `"none"` and `pred` is `""` → **should match** (normalise both to empty set)
- Capitalisation differences → always `.lower()` before compare
- Extra whitespace around `;` separators → strip each token

---

## Unit Tests

File: `code/evaluation/tests/test_scorer.py`

| Test | What it checks |
|---|---|
| `test_exact_match_scalar` | `"supported"` == `"supported"` → True; `"supported"` != `"contradicted"` → False |
| `test_exact_match_case_insensitive` | `"Supported"` == `"supported"` → True |
| `test_set_match_order_independent` | `"blurry_image;wrong_angle"` == `"wrong_angle;blurry_image"` → True |
| `test_set_none_sentinel` | `"none"` == `""` → True for set-valued fields |
| `test_set_metrics_basic` | `pred="a;b"` vs `gold="b;c"` → tp=1, pred=2, gold=2 |
| `test_set_metrics_excludes_none` | `pred="none"` vs `gold="none"` → tp=0, pred=0, gold=0 |
| `test_score_predictions_shape` | Returns dict with `per_field`, `set_metrics`, `overall_macro` keys |
| `test_score_predictions_perfect` | All predictions match gold → all accuracies = 1.0 |
| `test_score_predictions_all_wrong` | No predictions match gold → all accuracies = 0.0 |

Run with: `python -m pytest code/evaluation/tests/test_scorer.py -v`

---

## Acceptance Criteria

- `score_predictions()` returns the canonical dict shape described above
- All 9 unit tests pass
- `_norm("None") == _norm("none") == _norm("")` for set-valued fields (empty-sentinel contract)
- No imports from `code.main` — scorer is a standalone module

---

## Open Questions

- Should `overall_macro` weight all 8 columns equally, or weight `claim_status` higher? Current plan: equal weights (simpler, defensible). Revisit if R8 requests a weighted metric.
