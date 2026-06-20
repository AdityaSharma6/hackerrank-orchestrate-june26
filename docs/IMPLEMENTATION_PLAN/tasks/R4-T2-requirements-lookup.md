# R4-T2 — Implement `requirements_lookup.py`

> **Parent requirement:** R4 (User History + Evidence Requirements Lookups)  
> **Status:** Planned  
> **Estimated effort:** 45 min  
> **Dependencies:** None (pure Python constants; no `tools.py` dependency needed)

---

## Goal

Create `code/requirements_lookup.py` with a hardcoded `EVIDENCE_RULE_MAP` dict covering all 11 rules from `dataset/evidence_requirements.csv`, and a `get_evidence_rule()` function the verdict agent's tool layer (R5) will call.

**Why hardcoded?** Plan #5 post.md (L845, L858) explicitly mandates this. Hardcoding avoids per-call CSV I/O, makes the rules trivially introspectable inside agent prompts, and eliminates path-resolution issues during async fan-out. The CSV is read-only and will not change during the hackathon.

---

## Scope

### File to create

`code/requirements_lookup.py`

### `EVIDENCE_RULE_MAP`

Type: `dict[tuple[str, str], dict[str, str]]`  
Key: `(claim_object, issue_family_key)` — both lowercase, exact match  
Value: `{"requirement_id": str, "applies_to": str, "minimum_image_evidence": str}`

**All 11 rules to inline** (sourced from `dataset/evidence_requirements.csv`):

```python
EVIDENCE_RULE_MAP: dict[tuple[str, str], dict[str, str]] = {
    ("all", "general claim review"): {
        "requirement_id": "REQ_GENERAL_OBJECT_PART",
        "applies_to": "general claim review",
        "minimum_image_evidence": (
            "The claimed object and relevant part should be visible clearly enough "
            "to inspect the claimed condition."
        ),
    },
    ("all", "multi-image rows"): {
        "requirement_id": "REQ_GENERAL_MULTI_IMAGE",
        "applies_to": "multi-image rows",
        "minimum_image_evidence": (
            "Each submitted image should be considered separately; at least one "
            "relevant image should show the claimed object or part clearly enough "
            "to evaluate the claim."
        ),
    },
    ("all", "reviewability"): {
        "requirement_id": "REQ_REVIEW_TRUST",
        "applies_to": "reviewability",
        "minimum_image_evidence": (
            "The submitted images should provide visual evidence that is usable, "
            "relevant to the claim, and grounded in the claimed object."
        ),
    },
    ("car", "dent or scratch"): {
        "requirement_id": "REQ_CAR_BODY_PANEL",
        "applies_to": "dent or scratch",
        "minimum_image_evidence": (
            "The claimed car panel or bumper should be visible from an angle where "
            "surface marks or deformation can be assessed."
        ),
    },
    ("car", "crack, broken, or missing part"): {
        "requirement_id": "REQ_CAR_GLASS_LIGHT_MIRROR",
        "applies_to": "crack, broken, or missing part",
        "minimum_image_evidence": (
            "The claimed glass, light, mirror, or component should be visible clearly "
            "enough to inspect cracks, breakage, or missing parts."
        ),
    },
    ("car", "vehicle identity or orientation"): {
        "requirement_id": "REQ_CAR_IDENTITY_OR_SIDE",
        "applies_to": "vehicle identity or orientation",
        "minimum_image_evidence": (
            "When the claim depends on vehicle identity, side, or orientation, the "
            "image set should show enough context to match the claimed vehicle and part."
        ),
    },
    ("laptop", "screen, keyboard, or trackpad"): {
        "requirement_id": "REQ_LAPTOP_SCREEN_KEYBOARD_TRACKPAD",
        "applies_to": "screen, keyboard, or trackpad",
        "minimum_image_evidence": (
            "The claimed laptop screen, keyboard, or trackpad area should be visible "
            "clearly enough to inspect cracks, stains, missing keys, or surface damage."
        ),
    },
    ("laptop", "hinge, lid, corner, body, or port"): {
        "requirement_id": "REQ_LAPTOP_BODY_HINGE_PORT",
        "applies_to": "hinge, lid, corner, body, or port",
        "minimum_image_evidence": (
            "The claimed laptop hinge, lid, corner, body, base, or port should be "
            "visible with enough context to identify the relevant laptop part."
        ),
    },
    ("package", "crushed, torn, or seal damage"): {
        "requirement_id": "REQ_PACKAGE_EXTERIOR",
        "applies_to": "crushed, torn, or seal damage",
        "minimum_image_evidence": (
            "The package exterior and claimed side, corner, flap, or seal should be "
            "visible clearly enough to inspect packaging damage."
        ),
    },
    ("package", "water, stain, or label damage"): {
        "requirement_id": "REQ_PACKAGE_LABEL_OR_STAIN",
        "applies_to": "water, stain, or label damage",
        "minimum_image_evidence": (
            "The affected package surface or label should be visible clearly enough "
            "to assess stain, water damage, label readability, or label damage."
        ),
    },
    ("package", "contents or inner item"): {
        "requirement_id": "REQ_PACKAGE_CONTENTS",
        "applies_to": "contents or inner item",
        "minimum_image_evidence": (
            "The opened package and relevant contents area should be visible clearly "
            "enough to assess missing or damaged items."
        ),
    },
}
```

