# R1-T6: Wire code/main.py orchestrator + smoke test

**Parent requirement:** R1 - Project scaffolding & shared infrastructure
**Estimated effort:** 10 minutes
**Depends on:** R1-T1, R1-T2, R1-T3, R1-T4, R1-T5

## Context

The existing `code/main.py` is wired to the old OpenAI `AgentConfig` and
`run_agent_for_claim` from `code/agent.py`. It must be updated to use the new Gemini
`LLMClient`, read `GEMINI_API_KEY` / `GEMINI_MODEL` from env, and call the new DAG
orchestrator stub (`code/dag.py`). The entry point also needs a `--dry-run` flag (or
`PROVIDER=mock` env var behaviour) that runs the full orchestrator shell on exactly 1
sample claim (the first row of `dataset/sample_claims.csv`) and produces a shape-valid
`output.csv` row — all with zero API calls. This smoke test is the acceptance gate for
the entire R1 requirement: if it passes, every subsequent requirement (R2–R7) can plug in
real logic without touching the orchestrator wiring. The orchestrator shape: read CSV →
for each row call `dag.run_dag(row, config)` → call `output_validator.validate_and_coerce`
→ write to `output.csv`.

## Files to create / modify

- `code/main.py` — modify — update provider config; add `--dry-run` mode; wire to `dag.run_dag`; update env var names; keep `_fallback_row` and `_row_to_output` helpers
- `code/dag.py` — modify (stub from R1-T1) — add a `dry_run=True` path that returns a hardcoded shape-valid `Verdict`-compatible dict without calling any LLM

## Acceptance criteria

- `$env:PROVIDER='mock'; python -m code.main --dry-run` exits 0
- Stdout includes at least one line matching `[1/1] <user_id> -> not_enough_information (unknown)`
- `output.csv` is written with exactly 14 columns in correct order (verified by reading header row)
- `output.csv` contains exactly 1 data row (dry run processes only first row of sample CSV)
- No `import openai` anywhere in `main.py` or `dag.py`
- `OPENAI_API_KEY` / `OPENAI_MODEL` env vars are no longer read by `main.py`; replaced by `GEMINI_API_KEY` / `GEMINI_MODEL`
- `python -m code.main --help` (or running without args) prints usage and does NOT crash

## Verification

- **Tests:** no automated test — manual verification only (this is the smoke test)
- **Manual:**
  ```powershell
  $env:PROVIDER = 'mock'
  python -m code.main --dry-run

  # Check exit code
  echo "Exit: $LASTEXITCODE"
  # Expected: Exit: 0

  # Check output.csv columns
  python -c "
  import csv
  with open('output.csv') as f:
      cols = next(csv.reader(f))
  print('columns:', len(cols), cols)
  assert len(cols) == 14, f'expected 14 got {len(cols)}'
  print('PASS: column count')
  "
  # Expected: columns: 14 ['user_id', 'image_paths', ..., 'severity']  PASS: column count

  # Check no openai import
  Select-String -Path code\main.py -Pattern "openai"
  # Expected: 0 matches
  ```

- **Reviewer check:** Read `main.py`; verify `_config_from_env()` reads `GEMINI_API_KEY` and `GEMINI_MODEL`; verify `--dry-run` mode is clearly gated (not a global side effect of `PROVIDER=mock`); verify `_fallback_row` still produces a valid 14-column dict on exception

## Notes / pitfalls

- **`--dry-run` implementation:** The simplest approach is argparse with a single `--dry-run` flag that sets `PROVIDER=mock` internally and limits `input_csv` to the first row of `dataset/sample_claims.csv`. Do NOT read `dataset/claims.csv` in dry-run mode — this keeps the smoke test fast and self-contained.
- **`dag.run_dag` stub dry-run path:** In the stub, check `if config.provider == "mock": return STUB_VERDICT_DICT`. The stub dict must be a plain Python dict with all 10 verdict fields (the `_row_to_output` helper in `main.py` will merge in the 4 input columns). A good stub: `{"claim_status": "not_enough_information", "evidence_standard_met": False, "evidence_standard_met_reason": "Dry run stub.", "risk_flags": ["none"], "issue_type": "unknown", "object_part": "unknown", "claim_status_justification": "Dry run stub.", "supporting_image_ids": ["none"], "valid_image": False, "severity": "unknown"}`.
- **`asyncio` compatibility:** `dag.run_dag` is `async`. `main.py` currently uses `ThreadPoolExecutor`. The cleanest approach for R1: call `asyncio.run(dag.run_dag(row, config))` from inside the `_process` helper. Full async conversion is deferred to when R2–R5 implement real async logic.
- **Backward compatibility with `code/agent.py`:** Leave `agent.py` in place. Do not import it from `main.py` after this task. It will be replaced in R5. Any import of `AgentConfig` from `agent.py` must be removed from `main.py`.
- **`output.csv` overwrite on dry run:** Dry run should overwrite `output.csv` (not append) so repeated smoke tests are idempotent. This matches existing behavior.
- **Windows path:** Dry-run flag syntax on PowerShell is `python -m code.main --dry-run`. No forward-slash issues since it's a Python module reference.
