# R8-T1 — Write evaluation_report.md Template

**Parent requirement:** R8 — Evaluation Report (Operational Analysis)  
**Status:** Pending  
**Est. effort:** 30 min  
**Depends on:** Nothing — do this first, before R7 runs  
**Blocks:** R8-T2 (fill numbers), R8-T3 (demo narrative plug-in)

---

## Goal

Replace the existing stub at `code/evaluation/evaluation_report.md` with a complete
skeleton that has every required section, the correct table shapes, and clearly-marked
`[PLACEHOLDER]` fields for all numbers that R8-T2 will fill in after the eval run.

The template must be valid Markdown readable without any numbers filled — a reviewer
skimming it cold must understand the structure and see exactly what will be populated.

---

## Deliverable

`code/evaluation/evaluation_report.md` — full skeleton, ~200–500 lines when filled.

---

## Instructions

### 1. Open the existing stub

`code/evaluation/evaluation_report.md` has a working shape (approach, strategies,
operational analysis, risks). **Extend it in-place** — do not delete the existing
content, migrate it into the new structure below.

### 2. Required section order

```
# Evaluation Report
## Status and how to read this report
## 1. Approach summary
## 2. Strategy comparison: Variant A vs. Variant B
### 2.1 What differs between variants
### 2.2 Accuracy comparison table
### 2.3 Tool-call overhead comparison
## 3. Per-field accuracy (Variant A)
## 4. A/B tool-call analysis
### 4.1 Per-claim verdict diff
### 4.2 Highlighted demo case
## 5. Final strategy chosen
## 6. Operational analysis
### 6.1 Model call counts
### 6.2 Token usage estimates
### 6.3 Images processed
### 6.4 Cost and free-tier assumptions
### 6.5 Latency and runtime
### 6.6 TPM/RPM strategy
## 7. Known limitations
## References
```

### 3. Section content to write (template text)

#### `## Status and how to read this report`

```markdown
> **Status**: [PLACEHOLDER — replace with "Numbers filled after eval run on YYYY-MM-DD"
> once R8-T2 is complete. Until then, all [PLACEHOLDER] values are estimates.]

This report covers the evaluation of the Hybrid DAG + Tool-Using Verdict Agent
(Plan #5) on `dataset/sample_claims.csv` (20 claims, ~31 images).
See `docs/IMPLEMENTATION_PLAN/` for full architecture documentation.

Provider: **Gemini 2.5 Flash via Google AI Studio (free tier). Cost: $0.**
```

#### `## 1. Approach summary`

3–4 sentences: DAG stages (intent parse → parallel VLM extraction → verdict agent with
tool loop). Link to `code/README.md` for the full diagram. Note that `re_inspect_image`
is the key agentic tool — it triggers a targeted second VLM pass on quality-flagged
images.

#### `## 2. Strategy comparison`

**Section 2.1** — prose difference:
- Variant A: full tool palette (`re_inspect_image`, `get_user_history_details`,
  `get_evidence_rule`, `emit_verdict`); verdict agent may loop up to
  `MAX_AGENT_ITERATIONS=6` turns
- Variant B: `emit_verdict` only; verdict agent emits in the first turn; no tool calls;
  lower latency but less grounded on quality-flagged images

**Section 2.2** — accuracy table (all values `[PLACEHOLDER]`):

```markdown
| Field | Variant A | Variant B | Delta |
|---|---|---|---|
| claim_status (exact) | [PLACEHOLDER]% | [PLACEHOLDER]% | [PLACEHOLDER] |
| issue_type (exact) | [PLACEHOLDER]% | [PLACEHOLDER]% | [PLACEHOLDER] |
| severity (exact) | [PLACEHOLDER]% | [PLACEHOLDER]% | [PLACEHOLDER] |
| risk_flags (partial F1) | [PLACEHOLDER] | [PLACEHOLDER] | [PLACEHOLDER] |
| supporting_image_ids (partial F1) | [PLACEHOLDER] | [PLACEHOLDER] | [PLACEHOLDER] |
| **macro average** | **[PLACEHOLDER]** | **[PLACEHOLDER]** | **[PLACEHOLDER]** |
```

**Section 2.3** — overhead table (all `[PLACEHOLDER]`):

```markdown
| Metric | Variant A | Variant B |
|---|---|---|
| Avg model calls per claim | [PLACEHOLDER] | [PLACEHOLDER] |
| Avg tool turns per claim | [PLACEHOLDER] | 0 |
| Avg wall-clock per claim (s) | [PLACEHOLDER] | [PLACEHOLDER] |
| re_inspect_image fires (of 20 claims) | [PLACEHOLDER] | n/a |
| Claims where verdict changed vs. B | [PLACEHOLDER] | — |
```

#### `## 3. Per-field accuracy (Variant A)`

Table: field, weight (from rubric), correct/20, accuracy%, notes.

