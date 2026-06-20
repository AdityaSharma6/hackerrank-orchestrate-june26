# R8-T2 — Fill Numbers from R7 metrics.json

**Parent requirement:** R8 — Evaluation Report (Operational Analysis)  
**Status:** Pending  
**Est. effort:** 45 min  
**Depends on:** R8-T1 (template written), R7 run complete (metrics.json exists)  
**Blocks:** R9 (report must be done before final output.csv submission)

---

## Goal

Replace every `[PLACEHOLDER]` / `[PH]` marker in `code/evaluation/evaluation_report.md`
with actual numbers from R7's eval run. Also write or verify
`code/evaluation/operational_analysis.json`.

This is a fill-in task, not an authoring task. All section shells already exist from
R8-T1. The work here is: read metrics.json, run the accuracy comparison, and populate
the tables.

---

## Prerequisites

Before starting this task, confirm:

1. `code/.cache/metrics.json` exists and is non-empty
2. `code/.cache/ab_diff.json` exists (or R7 writes both variants' verdicts separately)
3. R7's eval harness has printed per-field accuracy for both Variant A and Variant B
4. At least one claim shows `variant_a_verdict != variant_b_verdict` in the diff

If (4) is not satisfied, check whether `re_inspect_image` fired at all. If it didn't
fire, the system prompt mandatory-rule trigger may not be working — fix R7 before
filling this report.

---

## Instructions

### 1. Read metrics.json

Expected schema (R7 writes this):

```json
{
  "run_id": "...",
  "provider": "gemini-2.5-flash",
  "model": "gemini-2.5-flash",
  "sample_claims_count": 20,
  "test_claims_count": 44,
  "model_calls": {
    "intent_parse": 20,
    "vlm_extraction": 37,
    "verdict_initial": 20,
    "verdict_tool_turn": 10,
    "re_inspect": 3
  },
  "token_usage": {
    "total_input": 110000,
    "total_output": 31000,
    "per_call_type": { ... }
  },
  "images_processed": { "sample": 31, "test": 85 },
  "latency_s": { "sample_cold_p50": 5.2, "sample_cold_total": 142 },
  "cache_hits": { "tier1": 0, "tier2": 0 },
  "accuracy": {
    "variant_a": { "claim_status": 0.85, "issue_type": 0.75, ... },
    "variant_b": { "claim_status": 0.75, "issue_type": 0.70, ... }
  },
  "tool_calls_per_claim": [ ... ],
  "ab_diff": [ ... ]
}
```

If metrics.json doesn't match this schema exactly, adapt the fill-in below to whatever
R7 actually produces. The intent is the same — don't rewrite the report structure.

### 2. Fill per-section

For each `[PLACEHOLDER]` or `[PH]` in the report:

#### Section 2.2 — Accuracy comparison table

- Read `metrics.json > accuracy.variant_a` and `accuracy.variant_b`
- Compute delta = variant_a - variant_b for each field
- Fill exact percentages (round to 1 decimal, e.g. `85.0%`)

#### Section 2.3 — Tool-call overhead

- `Avg model calls per claim` = total model calls ÷ 20
- `Avg tool turns per claim` = `verdict_tool_turn` ÷ 20
- `Avg wall-clock per claim` = `latency_s.sample_cold_total` ÷ 20
- `re_inspect_image fires` = `model_calls.re_inspect`
- `Claims where verdict changed` = `len(ab_diff)` where `variant_a != variant_b`

#### Section 3 — Per-field accuracy (Variant A)

- Correct / 20 = round(accuracy_fraction × 20)
- Fill notes if any field drops below 70%

#### Section 4.1 — Per-claim verdict diff table

- Iterate `metrics.json > ab_diff` (or `tool_calls_per_claim`)
- Fill one row per claim: claim_id, variant_b verdict, variant_a verdict, tool(s) fired,
  changed (Yes/No)

#### Section 4.2 — Demo case (case_007)

- Pull the actual log lines from R7's tool-call log (or `metrics.json > tool_calls_per_claim`)
- Paste real log excerpt; replace the skeleton from R8-T3 with the live data
- If case_007 doesn't exist or didn't fire re_inspect, find the first claim in ab_diff
  where `re_inspect` fired and substitute — update the section header accordingly

#### Section 5 — Final strategy

- Fill accuracy numbers from section 2.2
- If Variant A was unstable (loop didn't terminate on ≥2 claims), note that Variant B
  was used and give the specific claim IDs

#### Section 6.1 — Model call counts

- Fill actuals from `metrics.json > model_calls`
- If actuals differ significantly (>20%) from estimates in the template, update both
  columns (estimate → actual) and add a brief note

#### Section 6.2 — Token usage

- Fill from `metrics.json > token_usage`
- If per_call_type breakdown is missing, compute per-claim averages from totals

#### Section 6.5 — Latency

- Fill `latency_s.sample_cold_p50` for per-claim figure
- Fill total sample wall-clock from `latency_s.sample_cold_total`
- If warm-run numbers are available (second run on same cache), fill those too

#### Section 6.6 — TPM/RPM

- Confirm `SEMAPHORE` value used in the actual run (check `code/main.py` or env log)
- If 429s were observed in R7's log, report how many and which claims; note retry count

### 3. Update Status block

Change the top `## Status` block from:
```
> **Status**: Template...
```
to:
```
> **Status**: Numbers filled after eval run on YYYY-MM-DD (Variant A + Variant B on
> dataset/sample_claims.csv, 20 claims). Final test run (dataset/claims.csv, 44 claims)
> logged in code/.cache/metrics_test.json; see §6.1 for estimates vs. actuals.
```

### 4. Write operational_analysis.json

Create `code/evaluation/operational_analysis.json` with a brief excerpt:

```json
{
  "report": "code/evaluation/evaluation_report.md",
  "metrics_source": "code/.cache/metrics.json",
  "summary": {
    "provider": "gemini-2.5-flash",
    "cost_usd": 0,
    "sample_model_calls": 90,
    "test_model_calls": 199,
    "sample_images": 31,
    "test_images": 85,
    "sample_cold_runtime_s": 142,
    "test_cold_runtime_s_estimate": 312,
    "variant_a_macro_accuracy": 0.80,
    "variant_b_macro_accuracy": 0.74,
    "final_strategy": "variant_a"
  }
}
```

Replace all values with actuals from metrics.json. The file is a convenience pointer
for any tooling that wants to parse the numbers without reading the markdown.

---

## Validation checklist

- [ ] No `[PLACEHOLDER]` or `[PH]` strings remain in evaluation_report.md
- [ ] All percentage fields are numeric (not "TBD")
- [ ] Section 5 has an explicit "Final strategy: Variant A" (or B with reason)
- [ ] Demo case in §4.2 has actual log lines (not skeleton text)
- [ ] `operational_analysis.json` is valid JSON (run `python -c "import json; json.load(open('code/evaluation/operational_analysis.json'))"`)
- [ ] Report line count still 200–500 (adding real numbers shouldn't bloat it)

---

## Definition of done

- [ ] All [PLACEHOLDER] markers replaced with real numbers
- [ ] `code/evaluation/operational_analysis.json` created and valid
- [ ] `## Status` block updated with the run date
- [ ] Human reviewer has read the filled report and confirmed it makes sense
