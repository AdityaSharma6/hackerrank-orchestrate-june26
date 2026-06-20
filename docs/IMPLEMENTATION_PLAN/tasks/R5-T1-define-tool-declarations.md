# R5-T1 — Define Tool FunctionDeclarations

**Requirement:** R5 — Verdict Agent  
**Status:** Pending  
**Estimated hours:** 1.0  
**File(s):** `code\verdict_agent.py` (tool declaration section)  
**Depends on:** R6-T1 (Verdict schema — to confirm `emit_verdict` parameter names)

---

## Objective

Define all four `FunctionDeclaration` objects in Gemini SDK format. These declarations are the contract between the agent loop and its tool palette. Every parameter name, type, and description must be precise — the model uses description text to decide when and how to call each tool.

---

## Background

Gemini's function-calling API uses `google.generativeai.types.FunctionDeclaration` and `Tool`, not OpenAI's dict format. The parameter schema follows JSON Schema (subset). The `description` field on each parameter is the primary steering mechanism — vague descriptions produce wrong tool invocations.

The four tools and their exact roles:
1. **`re_inspect_image`** — Re-query the VLM on a specific image with a targeted question. No spatial zoom. Value is cognitive: a pointed question elicits different reasoning than the open-ended initial extraction.
2. **`get_user_history_details`** — Returns the raw `user_history.csv` row for a user_id. Use only when the bundle's history summary is insufficient for risk weighting.
3. **`get_evidence_rule`** — Returns the full text of an evidence requirement rule by rule ID. Use only when the rule's minimum evidence threshold needs literal interpretation.
4. **`emit_verdict`** — TERMINAL. Accepts all 10 output fields. Called exactly once as the agent's final action. All enum constraints must be listed in the description.

---

## Implementation specification

### Import block

```python
import google.generativeai as genai
from google.generativeai.types import FunctionDeclaration, Tool
```

### Tool 1: `re_inspect_image`

```python
re_inspect_decl = FunctionDeclaration(
    name="re_inspect_image",
    description=(
        "Re-examine a specific image with a targeted question. "
        "Use this when the initial extraction has non-empty image_quality_flags "
        "(blurry_image, wrong_angle, low_light_or_glare, cropped_or_obstructed) "
        "or when the initial extraction seems ambiguous for a specific aspect of the verdict. "
        "IMPORTANT: This tool asks the VLM a DIFFERENT QUESTION about the SAME full image. "
        "It does not zoom in spatially. Use a precise, specific question to elicit focused reasoning. "
        "Example question: 'Is the scratch on the hood surface-level or does it expose bare metal?'"
    ),
    parameters={
        "type": "object",
        "properties": {
            "image_id": {
                "type": "string",
                "description": "The image ID to re-inspect, e.g. 'img_1', 'img_2'. "
                               "Must match an image_id present in the artifact bundle."
            },
            "question": {
                "type": "string",
                "description": "Specific yes/no or short-answer question about the image. "
                               "Be precise. 'What is the severity of the visible damage?' is better "
                               "than 'Describe the image.'"
            }
        },
        "required": ["image_id", "question"]
    }
)
```

**Note:** `focus_region` is intentionally absent. See R5 requirement §Defenses — FM-1 fix.

### Tool 2: `get_user_history_details`

```python
get_user_history_details_decl = FunctionDeclaration(
    name="get_user_history_details",
    description=(
        "Fetch the full user history row for a given user_id. "
        "The artifact bundle already contains a history summary and history_flags. "
        "Call this tool ONLY if you need the raw claim counts "
        "(past_claim_count, accept_claim, manual_review_claim, rejected_claim, last_90_days_claim_count) "
        "to make a precise risk judgment that the summary does not support."
    ),
    parameters={
        "type": "object",
        "properties": {
            "user_id": {
                "type": "string",
                "description": "The user_id from the artifact bundle, e.g. 'user_023'."
            }
        },
        "required": ["user_id"]
    }
)
```

### Tool 3: `get_evidence_rule`

```python
get_evidence_rule_decl = FunctionDeclaration(
    name="get_evidence_rule",
    description=(
        "Fetch the full text of a specific evidence requirement rule by its rule ID. "
        "The artifact bundle already contains the applicable rules. "
        "Call this ONLY if you need the exact wording of a rule's minimum_image_evidence "
        "to determine whether the submitted images meet the standard. "
        "Valid rule IDs include: REQ_CAR_BODY_PANEL, REQ_CAR_GLASS, REQ_CAR_STRUCTURAL, "
        "REQ_LAPTOP_SCREEN, REQ_LAPTOP_STRUCTURAL, REQ_LAPTOP_BODY, "
        "REQ_PACKAGE_EXTERNAL, REQ_PACKAGE_CONTENTS, REQ_GENERAL_OBJECT_PART, REQ_REVIEW_TRUST."
    ),
    parameters={
        "type": "object",
        "properties": {
            "claim_object": {
                "type": "string",
                "description": "The claim object type: 'car', 'laptop', or 'package'."
            },
            "issue_family": {
                "type": "string",
                "description": "The issue family or rule_id. Examples: 'dent', 'crack', 'REQ_CAR_BODY_PANEL'."
            }
        },
        "required": ["claim_object", "issue_family"]
    }
)
```

