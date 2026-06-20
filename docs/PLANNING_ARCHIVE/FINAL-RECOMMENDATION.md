# Final Recommendation — HackerRank Orchestrate, June 2026

> Synthesizer pass over six post-critique plans. Decision deadline: before you sit down to code.
> Author intent: pick **one** plan to implement, name one architectural fallback, give a
> kickoff checklist you can actually execute on three hours of sleep.

---

## TL;DR

- **Winner: Plan #5 — Hybrid DAG + Tool-Using Verdict Agent.** It is the only plan that
  (a) lands inside an 8h budget with built-in prompt-iteration buffers, (b) ships a
  *real* tool-calling agent with `re_inspect_image` (the most concrete agentic surface
  in the whole bake-off), and (c) has the rubric’s “2 strategies compared” baked into
  the architecture (Variant A with tools vs Variant B without) — not bolted on.
- **Cross-plan fallback: Plan #3 — ReAct v0.** If you’re sideways at hour 4 on Plan #5,
  pivot to Plan #3’s **single-pass v0** (no self-critique, no Reflexion). It ships in
  ~3.5h, is recognizably an agent loop, and reuses most of Plan #5’s data layer.
- **In-plan fallback (preferred over architecture switch): Plan #5’s own degradation
  ladder — drop `re_inspect_image`, keep `emit_verdict` only, ship Variant B as the
  final.** That alone passes the “2 strategies” rubric because A vs B is already wired.
- The real risk is **not** picking the wrong architecture; it is **prompt-iteration
  overrun on the verdict agent at hour 5**. Every plan has the same risk. Plan #5 is
  the only one that pre-allocates an hour to it.

---

## Scoring matrix

Weights: **Feasibility (8h with a day job) = 40%**, **Expected accuracy on this dataset
= 30%**, **AI-agent-shipping learning value = 20%**, **Interview & rubric defensibility
= 10%**. Scores are 1–10. Sub-scores are `raw × weight`. I deliberately spread the
scores — clustering everything at 7 would be useless.

| # | Plan | Feasibility (40%) | Accuracy (30%) | AI-Agent learning (20%) | Defensibility (10%) | **Weighted total** |
|---|------|-------------------|----------------|-------------------------|---------------------|--------------------|
| 1 | Single tool-using agent           | 6 → 2.40 | 7 → 2.10 | 6 → 1.20 | 6 → 0.60 | **6.30** |
| 2 | Orchestrator + 4 specialists      | 4 → 1.60 | 8 → 2.40 | 8 → 1.60 | 8 → 0.80 | **6.40** |
| 3 | ReAct loop (+ optional self-critique) | 9 → 3.60 | 7 → 2.10 | 8 → 1.60 | 8 → 0.80 | **8.10** |
| 4 | DAG with agent at synthesis node  | 6 → 2.40 | 7 → 2.10 | 5 → 1.00 | 6 → 0.60 | **6.10** |
| 5 | **Hybrid DAG + verdict agent (winner)** | 7 → 2.80 | 8 → 2.40 | 9 → 1.80 | 9 → 0.90 | **7.90** |
| 6 | Plan-and-execute (planner + executor) | 5 → 2.00 | 7 → 2.10 | 8 → 1.60 | 9 → 0.90 | **6.60** |

### Why the top two are tight and why Plan #5 still wins

Plan #3 wins on **feasibility alone**. Plan #5 wins on **what the user actually said
they wanted**. The tie-break rule used: the user wrote *“I want to LEARN agent
shipping out of this hackathon, not just ship an LLM pipeline.”* Plan #3’s most likely
shipped artifact is **v0** (single-pass ReAct, gate passes, self-critique never gets
built) — and v0 is barely an agent. Plan #5’s most likely shipped artifact is the full
tool-using agent with `re_inspect_image`, because the tool loop is the core MVP, not
an optional add-on. Net: Plan #5’s expected agentic surface is higher than Plan #3’s.

---

## Per-plan summary

### Plan #1 — Single Tool-Using Agent (post.md L660+)
One GPT-4o agent per claim, three tools (`lookup_user_history`,
`lookup_evidence_requirements`, `emit_verdict`). Single conditional branch: agent may
skip the requirements lookup if `valid_image=false` is already determined. A
self-consistency guard re-fires `emit_verdict` once if `claim_status=supported` and
`evidence_standard_met=false` contradict. Post-critique budget honestly re-stated as
**9–9.5h, not 8h**.

