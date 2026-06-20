# R4-T3 — Issue Family Enum / Normalisation Helper (Optional)

> **Parent requirement:** R4 (User History + Evidence Requirements Lookups)  
> **Status:** Planned (optional — implement if R5 prompt testing shows LLM outputs non-canonical issue_family strings)  
> **Estimated effort:** 20 min  
> **Dependencies:** R4-T2 (`EVIDENCE_RULE_MAP` keys defined)

---

## Goal

Provide a lightweight normalisation helper that maps free-form LLM-generated `issue_family` strings (e.g. `"dent"`, `"scratched bumper"`, `"torn packaging"`) to the canonical `EVIDENCE_RULE_MAP` key strings. This insulates `get_evidence_rule` from minor LLM output variance without introducing fuzzy matching complexity into the core lookup function.

**This task is optional.** If the verdict agent (R5) can be reliably prompted to emit the exact canonical keys, skip this task. Implement only if prompt iteration in R5 shows repeated miss-matches in the fallback path.

---

## Scope

### File to create (or add to `requirements_lookup.py`)

Prefer adding to `code/requirements_lookup.py` as a private helper rather than a separate file, unless the normaliser grows large.

### Interface

```python
# Canonical issue_family keys extracted from EVIDENCE_RULE_MAP
ISSUE_FAMILY_KEYS: frozenset[str]  # all non-"all" keys, lowercased

def normalise_issue_family(claim_object: str, raw_issue_family: str) -> str:
    """Map a free-form issue_family string to the best canonical key.

    Strategy (in order):
    1. Exact match (after lower+strip) → return as-is.
    2. Token overlap: find EVIDENCE_RULE_MAP key for this claim_object
       where ≥1 significant word overlaps with raw_issue_family.
    3. No match → return raw_issue_family unchanged (get_evidence_rule will fallback).

    Args:
        claim_object: "car", "laptop", or "package"
        raw_issue_family: Free-form string from LLM output

    Returns:
        Canonical key string if match found, else raw_issue_family unchanged.
    """
```

### Token-overlap logic

```python
_STOP_WORDS = frozenset({"or", "and", "the", "a", "an", "of", "in", "on", "for"})

def _tokens(s: str) -> frozenset[str]:
    return frozenset(
        t for t in s.lower().replace(",", " ").split()
        if len(t) > 2 and t not in _STOP_WORDS
    )

# For each (claim_object, key) pair, find best overlap with raw_issue_family tokens
```

### Example normalisations

| `claim_object` | `raw_issue_family` (LLM output) | → canonical key |
|---|---|---|
| `"car"` | `"dent"` | `"dent or scratch"` |
| `"car"` | `"scratched bumper"` | `"dent or scratch"` |
| `"car"` | `"broken windshield"` | `"crack, broken, or missing part"` |
| `"package"` | `"torn box"` | `"crushed, torn, or seal damage"` |
| `"package"` | `"water stain"` | `"water, stain, or label damage"` |
| `"laptop"` | `"cracked screen"` | `"screen, keyboard, or trackpad"` |
| `"laptop"` | `"broken hinge"` | `"hinge, lid, corner, body, or port"` |

---

## Unit tests

Add to `code/tests/test_requirements_lookup.py`:

| Test | Call | Expected |
|------|------|----------|
| `test_normalise_dent` | `normalise_issue_family("car", "dent")` | `"dent or scratch"` |
| `test_normalise_torn_box` | `normalise_issue_family("package", "torn box")` | `"crushed, torn, or seal damage"` |
| `test_normalise_exact_passthrough` | `normalise_issue_family("car", "dent or scratch")` | `"dent or scratch"` (no-op) |
| `test_normalise_no_match_passthrough` | `normalise_issue_family("car", "zzz unknown")` | `"zzz unknown"` (unchanged, no raise) |
| `test_normalise_wrong_object_ignored` | `normalise_issue_family("car", "torn box")` | Does NOT return a package key |

---

## Acceptance criteria

- `normalise_issue_family` passes all unit tests.
- Function never raises.
- Does not modify `EVIDENCE_RULE_MAP` or affect `get_evidence_rule` when called independently.
- `get_evidence_rule(claim_object, normalise_issue_family(claim_object, raw))` returns the expected rule for all example normalisations above.

---

## Decision gate

Before implementing, check during R5 prompt testing:
- If `get_evidence_rule` fallback rate (non-`REQ_GENERAL_OBJECT_PART` hits / total calls) is ≥ 90% → **skip R4-T3**.
- If fallback rate is < 90% → **implement R4-T3** and wire `normalise_issue_family` into the verdict agent's tool call site.

---

## Out of scope

- Semantic / embedding-based matching.
- Handling `claim_object` normalisation (that is a separate concern; `claim_object` arrives from intent parser as a controlled value).

---

## References

- R4-T2: `EVIDENCE_RULE_MAP` keys defined there
- R4 requirement doc: `docs/IMPLEMENTATION_PLAN/requirements/R4-lookups.md`
- R5 (`verdict-agent`) — call site where normalisation would be applied
- `code/tools.py` L78–96 — existing token-overlap logic in `lookup_evidence_requirements` (can reference for inspiration, but do not import from tools just for this helper)
