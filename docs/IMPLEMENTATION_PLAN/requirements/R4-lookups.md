# R4 — User History + Evidence Requirements Lookups

> **Status:** Planned  
> **Type:** Deterministic (no LLM/VLM)  
> **Files:** `code/history_lookup.py`, `code/requirements_lookup.py`  
> **Child tasks:** R4-T1, R4-T2, R4-T3 (optional)

---

## Goal

Provide two pure-Python, zero-I/O-at-call-time lookup modules that act as deterministic DAG nodes:

1. **`history_lookup.py`** — wraps `tools.lookup_user_history` and enriches the result with a derived `risk_flag_candidates` list that the verdict agent and output validator can consume directly.
2. **`requirements_lookup.py`** — exposes a hardcoded `EVIDENCE_RULE_MAP` (all 11 rules inlined as Python constants) and a `get_evidence_rule()` function the verdict agent's tool layer calls.

Both modules must be importable in any context without triggering CSV reads or network calls.

---

## Scope

### `code/history_lookup.py`

Exposes one public function:

```python
def get_user_history(user_id: str, history_csv_path: str) -> dict:
    ...
```

**Return schema:**

| Key | Type | Notes |
|-----|------|-------|
| `user_id` | str | Echo of input |
| `known` | bool | False if user_id not in CSV |
| `summary` | str | `"No history record"` when unknown |
| `history_flags` | list[str] | Parsed from `";"` separator; `[]` when `"none"` or missing |
| `past_claim_count` | int | |
| `accept_claim` | int | |
| `manual_review_claim` | int | |
| `rejected_claim` | int | |
| `last_90_days_claim_count` | int | |
| `risk_flag_candidates` | list[str] | Derived from `history_flags`; see rules below |

**`risk_flag_candidates` derivation rules:**
- Start with an empty list.
- If `"user_history_risk"` is in `history_flags` → append `"user_history_risk"`.
- If `"manual_review_required"` is in `history_flags` → append `"manual_review_required"`.
- Any future flags in `history_flags` that are valid output risk-flag values are passed through unchanged.
- If `known=False` → `risk_flag_candidates = []` (no history = no flag).
- New users with `history_flags=["none"]` or `[]` → `risk_flag_candidates = []`.

**Implementation note:** Delegate CSV read and `lru_cache` to `tools.lookup_user_history`; this module adds only the derivation logic on top.

---

### `code/requirements_lookup.py`

Exposes two public names:

```python
EVIDENCE_RULE_MAP: dict[tuple[str, str], dict]
# Key: (claim_object, issue_family_key)  — both lowercase, exact match
# Value: {"requirement_id": str, "minimum_image_evidence": str, "applies_to": str}

def get_evidence_rule(claim_object: str, issue_family: str) -> dict:
    ...
```

**Why hardcoded?** Plan #5 (post.md L845, L858) explicitly mandates an `EVIDENCE_RULE_MAP` dict. Hardcoding the 11 rules (≈20 lines) avoids per-call CSV I/O, is trivially introspectable by the verdict agent, and eliminates path-resolution race conditions during async execution.

**`get_evidence_rule` behaviour:**
- Normalises `claim_object` and `issue_family` to lowercase and strips whitespace.
- Performs an exact lookup in `EVIDENCE_RULE_MAP`.
- Falls back to the first `"all"` rule (`REQ_GENERAL_OBJECT_PART`) if no exact match found.
- Returns a dict with keys `requirement_id`, `minimum_image_evidence`, `applies_to`; never raises.

**Issue family keys** (exact strings used as EVIDENCE_RULE_MAP keys):

| claim_object | issue_family_key |
|---|---|
| `"all"` | `"general claim review"` |
| `"all"` | `"multi-image rows"` |
| `"all"` | `"reviewability"` |
| `"car"` | `"dent or scratch"` |
| `"car"` | `"crack, broken, or missing part"` |
| `"car"` | `"vehicle identity or orientation"` |
| `"laptop"` | `"screen, keyboard, or trackpad"` |
| `"laptop"` | `"hinge, lid, corner, body, or port"` |
| `"package"` | `"crushed, torn, or seal damage"` |
| `"package"` | `"water, stain, or label damage"` |
| `"package"` | `"contents or inner item"` |

---

## Architecture context

```
                      ┌─────────────────────┐
   claims.csv ──────► │  dag.py (per claim) │
                      └─────────┬───────────┘
                                │ fan-out (parallel)
          ┌─────────────────────┼──────────────────┐
          ▼                     ▼                  ▼
   intent_parser.py      image_extractor.py   ◄── THIS REQUIREMENT
   (LLM call)            (VLM calls)          history_lookup.py
                                              requirements_lookup.py
          └─────────────────────┬──────────────────┘
                                ▼ fan-in
                         verdict_agent.py
                         (R5 — consumes all three)
                                │
                         output_validator.py
                         (R6 — merges risk_flag_candidates)
```

Both modules run deterministically and synchronously in the fan-out stage, in parallel with the LLM/VLM calls. They add no latency to the critical path because they complete in microseconds while image extraction dominates.

