# R9-T3 — Submission Bundling (code.zip + chat_transcript verification)

**Requirement:** R9 — Final Test Run + Submission Packaging  
**Status:** Planned  
**Depends on:** R9-T1 (output.csv verified), R9-T2 (README complete)  
**Estimated time:** 15 min

---

## Goal

Produce the three submittable artifacts in their final form and verify each against the HackerRank submission checklist. No new code — pure verification + packaging.

---

## Artifact 1: output.csv

### Checklist

```powershell
# Verify output.csv is tracked by git
git ls-files output.csv
# Expected output: output.csv
# If empty: git add output.csv && git commit -m "Add final output.csv"

# Verify row count
(Get-Content output.csv | Measure-Object -Line).Lines
# Expected: 45 (1 header + 44 data rows)
```

- [ ] `git ls-files output.csv` returns `output.csv` (file is committed)
- [ ] Row count = 45 lines (header + 44 data rows)
- [ ] File is UTF-8 encoded (not UTF-16 BOM)

---

## Artifact 2: code.zip

### Inclusion list

| Path | Include? | Notes |
|------|----------|-------|
| `code/` | ✅ All `.py` files | Agent, tools, schemas, main, evaluation |
| `code/README.md` | ✅ | Updated in R9-T2 |
| `code/evaluation/evaluation_report.md` | ✅ | Filled in by R8 |
| `requirements.txt` | ✅ | |
| `.env.example` | ✅ | Template only — no real keys |
| `docs/` | ✅ | Implementation plan, EPIC, etc. |
| `dataset/` | ✅ | Claims CSV, images, history, evidence requirements |
| `output.csv` | ✅ | Final predictions |
| `README.md` | ✅ | Repo root README |
| `problem_statement.md` | ✅ | |
| `AGENTS.md` | ✅ | |

### Exclusion list

| Path | Exclude | Reason |
|------|---------|--------|
| `.venv/` | ❌ | Virtualenv — too large, not portable |
| `__pycache__/` | ❌ | Compiled bytecode |
| `code/.cache/` | ❌ | LLM response cache — not part of submission |
| `.env` | ❌ | **Contains real API keys — never zip this** |
| `*.log` | ❌ | Debug logs |
| `%USERPROFILE%\hackerrank_orchestrate\log.txt` | ❌ | Submitted separately as chat_transcript |
| `.git/` | ❌ | Git history — not required |
| `code/evaluation/eval_predictions.csv` | ✅ or ❌ | Include if committed; exclude if gitignored |

### Build command

```powershell
# From repo root — Windows PowerShell
$exclude = @(".venv", "__pycache__", ".cache", ".env", "*.log", ".git")

# Simple approach using Compress-Archive (excludes .git automatically)
$items = Get-ChildItem -Path . -Exclude $exclude | Select-Object -ExpandProperty FullName
Compress-Archive -Path $items -DestinationPath "code.zip" -Force

# Verify size is sane (should be <100MB; warn if >50MB)
$size = (Get-Item code.zip).Length / 1MB
Write-Host "code.zip size: $([math]::Round($size, 1)) MB"
if ($size -gt 50) { Write-Warning "code.zip is large — check for accidental cache inclusion" }
```

### Verify zip contents

```powershell
# List top-level contents of the zip
Add-Type -AssemblyName System.IO.Compression.FileSystem
$zip = [System.IO.Compression.ZipFile]::OpenRead("code.zip")
$zip.Entries | Select-Object -First 50 -ExpandProperty FullName
$zip.Dispose()
```

- [ ] `code.zip` exists at repo root
- [ ] Zip contains `code/main.py`
- [ ] Zip contains `output.csv`
- [ ] Zip contains `requirements.txt`
- [ ] Zip contains `.env.example`
- [ ] Zip does NOT contain `.env`
- [ ] Zip does NOT contain `.venv/` or `__pycache__/`
- [ ] Zip does NOT contain `code/.cache/`
- [ ] Zip size < 100 MB

---

## Artifact 3: chat_transcript (log.txt)

The transcript is **not zipped** — submitted as a separate file to HackerRank.

### Verification

```powershell
$logPath = "$env:USERPROFILE\hackerrank_orchestrate\log.txt"

# Verify file exists
Test-Path $logPath
# Expected: True

# Verify agreement recorded
Select-String -Path $logPath -Pattern "AGREEMENT RECORDED:" | Select-Object -First 1

# Verify session entries exist
Select-String -Path $logPath -Pattern "SESSION START" | Measure-Object | Select-Object Count

# Verify final run entry exists (look for R9-T1 execution)
Select-String -Path $logPath -Pattern "final.*(run|test)|output\.csv" -CaseSensitive:$false | Select-Object -Last 3

# Print last entry for manual review
$content = Get-Content $logPath
$lastBlock = ($content | Select-String -Pattern "^## \[" | Select-Object -Last 1).LineNumber
if ($lastBlock) { $content[($lastBlock - 1)..($lastBlock + 15)] }
```

- [ ] `log.txt` exists at `%USERPROFILE%\hackerrank_orchestrate\log.txt`
- [ ] File contains `AGREEMENT RECORDED: C:\Repos\hackerrank-orchestrate-aditya`
- [ ] File contains ≥1 `SESSION START` entry
- [ ] File contains an entry covering the final test run (R9-T1)
- [ ] File does NOT contain any API keys or secrets

---

## Repo hygiene final check

```powershell
# Confirm .env is gitignored
git check-ignore -v .env
# Expected: .gitignore:<line>:.env    .env

# Confirm .env.example is committed
git ls-files .env.example
# Expected: .env.example

# Confirm code/.cache is gitignored
git check-ignore -v code/.cache
# Expected: .gitignore:<line>:...  code/.cache
```

- [ ] `.env` is gitignored (command returns non-empty output)
- [ ] `.env.example` is tracked by git
- [ ] `code/.cache/` is gitignored

---

## Submission steps (in order)

1. Verify all acceptance criteria above are checked off
2. `git add output.csv && git commit -m "Add final output.csv for submission"` (if not already committed)
3. Build `code.zip` using the command above
4. Locate `log.txt` at `%USERPROFILE%\hackerrank_orchestrate\log.txt`
5. Submit on HackerRank Community Platform:
   - Upload `code.zip`
   - Upload `output.csv`
   - Upload `log.txt` (chat transcript)

---

## References

- HackerRank submission requirements: `README.md` §Submission (lines 141–154)
- AGENTS.md log file location: `AGENTS.md` §2 (Windows: `%USERPROFILE%\hackerrank_orchestrate\log.txt`)
- Chat transcript logging rules: `AGENTS.md` §5
