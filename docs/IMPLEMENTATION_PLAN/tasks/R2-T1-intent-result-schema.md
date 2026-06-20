# R2-T1: Define IntentResult Pydantic Schema

**Parent requirement:** R2 - Intent Parser  
**Estimated effort:** 20 minutes  
**Depends on:** none

---

## Context

`code/schemas.py` already defines `Verdict`, enum constants, and coerce helpers.
`IntentResult` must be added to the same file so the DAG orchestrator, the intent
parser, and the verdict agent all import from one schema source of truth.

The schema mirrors the JSON object documented in plan §1 (Intent Parser).  All
eleven fields must be present.  The `object_part` and `issue_type` values are
free-form strings at parse time — coercion to allowed enum values happens in
the DAG orchestrator using the existing `coerce_object_part` and
`coerce_issue_type` helpers.

The `injection_flags` list must reuse `RISK_FLAG_VALUES` entries where applicable
(specifically `"text_instruction_present"`), so downstream validators see known
values.

---

## Files to create / modify

- `code\schemas.py` — **modify** — append `IntentResult` class after the existing `Verdict` class

---

## Acceptance criteria

- [ ] `IntentResult` is importable: `from schemas import IntentResult`
- [ ] All eleven fields present with correct types:
  - `translated_claim: str`
  - `language: str` (values: `en`, `hi`, `es`, `zh`, `mixed`)
  - `claim_object: str`
  - `issue_type: str`
  - `object_part: str`
  - `severity_hint: str` (values: `none`, `low`, `medium`, `high`, `unknown`)
  - `confidence: float` (range 0.0–1.0)
  - `injection_flags: list[str]`
  - `raw_claim_text: str`
  - `is_multi_part_claim: bool`
  - `secondary_issue_type: str | None`
  - `secondary_object_part: str | None`
- [ ] `IntentResult.model_validate({"translated_claim": "test crack", "language": "en", "claim_object": "laptop", "issue_type": "crack", "object_part": "screen", "severity_hint": "medium", "confidence": 0.9, "injection_flags": [], "raw_claim_text": "my screen is cracked", "is_multi_part_claim": False, "secondary_issue_type": None, "secondary_object_part": None})` succeeds without error
- [ ] `confidence` outside `[0.0, 1.0]` raises `ValidationError`
- [ ] `secondary_issue_type` and `secondary_object_part` accept `None` (Optional)

---

## Verification

- **Tests:** `python -m pytest code\tests\test_schemas.py::test_intent_result -v`  
  Expected: 1 passed
- **Manual:**
  ```powershell
  cd C:\Repos\hackerrank-orchestrate-aditya
  python -c "from code.schemas import IntentResult; print(IntentResult.model_fields.keys())"
  ```
  Expected output includes all eleven field names.
- **Reviewer check:** Confirm `IntentResult` sits after `Verdict` in `schemas.py`,
  does not duplicate existing enum constants, and uses `Field` annotations with
  meaningful `description=` strings for Gemini schema auto-derivation.

---

## Notes / pitfalls

- `google-generativeai` derives the JSON Schema from the Pydantic model passed to
  `response_schema=`. Use `Field(description="...")` on each field — the SDK
  includes descriptions in the schema sent to the model, which improves output
  quality.
- Keep `language` as a plain `str` rather than `Literal[...]` — the Gemini SDK
  has known issues serializing `Literal` with multiple values in `response_schema`.
  Validation can be done post-parse with a `@field_validator`.
- `confidence` needs `ge=0.0, le=1.0` constraints:
  `confidence: float = Field(..., ge=0.0, le=1.0, description="Parser confidence 0–1")`
- `injection_flags` default should be `default_factory=list` (empty list), not
  `["none"]` — unlike `risk_flags` in `Verdict`, an empty injection list is valid.
