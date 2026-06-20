# Implementation Plan — Hybrid DAG + Verdict Agent (Plan #5)

## What this is

This directory contains the full implementation plan for the HackerRank Orchestrate multi-modal evidence review challenge. The plan is organized as a three-level hierarchy:

```
Epic (1)
└── Requirements (R1–R9, 9 total)
    └── Tasks (R<N>-T<M>, 37 total)
```

Every level exists in two forms:
1. **Markdown files** in this directory tree — self-contained specs you can hand directly to a coding agent
2. **GitHub Issues** in `AdityaSharma6/hackerrank-orchestrate-june26` — with cross-references, labels (`epic`, `requirement`, `task`, `r1`–`r9`), and task-list checkboxes

---

## How to use this

**Fresh contributor — starting from scratch:**
1. Read `EPIC.md` to understand the goal, architecture, and success metrics
2. Pick a Requirement (`R1`–`R9`) in dependency order (R1 first, then R2–R4 in parallel, then R5, then R6–R7, then R8–R9)
3. Read the Requirement `.md` file to understand scope and acceptance criteria
4. Dispatch each child Task `.md` file to a coding agent — the task file is self-contained with inputs, outputs, and test criteria

**Existing contributor — checking what's ready:**
```
gh issue list --repo AdityaSharma6/hackerrank-orchestrate-june26 --label task --state open
```

**Coding agent workflow:**
- Task `.md` files are designed to be handed verbatim to a coding agent
- Each task specifies: inputs, outputs, acceptance tests, and which files to create/edit
- No additional context is needed beyond the task file + the dataset files

---

## Provider setup (Gemini)