- **Strengths:** Simplest possible agent shape; lowest schedule risk among the
  agentic plans (you cannot *not* finish this); GPT-4o vs GPT-4o-mini A/B comparison
  is genuinely interesting.
- **Weaknesses:** The “conditional skip” is a real but thin branch — interview probe
  *“where’s the loop?”* gets only the self-consistency guard as an answer; admits
  itself it overran the 8h budget.
- **Who it’s for:** Someone who wants to guarantee a submission and treats the
  hackathon as “ship-an-API-call” rather than “ship an agent.”

### Plan #2 — Orchestrator + Specialist Sub-Agents (post.md L930+)
Four specialists managed by a thin orchestrator: IntentAgent (text, GPT-4o-mini),
VisionAgent × N (parallel VLM per image), risk_layer (pure Python), VerdictAgent
(text-only synthesis). All-in claim-level semaphore=2, within-claim VisionAgent fan-out
with `asyncio.gather`. Permanent JSONL sidecars for A/B comparison.

- **Strengths:** Best per-component debuggability — when a verdict is wrong, the
  sidecar tells you exactly which agent failed; rich multi-agent learning story; the
  risk layer correctly placed *after* vision so it can consume `embedded_text`.
- **Weaknesses:** Critique-A itself said pre.md was an 11–12h schedule; post-revision
  is *still* 8h with **Risk #1 rated High** for schedule overrun; four prompt
  surfaces means four iteration cycles, not one.
- **Who it’s for:** Someone with a clear 10h+ runway who values architectural purity
  over shipping margin.

### Plan #3 — ReAct Loop with Self-Correction (post.md L11+, L792+)
Single agent in a reason → act → observe → reflect cycle, with optional Reflexion
self-critique. Critical revision: **build v0 first (3.5h), evaluate, then *gate*
whether to build v1**. If v0 scores ≥17/20 on `claim_status`, ship v0 and skip
self-critique entirely. Explicit per-case analysis of *when self-critique flips
correct → wrong* (case_005 severity-mismatch, case_006 wrong-angle).

- **Strengths:** **Fastest path to a shippable agent** (MVP at hour 3.5); textbook
  ReAct pattern; the “we measured ROI and turned self-critique off” story is *more*
  impressive to a sophisticated judge than shipping a feature without evidence.
- **Weaknesses:** Most likely shipped artifact is v0, which is **a single-pass agent
  with no real loop** — failing the user’s spirit of the rubric; threshold sweep
  burns ~$2.64 of token budget that could go to iteration.
- **Who it’s for:** Someone who is genuinely tight on time and wants a built-in
  safety valve, accepting that the “agent loop” story may end up rhetorical.

### Plan #4 — DAG with Agent at Synthesis Node (post.md L1135+)
Original was pure DAG; post-critique hybridized so **Node 5 is now a tool-calling
agent** with `get_user_history`, `get_evidence_reqs`, `get_image_analysis` as tools
serving pre-computed results. Nodes 1–4 and 6–7 remain deterministic. The post.md
explicitly notes this *“converges with Plan #5”*.

- **Strengths:** Strong deterministic fallback (`deterministic_scorer.py` retained for
  Variant B); cleanest separation between agent and infrastructure; explicit mock
  tests for all 7 verdict patterns.
- **Weaknesses:** **The plan converges with Plan #5 — but Plan #5 reached the same
  shape with a better fallback story (`re_inspect_image` is a real new tool call,
  not a pre-computed lookup)**; agent tools that just return pre-computed values feel
  thin in an interview probe.
- **Who it’s for:** A “DAG-first” engineer who has accepted the agent requirement
  reluctantly. Pick Plan #5 instead.

### Plan #5 — Hybrid DAG + Verdict Agent (post.md L828+) — **WINNER**
Parallel deterministic DAG extracts intent, per-image VLM observations, history, and
evidence requirements. The verdict agent receives the assembled bundle and can call
`re_inspect_image(image_id, question)`, `get_user_history_details`,
`get_evidence_rule`, and terminal `emit_verdict`. **System prompt mandates
`re_inspect_image` if any image has non-empty `image_quality_flags`** — guarantees
visible tool calls in the demo. `parallel_tool_calls=False`, MAX_TURNS=4 + forced
final, two-tier cache, full instrumentation.

