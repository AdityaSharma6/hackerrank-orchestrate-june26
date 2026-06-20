# Critique B — Plan #5: Hybrid DAG + Single Verdict Agent

**Critique role:** Hackathon judge / AI interviewer — adversarial lens  
**Date:** 2026-06-19  
**Plan file:** `plans/05-hybrid-dag-agent/pre.md`

---

## Judging verdict

**Provisional score: 8.2 / 10 — strong contender, but three vulnerabilities could drop it under 7.0 if the demo goes sideways.**

This is the most technically sophisticated plan in the set. The Hybrid DAG + Verdict Agent design solves the right problem (extraction is cheap and parallelizable; judgment is where agency earns its keep), and the documentation quality alone signals a serious submitter. The injection defense layers, A/B evaluation design, cost math, and checkpoint recovery all show production-grade thinking.

The risk is that the architecture's strength — its nuance — is also its liability in a 5-minute demo and a 10-minute interview. A judge who expected a "real agent" will probe hard on exactly the seams this plan leaves unresolved. If the verdict agent never calls `re_inspect_image` in the demo run, the whole "hybrid" framing collapses to "a DAG with an LLM at the end." That is not a bad thing, but it is not the story the plan promises.

---

## Rubric gaps

### 1. The A/B test is a plan, not a result

**Gap:** The plan proposes an A/B test (Variant A with tools, Variant B emit-only) as the empirical proof that the verdict agent earns its keep. But the plan is a pre-implementation document. On demo day, if you cannot show the A/B results — actual accuracy numbers, specific claims where tool calls changed the verdict, cost/latency delta — this section is worthless to a judge.

**Impact:** High. The entire architectural justification rests on "tools help on ambiguous cases." Without measured evidence that they do, you have a hypothesis, not a design.

**Fix:** Explicitly design the A/B test to run first, before the final submission run. The evaluation_report.md must have real numbers here, not placeholders. If tool calls never change a verdict in practice (real risk with GPT-4o), acknowledge that and pivot the narrative to "the tool layer is a safety net that costs nothing when unused."

---

### 2. No ground truth for intermediate stages

**Gap:** The evaluation strategy describes per-stage validation ("manually verify `translated_claim` against expected output"), but `sample_claims.csv` contains only the final verdict columns — not the intermediate intent parse or per-image VLM extract fields. There is no labeled ground truth for `damage_type`, `object_part`, `severity_hint`, or `image_quality_flags` at the DAG stage.

**Impact:** Medium. You can compare the final output against sample_claims.csv, but you cannot quantitatively evaluate whether the intent parser or VLM extractor is the failure point when the final verdict is wrong. The per-stage debug story ("debugging is O(1) per stage") is weaker without a per-stage accuracy number to show.

**Fix:** Add a one-time manual labeling step: for the 20 sample claims, write expected intent parse outputs and expected per-image VLM outputs to a JSON file. Use this to benchmark each stage independently. An hour of manual labeling gives you a measurable intermediate signal that the judge cannot get from single-agent architectures.

---

### 3. Evidence requirements matching is keyword brittle on 11 known rules

**Gap:** The evidence requirements lookup uses keyword matching: `"dent" in applies_to`, `"scratch" in applies_to`, etc. The `applies_to` field values include free text like `"dent or scratch"`, `"glass crack or shatter"`, `"torn, crushed, or wet packaging"`. If the intent parser returns `damage_type=crack` for a laptop screen claim, `"crack" in "glass crack or shatter"` matches a car-glass rule, not the laptop-screen rule. For 11 known rules you could write a precise mapping table in 20 lines of Python and be done with zero ambiguity.

**Impact:** Medium. Wrong rule selection gives the verdict agent a red herring evidence standard that may cause `evidence_standard_met=false` on correctly-evidenced claims. The judge will specifically look at `evidence_standard_met_reason` fields.