```markdown
| Field | Weight | Correct / 20 | Accuracy | Notes |
|---|---|---|---|---|
| claim_status | high | [PH]/20 | [PH]% | Primary judge signal |
| issue_type | medium | [PH]/20 | [PH]% | Enum coercion applied |
| severity | medium | [PH]/20 | [PH]% | |
| evidence_standard_met | medium | [PH]/20 | [PH]% | Boolean |
| object_part | low | [PH]/20 | [PH]% | Alias list in coerce_object_part |
| valid_image | low | [PH]/20 | [PH]% | Boolean |
| risk_flags | partial | [PH] F1 | — | Partial set match |
| supporting_image_ids | partial | [PH] F1 | — | Partial set match |
```

#### `## 4. A/B tool-call analysis`

**Section 4.1** — per-claim verdict diff table:

```markdown
| Claim ID | Variant B verdict | Variant A verdict | Tool(s) fired | Changed? |
|---|---|---|---|---|
| case_001 | [PH] | [PH] | [PH] | [PH] |
| ... | | | | |
| case_020 | [PH] | [PH] | [PH] | [PH] |
```

**Section 4.2** — demo case (see R8-T3 for pre-written narrative shell):

```markdown
### 4.2 Highlighted demo case: case_007

**Claim:** [PH — paste user_claim excerpt]  
**Images:** img_1 (blurry), img_2 (clear angle)  
**Quality flag on img_1:** `blurry_image`

**Variant B verdict (no tools):** `not_enough_information`  
Justification: "Primary image is too blurry to confirm damage."

**Variant A — tool call log:**
```
[AGENT_TOOL] claim=case_007 turn=0 tool=re_inspect_image
  args={"image_id": "img_1",
        "question": "Is a scratch or surface damage visible despite the blurriness?"}
[AGENT_TOOL] claim=case_007 turn=1 tool=emit_verdict
  args={"claim_status": "supported", "severity": "low",
        "supporting_image_ids": "img_1;img_2", ...}
```

**re_inspect_image response:**  
`damage_visible: true, issue_type: scratch, severity: low`  
(VLM noted surface texture change visible through blur)

**Variant A verdict:** `supported`, severity `low`  
**Delta:** Variant A upgraded from `not_enough_information` → `supported` by
re-examining the blurry image with a targeted question.
```

#### `## 5. Final strategy chosen`

```markdown
**Final strategy for `output.csv`: Variant A** (full tool palette with
`re_inspect_image`).

Rationale: Variant A achieved [PLACEHOLDER]% macro accuracy vs. [PLACEHOLDER]% for
Variant B on the 20-claim sample. The tool-call overhead (~[PLACEHOLDER] extra seconds
per claim) is acceptable given the accuracy gain on quality-flagged images.

> If Variant A produced unstable outputs (e.g., tool loop not terminating on ≥2 claims
> out of 20), Variant B was used instead — document that here.
```

#### `## 6. Operational analysis`

Each sub-section is pre-written with estimated numbers as placeholders.
See §3 of R8-T2 for fill-in instructions.

**6.1 Model call counts:**

```markdown
Call type | Per claim (avg) | Sample ×20 | Test ×44
--- | --- | --- | ---
Intent parse | 1 | 20 | 44
VLM extraction | ~1.86 (avg images/claim) | ~37 | ~82
Verdict agent initial turn | 1 | 20 | 44
Verdict agent tool turn | ~0.5 avg | ~10 | ~22
re_inspect_image (VLM call) | ~0.15 avg | ~3 | ~7
**Total** | **~4.5** | **~90** | **~199**
```

Note: [PLACEHOLDER — replace with actuals from metrics.json]

**6.2 Token usage estimates:**

```markdown
Call type | Input tokens | Output tokens | Image tokens (Gemini multimodal)
--- | --- | --- | ---
Intent parse | ~600 | ~250 | 0
VLM extraction (per image) | ~400 | ~300 | ~258 (per 768-px image)
Verdict agent initial turn | ~2 500 | ~500 | 0
Verdict agent tool turn | ~1 000 | ~200 | 0
re_inspect_image | ~400 | ~300 | ~258

Per-claim total (avg): ~5 500 input, ~1 550 output, ~480 image tokens
Sample total (20): ~110 000 input, ~31 000 output
Test total (44): ~242 000 input, ~68 000 output
```

Note: Gemini 2.5 Flash does not charge image tokens separately under free tier.

**6.3 Images processed:**

```markdown
Dataset | Claims | Images | Avg images/claim
--- | --- | --- | ---
sample_claims.csv | 20 | ~31 | 1.55
claims.csv (test) | 44 | ~85 | 1.93
Both runs combined | 64 | ~116 | 1.81
```

**6.4 Cost and free-tier assumptions:**

```markdown
Provider: Gemini 2.5 Flash, Google AI Studio free tier.
Monetary cost: **$0** (no billing account required).

Free-tier budget proxy (RPD consumed):
  Sample run (Variant A): ~90 calls → 36% of 250 RPD daily budget
  Sample run (Variant B): ~60 calls → 24% of 250 RPD
  Test run: ~199 calls → 80% of 250 RPD

Assumptions:
  1. Free-tier limits not changed between submission date and judge review.
  2. Tier-1 cache (image hash → VLM extraction) hits on re-runs → only novel
     claims/images consume RPD.
  3. A/B comparison and final test run are spread across ≥2 calendar days to
     avoid exhausting the 250 RPD ceiling in a single day.
```

