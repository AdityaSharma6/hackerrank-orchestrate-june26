# R6-T1 — output_validator.py: enum coercion + defaulting + truncation

## Parent requirement
R6 — Output Validation + CSV Writer

## Goal
Implement the core body of `code/output_validator.py`: four of the five pipeline functions that
transform a raw LLM dict into a fully-valid, schema-compliant `Verdict`.  Wire together the
existing `coerce_*` helpers from `code/schemas.py` rather than reimplementing them.

---

## Scope

**File to create:** `code/output_validator.py`

### Functions to implement in this task

#### `coerce_verdict(raw_dict: dict, claim_object: str) -> Verdict`

```
raw_dict  ──► coerce_claim_status(raw_dict["claim_status"])
          ──► coerce_issue_type(raw_dict["issue_type"])
          ──► coerce_object_part(claim_object, raw_dict["object_part"])
          ──► coerce_severity(raw_dict["severity"])
          ──► coerce_risk_flags(raw_dict.get("risk_flags", []))
          ──► bool(raw_dict["evidence_standard_met"])  (tolerates "true"/"false" strings)
          ──► bool(raw_dict.get("valid_image", True))  (optional — defaulted downstream)
          ──► Verdict(**assembled)
```

- All `coerce_*` imports come from `code.schemas`.
- If `raw_dict` is missing a key, use a safe default (e.g., `"unknown"` for enums,
  `["none"]` for lists, `True` for booleans).
- Do **not** call `truncate_justifications` or `coherent_valid_image_defaulting` here —
  those are separate pipeline steps.

#### `coherent_valid_image_defaulting(verdict: Verdict) -> Verdict`

Logic table (in priority order):

| Condition | `valid_image` default |
|---|---|
| `evidence_standard_met == False` | `False` |
| `claim_status == "supported"` | `True` |
| anything else | `True` |

Returns a new `Verdict` (use `verdict.model_copy(update={"valid_image": ...})`).

#### `truncate_justifications(verdict: Verdict) -> Verdict`

- Cap `claim_status_justification` at 500 chars: `value[:500]`.
- Cap `evidence_standard_met_reason` at 500 chars: `value[:500]`.
- Return updated `Verdict` via `model_copy`.

#### `supporting_image_ids_defaulting(verdict: Verdict) -> Verdict`

- If `verdict.supporting_image_ids` is empty or equals `[]`, set to `["none"]`.
- Return updated `Verdict` via `model_copy`.

---

## Implementation notes

- Import only from stdlib and `code.schemas`; no LLM calls.
- Keep each function ≤ 30 lines.
- `Verdict` uses Pydantic v2; use `model_copy(update={...})` not `verdict.copy(update={...})`.
- Handle the `valid_image=None` case: Pydantic will reject `None` for a `bool` field; accept
  it via `Optional[bool]` in a local subclass or use a plain dict before constructing
  `Verdict`.  Preferred approach: build the dict, patch `valid_image` before calling
  `Verdict(**dict)`.

---

## Unit tests

**File:** `code/tests/test_output_validator.py`

| Test | Scenario |
|---|---|
| `test_coerce_verdict_broken_issue_type` | `issue_type="broken"` → `"broken_part"` |
| `test_coerce_verdict_wing_mirror` | `claim_object="car"`, `object_part="wing_mirror"` → `"side_mirror"` |
| `test_coerce_verdict_missing_keys` | Empty `raw_dict` → no exception, all fields have safe defaults |
| `test_coerce_verdict_bool_string` | `evidence_standard_met="true"` (string) → `True` (bool) |
| `test_valid_image_defaulting_supported` | `claim_status="supported"`, missing `valid_image` → `True` |
| `test_valid_image_defaulting_evidence_false` | `evidence_standard_met=False` → `valid_image=False` regardless of status |
| `test_truncate_500` | 800-char justification → exactly 500 chars after truncation |
| `test_truncate_short` | 200-char justification → unchanged |
| `test_supporting_ids_empty` | `supporting_image_ids=[]` → `["none"]` |
| `test_supporting_ids_populated` | `["img_1", "img_2"]` → unchanged |

---

## Acceptance criteria
- All 10 unit tests pass with `pytest code/tests/test_output_validator.py`.
- `coerce_verdict` raises no exception on an all-empty input dict.
- `Verdict` model validation does not raise when constructed via `coerce_verdict`.

---

## Dependencies
- `code/schemas.py` (already exists — all `coerce_*` helpers + `Verdict`)
- R6-T2 (`apply_history_flag_merge`) may import from this file; no circular dependency.

---

## References
- `code/schemas.py` lines 170-270 — all `coerce_*` implementations
- `code/schemas.py` lines 111-167 — `Verdict` Pydantic model
- `plans/05-hybrid-dag-agent/post.md` L819-821 — validator in production patterns
