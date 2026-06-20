# R3-T1 — Define VLMExtraction Pydantic Schema

**Parent requirement:** R3 — Per-Image VLM Extractor  
**File:** `code/image_extractor.py` (new)

---

## Goal

Define the `VLMExtraction` Pydantic model that represents the structured output of one Gemini
multimodal call on a single image.  This schema is the contract between the VLM extractor and
the rest of the pipeline (DAG post-processor, artifact bundle, verdict agent).

---

## Scope

### What to implement

`VLMExtraction` Pydantic model in `code/image_extractor.py`:

```python
from __future__ import annotations
from typing import Optional
from pydantic import BaseModel, Field

class VLMExtraction(BaseModel):
    image_id: str = Field(..., description="Filename stem, e.g. 'img_1'")
    valid_for_review: bool = Field(..., description="False if image is completely unusable")
    visible_objects: list[str] = Field(default_factory=list)
    damage_visible: bool
    issue_type: str = Field(..., description="Closest allowed issue_type enum value")
    object_part: str = Field(..., description="Closest allowed object_part for this claim_object")
    severity: str = Field(..., description="none | low | medium | high | unknown")
    image_quality_flags: list[str] = Field(default_factory=list,
        description="Subset of: blurry_image, cropped_or_obstructed, low_light_or_glare, wrong_angle")
    grounding_description: str = Field(..., description="1-2 sentences; physical evidence only")
    wrong_object: bool = Field(..., description="True if visible object doesn't match claim_object")
    vehicle_color: Optional[str] = Field(None, description="Populated only for claim_object='car'")
    vehicle_description: Optional[str] = Field(None, description="Populated only for claim_object='car'")
```

### Constraints

- `issue_type` must accept any string at model level (coercion to allowed enum happens in R6
  output validator).  However, the prompt will constrain the model to the allowed list.
- `image_quality_flags` elements must be from the four quality flags only:
  `blurry_image`, `cropped_or_obstructed`, `low_light_or_glare`, `wrong_angle`.
  Risk flags like `wrong_object`, `damage_not_visible`, `claim_mismatch` are NOT produced by
  the VLM extractor — they are derived by the verdict agent (R5).
- `vehicle_color` and `vehicle_description` are `None` for non-car claims.  Use
  `model_dump(exclude_none=True)` when serialising to the artifact bundle.
- Do NOT add a `supports_claimed_part` field.  This field was deliberately removed (post.md
  revision FM-2).  The boolean `claimed_part_visible` is derived deterministically in
  `dag.py:compute_claimed_part_visible` after extraction, not by the VLM.

### What NOT to include

- No LLM call logic here — that belongs in R3-T2.
- No `focus_region` or `re_inspect` logic — R5 owns that.
- No `claim_status` or verdict fields — R5 owns those.

---

## Input / Output

- **Input:** none (pure type definition)
- **Output:** `VLMExtraction` class importable from `code/image_extractor.py`

---

## Implementation notes

1. Use `from __future__ import annotations` for forward references.
2. The schema is passed directly to `generation_config["response_schema"]` in the Gemini SDK
   call (R3-T2).  Pydantic v2 models are accepted by `google-generativeai >= 0.8`.
3. Add a `model_config = ConfigDict(extra="ignore")` so that unexpected Gemini response fields
   don't raise validation errors.
4. Default `image_quality_flags` to `[]`, not `None` — downstream code iterates it without
   null checks.

---

## Acceptance criteria

1. `from code.image_extractor import VLMExtraction` works without error.
2. `VLMExtraction(image_id="img_1", valid_for_review=True, visible_objects=[], damage_visible=False, issue_type="none", object_part="unknown", severity="unknown", image_quality_flags=[], grounding_description="No damage visible.", wrong_object=False)` constructs without error.
3. Extra fields in the constructor kwargs are silently ignored (Pydantic `extra="ignore"`).
4. `VLMExtraction.model_json_schema()` is a valid JSON Schema — confirms Gemini SDK can accept it.
5. A model with `vehicle_color=None` serialises to `{"vehicle_color": null}` with
   `model_dump()` and omits the key with `model_dump(exclude_none=True)`.

---

## Estimated effort

~30 min

---

## References

- `plans/05-hybrid-dag-agent/post.md` §2 — VLM extractor JSON schema
- `R3-vlm-extractor.md` §Scope — field definitions and allowed values
- `problem_statement.md` — allowed `issue_type` and `severity` enums