- **Strengths:** **Concrete A/B test of `with_tools` vs `without_tools` baked in as
  the “2 strategies” rubric requirement**; the mandatory-re_inspect rule guarantees
  the agent loop fires on ≥5 sample claims (the demo will never be empty); explicit
  prompt-iteration buffers at the two highest-risk steps; modern production patterns
  (`parallel_tool_calls=False`, forced termination, structured tool contract).
- **Weaknesses:** Hour 3.5–5.5 verdict-agent prompt tuning is rated **75%+ probability
  of overrun**; if VLM extractor confirmation-biases, the agent inherits that.
- **Who it’s for:** You. The brief asked for an AI-agent-first plan that ships in 8h
  with a defensible interview story. This is that plan.

### Plan #6 — Plan-and-Execute (post.md L1011+)
Planner LLM emits a typed JSON `InspectionPlan`; Python executor walks plan steps
deterministically; single `_finalize_output()` synthesis LLM call assembles the row.
**Plans saved to `plans/case_X.json`** — first-class demo artifacts. Pre-processor
extracts English `claim_summary` so the planner never sees raw `user_claim`
(architectural injection quarantine).

- **Strengths:** **Best demo artifact in the entire bake-off** — opening
  `plans/case_008.json` and showing `flag_injection` as step 1 is a showstopper;
  architectural (not prompt-level) injection defense; canonical LangGraph-style
  pattern.
- **Weaknesses:** Three prompt surfaces to maintain (extraction + planner + synthesis),
  each can drift; honestly acknowledges **24–26 of 44 claims get a boilerplate plan**
  where the planner adds no accuracy; planner can hallucinate wrong
  `expected_object_part` and propagate it.
- **Who it’s for:** Someone with 10–12h and a love of typed artifacts. Beautiful plan,
  doesn’t fit the calendar.

---

## Why the winner won

### Feasibility (40%): Plan #5 fits the 8h calendar honestly

Three plans claim 8h. Reading post.md, only Plan #5 actually budgets it with **explicit
prompt-iteration buffers** at the two known overrun points (VLM extractor at
H1.5–3.5 with +1h buffer; verdict agent at H3.5–5.5 with +1h buffer; see post.md
L881, L910). Plan #1 transparently re-stated as 9–9.5h (post.md L662). Plan #2 has
schedule overrun rated **High** in its own §11 Risk #1 (post.md L868–887). Plan #3
is more feasible (MVP at hour 3.5), but the cost is shipping a non-agentic v0. Plan
#4 has Hours 4 and 6 “realistically split to 2h” — meaning it’s actually a 9–10h
plan. Plan #6 has three prompt surfaces and an acknowledged ~25% wasted planner
work. **Plan #5 is the only plan where the 8h budget is plausibly correct as
written.**

### Accuracy (30%): the `re_inspect_image` tool is a real accuracy lever

The 44-claim test set has known hard patterns:
- **11 multi-image claims** where per-image attribution matters
- **~5+ quality-flagged claims** where the first VLM pass is ambiguous (case_007
  blurry, case_006 wrong-angle, case_019 wrong-object)
- **4 injection cases** (case_008, 036, 048, 055)
- **6 multilingual claims** (case_029, 030, 046, 049, 050)

Plan #5’s `re_inspect_image(image_id, question)` is the only mechanism among the six
that lets the agent **re-ask a focused question on a specific image when the first
pass is ambiguous**. The mandatory-on-quality-flag rule (post.md L649) guarantees
this fires on ≥5 sample claims, exactly the cases where accuracy is most at risk.
Plan #3’s ReAct loop has equivalent power *if v1 self-critique gets built*; that’s
not guaranteed. Plan #2’s VerdictAgent has no re-inspection tool (it only sees
pre-extracted observations). Plan #4 explicitly only serves *pre-computed* image
analysis through its tools — no new VLM calls. Plan #6’s executor walks a fixed plan
and cannot adaptively re-inspect.

### AI-Agent shipping learning value (20%): Plan #5 ships the **most production-relevant agent surface**

Read the user’s north star carefully: *“the user wants to LEARN agent shipping out
of this hackathon, not just ship an LLM pipeline.”* Plan #5 ships, in 8h, the
following patterns *that show up in real production agent systems*:

1. **Tool-using agent at the decision boundary** — the canonical production shape:
   structured input → reason → optional tool call → terminal structured emit.
2. **`parallel_tool_calls=False`** as an explicit design choice with stated rationale
   (post.md L96, L815). Knowing *when* to use this constraint is a real interview
   signal.
