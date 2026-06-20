# R4-T1 — Implement `history_lookup.py`

> **Parent requirement:** R4 (User History + Evidence Requirements Lookups)  
> **Status:** Planned  
> **Estimated effort:** 45 min  
> **Dependencies:** `code/tools.py` (already present)

---

## Goal

Create `code/history_lookup.py` with a single public function `get_user_history` that wraps `tools.lookup_user_history` and adds a derived `risk_flag_candidates` list. The module must be pure Python, synchronous, and have no side-effects on import.

---

## Scope

### File to create

`code/history_lookup.py`

### Public interface

```python
def get_user_history(user_id: str, history_csv_path: str) -> dict:
    """Return enriched user history dict with derived risk_flag_candidates.

    Args:
        user_id: The user identifier string (e.g. "user_005").
        history_csv_path: Absolute or relative path to user_history.csv.

    Returns:
        Dict with keys: user_id, known, summary, history_flags,
        past_claim_count, accept_claim, manual_review_claim,
        rejected_claim, last_90_days_claim_count, risk_flag_candidates.
    """
```

### Return schema

```python
{
    "user_id": str,                        # echo of input
    "known": bool,                         # False if user_id absent from CSV
    "summary": str,                        # history_summary from CSV; "No history record for this user." if unknown
    "history_flags": list[str],            # parsed from ";"-sep field; [] when "none" or missing
    "past_claim_count": int,
    "accept_claim": int,
    "manual_review_claim": int,
    "rejected_claim": int,
    "last_90_days_claim_count": int,
    "risk_flag_candidates": list[str],     # derived — see rules below
}
```

### `risk_flag_candidates` derivation

```python
PASSTHROUGH_FLAGS = {"user_history_risk", "manual_review_required"}

risk_flag_candidates = [f for f in history_flags if f in PASSTHROUGH_FLAGS]
```

- `known=False` → `history_flags=[]` → `risk_flag_candidates=[]` (tools.py already guarantees this).
- `history_flags=[]` (new user with `"none"` CSV value) → `risk_flag_candidates=[]`.
- Order preserved: `user_history_risk` before `manual_review_required` when both present (CSV order).

### Implementation sketch

```python
from __future__ import annotations
from typing import Any
from code.tools import lookup_user_history   # or relative import depending on package layout

_PASSTHROUGH_FLAGS = frozenset({"user_history_risk", "manual_review_required"})

def get_user_history(user_id: str, history_csv_path: str) -> dict[str, Any]:
    base = lookup_user_history(user_id, history_csv_path)
    base["risk_flag_candidates"] = [
        f for f in base["history_flags"] if f in _PASSTHROUGH_FLAGS
    ]
    return base
```

> **Note:** Keep it this thin. All CSV caching is in `tools._user_history_index` (lru_cache). Do not re-implement caching here.

---

## Unit tests

Create `code/tests/test_history_lookup.py` (or add to existing test file).

### Test cases

| Test | Input | Expected |
|------|-------|----------|
| `test_known_with_risk_flag` | `user_id="user_005"` | `known=True`, `risk_flag_candidates==["user_history_risk"]` |
| `test_known_with_two_flags` | `user_id="user_013"` | `risk_flag_candidates==["user_history_risk","manual_review_required"]` |
| `test_new_user_no_flags` | `user_id="user_006"` | `known=True`, `risk_flag_candidates==[]`, `past_claim_count==0` |
| `test_manual_review_only` | `user_id="user_032"` | `risk_flag_candidates==["manual_review_required"]` |
| `test_unknown_user` | `user_id="user_999"` | `known=False`, `summary=="No history record for this user."`, `risk_flag_candidates==[]` |
| `test_numeric_fields_are_int` | `user_id="user_001"` | `past_claim_count==2`, `accept_claim==2`, type is `int` |
| `test_history_flags_list_not_string` | Any known user | `isinstance(result["history_flags"], list)` |

### Fixture

Tests should resolve `history_csv_path` relative to the repo root, e.g.:

```python
import os
HISTORY_CSV = os.path.join(os.path.dirname(__file__), "..", "..", "dataset", "user_history.csv")
```

---

## Acceptance criteria

- All 7 unit tests pass.
- `import history_lookup` (or `from code import history_lookup`) does not raise and does not read any file.
- `get_user_history` called twice with the same `user_id` makes only one CSV read (lru_cache in tools.py).
- Module has no external dependencies beyond stdlib and `code/tools.py`.

---

## Out of scope

- Fuzzy matching on `history_flags` beyond the `PASSTHROUGH_FLAGS` set.
- Merging `risk_flag_candidates` into the output `risk_flags` column (R6).
- Config constant for `history_csv_path` (R1 owns config constants).

---

## References

- `code/tools.py` — `lookup_user_history` (L34–62)
- `dataset/user_history.csv` — source data for test expectations
- R4 requirement doc: `docs/IMPLEMENTATION_PLAN/requirements/R4-lookups.md`
- R6 (`output-validator`) — consumes `risk_flag_candidates`
