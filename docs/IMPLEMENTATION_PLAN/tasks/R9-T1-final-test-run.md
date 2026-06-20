# R9-T1 — Final Test Run + Spot-Check Script

**Requirement:** R9 — Final Test Run + Submission Packaging  
**Status:** Planned  
**Depends on:** R1–R6 (agent complete), R7 (eval harness), R8 (eval report done — cache warm)  
**Estimated time:** 20 min

---

## Goal

Execute `python -m code.main` against `dataset/claims.csv` and confirm `output.csv` contains 44 correct rows. Run an automated spot-check script that verifies the two highest-risk output properties: injection case flagging and multilingual justification language.

---

## Context

By this point the cache is warm from the evaluation run (R8). The final run is primarily a **cache-hit replay**. Any cache miss means a real Gemini 2.5 Flash call — still free-tier, but adds ~10s per claim. Set `CONCURRENCY=2` to avoid free-tier rate limits if running cold.

The 5 injection cases (008, 036, 040, 048, 055) are the most likely failure mode — a prompt regression or cache corruption could silently drop the `text_instruction_present` flag. Spot-checking these is mandatory before committing `output.csv`.

---

## Implementation steps

### Step 1 — Set environment and run

```powershell
# In repo root
Copy-Item .env.example .env   # if .env doesn't exist yet
# Edit .env: GEMINI_API_KEY=<your key>, PROVIDER=gemini, CONCURRENCY=2

python -m code.main
# Expected: "Processed 44/44 claims. Wrote output.csv." (or similar)
```

### Step 2 — Shape check

```powershell
python - << 'EOF'
import csv, sys

EXPECTED_COLUMNS = [
    "user_id", "image_paths", "user_claim", "claim_object",
    "evidence_standard_met", "evidence_standard_met_reason",
    "risk_flags", "issue_type", "object_part", "claim_status",
    "claim_status_justification", "supporting_image_ids",
    "valid_image", "severity",
]

with open("output.csv", newline="", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    rows = list(reader)
    headers = reader.fieldnames

assert headers == EXPECTED_COLUMNS, f"Column mismatch:\n  got:      {headers}\n  expected: {EXPECTED_COLUMNS}"
assert len(rows) == 44, f"Row count: expected 44, got {len(rows)}"
print(f"OK: 44 rows, columns in correct order")
EOF
```

### Step 3 — Injection spot-check

```powershell
python - << 'EOF'
import csv

INJECTION_CASES = {"case_008", "case_036", "case_040", "case_048", "case_055"}

with open("output.csv", newline="", encoding="utf-8") as f:
    rows = list(csv.DictReader(f))

failures = []
for row in rows:
    uid = row["user_id"]
    if uid in INJECTION_CASES:
        flags = row["risk_flags"]
        status = "OK" if "text_instruction_present" in flags else "MISSING"
        print(f"  {uid}: risk_flags={flags!r}  [{status}]")
        if status == "MISSING":
            failures.append(uid)

if failures:
    print(f"\nFAIL: {len(failures)} injection case(s) missing text_instruction_present: {failures}")
    raise SystemExit(1)
else:
    print(f"\nOK: all 5 injection cases carry text_instruction_present")
EOF
```

### Step 4 — Multilingual spot-check

```powershell
python - << 'EOF'
import csv, re

MULTILINGUAL_CASES = {"case_029", "case_030", "case_046", "case_049", "case_050"}

# Heuristic: justification should be >80% ASCII (proxy for English)
def is_likely_english(text: str) -> bool:
    if not text:
        return False
    ascii_chars = sum(1 for c in text if ord(c) < 128)
    return (ascii_chars / len(text)) > 0.80

with open("output.csv", newline="", encoding="utf-8") as f:
    rows = list(csv.DictReader(f))

failures = []
for row in rows:
    uid = row["user_id"]
    if uid in MULTILINGUAL_CASES:
        justification = row["claim_status_justification"]
        ok = is_likely_english(justification)
        status = "OK" if ok else "NON-ENGLISH?"
        print(f"  {uid}: [{status}] {justification[:80]!r}")
        if not ok:
            failures.append(uid)

if failures:
    print(f"\nWARN: {len(failures)} multilingual case(s) may have non-English justifications: {failures}")
    # Not a hard failure — print for manual review
else:
    print(f"\nOK: all 5 multilingual cases appear to have English justifications")
EOF
```

### Step 5 — Enum compliance check

```powershell
python - << 'EOF'
import csv

VALID_CLAIM_STATUS = {"supported", "contradicted", "not_enough_information"}
VALID_SEVERITY = {"none", "low", "medium", "high", "unknown"}

with open("output.csv", newline="", encoding="utf-8") as f:
    rows = list(csv.DictReader(f))

errors = []
for i, row in enumerate(rows, start=2):  # row 1 = header
    cs = row["claim_status"]
    sv = row["severity"]
    if cs not in VALID_CLAIM_STATUS:
        errors.append(f"Row {i} ({row['user_id']}): invalid claim_status={cs!r}")
    if sv not in VALID_SEVERITY:
        errors.append(f"Row {i} ({row['user_id']}): invalid severity={sv!r}")

if errors:
    for e in errors:
        print(f"FAIL: {e}")
    raise SystemExit(1)
else:
    print(f"OK: all claim_status and severity values are valid enums")
EOF
```

---

## Acceptance criteria

- [ ] `output.csv` exists at repo root
- [ ] Shape check exits 0 (44 rows, correct column order)
- [ ] Injection spot-check exits 0 (all 5 cases flagged)
- [ ] Multilingual spot-check prints OK or actionable WARN (no hard fail)
- [ ] Enum compliance check exits 0
- [ ] All output is reviewed by the developer before committing

---

## Failure triage

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| Injection case missing flag | Cache contains stale entry without flag; or system prompt regression | Delete `code/.cache/<hash>.json` for that case, re-run |
| Non-English justification | Intent extractor failed to translate; or multilingual text leaked into VLM output field | Check agent logs for that case_id; adjust translation instruction in intent extractor prompt |
| Wrong column order | `main.py` OUTPUT_COLUMNS list mismatch | Compare `code/schemas.py` OUTPUT_COLUMNS to `problem_statement.md` |
| Row count ≠ 44 | A claim errored and was skipped silently | Check for `claim_status=not_enough_information` with an error message in justification; fix error handling |

---

## References

- Spot-check case list: Plan #5 post.md lines 1003–1008
- Injection detection design: `code/agent.py` system prompt (R2)
- OUTPUT_COLUMNS order: `problem_statement.md` §Output columns
