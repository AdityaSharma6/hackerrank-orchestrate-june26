# R3-T4 — DAG Post-Processor (compute_claimed_part_visible)

**Parent requirement:** R3 — Per-Image VLM Extractor  
**File:** `code/dag.py` (NOT `code/image_extractor.py`)  
**Depends on:** R3-T1 (VLMExtraction schema), R2 (intent parser output schema)

---

## Goal

Implement the small deterministic function `compute_claimed_part_visible` in `code/dag.py`.
This runs after all VLM extractions complete and before the artifact bundle is assembled.
It adds a `claimed_part_visible: bool` key to each image dict by comparing the intent parser's
`object_part` against the VLM extractor's `object_part` via substring matching.

This is the **replacement for the removed `supports_claimed_part` VLM field** (post.md
revision FM-2).  The VLM cannot evaluate whether it supports a claim it was never told about;
the DAG post-processor computes this deterministically from the two independent outputs.

---

## Scope

### Function signature

```python
def compute_claimed_part_visible(
    intent: dict,
    images: list[dict],
) -> list[dict]:
    """Add claimed_part_visible: bool to each image dict in-place.

    Compares intent["object_part"] (what the user claimed) against each
    image["object_part"] (what the VLM observed). Uses bidirectional substring
    match to handle minor vocabulary differences.

    Returns the mutated images list.
    """
```

### Implementation

```python
def compute_claimed_part_visible(intent: dict, images: list[dict]) -> list[dict]:
    claimed_part = (intent.get("object_part") or "").lower().strip()
    for img in images:
        observed_part = (img.get("object_part") or "").lower().strip()
        if not claimed_part or not observed_part:
            img["claimed_part_visible"] = False
        else:
            img["claimed_part_visible"] = (
                claimed_part in observed_part or observed_part in claimed_part
            )
    return images
```

This matches:
- `claimed="rear_bumper"`, `observed="rear_bumper"` → `True`
- `claimed="rear_bumper"`, `observed="bumper"` → `True` ("bumper" in "rear_bumper")
- `claimed="front_bumper"`, `observed="hood"` → `False`
- `claimed=""`, `observed="door"` → `False` (unknown claim)
- `claimed="door"`, `observed="unknown"` → `False`

### Where it is called in `dag.py`

```python
# After asyncio.gather resolves all four DAG branches:
image_dicts = [v.model_dump() for v in vlm_results]
compute_claimed_part_visible(intent, image_dicts)

# Now assemble the artifact bundle:
bundle = {
    "intent": intent,
    "images": image_dicts,   # each has claimed_part_visible added
    "history": history,
    "requirements": requirements,
}
```

---

## Input / Output

**Input:**
- `intent: dict` — output of intent parser (R2); must have `"object_part"` key
- `images: list[dict]` — list of `VLMExtraction.model_dump()` dicts; each must have
  `"object_part"` key

**Output:** same `images` list, mutated in-place — each dict now has `claimed_part_visible: bool`

---

## Implementation notes

1. Mutation in-place is acceptable here — this function is called once per claim, not shared.
2. The substring match is intentionally simple.  Do NOT use fuzzy matching or embeddings —
   the implementation must be deterministic and zero-latency.
3. `object_part = "unknown"` should produce `False`, not `True` — the empty/unknown guard
   above handles this because `"unknown"` is neither a substring of typical part names nor
   does it contain them.
4. This function lives in `dag.py` (the orchestrator), not in `image_extractor.py` (the VLM
   node).  The separation keeps the VLM node ignorant of claim intent — critical for the
   no-confirmation-bias design.

---

## Acceptance criteria

Unit tests in `code/tests/test_dag.py`:

1. `claimed="rear_bumper"`, `observed="rear_bumper"` → `claimed_part_visible=True`
2. `claimed="rear_bumper"`, `observed="bumper"` → `claimed_part_visible=True`
3. `claimed="front_bumper"`, `observed="hood"` → `claimed_part_visible=False`
4. `claimed=""`, `observed="door"` → `claimed_part_visible=False`
5. `claimed="door"`, `observed="unknown"` → `claimed_part_visible=False`
6. Empty `images` list → returns `[]` without error
7. Function returns the same list object (mutation in-place, not a new list)
8. Multiple images in the list are all processed: returns list of length N for N inputs

---

## Estimated effort

~20 min (function is ~10 lines; tests are the main time investment)

---

## References

- `plans/05-hybrid-dag-agent/post.md` §2b "DAG Post-Processor" — reference implementation
- `R3-vlm-extractor.md` §Architecture context — where this function fits in the DAG
- R2 requirement — intent parser output (`object_part` field)
- R5 requirement — verdict agent consumes `claimed_part_visible` from the artifact bundle
