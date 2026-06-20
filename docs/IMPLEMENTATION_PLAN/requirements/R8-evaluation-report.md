# R8 — Evaluation Report (Operational Analysis)

**Status:** Planned  
**Owner:** TBD  
**Depends on:** R7 (evaluation harness + metrics.json)  
**Blocks:** R9 (final output.csv run — judge uses this report during review)  
**Est. effort:** 1.5–2 h (template + fill-in after R7 run)

---

## Goal

Produce `code/evaluation/evaluation_report.md` that satisfies **all six mandatory
operational analysis items** from the rubric (`problem_statement.md` §"Operational
analysis") and the **two-strategy comparison** requirement. The report is the primary
artifact a judge reads to assess cost awareness, throughput planning, and A/B rigor.

It must also contain a **highlighted demo case** (§ "A/B tool-call analysis") where
`re_inspect_image` demonstrably changed a verdict — the single most interview-ready
proof that a real tool-using agent was built.

Cost framing for this submission: **$0 under Gemini 2.5 Flash free tier.** The
operational analysis is therefore reframed from "USD cost" to "free-tier feasibility":
throughput vs. RPM ceiling, RPD budget consumption, and cache hit rate as the primary
dials.

---

## Scope

### In scope

| Deliverable | Path | Notes |
|---|---|---|
| Extended evaluation report | `code/evaluation/evaluation_report.md` | Replaces existing stub |
| Operational metrics pointer | `code/evaluation/operational_analysis.json` | Lightweight pointer or symlink to `code/.cache/metrics.json` from R7 |

The report must cover all six rubric items AND the following structure:

1. **Approach summary** — link to `docs/IMPLEMENTATION_PLAN/`; 3-sentence architecture recap
2. **Strategy comparison table** — Variant A (full tools) vs. Variant B (emit_verdict only)
3. **Per-field accuracy table** — claim_status, issue_type, severity, risk_flags, supporting_image_ids
4. **A/B tool-call analysis** — per-claim verdict diff table; calls-fired log
5. **Highlighted demo case** — case_007 (or first quality-flagged case found); log excerpt required
6. **Final strategy chosen** — explicit one-line statement; default Variant A; document if B substituted
7. **Operational analysis** — all 6 rubric sub-sections (see Acceptance criteria)
8. **Known limitations** — at least 4 items

### Out of scope

- The evaluation harness itself (R7 owns `code/evaluation/main.py`)
- Final test run on `claims.csv` (R9 owns)
- Any new model calls or code changes — this is a documentation task after R7 runs

---

## Architecture context

```
R7 evaluation harness
  └─ runs sample_claims.csv (Variant A, then Variant B)
  └─ writes code/.cache/metrics.json
        {model_calls, token_usage, image_count, latency_s, cache_hits,
         per_claim_verdicts, tool_call_log}
  └─ writes code/.cache/ab_diff.json
        {variant_a_verdicts, variant_b_verdicts, differing_claims}

R8 (this requirement)
  └─ reads metrics.json + ab_diff.json
  └─ produces evaluation_report.md   ← judge reads this
  └─ produces operational_analysis.json (pointer / excerpt)
```

The report is primarily human-authored (fill-in-template), not generated. Numbers come
from R7 outputs; narrative is written by the developer.

---

## Provider notes

**Provider:** Gemini 2.5 Flash via Google AI Studio (free tier)  
**Cost:** $0 — no billing account required  

The operational analysis section **must not** use USD cost tables. Instead it reports:

- Free-tier limits consumed: RPM headroom, RPD budget
- Cache hit rate as the primary cost-avoidance mechanism
- Semaphore setting (`SEMAPHORE=2`) as the primary throttle
- `tenacity` exponential backoff as the 429-handling strategy

**Gemini 2.5 Flash free-tier reference numbers (for the report):**

| Limit | Value | Source |
|---|---|---|
| Requests per minute (RPM) | 10 | Google AI Studio free tier |
| Requests per day (RPD) | 250 | Google AI Studio free tier |
| Tokens per minute (TPM) | 250 000 | Gemini 2.5 Flash |
| Context window | 1 000 000 tokens | Gemini 2.5 Flash |

With `SEMAPHORE=2` and ~4.5 model calls per claim, throughput is safely below 10 RPM
(~2 in-flight × ~3 s/call → ~40 req/min ceiling, but capped by API at 10 RPM, yielding
~10 req/min effective). The RPD budget (250/day) is the binding constraint for fresh
full-pipeline runs.

---

## Acceptance criteria

The requirement is **done** when `code/evaluation/evaluation_report.md`:

- [ ] **AC-1 (rubric: model call count)** — states approximate call count for sample
  (20 claims) and test (44 claims) separately, broken down by call type
  (intent parse, VLM extraction, verdict agent initial, verdict agent tool, re_inspect)
- [ ] **AC-2 (rubric: token usage)** — has a table with per-call-type input/output token
  estimates; clearly notes image tokens handled as multimodal context (not billed separately
  in Gemini free tier)
- [ ] **AC-3 (rubric: image count)** — states ~31 images (sample) and ~85 images (test)
  and ~116 total across both runs; breaks down avg images/claim (1.86)
- [ ] **AC-4 (rubric: cost + assumptions)** — states $0 under Gemini free tier;
  documents RPD consumption (sample: ~90 calls ≈ 36% of 250 RPD; test: ~200 calls ≈
  80% of 250 RPD) as the budget proxy; lists the three free-tier assumptions
- [ ] **AC-5 (rubric: latency)** — states cold sample wall-clock (~2–3 min at
  SEMAPHORE=2), cold test wall-clock (~5–7 min), warm/cached re-run (<10 s);
  explains per-claim latency breakdown (intent ~0.5 s, VLM ~1.5 s, verdict ~3 s,
  re_inspect +2 s)
- [ ] **AC-6 (rubric: TPM/RPM strategy)** — documents SEMAPHORE=2 rationale, tenacity
  backoff config, tier-1/tier-2 cache design, checkpoint recovery for partial failures
- [ ] **AC-7 (strategy comparison)** — Variant A vs. Variant B table with per-field
  accuracy columns AND tool-call overhead columns (calls fired, latency delta)
- [ ] **AC-8 (demo case)** — at least one claim (case_007 or first quality-flagged match)
  with: initial VLM output, re_inspect_image args, re_inspect response, and final
  verdict diff vs. Variant B; includes actual log lines (not invented)
- [ ] **AC-9 (final strategy statement)** — explicit one-liner: "Final strategy for
  output.csv: **Variant A** [or Variant B if A unstable], reason: …"
- [ ] **AC-10 (limitations)** — ≥4 limitations, including: (a) confident-but-wrong VLM,
  (b) multi-claim partial handling, (c) no second-opinion model, (d) RPD ceiling
  constrains same-day re-runs
- [ ] **AC-11 (length)** — 200–500 lines; readable in <10 min

---

## Child tasks

| ID | Title | Est. | Depends on |
|---|---|---|---|
| R8-T1 | Write evaluation_report.md template with all sections + placeholders | 30 min | Nothing (do first) |
| R8-T2 | Fill numbers from R7's metrics.json after eval run | 45 min | R7 run complete |
| R8-T3 | Pre-write demo case narrative snippet (pluggable) | 20 min | R8-T1 skeleton |

---

## Open questions

1. **RPD math:** If R7 does 2 full A/B runs (sample + re-runs), plus R9 does the test
   run, total API calls may approach or exceed 250 RPD in a single day. Plan: stagger
   runs over two calendar days, or rely on tier-1 cache to skip re-runs. Document
   whichever is used.

2. **Demo case availability:** case_007 is pre-designed. If the actual dataset doesn't
   include a quality-flagged claim at that ID, use the first claim where
   `blurry_image` or `cropped_or_obstructed` appears in risk_flags AND Variant A ≠
   Variant B verdict. R8-T3 pre-writes the narrative shell so only log values need
   substitution.

3. **operational_analysis.json:** R7 may already write this file as part of its metrics
   output. If so, R8 just adds a one-line pointer in the report. If not, R8 writes a
   minimal JSON with the summary stats from the report.

4. **Report auto-generation vs. manual:** The template (R8-T1) has placeholders. After
   R7 runs, numbers are filled manually (R8-T2). A future enhancement could have R7
   auto-populate a sub-section — but that is out of scope for the hackathon submission.

---

## References

- `problem_statement.md` §"Operational analysis" — mandatory rubric items
- `code/evaluation/evaluation_report.md` — existing stub (shape to reuse)
- `docs/IMPLEMENTATION_PLAN/plans/05-hybrid-dag-agent/post.md` L715–745 — A/B demo case design
- `docs/IMPLEMENTATION_PLAN/plans/05-hybrid-dag-agent/post.md` L749–789 — cost/latency model (adapted for Gemini free tier)
- `C:\Users\aditysharma\.copilot\session-state\9447765a-7e91-4b14-9426-c2da918e17ef\files\final-recommendation.md` — architecture decision record
- R7 requirement doc — owns metrics.json schema
