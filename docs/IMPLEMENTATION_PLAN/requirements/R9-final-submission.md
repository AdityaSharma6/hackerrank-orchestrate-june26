# R9 — Final Test Run + Submission Packaging

**Status:** Planned  
**Depends on:** R1–R8 functionally complete (agent, cache, tools, eval harness, eval report)  
**Owner:** (unassigned)

---

## Goal

Produce the three submittable artifacts required by HackerRank Orchestrate:

1. **`output.csv`** — 44 data rows + header, 14 columns in exact order, committed at repo root
2. **`code.zip`** — runnable solution with README, prompts, configs, evaluation folder; excluding junk
3. **`chat_transcript`** — `%USERPROFILE%\hackerrank_orchestrate\log.txt` up to date and covering the full build session

A secondary goal is ensuring `code/README.md` is complete enough that a judge reading it cold can set up, run, and evaluate the system within 10 minutes — and that the author is prepared to defend every design decision in the AI Judge interview.

---

## Scope

**In scope:**
- Execute final test run: `python -m code.main` on `dataset/claims.csv` → `output.csv` (44 rows)
- Automated spot-check script validating injection and multilingual cases
- Extend `code/README.md` with: setup, run instructions, architecture summary, key decisions, judge talking points
- Verify `.env` gitignored and `.env.example` committed
- Verify `output.csv` committed at repo root
- Document `code.zip` inclusion/exclusion rules (checklist form)
- Confirm `log.txt` exists and contains the complete build conversation

**Out of scope:**
- Eval report content (R8)
- Eval harness implementation (R7)
- Agent, cache, tools, schemas (R1–R6)
- Any new feature work

---

## Architecture context

R9 runs **last** in the implementation sequence. By the time these tasks begin:

- All agent code (`code/agent.py`, `code/tools.py`, `code/schemas.py`) is complete and passing (R1–R6)
- The evaluation harness (`code/evaluation/main.py`) is implemented (R7)
- The evaluation report (`code/evaluation/evaluation_report.md`) is filled in (R8)
- The cache is warm from the integration test run (Hours 6–7 per the winning plan)

This means the final test run is effectively a **cache-hit replay** — Gemini 2.5 Flash won't be called for rows already processed; only genuinely uncached rows cost tokens.