### Tool 4: `emit_verdict` (terminal)

```python
emit_verdict_decl = FunctionDeclaration(
    name="emit_verdict",
    description=(
        "TERMINAL TOOL. Emit the final structured verdict for this claim. "
        "Must be called exactly once, as the final action. "
        "Do not call any other tool after this."
    ),
    parameters={
        "type": "object",
        "properties": {
            "claim_status": {
                "type": "string",
                "description": "Final verdict. MUST be one of: supported | contradicted | not_enough_information"
            },
            "evidence_standard_met": {
                "type": "boolean",
                "description": "true if submitted images meet the minimum evidence standard; false otherwise."
            },
            "evidence_standard_met_reason": {
                "type": "string",
                "description": "Short reason explaining why evidence standard is or is not met. 1-2 sentences."
            },
            "risk_flags": {
                "type": "string",
                "description": (
                    "Semicolon-separated risk flags, or 'none'. "
                    "Allowed values: none | blurry_image | cropped_or_obstructed | low_light_or_glare | "
                    "wrong_angle | wrong_object | wrong_object_part | damage_not_visible | "
                    "claim_mismatch | possible_manipulation | non_original_image | "
                    "text_instruction_present | user_history_risk | manual_review_required"
                )
            },
            "issue_type": {
                "type": "string",
                "description": (
                    "Visible issue type (observed, not claimed). "
                    "MUST be one of: dent | scratch | crack | glass_shatter | broken_part | "
                    "missing_part | torn_packaging | crushed_packaging | water_damage | stain | none | unknown"
                )
            },
            "object_part": {
                "type": "string",
                "description": (
                    "Relevant object part. "
                    "Car: front_bumper | rear_bumper | door | hood | windshield | side_mirror | "
                    "headlight | taillight | fender | quarter_panel | body | unknown. "
                    "Laptop: screen | keyboard | trackpad | hinge | lid | corner | port | base | body | unknown. "
                    "Package: box | package_corner | package_side | seal | label | contents | item | unknown."
                )
            },
            "claim_status_justification": {
                "type": "string",
                "description": "Concise image-grounded explanation. Reference specific image IDs (e.g. img_1, img_2)."
            },
            "supporting_image_ids": {
                "type": "string",
                "description": "Semicolon-separated image IDs that support the verdict, or 'none'."
            },
            "valid_image": {
                "type": "boolean",
                "description": "true if the image set is usable for automated review; false otherwise."
            },
            "severity": {
                "type": "string",
                "description": "Visible damage severity. MUST be one of: none | low | medium | high | unknown"
            }
        },
        "required": [
            "claim_status", "evidence_standard_met", "evidence_standard_met_reason",
            "risk_flags", "issue_type", "object_part", "claim_status_justification",
            "supporting_image_ids", "valid_image", "severity"
        ]
    }
)
```

### Assembling the Tool object

```python
VERDICT_AGENT_TOOL = Tool(function_declarations=[
    re_inspect_decl,
    get_user_history_details_decl,
    get_evidence_rule_decl,
    emit_verdict_decl
])

VERDICT_AGENT_TOOL_EMIT_ONLY = Tool(function_declarations=[
    emit_verdict_decl
])
```

`VERDICT_AGENT_TOOL` is used for Variant A. `VERDICT_AGENT_TOOL_EMIT_ONLY` is used for Variant B.

---

## Acceptance criteria

- [ ] All 4 `FunctionDeclaration` objects are instantiated without error using `google-generativeai>=0.8`
- [ ] `emit_verdict_decl` has all 10 fields in `required`
- [ ] `re_inspect_image` does NOT have a `focus_region` parameter
- [ ] `emit_verdict_decl.parameters` lists all allowed enum values in each field's description
- [ ] A unit test asserts `Tool(function_declarations=[...])` constructs without exception
- [ ] `VERDICT_AGENT_TOOL_EMIT_ONLY` contains exactly 1 declaration (`emit_verdict`)

---

## Notes

- The `parameters` dict must follow JSON Schema object format with `"type": "object"` at root. Gemini rejects schema without the top-level `type` key.
- Do NOT use `google.ai.generativelanguage` low-level types unless the high-level SDK is unavailable. The high-level `google.generativeai` types are preferred for maintainability.
- If a future SDK version changes the `FunctionDeclaration` constructor signature, these declarations are the authoritative source of truth and must be updated in-place.
