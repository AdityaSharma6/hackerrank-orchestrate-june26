# R1-T3: Implement code/config.py — enums, OUTPUT_COLUMNS, constants

**Parent requirement:** R1 - Project scaffolding & shared infrastructure
**Estimated effort:** 15 minutes
**Depends on:** R1-T1

## Context

Currently enum lists (`CLAIM_STATUS_VALUES`, `ISSUE_TYPE_VALUES`, etc.) live in
`code/schemas.py` interleaved with Pydantic models. `code/agent.py` also inlines some of
these values in the system prompt string. Plan #5 establishes `code/config.py` as the
single source of truth for all allowed values, pipeline constants, and the `OUTPUT_COLUMNS`
ordering. Every other module (R2–R7) will import from `config`, not from `schemas`. The
`schemas.py` Pydantic `Verdict` model and coerce helpers can still import from `config`
to avoid duplication — this is a one-way dependency (`schemas → config`, not the reverse).
This task also adds the new operational constants that the Plan #5 architecture requires:
`MAX_TURNS` (agent loop cap), `SEMAPHORE_SIZE` (concurrency gate), and `RETRY_BACKOFF`
(tenacity config tuple).

## Files to create / modify

- `code/config.py` — new (was stub from R1-T1) — full implementation
- `code/schemas.py` — modify — import enum lists from `config` instead of re-declaring them (keep Verdict model and coerce helpers unchanged)

## Acceptance criteria

- `from code.config import OUTPUT_COLUMNS` returns a list of exactly 14 strings in the order specified by `problem_statement.md`
- `from code.config import OBJECT_PARTS_BY_OBJECT` returns a dict with keys `"car"`, `"laptop"`, `"package"`, each mapping to a non-empty list
- `from code.config import MAX_TURNS, SEMAPHORE_SIZE, RETRY_BACKOFF` all resolve without error
- `MAX_TURNS == 4` (main loop cap; +1 forced final outside loop = 5 total, per Plan #5 §Verdict Agent)
- `SEMAPHORE_SIZE == 2` (free-tier default; overridable via `SEMAPHORE_SIZE` env var in `main.py`)
- `RETRY_BACKOFF` is a dict or namedtuple with at least keys `multiplier`, `min_wait`, `max_wait`, `max_attempts`
- `python -m pytest code/tests/test_config.py -q` passes all assertions
- `code/schemas.py` still exports `Verdict`, all coerce functions, `OUTPUT_COLUMNS` (re-exported from config), and `OBJECT_PARTS_BY_OBJECT` (re-exported) — backward compat for existing `main.py` imports

## Verification

- **Tests:**
  ```powershell
  python -m pytest code/tests/test_config.py -v
  # Expected: all tests pass
  ```
  Test file must cover:
  - `len(config.OUTPUT_COLUMNS) == 14`
  - `"claim_status" in config.CLAIM_STATUS_VALUES`
  - `"gemini-2.5-flash"` is a valid value reachable via `config.DEFAULT_MODEL` (or just check the constant exists)
  - All three `OBJECT_PARTS_BY_OBJECT` keys present
  - `config.MAX_TURNS >= 4`

- **Manual:**
  ```powershell
  python -c "from code.config import OUTPUT_COLUMNS; print(len(OUTPUT_COLUMNS), OUTPUT_COLUMNS[0], OUTPUT_COLUMNS[-1])"
  # Expected: 14 user_id severity
  ```

- **Reviewer check:** Read `config.py`; confirm all enum values match `problem_statement.md` exactly (no typos); confirm `schemas.py` no longer declares its own copies of the enum lists

## Notes / pitfalls

- `OUTPUT_COLUMNS` order matters for the CSV writer — wrong column order means the
  evaluator will score the submission 0. Copy the order from `problem_statement.md §Required output` verbatim:
  `user_id, image_paths, user_claim, claim_object, evidence_standard_met, evidence_standard_met_reason, risk_flags, issue_type, object_part, claim_status, claim_status_justification, supporting_image_ids, valid_image, severity`
- `MAX_TURNS = 4` is the main loop count; the plan's forced-final turn happens OUTSIDE the
  loop. Total API calls = `MAX_TURNS + 1 = 5`. Do not confuse `MAX_TURNS` with total calls.
- When updating `schemas.py` to import from `config`, use star-re-export pattern carefully:
  `from code.config import CLAIM_STATUS_VALUES, ISSUE_TYPE_VALUES, ...` at the top of
  `schemas.py` — do not use `from code.config import *` to keep imports explicit
- `RETRY_BACKOFF` should be read-only; a `dataclasses.dataclass(frozen=True)` or a simple
  `dict` literal is fine. The values `(multiplier=1, min_wait=2, max_wait=60, max_attempts=3)`
  come from Plan #5 §Retry Strategy
- Add `DEFAULT_MODEL: str = os.getenv("GEMINI_MODEL", "gemini-2.5-flash")` to config so
  that `llm_client.py` (R1-T4) does not need to re-read the env var

## config.py skeleton

```python
"""Canonical configuration: enum values, column order, and pipeline constants.

All other modules import from here. Do not declare enum values anywhere else.
"""

from __future__ import annotations
import os
from dataclasses import dataclass

# ── Allowed output values ──────────────────────────────────────────────────────
CLAIM_STATUS_VALUES = ["supported", "contradicted", "not_enough_information"]
ISSUE_TYPE_VALUES = [...]        # 12 values from problem_statement.md
SEVERITY_VALUES = [...]          # 5 values
RISK_FLAG_VALUES = [...]         # 14 values
CAR_PARTS = [...]
LAPTOP_PARTS = [...]
PACKAGE_PARTS = [...]
OBJECT_PARTS_BY_OBJECT = {"car": CAR_PARTS, "laptop": LAPTOP_PARTS, "package": PACKAGE_PARTS}

# ── Output column order (must match problem_statement.md exactly) ──────────────
OUTPUT_COLUMNS: list[str] = [
    "user_id", "image_paths", "user_claim", "claim_object",
    "evidence_standard_met", "evidence_standard_met_reason",
    "risk_flags", "issue_type", "object_part", "claim_status",
    "claim_status_justification", "supporting_image_ids",
    "valid_image", "severity",
]

# ── Pipeline constants ─────────────────────────────────────────────────────────
MAX_TURNS: int = 4          # Main agent loop cap; +1 forced final = 5 total API calls
SEMAPHORE_SIZE: int = int(os.getenv("SEMAPHORE_SIZE", "2"))
DEFAULT_MODEL: str = os.getenv("GEMINI_MODEL", "gemini-2.5-flash")

@dataclass(frozen=True)
class _RetryBackoff:
    multiplier: int = 1
    min_wait: int = 2
    max_wait: int = 60
    max_attempts: int = 3

RETRY_BACKOFF = _RetryBackoff()
```