1. Sign up at [https://aistudio.google.com/](https://aistudio.google.com/) — no credit card needed
2. Create an API key (click "Get API key")
3. Copy `.env.example` to `.env` in the repo root:
   ```bash
   cp .env.example .env
   ```
4. Set your key:
   ```
   GEMINI_API_KEY=your_key_here
   ```
5. Free tier limits on `gemini-2.5-flash`: ~10 RPM, 250 RPD
   - The pipeline processes 44 claims with caching — stays well within free tier
   - If you hit rate limits, the `code/cache.py` disk cache avoids re-calling for repeated runs

---

## Architecture summary

The system uses a **Hybrid DAG + Verdict Agent** architecture (Plan #5):

```
claims.csv
    │
    ├─── Intent Parser (R2) ──────────────────┐
    │    [Gemini structured output]            │
    │                                          │
    ├─── Per-Image VLM Extractor (R3) ────────┤
    │    [asyncio parallel, 1 call/image]      │
    │                                          ▼
    ├─── History Lookup (R4)          Verdict Agent (R5)
    │    [CSV lookup, no LLM]         [Tool-using Gemini]
    │                                  ├─ re_inspect_image
    └─── Evidence Requirements (R4)    ├─ get_user_history_details
         [CSV lookup, no LLM]          ├─ get_evidence_rule
                                       └─ emit_verdict (terminal)
                                              │
                                         output.csv (R6)
```

**Key design decisions:**
- Parallel VLM extraction reduces latency from ~44s to ~10s
- Verdict agent has MAX_TURNS=4 to stay within free-tier rate limits
- Variant A (with tools) vs Variant B (no tools) satisfies the 2-strategy rubric requirement
- Full disk cache means second run is near-instant

---

## Issue tracking table (fallback)

> This table is a static fallback in case GitHub issue views get noisy.
> Sort filter: `label:task` in GitHub Issues is the live view.

| Issue # | Type | Phase | Title | File |
|---------|------|-------|-------|------|
| [#1](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/1) | epic | — | [EPIC] Multi-modal evidence review: Hybrid DAG + Verdict Agent | `docs/IMPLEMENTATION_PLAN/EPIC.md` |
| [#2](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/2) | requirement | R1 | R1 — Project Scaffolding & Shared Infrastructure | `requirements/R1-scaffolding.md` |
| [#3](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/3) | requirement | R2 | R2 — Intent Parser (DAG Node) | `requirements/R2-intent-parser.md` |
| [#4](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/4) | requirement | R3 | R3 — Per-Image VLM Extractor (DAG node) | `requirements/R3-vlm-extractor.md` |
| [#5](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/5) | requirement | R4 | R4 — User History + Evidence Requirements Lookups | `requirements/R4-lookups.md` |
| [#6](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/6) | requirement | R5 | R5 — Verdict Agent (Tool-Using LLM) | `requirements/R5-verdict-agent.md` |
| [#7](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/7) | requirement | R6 | R6 — Output Validation + CSV Writer | `requirements/R6-output-validation.md` |
| [#8](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/8) | requirement | R7 | R7 — Evaluation Harness + A/B Comparison | `requirements/R7-evaluation-harness.md` |
| [#9](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/9) | requirement | R8 | R8 — Evaluation Report (Operational Analysis) | `requirements/R8-evaluation-report.md` |
| [#10](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/10) | requirement | R9 | R9 — Final Test Run + Submission Packaging | `requirements/R9-final-submission.md` |
| [#11](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/11) | task | R1 | R1-T1: Create package skeleton + stub modules | `tasks/R1-T1-package-skeleton.md` |
| [#12](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/12) | task | R1 | R1-T2: Update requirements.txt + .env.example for Gemini SDK | `tasks/R1-T2-requirements-env.md` |
| [#13](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/13) | task | R1 | R1-T3: Implement code/config.py — enums, OUTPUT_COLUMNS, constants | `tasks/R1-T3-config.md` |
| [#14](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/14) | task | R1 | R1-T4: Implement code/llm_client.py — Gemini wrapper + mock + retry | `tasks/R1-T4-llm-client.md` |
| [#15](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/15) | task | R1 | R1-T5: Implement code/cache.py — two-tier disk + memory cache | `tasks/R1-T5-cache.md` |
| [#16](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/16) | task | R1 | R1-T6: Wire code/main.py orchestrator + smoke test | `tasks/R1-T6-main-smoke-test.md` |
| [#17](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/17) | task | R2 | R2-T1: Define IntentResult Pydantic Schema | `tasks/R2-T1-intent-result-schema.md` |
| [#18](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/18) | task | R2 | R2-T2: Write intent_parser.py Prompt + Gemini Structured-Output Call | `tasks/R2-T2-intent-parser-gemini-call.md` |
| [#19](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/19) | task | R2 | R2-T3: Add Multilingual + Injection Unit Tests | `tasks/R2-T3-multilingual-injection-tests.md` |
| [#20](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/20) | task | R2 | R2-T4: Add Fallback Handling for Low-Confidence Parses | `tasks/R2-T4-low-confidence-fallback.md` |
| [#21](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/21) | task | R3 | R3-T1: Define VLMExtraction Pydantic Schema | `tasks/R3-T1-vlm-extraction-schema.md` |
| [#22](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/22) | task | R3 | R3-T2: Implement image_extractor.py Prompt + Gemini Multimodal Call | `tasks/R3-T2-vlm-gemini-call.md` |
| [#23](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/23) | task | R3 | R3-T3: Parallel Extraction Wrapper (asyncio.gather + Semaphore) | `tasks/R3-T3-parallel-extraction-wrapper.md` |
| [#24](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/24) | task | R3 | R3-T4: DAG Post-Processor (compute_claimed_part_visible) | `tasks/R3-T4-dag-post-processor.md` |
| [#25](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/25) | task | R3 | R3-T5: Adversarial Test Cases (Cases 007, 008, 019, 036) | `tasks/R3-T5-adversarial-test-cases.md` |
| [#26](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/26) | task | R4 | R4-T1: Implement history_lookup.py | `tasks/R4-T1-history-lookup.md` |
| [#27](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/27) | task | R4 | R4-T2: Implement requirements_lookup.py | `tasks/R4-T2-requirements-lookup.md` |
| [#28](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/28) | task | R4 | R4-T3: Issue Family Enum / Normalisation Helper (Optional) | `tasks/R4-T3-issue-family-enum.md` |
| [#29](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/29) | task | R5 | R5-T1: Define Tool FunctionDeclarations | `tasks/R5-T1-define-tool-declarations.md` |
| [#30](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/30) | task | R5 | R5-T2: Write System Prompt | `tasks/R5-T2-system-prompt.md` |
| [#31](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/31) | task | R5 | R5-T3: Implement Agent Loop (MAX_TURNS=4) + Forced Final emit_verdict | `tasks/R5-T3-agent-loop.md` |
| [#32](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/32) | task | R5 | R5-T4: Tool Dispatcher + _log_tool_call() Instrumentation | `tasks/R5-T4-tool-dispatcher-logging.md` |
| [#33](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/33) | task | R5 | R5-T5: Variant A/B Toggle + Integration Smoke Test on 3 Sample Claims | `tasks/R5-T5-ab-toggle-smoke-test.md` |
| [#34](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/34) | task | R6 | R6-T1: output_validator.py: enum coercion + defaulting + truncation | `tasks/R6-T1-output-validator-coerce.md` |
| [#35](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/35) | task | R6 | R6-T2: History flag merge + risk_flags deduplication | `tasks/R6-T2-history-flag-merge.md` |
| [#36](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/36) | task | R6 | R6-T3: CSV writer: strict 14-column order, QUOTE_ALL, checkpoint recovery | `tasks/R6-T3-csv-writer.md` |
| [#37](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/37) | task | R7 | R7-T1: Per-Field Accuracy Scorer | `tasks/R7-T1-per-field-accuracy-scorer.md` |
| [#38](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/38) | task | R7 | R7-T2: Variant A/B Runner | `tasks/R7-T2-variant-ab-runner.md` |
| [#39](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/39) | task | R7 | R7-T3: Confusion Matrix + Tool-Call Diff (A/B Verdict Change Analysis) | `tasks/R7-T3-confusion-matrix-and-tool-diff.md` |
| [#40](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/40) | task | R7 | R7-T4: metrics.json Dump + Stdout Table Formatting | `tasks/R7-T4-metrics-json-and-stdout-table.md` |
| [#41](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/41) | task | R8 | R8-T1: Write evaluation_report.md Template | `tasks/R8-T1-report-template.md` |
| [#42](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/42) | task | R8 | R8-T2: Fill Numbers from R7 metrics.json | `tasks/R8-T2-fill-numbers.md` |
| [#43](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/43) | task | R8 | R8-T3: Pre-write Demo Case Narrative Snippet | `tasks/R8-T3-demo-case-narrative.md` |
| [#44](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/44) | task | R9 | R9-T1: Final Test Run + Spot-Check Script | `tasks/R9-T1-final-test-run.md` |
| [#45](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/45) | task | R9 | R9-T2: code/README.md — Setup, Run, Architecture, Judge Talking Points | `tasks/R9-T2-readme-and-talking-points.md` |
| [#46](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/46) | task | R9 | R9-T3: Submission Bundling (code.zip + chat_transcript verification) | `tasks/R9-T3-submission-bundling.md` |
| [#47](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/47) | task | R9 | R9-T4: Pre-Merge Sanity Checklist | `tasks/R9-T4-pre-merge-sanity.md` |

---

## Source-of-truth archive

The `docs/PLANNING_ARCHIVE/` directory contains the design artifacts from the 6-architecture bake-off held before coding began:

| File | Description |
|------|-------------|
| [`FINAL-RECOMMENDATION.md`](../PLANNING_ARCHIVE/FINAL-RECOMMENDATION.md) | Final recommendation selecting Plan #5 (Hybrid DAG + Verdict Agent) over 5 alternatives, with rationale |
| [`plan-05-post.md`](../PLANNING_ARCHIVE/plan-05-post.md) | The revised winning plan document — full spec including DAG nodes, agent loop design, and free-tier cost model |
| [`plan-05-critique-engineer.md`](../PLANNING_ARCHIVE/plan-05-critique-engineer.md) | Engineer's critique of Plan #5 — implementation risks and mitigations |
| [`plan-05-critique-judge.md`](../PLANNING_ARCHIVE/plan-05-critique-judge.md) | Judge's critique of Plan #5 — rubric alignment and scoring assessment |

---

## Local development quickstart

1. **Clone and enter the repo:**
   ```bash
   git clone https://github.com/AdityaSharma6/hackerrank-orchestrate-june26.git
   cd hackerrank-orchestrate-june26
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up secrets:**
   ```bash
   cp .env.example .env
   # Edit .env and set GEMINI_API_KEY=your_key_here
   ```

4. **Run the pipeline:**
   ```bash
   python -m code.main
   # Output written to output.csv
   # To see options:
   python -m code.main --help
   ```

5. **Run the evaluation harness (sample claims):**
   ```bash
   python -m code.evaluation.main
   # Reads dataset/sample_claims.csv, writes evaluation/metrics.json
   ```
