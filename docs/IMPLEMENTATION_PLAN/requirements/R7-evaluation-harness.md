# R7 — Evaluation Harness + A/B Comparison

**Status:** Planning  
**Owner:** (unassigned)  
**Depends on:** R1 (LLM client + cache), R4 (verdict agent variants), R5 (pipeline runner)

---

## Goal

The rubric explicitly requires **two strategies compared**. This requirement is what satisfies that check — not as an afterthought, but as the architectural centrepiece of the whole submission.

Plan #5 bakes the A/B surface directly into the verdict agent:

- **Variant A** — full tool palette: `re_inspect_image`, `get_user_history_details`, `get_evidence_rule`, `emit_verdict`
- **Variant B** — `emit_verdict` only (no tools; the agent produces a verdict in a single pass from the artifact bundle)

R7 invokes the production pipeline **twice** against the 20-row gold set, collects structured predictions for each variant, and produces a concrete, quantitative comparison that can be pasted verbatim into the evaluation report (R8).

The key demo moment: at least one claim where Variant A's `re_inspect_image` call **changed the final verdict** versus Variant B. This is logged with `claim_id + before/after status`, and is the most defensible answer to a judge's *"what's actually agentic about this?"* probe.

---

## Scope

**In scope:**

- Extend `code/evaluation/main.py` (reuse the uncommitted scaffolding — per-field accuracy scaffolding, confusion matrix, and set-valued metric helpers are already present)
- Run the pipeline with Variant A → write `code/evaluation/eval_predictions_variant_a.csv`
- Run the pipeline with Variant B → write `code/evaluation/eval_predictions_variant_b.csv`
- Per-field exact-match accuracy table for both variants side-by-side (8 scored columns)
- Micro precision / recall / F1 for set-valued fields (`risk_flags`, `supporting_image_ids`)
- `claim_status` confusion matrix (3 × 3) for each variant
- Tool-call analysis: for each claim where Variant A invoked `re_inspect_image`, log whether the verdict changed vs Variant B
- Token usage + cache hit rate summary (read from `llm_client` instrumentation)
- All metrics dumped to `code/evaluation/metrics.json`
- Stdout formatted as ASCII tables for live review

**Out of scope:**

- Writing the evaluation report narrative (R8)
- Final test-set run on `dataset/claims.csv` (R9)
- Implementing the pipeline variants themselves (R4, R5)
- Implementing the LLM client cache (R1)

---

## Architecture Context

```
dataset/sample_claims.csv  (20 labeled rows, gold)
        │
        ├──► pipeline(variant="A")  ──► eval_predictions_variant_a.csv
        │         │
        │         └── tool palette: re_inspect_image + get_user_history_details
        │                           + get_evidence_rule + emit_verdict
        │
        └──► pipeline(variant="B")  ──► eval_predictions_variant_b.csv
                  │
                  └── tool palette: emit_verdict only
        │
        ▼
  evaluate(predictions_a, predictions_b, gold_rows)
        │
        ├── per-field accuracy (both variants, side-by-side)
        ├── set-valued precision/recall/F1 (risk_flags, supporting_image_ids)
        ├── claim_status confusion matrix (one per variant)
        ├── tool-call diff (Variant A re_inspect_image → verdict change?)
        └── token usage + cache hit rate
        │
        ▼
  metrics.json  +  stdout table
```

The pipeline variant is selected via a flag (e.g., `VARIANT=A|B` env var or `config.variant`). **No code duplication** — the same `process_claims()` function is called twice with different config objects. The only difference between variants is the tool list passed to the verdict agent.

R1's cache is keyed on `(model, prompt_hash)`. Variant B shares all DAG-phase prompts with Variant A (intent parser, VLM extractor, history lookup, requirements lookup). Only the verdict agent call differs. Because the DAG phase dominates token spend and latency, the second variant run is **effectively free** after the first cold run.

---

## Provider Notes

| Parameter | Value |
|---|---|
| Provider | Google AI Studio / Gemini API (free tier) |
| Rate limit | ~10 RPM |
| Semaphore | 2–3 concurrent claims |
| Expected cold-run latency | ~2 min for 20 claims at semaphore=2 |
| Cached second-run latency | < 10 seconds (DAG phase served from R1 cache) |
| Cache force-multiplier | Variant B reuses all DAG-phase cache hits from Variant A run |

**Rate-limit strategy:** Use a semaphore of 2 for the cold run. After Variant A completes, all DAG-phase responses are in the R1 cache. Variant B can run at semaphore=10 because the only un-cached calls are the `emit_verdict`-only verdict agent calls (20 calls × ~200 tokens each = negligible).

**Cache key coordination with R1:** The cache key must include `(model_id, prompt_content_hash)` but **NOT** `variant`. The DAG-phase prompts (intent parser, VLM extractor) must be byte-identical across both variants for cache hits to fire. R7 must not inject variant metadata into DAG-phase prompts.

---

## Acceptance Criteria