**Consumers:**
- `verdict_agent.py` (R5) calls `get_evidence_rule(claim_object, issue_family)` via a registered tool.
- `verdict_agent.py` (R5) receives the full `get_user_history` dict in its context bundle.
- `output_validator.py` (R6) reads `risk_flag_candidates` and merges them into the final `risk_flags` column.

---

## Provider notes

**N/A.** Both modules are pure deterministic Python. No LLM, no VLM, no API keys required. No async. No external dependencies beyond the standard library and `tools.py` (already in-repo).

---

## Acceptance criteria

### `history_lookup.py`

| # | Test scenario | Expected result |
|---|---|---|
| AC-R4-1 | `get_user_history("user_005", ...)` | `risk_flag_candidates == ["user_history_risk"]`, `known == True` |
| AC-R4-2 | `get_user_history("user_013", ...)` | `risk_flag_candidates == ["user_history_risk", "manual_review_required"]`, `known == True` |
| AC-R4-3 | `get_user_history("user_006", ...)` | `risk_flag_candidates == []`, `known == True` (new user, `history_flags=[]`) |
| AC-R4-4 | `get_user_history("user_999", ...)` (unknown) | `known == False`, `summary == "No history record for this user."`, `risk_flag_candidates == []` |
| AC-R4-5 | `get_user_history("user_032", ...)` | `risk_flag_candidates == ["manual_review_required"]` (flags=`"manual_review_required"` only) |
| AC-R4-6 | All numeric fields for user_001 are int, not str | `past_claim_count == 2`, `accept_claim == 2` |

### `requirements_lookup.py`

| # | Test scenario | Expected result |
|---|---|---|
| AC-R4-7 | `len(EVIDENCE_RULE_MAP)` | `== 11` |
| AC-R4-8 | `get_evidence_rule("car", "dent or scratch")` | Returns dict with `requirement_id == "REQ_CAR_BODY_PANEL"` |
| AC-R4-9 | `get_evidence_rule("package", "water, stain, or label damage")` | Returns dict with `requirement_id == "REQ_PACKAGE_LABEL_OR_STAIN"` |
| AC-R4-10 | `get_evidence_rule("laptop", "hinge, lid, corner, body, or port")` | Returns dict with `requirement_id == "REQ_LAPTOP_BODY_HINGE_PORT"` |
| AC-R4-11 | `get_evidence_rule("car", "unknown nonsense")` | Falls back to `REQ_GENERAL_OBJECT_PART`, does not raise |
| AC-R4-12 | All 11 `requirement_id` values present as EVIDENCE_RULE_MAP values | No rule omitted |

---

## Child tasks

| Task | Slug | Description | Est. |
|------|------|-------------|------|
| R4-T1 | `history-lookup` | Implement `history_lookup.py` with derived `risk_flag_candidates` + unit tests | 45 min |
| R4-T2 | `requirements-lookup` | Implement `requirements_lookup.py` with hardcoded `EVIDENCE_RULE_MAP` (all 11 rules) + `get_evidence_rule` + unit tests | 45 min |
| R4-T3 | `issue-family-enum` | (Optional) Issue family normalisation helper / enum for downstream fuzzy matching | 20 min |

---

## Open questions

1. **Fuzzy matching for `get_evidence_rule`:** Should `issue_family` support fuzzy/token matching (like `tools.lookup_evidence_requirements` already does), or should it be strict exact-match from a fixed enum? Strict matching is more predictable for the verdict agent tool; fuzzy matching tolerates free-form LLM output. Current plan: **exact match with graceful fallback to `REQ_GENERAL_OBJECT_PART`**. The verdict agent (R5) is responsible for passing the correct canonical key.

2. **`"all"`-scoped rules in EVIDENCE_RULE_MAP:** The three `"all"` rules (`REQ_GENERAL_OBJECT_PART`, `REQ_GENERAL_MULTI_IMAGE`, `REQ_REVIEW_TRUST`) apply to every claim. Should `get_evidence_rule` always include them, or return only the most specific match? Current plan: **return only the single most specific match** and let the verdict agent request the `"all"` rules separately if needed, to keep tool output small.

3. **Path coupling:** `get_user_history` requires `history_csv_path` as an argument. Should `history_lookup.py` instead resolve the path from a config constant (e.g., `config.HISTORY_CSV_PATH`) so callers don't need to manage it? Leaning toward config constant for cleanliness, but R1 owns config — dependency to track.

---

## References

- `dataset/user_history.csv` — 47 rows, source of truth for acceptance criteria values
- `dataset/evidence_requirements.csv` — 11 rules, inlined into `EVIDENCE_RULE_MAP`
- `code/tools.py` — `lookup_user_history`, `lookup_evidence_requirements` (reused by R4-T1)
- Plan #5 post.md L845–858 — mandates `history_lookup.py`, `requirements_lookup.py`, and hardcoded `EVIDENCE_RULE_MAP`
- R5 (`verdict-agent.md`) — wires `get_evidence_rule` as a callable tool
- R6 (`output-validator.md`) — consumes `risk_flag_candidates` for final flag merge