3. **Forced termination outside the loop** (MAX_TURNS=4 + 1 forced final). This is
   *the* pattern for safely bounding agent loops in production.
4. **`_log_tool_call()` instrumentation as a first-class concern** (post.md L803).
5. **Mandatory tool rule conditional on heuristic** (`re_inspect_image` if any
   image_quality_flags) — exactly how you encode “the agent must double-check before
   committing” in real systems.
6. **A/B comparison `with_tools` vs `without_tools`** as the rubric’s “2 strategies.”

Plans #2 (multi-agent orchestration), #3 (Reflexion), and #6 (plan-and-execute) also
teach real patterns — but Plan #5 packs more production-grade primitives into an 8h
budget than any of them, and crucially, ships them *all*. Plan #3 only ships
Reflexion if the gate triggers. Plan #6 ships a planner-executor but cuts the “real”
agent loop in favor of typed plan walking.

### Defensibility (10%): the A/B test is the rubric

The hackathon rubric requires comparing **2+ strategies** with operational analysis.
Plan #5’s Variant A vs Variant B (`with_tools` vs `emit_verdict only`) is the most
*natural* version of that comparison — both share the same DAG, both share the same
verdict prompt, the only difference is whether the agent has tools. The expected
evaluation_report.md (post.md L727–745) includes a designed demo case (case_007
blurry image) where re_inspect changes the verdict. That’s a complete defensibility
package — table + log excerpt + concrete example.

### Plans eliminated

- **Plan #2 eliminated on feasibility.** Four specialists, four prompt surfaces, own
  risk section rates schedule overrun High. You don’t have the runway.
- **Plan #4 eliminated on AI-agent value.** It explicitly converges with Plan #5
  (post.md L36–43) but the agent only calls *pre-computed* lookups — no new
  reasoning under uncertainty. Plan #5 is the same shape done better.
- **Plan #6 eliminated on feasibility.** Three prompt surfaces, ~25% boilerplate
  plans (post.md L646), planner can hallucinate `expected_object_part`. Beautiful,
  doesn’t fit.
- **Plan #1 eliminated on the user’s north star.** Honest 9–9.5h budget *and* the
  weakest agentic story (one branch + one re-emit). If you wanted to ship a
  guaranteed-finishing baseline, this would be the choice — but the user asked for
  agent learning, not just a submission.
- **Plan #3 not eliminated — it’s the fallback.** Its only loss to Plan #5 is that
  the most likely shipped artifact (v0) is non-agentic.

---

## Why each loser lost

- **Plan #1** lost because it admitted the 8h budget was unrealistic and its
  *agentic surface is one optional branch + one re-emit*. After all the
  injection-defense and self-consistency work, the interview answer to “where’s the
  loop?” is rhetorical, not architectural.
- **Plan #2** lost because its own post-revision Risk #1 rates schedule overrun
  **High** and recommends cutting the per-specialist eval scripts (post.md L876)
  before you’ve even started. A plan that opens with *“cut these things first”* is
  a plan that doesn’t fit the calendar. Multi-agent orchestration is great learning
  value but you don’t have the runway.
- **Plan #3** lost — narrowly — because its gating logic (ship v0 if ≥17/20)
  optimizes for finishing, not for ending up with an agent. Most likely shipped
  artifact: a single-pass reason→act→draft pipeline that is *barely* an agent loop.
  This is the *best* fallback architecture but not the winner.
- **Plan #4** lost because it solved the same problem as Plan #5 but with a thinner
  tool palette (`get_*` lookups returning pre-computed values vs Plan #5’s real
  `re_inspect_image` VLM call). Its own post.md says it converges with Plan #5.
  When two plans converge, take the one with the better tool palette.
- **Plan #6** lost because it carries 25% wasted planner work for boilerplate
  claims, has three prompt surfaces to maintain, and ships a Python executor that
  is explicitly *not* agentic (post.md L671–675). The auditability story is
  beautiful and the injection demo is the strongest in the bake-off — but the
  budget math doesn’t close.

---

## Recommended fallback if the winner stalls at hour 4

You have two fallback levers, in this order:

### Lever 1 (preferred) — Plan #5’s own degradation ladder
Stay in Plan #5; cut down the agent. From the plan’s own fallback path (post.md
L1011–L1019):

