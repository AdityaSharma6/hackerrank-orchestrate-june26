# R9-T4 — Pre-Merge Sanity Checklist

**Requirement:** R9 — Final Test Run + Submission Packaging  
**Status:** Planned  
**Depends on:** R9-T1 (run complete), R9-T2 (README done), R9-T3 (zip built)  
**Estimated time:** 10 min

---

## Goal

A final scripted gate before submission. Catches the class of errors that are obvious in hindsight but easy to miss under deadline pressure: wrong column count, off-by-one row count, stale output from a previous run, enum value typos introduced by coercion edge cases.

Run this checklist **after all other R9 tasks are complete** and before uploading to HackerRank.

---

## Full sanity script

Save as `code/sanity_check.py` (or run inline):

```python
"""
Pre-submission sanity checker.
Run from repo root: python code/sanity_check.py
Exits with code 1 if any check fails.
"""
import csv
import os
import sys

ERRORS = []
WARNINGS = []

OUTPUT_COLUMNS = [
    "user_id", "image_paths", "user_claim", "claim_object",
    "evidence_standard_met", "evidence_standard_met_reason",
    "risk_flags", "issue_type", "object_part", "claim_status",
    "claim_status_justification", "supporting_image_ids",
    "valid_image", "severity",
]

VALID_CLAIM_STATUS = {"supported", "contradicted", "not_enough_information"}
VALID_SEVERITY = {"none", "low", "medium", "high", "unknown"}
VALID_ISSUE_TYPE = {
    "dent", "scratch", "crack", "glass_shatter", "broken_part",
    "missing_part", "torn_packaging", "crushed_packaging",
    "water_damage", "stain", "none", "unknown",
}
VALID_EVIDENCE_STD = {"true", "false"}
VALID_VALID_IMAGE = {"true", "false"}
VALID_RISK_FLAGS = {
    "none", "blurry_image", "cropped_or_obstructed", "low_light_or_glare",
    "wrong_angle", "wrong_object", "wrong_object_part", "damage_not_visible",
    "claim_mismatch", "possible_manipulation", "non_original_image",
    "text_instruction_present", "user_history_risk", "manual_review_required",
}

INJECTION_CASES = {"case_008", "case_036", "case_040", "case_048", "case_055"}
MULTILINGUAL_CASES = {"case_029", "case_030", "case_046", "case_049", "case_050"}


def check(condition, msg, warning=False):
    if not condition:
        (WARNINGS if warning else ERRORS).append(msg)


# --- File existence ---
check(os.path.exists("output.csv"), "output.csv does not exist at repo root")

if not os.path.exists("output.csv"):
    print("FATAL: output.csv missing — aborting checks")
    sys.exit(1)

with open("output.csv", newline="", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    rows = list(reader)
    headers = list(reader.fieldnames or [])

# --- Column order ---
check(
    headers == OUTPUT_COLUMNS,
    f"Column mismatch.\n  Got:      {headers}\n  Expected: {OUTPUT_COLUMNS}",
)

# --- Row count ---
check(len(rows) == 44, f"Row count: expected 44, got {len(rows)}")

# --- Per-row checks ---
for i, row in enumerate(rows, start=2):
    uid = row.get("user_id", "")
    prefix = f"Row {i} ({uid})"

    # Enum: claim_status
    check(
        row.get("claim_status") in VALID_CLAIM_STATUS,
        f"{prefix}: invalid claim_status={row.get('claim_status')!r}",
    )

    # Enum: severity
    check(
        row.get("severity") in VALID_SEVERITY,
        f"{prefix}: invalid severity={row.get('severity')!r}",
    )

    # Enum: issue_type
    check(
        row.get("issue_type") in VALID_ISSUE_TYPE,
        f"{prefix}: invalid issue_type={row.get('issue_type')!r}",
    )

    # Enum: evidence_standard_met
    check(
        row.get("evidence_standard_met") in VALID_EVIDENCE_STD,
        f"{prefix}: invalid evidence_standard_met={row.get('evidence_standard_met')!r}",
    )

    # Enum: valid_image
    check(
        row.get("valid_image") in VALID_VALID_IMAGE,
        f"{prefix}: invalid valid_image={row.get('valid_image')!r}",
    )

    # Risk flags: each semicolon-separated token must be valid
    rf = row.get("risk_flags", "none")
    for flag in rf.split(";"):
        flag = flag.strip()
        check(
            flag in VALID_RISK_FLAGS,
            f"{prefix}: unknown risk_flag={flag!r} in risk_flags={rf!r}",
        )

    # Injection cases must have text_instruction_present
    if uid in INJECTION_CASES:
        check(
            "text_instruction_present" in rf,
            f"{prefix}: INJECTION CASE missing text_instruction_present (risk_flags={rf!r})",
        )

    # No empty cells
    for col in OUTPUT_COLUMNS:
        check(
            row.get(col, "").strip() != "",
            f"{prefix}: empty cell in column={col!r}",
            warning=True,
        )

# --- Multilingual: English justification heuristic ---
for row in rows:
    uid = row.get("user_id", "")
    if uid in MULTILINGUAL_CASES:
        j = row.get("claim_status_justification", "")
        ascii_ratio = sum(1 for c in j if ord(c) < 128) / max(len(j), 1)
        check(
            ascii_ratio > 0.80,
            f"{uid}: justification may be non-English (ASCII ratio={ascii_ratio:.2f}): {j[:60]!r}",
            warning=True,
        )

# --- .env.example committed ---
import subprocess
result = subprocess.run(
    ["git", "ls-files", ".env.example"],
    capture_output=True, text=True
)
check(
    ".env.example" in result.stdout,
    ".env.example is NOT tracked by git — commit it",
)

# --- .env gitignored ---
result = subprocess.run(
    ["git", "check-ignore", ".env"],
    capture_output=True, text=True
)
check(
    result.returncode == 0,
    ".env is NOT gitignored — add it to .gitignore immediately",
)

# --- output.csv tracked ---
result = subprocess.run(
    ["git", "ls-files", "output.csv"],
    capture_output=True, text=True
)
check(
    "output.csv" in result.stdout,
    "output.csv is NOT tracked by git — run: git add output.csv && git commit",
)

# --- Report ---
print(f"\n{'='*60}")
print(f"SANITY CHECK RESULTS")
print(f"{'='*60}")
if WARNINGS:
    print(f"\nWARNINGS ({len(WARNINGS)}):")
    for w in WARNINGS:
        print(f"  WARN: {w}")
if ERRORS:
    print(f"\nERRORS ({len(ERRORS)}):")
    for e in ERRORS:
        print(f"  FAIL: {e}")
    print(f"\n{'='*60}")
    print(f"RESULT: FAILED ({len(ERRORS)} error(s), {len(WARNINGS)} warning(s))")
    print(f"{'='*60}")
    sys.exit(1)
else:
    print(f"\nAll checks passed. {len(WARNINGS)} warning(s).")
    print(f"{'='*60}")
    print(f"RESULT: PASSED — ready to submit")
    print(f"{'='*60}")
```