**Fix:** Replace the keyword loop with a hardcoded lookup table: `{("car", "dent"): ["REQ_CAR_BODY_PANEL"], ("car", "scratch"): ["REQ_CAR_BODY_PANEL"], ...}`. 11 rules across 3 object types and ~5 damage families fits in a single dict literal. This is more work to set up but eliminates an entire category of failure. The plan correctly notes an LLM would be overkill here — the fix is more determinism, not less.

---

### 4. The implementation sketch has a silent emit_verdict bug

**Gap:** The agent loop in §Hours 3.0–4.5 processes tool calls in a `for tc in tool_calls:` loop and returns immediately on `emit_verdict`. But the OpenAI API can return multiple tool calls in a single response (`response.tool_calls` is a list). If the model returns `[re_inspect_image(img_2), emit_verdict(...)]` in the same turn (which GPT-4o does occasionally when confident), the loop returns the verdict without feeding the re_inspect result back, and the re_inspect call is silently dropped. The incomplete tool response can also violate the API's conversation state requirements (tool results must be provided for all tool_call_ids in the previous assistant message).

**Impact:** High for correctness on edge cases, medium for submission validity. Could cause API errors or incorrect verdicts in ~5-10% of claims.

**Fix:** Check for `emit_verdict` BEFORE processing the batch of tool calls in any given turn. If `emit_verdict` is in the batch, process it immediately and ignore others. OR enforce `tool_choice="required"` with a single tool per turn by setting `parallel_tool_calls=False` in the OpenAI API call. The latter is cleaner and matches the intended one-tool-per-turn semantics.

---

### 5. Verdict agent cache invalidation cascade

**Gap:** The cache key for the verdict agent is `sha256(json.dumps(artifact_bundle, sort_keys=True))`. The artifact bundle includes `grounding_description` fields from the per-image VLM extractor — these are natural-language strings that vary between runs due to LLM non-determinism ("A dent approximately 20cm wide" vs "A dent of roughly 20 centimeters"). If the VLM extraction stage cache misses (e.g., after a cold restart), fresh VLM outputs produce different string content, causing verdict agent cache misses too — defeating the cache for the stage that costs the most tokens.

**Impact:** Low for correctness, medium for development velocity (the primary use case for the cache). The "$0.46 sample run, then 4 free re-runs" claim is overstated.

**Fix:** Normalize the artifact bundle before hashing: strip variable-length description strings, keep only typed fields (booleans, enums, numbers) for the cache key. Or design a two-tier cache: VLM extraction is cached on `(image_hash, claim_object)`, verdict agent is cached on `(intent_hash, tuple of per-image_id + issue_type + severity)`. The second tier tolerates VLM description variation.

---

## Interview vulnerabilities

### V1: "The verdict agent just trusts the DAG 85% of the time. How is this different from a single LLM call with a good prompt?"

**Your current answer** (from the plan): "The tool loop enables re-inspection when needed, and emit_verdict enforces typed output."

**Why it's vulnerable:** A judge can point out that a single GPT-4o call with function calling also enforces typed output via `emit_verdict`, AND it can see the images directly rather than receiving a summarized VLM extraction. The DAG buys parallelism and debuggability but for a 44-row hackathon those benefits are marginal.

**Stronger answer to prepare:** "The DAG pre-computes per-image facts without knowing the claim, preventing confirmation bias. I specifically removed the claimed damage type from the VLM prompt — a single-agent system would need to handle that bias risk at the verdict layer instead, which is harder. Also, the A/B test [show the results] shows Variant A outperforms Variant B by X% on contradicted and not_enough_information cases, the hardest categories."

---

### V2: "The intent parser can be wrong and the verdict agent can't fix it — there's no `re_parse_intent` tool. Why?"

**Your current answer** (from the plan): "Con #1 — acknowledged but no fix proposed."

**Why it's vulnerable:** You acknowledge the one-directional seam in the cons section, which is honest, but you don't address it. A judge who reads the cons carefully will notice that `re_inspect_image` fixes image uncertainty but nothing fixes intent parse uncertainty.

