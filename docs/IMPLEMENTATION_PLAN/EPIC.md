# [EPIC] Multi-modal evidence review: Hybrid DAG + Verdict Agent (Plan #5)

**Tracked as GitHub Issue:** [#1](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/1)

---

## Goal
Build an AI-Agent-first multi-modal evidence review system that produces a 14-column `output.csv` for all 44 claims in `dataset/claims.csv`. Architecture: **Hybrid DAG + Verdict Agent** (Plan #5, winner of yesterday's 6-architecture bake-off — see `docs/PLANNING_ARCHIVE/FINAL-RECOMMENDATION.md`).

## Why this architecture
- Deterministic DAG for parallelizable extraction (intent, per-image VLM, history, evidence requirements lookup)
- A single tool-using **verdict agent** at the synthesis node with `re_inspect_image`, `get_user_history_details`, `get_evidence_rule`, and terminal `emit_verdict` tools
- Built-in A/B comparison (Variant A with tools vs Variant B without) — satisfies the rubric's 2-strategy requirement natively
- Free-tier feasible: total run cost = $0 under Google AI Studio's Gemini 2.5 Flash free tier

## Provider
**Google AI Studio / Gemini API (free tier)** — model `gemini-2.5-flash`. Single SDK (`google-generativeai`). ~10 RPM / 250 RPD free tier. Cache aggressively. Fallback documented in R5 = Groq Llama-4-Scout.

## Success metrics
- `output.csv` exists at repo root with 44 rows, 14 columns in exact order
- ≥15/20 `claim_status` exact match on `dataset/sample_claims.csv`
- All 5 injection cases (008, 036, 040, 048, 055) carry `text_instruction_present` flag
- ≥5 visible `re_inspect_image` tool calls logged across the 20 sample claims
- At least 1 case where `re_inspect_image` demonstrably changed the verdict (A/B demo evidence)
- `code/evaluation/evaluation_report.md` complete with all 6 mandatory operational-analysis sections
- code.zip and chat_transcript ready for submission

## Requirements
- [ ] [#2](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/2) - R1: Project scaffolding & infrastructure
- [ ] [#3](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/3) - R2: Intent Parser (DAG node)
- [ ] [#4](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/4) - R3: Per-Image VLM Extractor (DAG node)
- [ ] [#5](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/5) - R4: User History + Evidence Requirements Lookups
- [ ] [#6](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/6) - R5: Verdict Agent (tool-using LLM, the agentic centerpiece)
- [ ] [#7](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/7) - R6: Output validation + CSV writer
- [ ] [#8](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/8) - R7: Evaluation harness + A/B comparison
- [ ] [#9](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/9) - R8: Evaluation report (operational analysis)
- [ ] [#10](https://github.com/AdityaSharma6/hackerrank-orchestrate-june26/issues/10) - R9: Final test run + submission packaging

## Reference docs in repo
- `docs/IMPLEMENTATION_PLAN/README.md` — orientation + tracking table
- `docs/IMPLEMENTATION_PLAN/EPIC.md` — this file
- `docs/IMPLEMENTATION_PLAN/requirements/R1..R9-*.md` — requirement specs
- `docs/IMPLEMENTATION_PLAN/tasks/R<N>-T<M>-*.md` — agent-pickable task specs
- `docs/PLANNING_ARCHIVE/FINAL-RECOMMENDATION.md` — the bake-off recommendation
- `docs/PLANNING_ARCHIVE/plan-05-post.md` — revised winning plan
- `docs/PLANNING_ARCHIVE/plan-05-critique-engineer.md` and `plan-05-critique-judge.md`

## Status
Open. Track child requirement/task issues for in-flight work.