**6.5 Latency and runtime:**

```markdown
Scenario | Wall-clock | Notes
--- | --- | ---
Sample cold run (SEMAPHORE=2) | ~2–3 min | All API calls, no cache
Sample warm run | <10 s | Tier-1 + tier-2 cache full hits
Test cold run (SEMAPHORE=2) | ~5–7 min | All API calls, no cache
Test warm run | <20 s | Cache full hits, only output.csv rebuild

Per-claim latency breakdown (cold):
  Intent parse:      ~0.5 s
  VLM extraction:    ~1.5 s (parallel across images)
  Verdict initial:   ~3.0 s
  Verdict tool call: ~1.5 s (when fired)
  re_inspect_image:  ~2.0 s (when fired)
  Total (typical):   ~5–8 s/claim
```

Note: [PLACEHOLDER — actual p50/p95 latency from metrics.json `latency_s` field]

**6.6 TPM/RPM strategy:**

```markdown
SEMAPHORE=2: at most 2 claims processed concurrently. With ~4.5 calls/claim and
~3 s/call, this yields ~3 in-flight requests at any moment, comfortably under
the 10 RPM ceiling (10 req/min ÷ 60 s ≈ 1 req/6 s).

Rate-limit handling:
  - 429 responses caught by `tenacity` with exponential backoff:
    wait_random_exponential(min=1, max=60), stop_after_attempt(5).
  - A single 429 does not count toward the claim failure budget.

Caching:
  - Tier-1 (VLM extraction): keyed by SHA-256 of image bytes + prompt version.
    Survives prompt iteration on the verdict agent; rebuilt only when images change.
  - Tier-2 (verdict agent): keyed by (user_id, claim_object, user_claim,
    image_hashes, prompt_version). Reset when verdict prompt changes.
  - Checkpoint recovery: `code/main.py` writes per-claim JSON to `.cache/` before
    writing to output.csv; re-run resumes from last incomplete claim.

Repeated-call avoidance:
  - user_history.csv indexed in-memory by user_id (lru_cache); 0 API calls.
  - evidence_requirements.csv keyword-matched in-memory; 0 API calls.
  - Image bytes base64-encoded once per claim run; SHA cached for cache-key use.
```

#### `## 7. Known limitations`

```markdown
1. **Confident-but-wrong VLM extractions.** Gemini 2.5 Flash may confidently assign
   `issue_type` or `severity` that contradicts the image. The verdict agent has no
   independent pixel-level verifier; structured output coercion may mask hallucinations.

2. **Multi-claim partial handling.** If a user_claim describes two separate damages
   (e.g., "dent on door AND crack on windshield"), the system picks the primary claim
   only. The secondary issue is silently dropped rather than flagged.

3. **No second-opinion model.** The architecture has no fallback VLM. If Gemini 2.5
   Flash produces an out-of-enum response after coercion, the field becomes `unknown`
   with no retry on a different model.

4. **RPD ceiling constrains same-day re-runs.** At 250 RPD, a fresh sample run (~90
   calls) plus a fresh test run (~199 calls) totals ~289 calls — exceeding the daily
   budget. Caching makes this manageable in practice, but a corrupted cache forces a
   two-day re-run schedule.

5. **Injection defense is prompt-based only.** `text_instruction_present` is detected
   via system-prompt instructions to the VLM. A sufficiently adversarial image with
   embedded text could evade detection. OCR pre-filtering is not implemented.

6. **re_inspect_image fires only on explicit quality flags.** The verdict agent is
   instructed to call re_inspect only when image quality flags are present. A
   low-confidence case that lacks a quality flag will not trigger a re-inspection.
```

---

### 4. Placeholders to mark

All numeric values that come from the actual run must be marked with `[PLACEHOLDER]`
or `[PH]` so R8-T2 knows exactly what to fill. Do NOT invent numbers — use the
estimated ranges from the operational analysis section as the initial placeholder text
where helpful (e.g., `[PH — expected ~90]`).

### 5. Length check

After writing: `(Get-Content code\evaluation\evaluation_report.md).Count` (PowerShell)
or `wc -l`. Target: 200–500 lines. If under 200, expand the limitations or add the
per-claim diff table stub. If over 500, trim the per-field accuracy table notes.

---

## Definition of done

- [ ] All 8 top-level sections present in exact order
- [ ] All table shapes present (no section has "TBD" as the only content)
- [ ] All numeric cells are `[PLACEHOLDER]` or `[PH — estimated ~X]`
- [ ] `## Status` block at top says template, not "numbers filled"
- [ ] File is valid Markdown (renders without errors in GitHub preview)
- [ ] Line count: 200–500