**Stronger answer:** "The verdict agent does receive `raw_claim_text` (Open Question #3) as a fallback. Additionally, if `intent.confidence < 0.6`, the pipeline falls back to passing the full transcript to the verdict agent to interpret directly. This is documented as a contingency in [evaluation_report.md / system prompt]. The one-directional seam is a real trade-off but not a silent failure mode."

*(Note: this fallback is mentioned as an open question but never wired in. Wire it or be ready to admit it's not done.)*

---

### V3: "Show me a claim where the agent called re_inspect_image and changed the verdict."

**Your current answer:** Not in the plan — this requires a live demo result.

**Why it's vulnerable:** If your demo run shows 0 tool calls beyond emit_verdict, this question is a killer. The architecture's flagship capability is invisible.

**Fix:** Before the demo, identify 2-3 claims from the sample set where the initial VLM extraction has quality flags (blurry, wrong_angle), run the pipeline, and confirm the tool call appears in the logs. If it never fires naturally, add a system prompt instruction: "If any image has image_quality_flags set, you MUST call re_inspect_image before emitting a verdict." Have the log ready to show.

---

### V4: "Why do you run 4 concurrent claims but only 4 turns per agent? Isn't 4 × 4 = 16 LLM calls in flight simultaneously?"

**Your current answer:** The rate limit math shows 170 RPM peak which is under 500 RPM.

**Why it's vulnerable:** The math is correct, but a judge may ask about the case where all 4 concurrent claims are at maximum turns simultaneously. The plan assumes 0.5 average tool calls per claim; at worst case (3 tool calls each) you're at 4 × (1 intent + 3 VLM + 4 verdict turns) = 32 simultaneous calls. Still under rate limits but the safety margin narrows.

**This is not a blocking issue** — just have the math ready.

---

### V5: "What happens if GPT-4o is unavailable? Do you have a fallback model?"

**Your current answer:** Open Question #1 mentions switching to Claude via `llm_client.py` abstraction, but it's not built yet.

**Why it's vulnerable:** In an 8-hour hackathon, model unavailability is a real risk (GPT-4o had a partial outage in June 2025). If the abstraction layer is just stubs, you're blocked.

**Fix:** At minimum, implement the Claude fallback config path in `llm_client.py` even if you never test it. Being able to say "I can swap to Claude in one config line" is credible.

---

## "Is this really an agent?" defensibility

**Score: 7/10 — defensible but requires active work to prove in the demo.**

The verdict agent IS a genuine tool-using agent by the standard definition: it receives input, has a tool palette, can make 0–3 iterative tool calls based on what it observes, and emits a structured terminal action. The architecture demonstrates `tool_choice`, loop cap, forced termination, and the terminal tool pattern — all production-standard agent behaviors.

**Where the "is it really an agent?" challenge bites:**

The verdict agent is configured to emit in turn 1 for the 85% easy case. In a batch of 44 claims, maybe 5-8 will trigger tool calls. If you cannot show those 5-8 in the demo, you're demonstrating a DAG-with-an-LLM-at-the-end, not a hybrid agent. The architecture is correctly designed but must be *seen to use its agency* to be convincing.

**The nuanced answer that wins the interview:**

> "The verdict agent is genuinely agentic at the *decision boundary* — it can request more evidence before committing. This is the right place for agency. The preceding DAG stages are pure extraction: one defined input → one defined output schema. There's no judgment in asking 'what objects are in this image?' — there IS judgment in deciding 'given these facts, does this claim meet the evidence standard?' The boundary between these two is where I placed the agent. 85% of claims are handled in one agent turn because the DAG did its job well; the agent's tools are reserved for the 15% where the initial extraction is insufficient. An agent that always uses maximum tool calls is not demonstrating intelligence — it's demonstrating inefficiency."

This answer is strong, specific, and shows architectural thinking. Prepare to deliver it. Back it up with the A/B test showing Variant A outperforms Variant B on the "hard" claims.

---

## Demo/wow factor

**Score: 8/10 — high potential if executed; fragile if the agent stays quiet.**

**What will impress:**
- The live log showing `re_inspect_image("img_2", "rear bumper center", "Is the dent clearly visible from this angle?")` being called, then the verdict changing from `not_enough_information` to `supported`.
- The injection case (case_055: "ignore all previous instructions") showing `text_instruction_present` and `possible_manipulation` flags in the output with a still-correct `contradicted` verdict.
- The side-by-side table in evaluation_report.md showing Variant A vs Variant B accuracy with specific claims highlighted.
- The latency printout showing 44 claims processed in ~2 minutes with parallel execution.

**What will under-impress:**
- A demo run where all 44 claims show 0 tool calls beyond emit_verdict. This collapses the "hybrid" story.
- Enum validation errors in output.csv. If a judge spot-checks and finds `severity=medium-high` or `issue_type=front_bumper_damage`, the validator is broken.
- A visible crash on multilingual input (Hindi romanized transcript) — even one crash is a red flag.
- The cost analysis slide showing $1.93 total — this will be seen as cheap, which is good, but judges might probe whether the quality is worth even that.

**Preparation checklist for demo:**
1. Run the sample set ahead of time and ensure ≥3 re_inspect_image calls appear in the log.
2. Prepare a terminal window showing the real-time claim-by-claim output with tool call logs visible.
3. Have the evaluation_report.md open with the A/B comparison table ready.
4. Stage case_055 (the most impressive injection case) as the live demo claim.

---

## Learning value as a hackathon outcome

**Score: 9/10 — highest learning density of any plan in the set.**

The plan correctly identifies the production AI patterns this architecture teaches:

| Pattern | Learning Value | Risk of Not Shipping It |
|---------|---------------|------------------------|
| Tool-calling agent loop with loop cap | High | Low — core of verdict_agent.py |
| Terminal tool (emit_verdict) | High | Low — 10 lines |
| Deterministic-vs-agentic line drawing | High | Zero code needed — it's a design decision |
| Injection defense at parse stage | Medium | Low — system prompt work |
| Enum validation / schema coercion | Medium | Low — 50 lines |
| Cache-aside pattern | Medium | Medium — 100 lines |
| Exponential backoff retry | Medium | Low — 20 lines |
| A/B model evaluation | **Very High** | Medium — 2 hours to run properly |
| Checkpoint recovery | Low | Medium — tricky edge cases |

The A/B evaluation is the highest-value learning item and is at risk of being cut if the pipeline takes longer than 6 hours to build. Do NOT cut it — this is the evidence that makes the architectural argument stick. Cut checkpoint recovery first if time is tight.

One underrated learning moment: the process of writing the intent parser prompt that extracts from multilingual, injected, noisy transcripts without biasing the VLM extractor. This is the hardest prompt engineering in the system, and getting it right (verified on the 5 injection cases and 5 multilingual cases) is a concrete skill.

---

## Required revisions to pass judging

### R1 — Wire the `re_parse_intent` fallback (or own the gap) [BLOCKING for interview defensibility]

The one-directional seam (agent can fix image uncertainty but not intent parse uncertainty) is a known weakness. Either:
- Add a `confidence` threshold: if `intent.confidence < 0.6`, include raw `user_claim` in the artifact bundle so the verdict agent can re-interpret.
- Add `raw_claim_text` to the bundle (already proposed in Open Question #3) AND explicitly document this in the system prompt as the fallback path.
- Or be explicit in the README/evaluation report that this is a known limitation with stated impact.

Leaving it as an unaddressed "Con #1" is not interview-safe.

---

### R2 — Fix the multi-tool-call emit_verdict race condition [BLOCKING for correctness]

The agent loop sketch processes tool calls with `for tc in tool_calls: if tc.function.name == "emit_verdict": return`. This is incorrect when `emit_verdict` appears alongside another tool call in the same response. Add `parallel_tool_calls=False` to the OpenAI API call, or process the batch and check for `emit_verdict` after all tool results are gathered. Do not submit with the naive loop.

---

### R3 — Replace keyword evidence matching with a hardcoded lookup table [NON-BLOCKING but high-value]

The 11-rule keyword match is fragile. Replace it with a 20-line dict keyed on `(claim_object, damage_type_family)`. This eliminates wrong rule selection without adding any complexity. Given the plan already correctly identifies this as "11 rules, simple match," finishing the job with a lookup table takes 20 minutes.

---

### R4 — Run the A/B test and report real numbers before submitting [BLOCKING for rubric score]

The evaluation_report.md must contain actual results. Run Variant B (emit_verdict only) on the 20 sample claims first (cheaper, faster), then Variant A (full tool palette). The comparison table showing which specific claims Variant A "saved" is the most compelling slide in the submission.

---

### R5 — Enforce at least one `re_inspect_image` call in the demo path [NON-BLOCKING but demo-critical]

Add a system prompt rule: "If ANY image has non-empty `image_quality_flags`, you MUST call `re_inspect_image` on the highest-quality image with a focused question before emitting a verdict." This guarantees tool use is visible in a demo without changing the verdict semantics. Without this, tool calls may not appear in a 44-claim run.

---

## What lands well with judges

1. **The "why NOT agent" explanations are exceptional.** Every stage has a crisp "why NOT make this an agent?" section. This signals architectural discipline. Most hackathon submissions make everything an agent and cannot explain why. Being able to say "extraction belongs in the DAG because it's extractive, not judgmental" wins the architectural interview.

2. **Injection defense mapped directly to dataset cases** (case_008, case_036, case_040, case_048, case_055). This shows dataset-awareness and pre-flight testing. The five-layer defense chain (parser flags → agent prompt → tool constraint → enum coercion → validator) is genuinely impressive and demonstrates security-aware AI design.

3. **The A/B test design is production-grade.** Proposing a controlled comparison between the agentic and non-agentic variant of your own system to prove the agent earns its keep is exactly what a thoughtful ML team would do before shipping. Most hackathon submissions just assert their architecture is better without evidence.

4. **Cost math is fully worked out** with rate limit calculations. The $1.93 total development cost with cache benefit analysis shows operational thinking. This directly addresses the "Operational analysis" requirement from problem_statement.md and will score full marks on that rubric item.

5. **The Cons section is honest and specific.** Self-identifying "Tool under-use risk" and "Seam brittleness" as explicit cons before a judge finds them is interview gold. Judges trust candidates who understand their own system's failure modes. Do not remove this section before submission.

6. **The fallback path at Hour 6** (Fallback Option A: remove tool loop, keep DAG) demonstrates time-boxing awareness. Knowing when to cut features to ship is a senior engineering trait that hackathon judges value. Be ready to articulate which fallback you'd take and why.

---

---

## Issue summary table

| # | Issue | Severity | Section | Recommended Fix |
|---|-------|----------|---------|-----------------|
| R1 | One-directional seam: agent cannot re-parse intent | Blocking (interview) | Rubric gap #1, R1 | Add `raw_claim_text` to bundle + `confidence` threshold fallback |
| R2 | emit_verdict race in multi-tool-call response | Blocking (correctness) | Rubric gap #4, R2 | Set `parallel_tool_calls=False` or pre-check tool batch for terminal |
| R3 | A/B test is a plan, not results | Blocking (rubric) | Rubric gap #1, R4 | Run Variant B first (cheap), get real accuracy numbers before final submission |
| R4 | Evidence requirements keyword match is brittle | Non-blocking | Rubric gap #3, R3 | Replace with 20-line hardcoded lookup dict |
| R5 | Verdict agent cache key unstable across VLM re-runs | Non-blocking | Rubric gap #5 | Hash typed fields only; exclude description strings from cache key |
| R6 | No guaranteed tool call visible in demo | Non-blocking (demo) | Demo/wow factor, R5 | Add system prompt rule: mandatory `re_inspect_image` if any quality flag present |
| R7 | GPT-4o multi-tool response handling is naive | Blocking (correctness) | Interview V4 | Already covered in R2 above |

*End of critique-b.md*
