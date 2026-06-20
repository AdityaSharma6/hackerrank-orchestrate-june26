# R2-T4: Add Fallback Handling for Low-Confidence Parses

**Parent requirement:** R2 - Intent Parser  
**Estimated effort:** 20 minutes  
**Depends on:** R2-T2

---

## Context

When `IntentResult.confidence < 0.6`, the parser's field extraction is uncertain
(e.g., a heavily garbled transcript or an unusual language variant).  The verdict
agent needs to know this so it can fall back to the raw transcript rather than
trusting `issue_type` / `object_part` blindly.

This task adds a thin wrapper in `code/intent_parser.py` that annotates the
artifact bundle dict with `intent_low_confidence: True` when confidence is below
the threshold, and validates that `raw_claim_text` is populated in all cases.

The threshold (`0.6`) and the flag name (`intent_low_confidence`) are defined as
module-level constants so they can be adjusted without hunting through the code.

---

## Files to create / modify

- `code\intent_parser.py` — **modify** — add `LOW_CONFIDENCE_THRESHOLD = 0.6`
  constant and `to_bundle_entry(result: IntentResult) -> dict` helper

---

## The `to_bundle_entry` helper

```python
LOW_CONFIDENCE_THRESHOLD = 0.6

def to_bundle_entry(result: IntentResult) -> dict:
    """Convert IntentResult to the 'intent' key of the artifact bundle."""
    entry = result.model_dump()
    entry["intent_low_confidence"] = result.confidence < LOW_CONFIDENCE_THRESHOLD
    return entry
```

The DAG orchestrator calls this helper after `parse_intent` returns, not inside
`parse_intent` itself, so the raw `IntentResult` remains clean and testable.

---

## Acceptance criteria

- [ ] `LOW_CONFIDENCE_THRESHOLD = 0.6` constant exists in `intent_parser.py`
- [ ] `to_bundle_entry(result)` returns a dict with key `intent_low_confidence`
- [ ] `intent_low_confidence` is `True` when `result.confidence < 0.6`
- [ ] `intent_low_confidence` is `False` when `result.confidence >= 0.6`
- [ ] `raw_claim_text` is never empty string in any `IntentResult` returned by
      `parse_intent` (validated by a `@field_validator` or by test assertion)
- [ ] Unit test for `to_bundle_entry` passes without API call (pure function)

---

## Verification

- **Tests:**
  ```powershell
  cd C:\Repos\hackerrank-orchestrate-aditya
  python -m pytest code\tests\test_intent_parser.py::test_low_confidence_flag -v
  python -m pytest code\tests\test_intent_parser.py::test_high_confidence_no_flag -v
  ```
  Expected: 2 passed (no API key needed — tests use `IntentResult` stubs)

- **Manual:**
  ```powershell
  python -c "
  from code.intent_parser import to_bundle_entry
  from code.schemas import IntentResult
  low = IntentResult(translated_claim='test', language='en', claim_object='car',
                     issue_type='dent', object_part='body', severity_hint='unknown',
                     confidence=0.4, injection_flags=[], raw_claim_text='test',
                     is_multi_part_claim=False, secondary_issue_type=None,
                     secondary_object_part=None)
  bundle = to_bundle_entry(low)
  print('low_confidence flag:', bundle['intent_low_confidence'])  # should be True
  "
  ```

- **Reviewer check:** Confirm the verdict agent system prompt (R5) references
  `intent_low_confidence` and instructs the agent to use `raw_claim_text` as the
  primary claim description when this flag is `True`.

---

## Notes / pitfalls

- The `0.6` threshold is a starting guess.  After running evaluation (R6), review
  the confusion matrix for cases where `confidence < 0.6` correlated with wrong
  `claim_status`.  Adjust the threshold based on evidence.
- Do NOT raise an exception when confidence is low — low confidence is a normal
  operating state, not an error.  The fallback is handled by the verdict agent.
- If the Gemini response is entirely unparseable (e.g., API error, JSON decode
  error), `parse_intent` should catch the exception and return a minimal
  `IntentResult` with `confidence=0.0`, `issue_type="unknown"`, and the raw
  `user_claim` in `raw_claim_text`.  This ensures the DAG never crashes on a
  single-node failure.
- A `raw_claim_text` validator could be:
  ```python
  @field_validator("raw_claim_text")
  @classmethod
  def _require_raw_text(cls, v: str) -> str:
      if not v or not v.strip():
          raise ValueError("raw_claim_text must not be empty")
      return v.strip()
  ```