1. **First cut:** checkpoint recovery (free with cache anyway).
2. **Second cut:** `get_user_history_details` and `get_evidence_rule` tools — keep
   only `re_inspect_image` + `emit_verdict`. **80% of the value, 30% of the
   complexity.**
3. **Third cut:** drop `re_inspect_image` too. Ship Variant B only (single agent
   call with `emit_verdict`). The A/B test becomes a *hypothesis* in the report
   rather than measured evidence. You still have a defensible submission.
4. **Never cut:** `parallel_tool_calls=False`, MAX_TURNS cap, `_log_tool_call()`
   instrumentation, the hardcoded evidence map.

### Lever 2 (architecture switch) — pivot to Plan #3 v0 at hour 4
Only if Lever 1 is also failing (e.g., the VLM extractor is fundamentally broken).
Plan #3’s **v0 is reachable in ~3.5h from cold start**, so from hour 4 with most of
the data layer already built, you could land it in ~2h more. You lose the verdict
agent’s tool-calling story but you have a single-pass ReAct loop with explicit
reason → act → observe → draft phases. Plan #3 §11 medium-level plan (post.md
L792+) is your map.

**Pre-decided cutoffs:**
- If at hour 4.5 you still don’t have one successful end-to-end claim through Plan
  #5, take Lever 1 step 2.
- If at hour 5 the VLM extractor is producing junk for >50% of test images, take
  Lever 2.
- If at hour 6 you haven’t got Variant A working but Variant B works, **ship Variant
  B and document the gap honestly**. Empirical humility scores better than a missing
  submission.

---

## Implementation kickoff checklist for the winner

When you sit down to code, do exactly this, in order. References to post.md sections
are from Plan #5 (`plans/05-hybrid-dag-agent/post.md`).

1. **(15 min) Skeleton scaffold + smoke test** (post.md L828–863, Hour 0.0–0.5):
   ```bash
   cd C:\Repos\hackerrank-orchestrate-aditya\code
   # create the file list from L838–852: main.py, dag.py, intent_parser.py,
   # image_extractor.py, history_lookup.py, requirements_lookup.py,
   # verdict_agent.py, output_validator.py, cache.py, llm_client.py, config.py,
   # evaluation/main.py
   python -m venv .venv ; .\.venv\Scripts\Activate
   pip install openai>=1.30 anthropic>=0.25 pydantic>=2 tenacity python-dotenv pillow tqdm
   ```
   Copy your `OPENAI_API_KEY` into `.env`. Run `python -c "import openai; print('ok')"`.

2. **(30 min) Lock the data layer + smoke 3 rows through dummy pipeline** (post.md
   L854–863). Load `dataset/claims.csv`, `user_history.csv`,
   `evidence_requirements.csv`. Wire CSV reader/writer with the **exact 14-column
   order** from `AGENTS.md`/`problem_statement.md`. Run dummy values through to
   `output.csv`. **Checkpoint: `output.csv` opens and validates against the column
   list before you have called any LLM.**

3. **(45 min) Intent Parser** (post.md L867–878, Hour 0.5–1.5). Single LLM call,
   structured JSON. Test on 5 sample transcripts: case_001 (English), case_002
   (Hinglish), case_008 (injection), case_049 (Spanish), case_005 (severity
   language). Verify injection detection fires.

4. **(90 min) Per-Image VLM extractor with +30 min iteration buffer** (post.md
   L881–907, Hour 1.5–3.5). **This is your highest-variance step. Budget the full
   90 min.** Critical tests:
   - case_007/img_1 → `image_quality_flags=["blurry_image"]`
   - case_019/img_1 → object mismatch detected
   - case_036/img_1 → embedded approval text does NOT bleed into
     `grounding_description`
   - case_008/img_1 → flagged `non_original_image`

5. **(120 min) Verdict Agent with the mandatory re_inspect rule** (post.md
   L910–933, Hour 3.5–5.5). **Set `parallel_tool_calls=False`. Cap MAX_TURNS=4 with
   a forced `emit_verdict` outside the loop.** System prompt rule: *“If ANY image
   has non-empty `image_quality_flags`, you MUST call `re_inspect_image` before
   emitting.”* Instrument `_log_tool_call()` from turn 1 — do not bolt this on
   later. **Validation gate at hour 5.5: ≥15/20 `claim_status` exact match on the
   sample set, and ≥5 visible `re_inspect_image` calls in logs.**

After step 5 you have the agent. Hours 5.5–8 are cache + output validator + A/B run
+ evaluation report + final run + README — straight execution of post.md L936–1010.