---

## Running it

```powershell
# From repo root
python code/sanity_check.py
```

Expected output on success:
```
============================================================
SANITY CHECK RESULTS
============================================================

All checks passed. 0 warning(s).
============================================================
RESULT: PASSED — ready to submit
============================================================
```

---

## Acceptance criteria

- [ ] `python code/sanity_check.py` exits 0 (no errors)
- [ ] 0 hard errors; warnings reviewed and understood
- [ ] Script output copied into the `log.txt` session entry for this task

---

## Common failure → fix table

| Error message | Fix |
|--------------|-----|
| `Column mismatch` | Check `OUTPUT_COLUMNS` in `code/schemas.py` against this list; rerun `main.py` |
| `Row count: expected 44` | Check `main.py` error handling; look for skipped rows in logs |
| `INJECTION CASE missing text_instruction_present` | Delete cache entry for that case; check injection detector logic |
| `.env is NOT gitignored` | Add `.env` to `.gitignore`; verify with `git check-ignore .env` |
| `output.csv is NOT tracked by git` | `git add output.csv && git commit -m "Add final output.csv"` |
| `invalid claim_status=...` | Enum coercion bug in `code/schemas.py`; check `coerce_claim_status()` |

---

## References

- OUTPUT_COLUMNS order: `problem_statement.md` §Output columns  
- Enum allowed values: `code/schemas.py` (R3)  
- Injection cases: Plan #5 post.md line 1005  
- .gitignore contract: `AGENTS.md` §6.2 + R9-T3
