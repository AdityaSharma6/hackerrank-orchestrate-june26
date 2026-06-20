# R6-T2 — History flag merge + risk_flags deduplication

## Parent requirement
R6 — Output Validation + CSV Writer

## Goal
Implement `apply_history_flag_merge` in `code/output_validator.py`: ensure that
`user_history_risk` and `manual_review_required` are always present in `Verdict.risk_flags`
when the user's history record warrants them, and that the final flag list is deduplicated and
`"none"`-clean.

---

## Scope

**File to extend:** `code/output_validator.py` (created in R6-T1)

### Function to implement

#### `apply_history_flag_merge(verdict: Verdict, history_dict: dict) -> Verdict`

```python
def apply_history_flag_merge(verdict: Verdict, history_dict: dict) -> Verdict:
    ...
```

`history_dict` is the row from `dataset/user_history.csv` for the current `user_id`, converted
to a Python dict.  Expected keys (all optional, default `False`):

| Key | Triggers flag |
|---|---|
| `"user_history_risk"` truthy value | `"user_history_risk"` |
| `"manual_review_required"` truthy value | `"manual_review_required"` |

Algorithm:

1. Start from `list(verdict.risk_flags)`.
2. For each trigger key: if the value in `history_dict` is truthy (non-empty string, `True`,
   `"true"`, `"1"`, non-zero int), append the corresponding flag if not already present.
3. Pass the merged list through `coerce_risk_flags()` (from `code.schemas`) to:
   - Remove duplicates (preserving order of first occurrence).
   - Strip `"none"` if any real flag is present.
   - Return `["none"]` if the list is empty.
4. Return `verdict.model_copy(update={"risk_flags": merged})`.

**Truthy helper:** define a local `_is_truthy(val) -> bool` that returns `True` for
`True`, `"true"`, `"1"`, `"yes"`, `1` and `False` for everything else including `None`,
`""`, `"false"`, `"0"`, `"no"`.

**Empty / missing history:** if `history_dict` is `None` or `{}`, return `verdict` unchanged.

---

## Implementation notes

- This function must not remove flags already present on the verdict (e.g., `blurry_image`
  from the VLM stage must survive the merge).
- Do **not** add `user_history_risk` if the key is absent from `history_dict`; absence ≠
  `False`.  Only trigger on explicitly truthy values.
- `coerce_risk_flags` is idempotent — safe to call even when no new flags were added.

---

## Unit tests

**File:** `code/tests/test_output_validator.py` (extend same file as R6-T1)

| Test | Scenario |
|---|---|
| `test_history_merge_both_flags` | `history_dict={"user_history_risk": True, "manual_review_required": True}` → both flags in `risk_flags` |
| `test_history_merge_single_flag` | `history_dict={"user_history_risk": "true"}` → `user_history_risk` present, `manual_review_required` absent |
| `test_history_merge_no_flags` | `history_dict={"user_history_risk": False}` → `risk_flags` unchanged |
| `test_history_merge_dedup` | Verdict already has `user_history_risk`; history also has it → no duplicate in result |
| `test_history_merge_none_removed` | Verdict has `risk_flags=["none"]`; history triggers a flag → `"none"` is removed from result |
| `test_history_merge_existing_flags_preserved` | Verdict has `["blurry_image"]`; history adds `user_history_risk` → both present |
| `test_history_merge_empty_dict` | `history_dict={}` → verdict returned unchanged |
| `test_history_merge_none_dict` | `history_dict=None` → verdict returned unchanged, no exception |
| `test_truthy_string_variants` | `"1"`, `"yes"`, `"true"` all trigger the flag; `"false"`, `"0"`, `""` do not |

---

## Acceptance criteria
- All 9 tests pass with `pytest code/tests/test_output_validator.py`.
- Existing `blurry_image` / VLM-derived flags are never dropped.
- `coerce_risk_flags` is called exactly once inside `apply_history_flag_merge`.
- Function handles `None` history gracefully without raising.

---

## Dependencies
- R6-T1 (must be done first — `output_validator.py` must exist)
- `code/schemas.py` — `coerce_risk_flags`, `Verdict`
- `dataset/user_history.csv` — reference for actual column names used in integration

---

## References
- `code/schemas.py` lines 258-270 — `coerce_risk_flags` implementation (dedup + none-removal)
- `code/schemas.py` lines 31-46 — `RISK_FLAG_VALUES` (canonical flag names)
- R6 requirement doc — Architecture context diagram showing merge as second pipeline step