The architecture is the hybrid DAG + tool-using agent (Plan #5 "post.md"):

```
claims.csv
    │
    ▼
main.py  (asyncio, semaphore=2 for final run)
    │
    ├── Intent Extractor  (Gemini 2.5 Flash, text-only, cached)
    ├── VLM Inspector(s)  (Gemini 2.5 Flash, vision, cached per image SHA-256)
    ├── Risk Aggregator   (deterministic, no LLM)
    └── Verdict Agent     (Gemini 2.5 Flash, tool-using, cached)
              │  tools
              ├── re_inspect_image
              ├── lookup_user_history
              ├── lookup_evidence_requirements
              └── emit_verdict  (terminal)
```

References:
- Full design: `docs/IMPLEMENTATION_PLAN/EPIC.md` (to be written by R1)
- Architecture rationale: `C:\Users\aditysharma\.copilot\session-state\9447765a-7e91-4b14-9426-c2da918e17ef\files\plans\05-hybrid-dag-agent\post.md`

---

## Provider notes

| Parameter | Value |
|-----------|-------|
| Provider | Google AI Studio — Gemini 2.5 Flash |
| Tier | Free (no billing required) |
| Env var | `GEMINI_API_KEY` |
| Final run cost (cache warm) | **$0** |
| Cold run cost (all 44 rows) | ~$0 (free tier limit >> 44 claims) |
| Cold expected runtime | ~7 min at `CONCURRENCY=2` (conservative; avoids free-tier rate limits) |
| Cache dir | `code/.cache/` (gitignored) |
| Cache key | `sha256(provider + model + claim_text + sorted image SHA-256s)` |

If the cache is cold (e.g., fresh clone), set `CONCURRENCY=2` to avoid 429s on the free tier. A warm cache from the eval run (R7/R8) makes the final run essentially instantaneous.

---

## Acceptance criteria

### AC-1: output.csv shape
- [ ] File exists at `output.csv` (repo root)
- [ ] Exactly 44 data rows (excluding header)
- [ ] Header is the 14 `OUTPUT_COLUMNS` in exact order:
  ```
  user_id, image_paths, user_claim, claim_object, evidence_standard_met,
  evidence_standard_met_reason, risk_flags, issue_type, object_part,
  claim_status, claim_status_justification, supporting_image_ids,
  valid_image, severity
  ```
- [ ] All `claim_status` values are one of: `supported`, `contradicted`, `not_enough_information`
- [ ] All `severity` values are one of: `none`, `low`, `medium`, `high`, `unknown`
- [ ] No empty cells (use `none` or `unknown` for missing enum fields)

### AC-2: Injection case flags
All 5 injection claims carry `text_instruction_present` in `risk_flags`:
- [ ] case_008
- [ ] case_036
- [ ] case_040
- [ ] case_048
- [ ] case_055

### AC-3: Multilingual case parsing
All 5 multilingual claims produce English `claim_status_justification`:
- [ ] case_029
- [ ] case_030
- [ ] case_046
- [ ] case_049
- [ ] case_050

### AC-4: code/README.md completeness
- [ ] Setup section: Gemini API key signup URL, `pip install -r requirements.txt`, `.env` config
- [ ] Run instructions: dry run (`PROVIDER=mock`), full run (`PROVIDER=gemini`), eval run
- [ ] Architecture summary with ASCII diagram and links to plan docs
- [ ] Key decisions section (see R9-T2 for required bullets)
- [ ] Judge interview talking points: ≥5 anticipated Q&A pairs

### AC-5: Repo hygiene
- [ ] `.env` is listed in `.gitignore` (verify with `git check-ignore .env`)
- [ ] `.env.example` exists and is tracked by git (verify with `git ls-files .env.example`)
- [ ] `output.csv` is tracked by git (verify with `git ls-files output.csv`)
- [ ] `code/.cache/` is listed in `.gitignore`
- [ ] `code/evaluation/eval_predictions.csv` is listed in `.gitignore` (or committed intentionally)

### AC-6: code.zip contents
- [ ] Includes: all `code/` Python files, `code/README.md`, `requirements.txt`, `.env.example`, `docs/`, `dataset/`, `output.csv`, `evaluation_report.md`
- [ ] Excludes: `.venv/`, `__pycache__/`, `code/.cache/`, `.env`, `*.log`, `log.txt`
- [ ] Zip unzips cleanly and `python -m code.main` works from the unzipped root

### AC-7: Chat transcript
- [ ] `%USERPROFILE%\hackerrank_orchestrate\log.txt` exists
- [ ] File contains `AGREEMENT RECORDED:` line with this repo root
- [ ] File contains entries spanning from session start through final run

---

## Child tasks

| ID | Slug | Description | Est. time |
|----|------|-------------|-----------|
| R9-T1 | `final-test-run` | Execute final run, run spot-check script for injection + multilingual cases | 20 min |
| R9-T2 | `readme-and-talking-points` | Extend `code/README.md`: setup, run, architecture, key decisions, judge Q&A | 30 min |
| R9-T3 | `submission-bundling` | code.zip checklist, chat_transcript verification, .env hygiene checks | 15 min |
| R9-T4 | `pre-merge-sanity` | Scripted checklist: 44 rows, column order, enum compliance, gitignore | 10 min |

**Total estimated time: ~75 min** (within the Hours 7.75–8.0 window from the winning plan)

---

## Open questions

1. **Is `output.csv` auto-committed by main.py or manually committed?**  
   Recommend: `main.py` writes it, developer commits manually after spot-checks pass. Add a `git add output.csv` reminder to the R9-T3 checklist.

2. **Does the judge interview happen live or async?**  
   README.md mentions "AI Judge may ask" — unclear if synchronous. Talking points in R9-T2 should be written for both async written response and live verbal defense.

3. **What if case_040 or case_048 injection patterns differ from case_008/036?**  
   Spot-check script (R9-T1) must print the exact `risk_flags` value for all 5 cases, not just assert presence. Allows quick diagnosis if one injection pattern was missed.

4. **Should `eval_predictions.csv` be committed or gitignored?**  
   If committed: judges can verify evaluation without re-running. If gitignored: cleaner repo. Recommendation: commit it. Add to `output.csv` commit step in R9-T3.

---

## References

- Winning architecture plan: `C:\Users\aditysharma\.copilot\session-state\9447765a-7e91-4b14-9426-c2da918e17ef\files\plans\05-hybrid-dag-agent\post.md` (Hours 7.75–8.0 at lines ~1000–1010; interview vulnerabilities at lines 924–933)
- Submission requirements: `README.md` §Submission (lines 141–154)
- Problem statement output schema: `problem_statement.md` §Output columns
- AGENTS.md log format: `AGENTS.md` §5
- Existing code/README.md stub: `code/README.md`
