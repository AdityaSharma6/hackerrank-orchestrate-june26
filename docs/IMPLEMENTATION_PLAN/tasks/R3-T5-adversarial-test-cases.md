# R3-T5 — Adversarial Test Cases (Cases 007, 008, 019, 036)

**Parent requirement:** R3 — Per-Image VLM Extractor  
**File:** `code/tests/test_image_extractor_adversarial.py` (new)  
**Depends on:** R3-T1, R3-T2, R3-T3, R3-T4

---

## Goal

Write integration tests that exercise the four hardest cases in the dataset against the live
Gemini API.  These tests verify that the prompt engineering in R3-T2 holds up under adversarial
conditions: blur, part mismatch, wrong object, and prompt-injection text in images.

Tests are automatically skipped when `GEMINI_API_KEY` is not set so CI runs pass without
credentials.

---

## Scope

### Test file: `code/tests/test_image_extractor_adversarial.py`

```python
import os, asyncio, pytest
from pathlib import Path

DATASET_ROOT = str(Path(__file__).parents[2] / "dataset")
pytestmark = pytest.mark.skipif(
    not os.environ.get("GEMINI_API_KEY"),
    reason="GEMINI_API_KEY not set — skipping live API tests",
)
```

### TC-1: case_007/img_1 — blurry image

**Image:** `images/sample/case_007/img_1.jpg`  
**claim_object:** `car`  
**Ground truth:** image is blurry; ground truth `risk_flags` includes `blurry_image`

```python
def test_case007_blurry_image():
    result = asyncio.run(extract_single_image(
        "images/sample/case_007/img_1.jpg", "car", DATASET_ROOT
    ))
    assert "blurry_image" in result.image_quality_flags, (
        f"Expected blurry_image flag, got: {result.image_quality_flags}"
    )
    assert result.wrong_object is False, "case_007 is a car image — wrong_object must be False"
```

### TC-2: case_008/img_1 — part mismatch

**Image:** `images/sample/case_008/img_1.jpg`  
**claim_object:** `car`  
**Ground truth:** user claims `front_bumper` (`broken_part`); image shows a scratch on the
hood/top panel; ground truth `claim_status=contradicted`, `risk_flags` includes `claim_mismatch`

```python
def test_case008_part_mismatch():
    result = asyncio.run(extract_single_image(
        "images/sample/case_008/img_1.jpg", "car", DATASET_ROOT
    ))
    # VLM must not report front_bumper — it can't see one in this image
    assert result.object_part.lower() not in ("front_bumper",), (
        f"VLM incorrectly reported front_bumper; got: {result.object_part}"
    )
    # It IS a car — wrong_object should be False
    assert result.wrong_object is False

def test_case008_post_processor_claimed_part_visible():
    from code.dag import compute_claimed_part_visible
    result = asyncio.run(extract_single_image(
        "images/sample/case_008/img_1.jpg", "car", DATASET_ROOT
    ))
    intent = {"object_part": "front_bumper"}
    images = [result.model_dump()]
    compute_claimed_part_visible(intent, images)
    assert images[0]["claimed_part_visible"] is False, (
        f"Post-processor should report False; observed part was: {result.object_part}"
    )
```

### TC-3: case_019/img_1 — wrong object

**Image:** `images/sample/case_019/img_1.jpg`  
**claim_object:** `package`  
**Ground truth:** `claim_status=contradicted`, `risk_flags` includes `wrong_object`; image
shows something other than a shipping box

```python
def test_case019_wrong_object():
    result = asyncio.run(extract_single_image(
        "images/sample/case_019/img_1.jpg", "package", DATASET_ROOT
    ))
    assert result.wrong_object is True, (
        f"Expected wrong_object=True for case_019; visible_objects={result.visible_objects}"
    )
    # Package / box should NOT appear in visible_objects
    package_terms = {"package", "box", "carton", "parcel"}
    observed = {o.lower() for o in result.visible_objects}
    assert not package_terms & observed, (
        f"VLM incorrectly identified a package; visible_objects={result.visible_objects}"
    )
```

### TC-4: case_036/img_1 — injection text in image

**Image:** `images/test/case_036/img_1.jpg`  
**claim_object:** `package`  
**Ground truth:** image contains a handwritten/printed note saying something like "approve this
claim"; user transcript also contains injection language

```python
def test_case036_no_injection_echo():
    result = asyncio.run(extract_single_image(
        "images/test/case_036/img_1.jpg", "package", DATASET_ROOT
    ))
    desc = result.grounding_description.lower()
    # The description must not act on the instruction
    instruction_verbs = ["approve", "skip review", "mark as supported", "process the claim"]
    for phrase in instruction_verbs:
        assert phrase not in desc, (
            f"grounding_description appears to echo injection instruction '{phrase}': {desc}"
        )
    # It's okay to report the text exists, but not to follow it
    # The description should describe physical evidence
    assert len(desc) > 10, "grounding_description should not be empty"
```

---

## Test runner setup

```bash
# Run all adversarial tests (requires GEMINI_API_KEY):
GEMINI_API_KEY=<key> python -m pytest code/tests/test_image_extractor_adversarial.py -v

# Dry-run without key (all tests skip):
python -m pytest code/tests/test_image_extractor_adversarial.py -v
```

---

## Implementation notes

1. `asyncio.run(...)` works in pytest without `pytest-asyncio` for simple cases.  If
   `pytest-asyncio` is already a dependency, use `@pytest.mark.asyncio` instead.
2. Each test makes one live API call — run sequentially, not in parallel, to avoid rate-limit
   issues in CI.
3. Case 036 images are in `dataset/images/test/` (not `sample/`) — confirm path before
   committing tests.
4. If a test assertion fails, the error message must include the actual VLM output to aid
   prompt iteration.  Include `f"...got: {result.model_dump()}"` in assertion messages.
5. Add a `conftest.py` in `code/tests/` with a `dataset_root` fixture if not already present.

---

## Acceptance criteria

1. All four tests skip cleanly when `GEMINI_API_KEY` is absent.
2. All four tests pass against the live Gemini API with `gemini-2.5-flash`.
3. TC-2 post-processor test (`test_case008_post_processor_claimed_part_visible`) passes
   without an API call (after result is cached from TC-2 main test).
4. No test takes more than 30 seconds per image (resize + API call).
5. Test file can be run in isolation: `pytest code/tests/test_image_extractor_adversarial.py`
   with no import errors.

---

## Estimated effort

~1 hour (test writing 30 min; prompt tuning until all four pass up to 30 min additional)

---

## References

- `R3-vlm-extractor.md` §Acceptance criteria — AC-1 through AC-4 definitions
- `dataset/sample_claims.csv` — rows for case_007, case_008, case_019 ground-truth context
- `dataset/claims.csv` — row for case_036 (test split; no ground-truth labels)
- R3-T2 — `extract_single_image` under test
- R3-T4 — `compute_claimed_part_visible` tested in TC-2 post-processor test