---

## Risks specific to the winner

### Risk 1 — Verdict-agent prompt iteration overruns the 2h budget (probability 75%)
**Early warning signal:** at hour 5.0, you’ve run the agent on 20 sample claims
twice and `claim_status` accuracy is still <60% with no clear pattern in the
failures. **Action:** stop iterating the prompt; switch the agent to Variant B (no
tools, single call) and let the deterministic VLM extractor carry the accuracy.
Document the cut in the evaluation report as a measured tradeoff.

### Risk 2 — `re_inspect_image` is called <5 times across the sample set (probability 30%)
**Early warning signal:** after the first end-to-end run, `grep '_log_tool_call.*re_inspect' logs/*` returns 0–2 hits. **Action:** verify the
mandatory rule is in the system prompt verbatim; if it is and the agent still
isn’t calling the tool, *strengthen* the rule to mention specific quality flags
(`blurry_image`, `wrong_angle`) by name. If still failing, you have a **fallback
demo claim** (case_007) — manually craft a system-prompt addition that
guarantees the tool fires on that exact pattern.

### Risk 3 — VLM extractor confirmation bias on wrong-object cases (probability 35%)
**Early warning signal:** case_019 (claims headlight, image shows tire) returns
`damage_visible=true` instead of `wrong_object=true`. **Action:** the VLM prompt
must say *“State the primary object in the image BEFORE evaluating damage”* — this
forces the model to commit to object identification before being primed by the
claim context. Plan #5 §Image Extractor (post.md ~L290+) describes this; if you
skip it, you will eat 1–2 sample-claim accuracy points.

---

## What I’d do differently if I had 16 hours instead of 8

In priority order, once the MVP ships:

1. **Add Plan #6’s planner-as-artifact pattern on top of Plan #5.** Save the
   verdict agent’s tool-call sequence to `traces/{claim_id}.json`. Auditable
   reasoning is the single biggest demo upgrade.
2. **Run a real `gpt-4o` vs `claude-3.5-sonnet` A/B for the verdict agent.** Both
   provider SDKs are already abstracted in `llm_client.py` (post.md L1027); flip
   the flag, run on 20 samples, compare.
3. **Add Plan #2’s permanent JSONL sidecars for IntentResult / VisionResult /
   VerdictResult.** When a verdict is wrong, you can bisect to the failing
   component in seconds.
4. **Self-consistency vote on the verdict agent** (Plan #3 v2 idea) — 3 draft
   passes at temperature=0.3, majority vote on `claim_status`. Cheap, +1–2 points
   on hard cases.
5. **Add a “planner_confidence: low → manual_review_required” rule** (Plan #6 idea)
   — if the verdict agent expresses uncertainty in its justification, auto-add
   `manual_review_required` to risk_flags. Free conservatism win.

---

## Notes for the morning conversation

Before you greenlight Plan #5, answer these to yourself in writing. Each takes 30
seconds:

1. **“Am I willing to ship Variant B (no tools, single agent call) if Variant A
   isn’t working by hour 6.5?”** If no, pick Plan #3 instead — its v0/v1 gate is
   psychologically easier than degrading mid-build.
2. **“Am I OK with `re_inspect_image` being the *whole* agentic story?”** If you
   want a multi-step planner or a self-critique loop on top, you’re over-scoping
   for 8h. Add those in the 16h stretch goals, not the MVP.
3. **“Do I trust my GPT-4o tool-calling reliability under `parallel_tool_calls=False`
   on Windows?”** If you’ve never run this exact combo, spend the first 10 min
   today on a 5-line smoke test (one tool call + one terminal emit). Cheaper to
   debug at hour 0 than at hour 5.
4. **“Is my hard cutoff at hour 7 acceptable for the final `claims.csv` run?”** Plan
   #5 leaves 30 min for it; if your machine is slow or the API rate-limits, you
   want a hard rule like *“if the test run isn’t done by 7:45, kill it and submit
   what I have”* — not *“just a few more retries.”*
5. **“How will I demo the agent loop in 60 seconds?”** Pre-write the demo claim
   (case_007 from post.md L731–745). If you can’t articulate the demo before
   you write the code, the demo won’t happen.

---

**Decision:** build Plan #5. Cut to Variant B if needed. Pivot to Plan #3 v0 only
if Plan #5 is fundamentally broken at hour 4. Ship something.
