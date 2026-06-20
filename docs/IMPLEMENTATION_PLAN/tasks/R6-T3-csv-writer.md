# R6-T3 — CSV writer: strict 14-column order, QUOTE_ALL, checkpoint recovery

## Parent requirement
R6 — Output Validation + CSV Writer

## Goal
Implement `code/csv_writer.py`: write validated `Verdict` objects plus their input columns to
`output.csv` in the exact format produced by `dataset/sample_claims.csv` — 14 columns, every
value double-quoted, booleans as lowercase strings, multi-valued fields semicolon-joined.

---

## Scope

**File to create:** `code/csv_writer.py`

### Public API

```python
def write_header(output_path: str | Path) -> None:
    """Write the 14-column header row. Overwrites any existing file."""

def write_row(
    output_path: str | Path,
    *,
    user_id: str,
    image_paths: str,        # semicolon-joined, already formatted by caller
    user_claim: str,
    claim_object: str,
    verdict: Verdict,
) -> None:
    """Append one data row to output_path using QUOTE_ALL."""

def write_all(
    output_path: str | Path,
    rows: list[dict],        # each dict has keys: user_id, image_paths, user_claim, claim_object, verdict
    skip_existing: bool = True,
) -> None:
    """Write header + all rows. If skip_existing=True, reads existing user_ids and skips."""
```

### Serialisation rules

| Field | Type | CSV representation |
|---|---|---|
| `evidence_standard_met` | `bool` | `"true"` or `"false"` (lowercase) |
| `valid_image` | `bool` | `"true"` or `"false"` (lowercase) |
| `risk_flags` | `List[str]` | `"flag1;flag2"` or `"none"` |
| `supporting_image_ids` | `List[str]` | `"img_1;img_2"` or `"none"` |
| all other fields | `str` | verbatim |

### Column order

Strictly follow `OUTPUT_COLUMNS` from `code/schemas.py`:

```
user_id, image_paths, user_claim, claim_object,
evidence_standard_met, evidence_standard_met_reason,
risk_flags, issue_type, object_part, claim_status,
claim_status_justification, supporting_image_ids,
valid_image, severity
```

### Checkpoint recovery (`skip_existing=True`)

1. If `output_path` does not exist, write header then all rows.
2. If `output_path` exists: read the existing `user_id` column into a set.
3. Open file in **append** mode; skip rows whose `user_id` is already in the set.
4. This makes the main pipeline re-runnable without losing progress on API failures.

### CSV dialect

```python
import csv
writer = csv.writer(f, quoting=csv.QUOTE_ALL, lineterminator="\n")
```

- `lineterminator="\n"` (not `\r\n`) for cross-platform consistency.
- Encoding: `utf-8`.
- No BOM.

---

## Implementation notes

- Use `pathlib.Path` internally; accept both `str` and `Path` in public API.
- `write_header` should truncate/create the file (`mode="w"`).
- `write_row` should append to an existing file (`mode="a"`).
- Do not buffer rows in memory — write immediately for crash resilience.
- The `image_paths` arg is a pre-formatted semicolon string (the caller joins them); the CSV
  writer does not re-process image paths.

---

## Unit tests

**File:** `code/tests/test_csv_writer.py`

| Test | Scenario |
|---|---|
| `test_header_columns` | `write_header` produces a row with exactly the 14 `OUTPUT_COLUMNS` names in order |
| `test_all_values_quoted` | Every cell in output starts and ends with `"` (QUOTE_ALL check) |
| `test_bool_lowercase` | `evidence_standard_met=True` → cell value `"true"`, not `"True"` |
| `test_risk_flags_joined` | `risk_flags=["blurry_image","wrong_angle"]` → `"blurry_image;wrong_angle"` |
| `test_risk_flags_none` | `risk_flags=["none"]` → `"none"` |
| `test_supporting_ids_joined` | `supporting_image_ids=["img_1","img_2"]` → `"img_1;img_2"` |
| `test_column_order` | Parsed CSV columns match `OUTPUT_COLUMNS` exactly, in order |
| `test_checkpoint_skip` | Second `write_all` call with same `user_id` does not duplicate row |
| `test_checkpoint_append` | Second `write_all` call with new `user_id` appends exactly one new row |
| `test_utf8_no_bom` | File bytes do not start with UTF-8 BOM (`\xef\xbb\xbf`) |
| `test_lineterminator` | Lines end with `\n`, not `\r\n` |

Use `tmp_path` pytest fixture (writes to a temp dir within the repo's test workspace, not
`/tmp`).

---

## Acceptance criteria
- All 11 unit tests pass with `pytest code/tests/test_csv_writer.py`.
- Running `code/main.py` on `dataset/claims.csv` produces `output.csv` that can be loaded
  with `pandas.read_csv("output.csv")` without warnings and has exactly 14 columns.
- Re-running `code/main.py` after partial completion does not produce duplicate rows.

---

## Dependencies
- R6-T1 (for `Verdict` type used in function signatures)
- `code/schemas.py` — `OUTPUT_COLUMNS`, `Verdict`

---

## References
- `dataset/sample_claims.csv` line 1 — ground-truth column order and quoting proof
- `code/schemas.py` lines 93-108 — `OUTPUT_COLUMNS` list
- `plans/05-hybrid-dag-agent/post.md` L823 — "Checkpoint recovery | CSV writer" production
  pattern
- Python stdlib `csv` docs — `csv.QUOTE_ALL`, `csv.writer`