1. `python -m code.evaluation.main` completes without error and produces:
   - `code/evaluation/eval_predictions_variant_a.csv`
   - `code/evaluation/eval_predictions_variant_b.csv`
   - `code/evaluation/metrics.json`

2. Per-field accuracy table is printed to stdout for **both** variants, side-by-side, across all 8 scored columns:
   `evidence_standard_met`, `risk_flags`, `issue_type`, `object_part`, `claim_status`, `supporting_image_ids`, `valid_image`, `severity`

3. Confusion matrix for `claim_status` (3 × 3) printed for each variant.

4. **At least 1 claim** is identified where Variant A's `re_inspect_image` invocation changed the verdict compared to Variant B. This claim is logged with:
   ```
   [A/B DIFF] claim_id=case_XXX  variant_b=not_enough_information  variant_a=supported
              re_inspect_image called with: {"image_id": "img_1", "question": "..."}
   ```
   If no claim flips, evaluation still completes but logs a warning: `[A/B DIFF] No verdict changes detected — check re_inspect_image invocation rate.`

5. Token usage and cache hit rate summary printed:
   ```
   Variant A: total_tokens=XXXX  cached_tokens=XXXX  cache_hit_rate=XX%
   Variant B: total_tokens=XXXX  cached_tokens=XXXX  cache_hit_rate=XX%
   ```

6. On a **cached second run** (both variants already cached), total elapsed time < 10 seconds.

7. `metrics.json` schema includes:
   ```json
   {
     "variant_a": { "per_field": {...}, "set_metrics": {...}, "confusion_matrix": {...} },
     "variant_b": { "per_field": {...}, "set_metrics": {...}, "confusion_matrix": {...} },
     "ab_diff": { "verdict_changes": [...], "re_inspect_calls": {...} },
     "token_usage": { "variant_a": {...}, "variant_b": {...} },
     "elapsed_seconds": { "variant_a": 0.0, "variant_b": 0.0 }
   }
   ```

---

## Child Tasks

| ID | Slug | Description | Depends on |
|----|------|-------------|------------|
| R7-T1 | per-field-accuracy-scorer | Implement accuracy scorer for all 8 columns incl. set-valued micro P/R/F1; unit tests against synthetic rows | — |
| R7-T2 | variant-ab-runner | Invoke pipeline twice (Variant A then B), write both prediction CSVs; semaphore-aware; reuses R1 cache | R7-T1, R1, R5 |
| R7-T3 | confusion-matrix-and-tool-diff | claim_status 3×3 confusion matrix; tool-call analysis for re_inspect_image → verdict change detection | R7-T2 |
| R7-T4 | metrics-json-and-stdout-table | Assemble metrics.json from all scorer outputs; formatted ASCII stdout table for live review | R7-T3 |

---

## Open Questions

1. **Tool-call instrumentation surface:** How does R5's pipeline expose per-claim tool-call logs? R7-T3 needs `(claim_id, tool_name, tool_args, pre_verdict, post_verdict)`. Coordinate with R4/R5 on the instrumentation contract — options are a returned sidecar dict, a JSONL log file, or in-memory accumulator passed through `process_claims()`.

2. **Cache key scope:** Confirm with R1 that the cache key does NOT include variant metadata. If R1 adds any variant-aware fields to the DAG-phase prompt, cache hits will not fire for Variant B and the 10-second cached-run criterion will fail.

3. **Variant config API:** What does `config.variant` look like? An enum? A list of allowed tool names? R7-T2 needs to construct two `PipelineConfig` objects that differ only in the tool list.

4. **metrics.json consumer format:** R8 will read `metrics.json` to generate the evaluation report. Confirm field names and nesting with R8's author before finalising the schema in R7-T4.

5. **No-flip warning threshold:** If Variant A never calls `re_inspect_image` at all (e.g., because the sample claims are "easy"), the A/B story collapses. Should R7-T3 assert that `re_inspect_image` was called at least N times, or just log a warning? Suggest: hard warning printed + `metrics.json` flag `ab_diff.re_inspect_call_count`, then let the human decide.

---

## References

- `code/evaluation/main.py` — uncommitted scaffolding to extend (per-field accuracy, confusion matrix, set-valued metrics already present)
- `dataset/sample_claims.csv` — 20 labeled rows (gold)
- `C:\Users\aditysharma\.copilot\session-state\9447765a-7e91-4b14-9426-c2da918e17ef\files\plans\05-hybrid-dag-agent\post.md` — Plan #5 architecture (Variant A/B design, A/B instrumentation rationale)
- `C:\Users\aditysharma\.copilot\session-state\9447765a-7e91-4b14-9426-c2da918e17ef\files\final-recommendation.md` — 2-strategy rubric requirement (§TL;DR, scoring matrix)
- R1 requirement — LLM client + cache key shape (dependency for 10-second cached-run criterion)
- R4 requirement — verdict agent variants (Variant A / Variant B tool palettes)
- R5 requirement — pipeline runner (`process_claims()` signature, config object shape)
- R8 requirement — evaluation report (consumer of `metrics.json`)