### `get_evidence_rule` function

```python
_FALLBACK_KEY = ("all", "general claim review")

def get_evidence_rule(claim_object: str, issue_family: str) -> dict[str, str]:
    """Return the evidence rule dict for the given claim_object + issue_family.

    Performs exact lookup (after normalisation). Falls back to
    REQ_GENERAL_OBJECT_PART if no match found. Never raises.

    Args:
        claim_object: e.g. "car", "laptop", "package", "all"
        issue_family: The canonical issue_family_key string,
                      e.g. "dent or scratch", "water, stain, or label damage"

    Returns:
        Dict with keys: requirement_id, applies_to, minimum_image_evidence
    """
    key = (claim_object.lower().strip(), issue_family.lower().strip())
    return EVIDENCE_RULE_MAP.get(key, EVIDENCE_RULE_MAP[_FALLBACK_KEY])
```

**Behaviour contract:**
- Normalise both args: `.lower().strip()`.
- Exact lookup only — no fuzzy matching (R5's tool prompt is responsible for passing canonical keys).
- Fallback to `("all", "general claim review")` / `REQ_GENERAL_OBJECT_PART` on miss.
- Return is always a copy-safe dict (the values in `EVIDENCE_RULE_MAP` are never mutated).

---

## Unit tests

Create `code/tests/test_requirements_lookup.py`.

### Test cases

| Test | Call | Expected |
|------|------|----------|
| `test_map_has_11_rules` | `len(EVIDENCE_RULE_MAP)` | `== 11` |
| `test_car_dent_or_scratch` | `get_evidence_rule("car", "dent or scratch")` | `requirement_id == "REQ_CAR_BODY_PANEL"` |
| `test_package_label_or_stain` | `get_evidence_rule("package", "water, stain, or label damage")` | `requirement_id == "REQ_PACKAGE_LABEL_OR_STAIN"` |
| `test_laptop_hinge` | `get_evidence_rule("laptop", "hinge, lid, corner, body, or port")` | `requirement_id == "REQ_LAPTOP_BODY_HINGE_PORT"` |
| `test_car_glass` | `get_evidence_rule("car", "crack, broken, or missing part")` | `requirement_id == "REQ_CAR_GLASS_LIGHT_MIRROR"` |
| `test_package_contents` | `get_evidence_rule("package", "contents or inner item")` | `requirement_id == "REQ_PACKAGE_CONTENTS"` |
| `test_fallback_unknown_issue` | `get_evidence_rule("car", "completely unknown thing")` | `requirement_id == "REQ_GENERAL_OBJECT_PART"`, no exception |
| `test_case_insensitive_normalisation` | `get_evidence_rule("Car", "Dent Or Scratch")` | `requirement_id == "REQ_CAR_BODY_PANEL"` |
| `test_all_rules_have_required_keys` | iterate `EVIDENCE_RULE_MAP.values()` | each dict has `requirement_id`, `applies_to`, `minimum_image_evidence` |
| `test_all_11_requirement_ids_present` | collect all `requirement_id` values | set of 11 matches expected set |

**Expected `requirement_id` set:**
```python
{
    "REQ_GENERAL_OBJECT_PART", "REQ_GENERAL_MULTI_IMAGE", "REQ_REVIEW_TRUST",
    "REQ_CAR_BODY_PANEL", "REQ_CAR_GLASS_LIGHT_MIRROR", "REQ_CAR_IDENTITY_OR_SIDE",
    "REQ_LAPTOP_SCREEN_KEYBOARD_TRACKPAD", "REQ_LAPTOP_BODY_HINGE_PORT",
    "REQ_PACKAGE_EXTERIOR", "REQ_PACKAGE_LABEL_OR_STAIN", "REQ_PACKAGE_CONTENTS",
}
```

---

## Acceptance criteria

- All unit tests pass.
- `import requirements_lookup` raises no exceptions and makes no file I/O.
- `get_evidence_rule` never raises regardless of input.
- `EVIDENCE_RULE_MAP` is importable as a module-level constant (R5 can read it directly in tool registration).
- No CSV file path is required at import or call time.

---

## Out of scope

- Fuzzy / token-based fallback matching (that lives in `tools.lookup_evidence_requirements` for other uses).
- Tool registration / wiring into the verdict agent (R5).
- Adding new rules beyond the 11 in `evidence_requirements.csv`.

---

## References

- `dataset/evidence_requirements.csv` — 11 rows, inlined verbatim
- Plan #5 post.md L845, L858 — hardcoded `EVIDENCE_RULE_MAP` mandate
- R4 requirement doc: `docs/IMPLEMENTATION_PLAN/requirements/R4-lookups.md`
- R5 (`verdict-agent`) — calls `get_evidence_rule` via tool wrapper
