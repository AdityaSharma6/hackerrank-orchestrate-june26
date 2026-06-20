# R7-T3 — Confusion Matrix + Tool-Call Diff (A/B Verdict Change Analysis)

**Parent requirement:** R7 — Evaluation Harness + A/B Comparison  
**Status:** Planning  
**Estimated effort:** 1.5 h  
**Depends on:** R7-T2 (VariantResult with tool_call_log)

---

## Goal

This task produces the two outputs that make the A/B story concrete and defensible:

1. **Confusion matrix** — 3 × 3 grid (gold rows vs predicted columns) for `claim_status`, printed for each variant. This surfaces systematic errors (e.g., "Variant B always over-predicts `not_enough_information` when re-inspection would help").

2. **Tool-call diff** — for each claim where Variant A invoked `re_inspect_image`, compare Variant A's final verdict to Variant B's final verdict. Any row where they differ is the A/B demo evidence: a claim where having the tool actually changed the outcome.

The tool-call diff is the single most important output for answering the judge's *"what's actually agentic about this?"* question. Make it loud.

---

## Files to Create / Modify

| File | Action |
|---|---|
| `code/evaluation/analysis.py` | **Create** — confusion matrix + tool-call diff functions |
| `code/evaluation/main.py` | **Modify** — call analysis functions after `run_variants()` |

---

## Confusion Matrix

### Function signature

```python
# code/evaluation/analysis.py

CLAIM_STATUS_LABELS = ["supported", "contradicted", "not_enough_information"]


def build_confusion_matrix(
    predictions: list[dict[str, str]],
    gold_rows: list[dict[str, str]],
) -> dict[tuple[str, str], int]:
    """
    Returns a dict keyed by (gold_label, pred_label).
    All 9 combinations are present (zero-filled).
    """
    ...


def print_confusion_matrix(matrix: dict[tuple[str, str], int], variant_name: str) -> None:
    """Prints a formatted 3x3 ASCII table to stdout."""
    ...
```

### Printed format (example)

```
=== claim_status confusion matrix — Variant A (rows: gold, cols: pred) ===
                        supported  contrad.  not_enough
  gold=supported              14         0           1
  gold=contradicted            0         3           0
  gold=not_enough              1         0           1
```

Abbreviate `contradicted` → `contrad.` and `not_enough_information` → `not_enough` to keep the table narrow.

---

## Tool-Call Diff

### Function signature

```python
def compute_ab_diff(
    result_a: "VariantResult",      # from runner.py
    result_b: "VariantResult",      # from runner.py
) -> dict:
    """
    Returns:
    {
      "re_inspect_calls": [
          {
            "claim_id": str,
            "question": str,          # from tool_call_log
            "image_id": str,
            "variant_b_verdict": str,
            "variant_a_verdict": str,
            "verdict_changed": bool,
          },
          ...
      ],
      "verdict_change_count": int,
      "re_inspect_call_count": int,
      "no_change_warning": bool,    # True if verdict_change_count == 0
    }
    ```
    """
    ...


def print_ab_diff(diff: dict) -> None:
    """Prints A/B diff summary to stdout. Makes verdict changes loud."""
    ...
```

### Printed format (example — verdict changed)

```
=== A/B Tool-Call Diff ===
re_inspect_image calls in Variant A: 4
Verdict changes (A != B):            2

[A/B DIFF] claim_id=case_007
           Variant B verdict : not_enough_information
           Variant A verdict : supported              ← CHANGED
           re_inspect called : image_id=img_2
                               question="Is the crack visible on the windshield in this image?"

[A/B DIFF] claim_id=case_015
           Variant B verdict : supported
           Variant A verdict : contradicted           ← CHANGED
           re_inspect called : image_id=img_1
                               question="Does the damage appear on the rear bumper or the door?"
```

### Printed format (no verdict change — warning)

```
=== A/B Tool-Call Diff ===
re_inspect_image calls in Variant A: 3
Verdict changes (A != B):            0

[WARNING] No verdict changes detected. The re_inspect_image tool was called but did not
          alter any final verdict in this sample. Consider:
            1. Checking that Variant A actually uses the re_inspect response (not just appends it)
            2. Whether the 20-row sample has enough ambiguous cases to exercise the tool
          See metrics.json ab_diff.no_change_warning for downstream consumers.
```

---

## Data Flow

```
VariantResult(A).tool_call_log   ─┐
                                  ├─► compute_ab_diff() ──► diff dict
VariantResult(B).predictions     ─┘

VariantResult(A).predictions  ─┐
                                ├─► build_confusion_matrix() ──► matrix_a
gold_rows                      ─┘

VariantResult(B).predictions  ─┐
                                ├─► build_confusion_matrix() ──► matrix_b
gold_rows                      ─┘
```

---

## Edge Cases

| Scenario | Handling |
|---|---|
| `re_inspect_image` not called for any claim | `re_inspect_call_count=0`, `no_change_warning=True`, print warning |
| Variant A verdict is same as Variant B for all re-inspect claims | `verdict_change_count=0`, `no_change_warning=True`, print warning |
| Tool-call log missing for some claims (R5 instrumentation partial) | Skip those claims in diff; log count of skipped rows |
| `claim_id` not found in Variant B predictions | Log warning, skip that claim |

---

## Acceptance Criteria

- Confusion matrix printed for each variant with correct label ordering
- `compute_ab_diff()` returns the schema above; all 9 fields present
- At least one `[A/B DIFF]` entry printed if any re-inspect call changed a verdict
- Warning printed (not exception raised) if `verdict_change_count == 0`
- `no_change_warning` flag set correctly in returned dict for R7-T4 to persist to `metrics.json`
- `print_ab_diff()` output is human-readable without wrapping at 120 columns

---

## Open Questions

- **Claim ID stability:** The diff joins on `claim_id`. If Variant A and Variant B produce rows in a different order (e.g., due to async completion ordering), the join must be by `claim_id` not by row index. Confirm with R7-T2 that claim_ids are stable and present in both `predictions` and `tool_call_log`.
- **Multi-tool claims:** If `re_inspect_image` is called multiple times for the same claim (e.g., once per image), the diff entry should list all calls. Should the `question` field be a list or a string? Suggest: list, with first call shown in the printed summary and full list in `metrics.json`.
