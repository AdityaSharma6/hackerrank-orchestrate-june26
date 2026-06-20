# R6 — Output Validation + CSV Writer

## Goal

Guarantee that every verdict emitted by the R5 verdict agent is safe, schema-compliant, and
deterministically serialised to `output.csv` before any row is written to disk.  This stage acts
as the last defensive line: it coerces free-form LLM strings into allowed enum values, merges
history-driven risk flags, fills in safe defaults for missing booleans, caps long free-text
fields, and hands a fully-typed `Verdict` object to the CSV writer which faithfully reproduces
the column order and quoting style mandated by `dataset/sample_claims.csv`.

---

## Scope

### `code/output_validator.py` (new file)

| Function | Responsibility |
|---|---|
| `coerce_verdict(raw_dict, claim_object) -> Verdict` | Calls all `coerce_*` helpers from `code/schemas.py`; constructs and returns a validated `Verdict` |
| `apply_history_flag_merge(verdict, history_dict) -> Verdict` | Appends `user_history_risk` and/or `manual_review_required` if present in `history_dict`; deduplicates via `coerce_risk_flags` |
| `coherent_valid_image_defaulting(verdict) -> Verdict` | Fills `valid_image` when absent: `True` if `claim_status == "supported"`, `False` if `evidence_standard_met == False`, else `True` |
| `truncate_justifications(verdict) -> Verdict` | Hard-caps `claim_status_justification` and `evidence_standard_met_reason` at 500 characters |
| `supporting_image_ids_defaulting(verdict) -> Verdict` | Sets `supporting_image_ids` to `["none"]` when the list is empty or missing |

These five functions are applied in a fixed pipeline order by the DAG orchestrator (see
Architecture context below).  Each returns a new/mutated `Verdict`; they must be side-effect
free otherwise.

### `code/csv_writer.py` (new file)

- Reads column order from `OUTPUT_COLUMNS` in `code/schemas.py` (14 columns, exact order).
- Opens the output file once; uses `csv.writer` with `quoting=csv.QUOTE_ALL`.
- Serialises `bool` fields (`evidence_standard_met`, `valid_image`) as lowercase strings
  `"true"` / `"false"`.
- Serialises list fields (`risk_flags`, `supporting_image_ids`) by joining with `";"`.
- Writes header row on first call (or always, depending on invocation mode).
- Supports checkpoint recovery: caller passes the output path; function checks whether the file
  already exists and skips already-written rows (identified by `user_id`).

### Out of scope

- Verdict agent logic (R5).
- Evaluation scoring / accuracy metrics (R7).
- LLM calls or image analysis of any kind.

---

## Architecture context

```
[R5 Verdict Agent]
        │
        │  raw_dict (unvalidated LLM output)
        ▼
coerce_verdict(raw_dict, claim_object)
        │
apply_history_flag_merge(verdict, history_dict)
        │
coherent_valid_image_defaulting(verdict)
        │
truncate_justifications(verdict)
        │
supporting_image_ids_defaulting(verdict)
        │
        │  fully-typed Verdict
        ▼
[csv_writer.py]  ──► output.csv
```

This pipeline fires **once per claim row**.  No batching, no async — purely synchronous
transforms.  The DAG orchestrator in `code/dag.py` imports and calls these helpers directly
after receiving the verdict dict from the agent loop.

---

## Provider notes

N/A — this requirement is pure Python.  No LLM calls, no external APIs.  Only stdlib (`csv`,
`pathlib`) plus Pydantic (already a project dependency via `code/schemas.py`).

---

## Acceptance criteria

1. **Enum coercion — issue_type**  
   Input `issue_type="broken"` → `coerce_issue_type` returns `"broken_part"` →
   `coerce_verdict` stores `"broken_part"` on the resulting `Verdict`.

2. **Enum coercion — object_part alias**  
   Input `claim_object="car"`, `object_part="wing_mirror"` →
   `coerce_object_part("car", "wing_mirror")` returns `"side_mirror"` →
   `Verdict.object_part == "side_mirror"`.

3. **History flag merge**  
   `history_dict = {"user_history_risk": True, "manual_review_required": True}` →
   both flags appear in `Verdict.risk_flags`; duplicates removed; `"none"` removed if present.

4. **`valid_image` defaulting — supported claim**  
   `Verdict(claim_status="supported", valid_image=None)` →
   `coherent_valid_image_defaulting` returns a `Verdict` with `valid_image=True`.

5. **Justification truncation**  
   A `claim_status_justification` string of 800 chars →
   `truncate_justifications` returns a `Verdict` where the field is exactly 500 chars.

6. **CSV column order and quoting**  
   `csv_writer.write_row(verdict, row_inputs)` produces a row with all 14 columns in the
   exact `OUTPUT_COLUMNS` order; every value is double-quoted (`csv.QUOTE_ALL`).

7. **Multi-valued field defaults**  
   A `Verdict` with an empty `supporting_image_ids` list →
   the CSV cell reads `"none"` (not `""` or `"[]"`).

---

## Child tasks

| ID | Slug | Summary |
|---|---|---|
| R6-T1 | `output-validator-coerce` | Implement `output_validator.py`: `coerce_verdict`, `coherent_valid_image_defaulting`, `truncate_justifications`, `supporting_image_ids_defaulting` + unit tests |
| R6-T2 | `history-flag-merge` | Implement `apply_history_flag_merge` + risk_flags deduplication logic + unit tests |
| R6-T3 | `csv-writer` | Implement `csv_writer.py` with strict 14-column order, `QUOTE_ALL`, bool/list serialisation, checkpoint recovery + unit tests against sample format |

---

## Open questions

1. **`valid_image` on `not_enough_information`** — when `claim_status` is
   `"not_enough_information"` and `valid_image` is absent, the spec is ambiguous.  Current
   plan: default to `True` (image was usable, just insufficient).  Confirm with problem owner.

2. **Checkpoint granularity** — should the CSV writer skip rows by `user_id` (string match) or
   by row index?  `user_id` is safer but assumes uniqueness.  Confirm whether `claims.csv` has
   duplicate user IDs.

3. **500-char cap — hard truncation vs. sentence-boundary** — truncating mid-sentence may look
   odd in evaluation.  Is a hard 500-char slice acceptable, or should we attempt to truncate at
   the last full sentence within the limit?

4. **`evidence_standard_met=False` + `claim_status="supported"` conflict** — if the agent
   emits this contradictory pair, which field wins for `valid_image` defaulting?  Current plan:
   `evidence_standard_met=False` takes priority → `valid_image=False`.

---

## References

- `code/schemas.py` — `Verdict`, `OUTPUT_COLUMNS`, all `coerce_*` helpers
- `dataset/sample_claims.csv` — ground-truth column order and `csv.QUOTE_ALL` quoting style
- `problem_statement.md` — allowed enum values for all output fields
- `plans/05-hybrid-dag-agent/post.md` L819-821 — validator + coherent defaulting in
  production patterns table
