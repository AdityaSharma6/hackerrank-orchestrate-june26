# R9-T2 — code/README.md — Setup, Run, Architecture, Judge Talking Points

**Requirement:** R9 — Final Test Run + Submission Packaging  
**Status:** Planned  
**Depends on:** R9-T1 (final run complete; know actual runtime + cost numbers)  
**Estimated time:** 30 min

---

## Goal

Extend the existing `code/README.md` stub so that a judge reading it cold can:
1. Set up the environment and run the system in under 10 minutes
2. Understand every significant architectural decision without reading the source
3. Anticipate and answer AI Judge interview questions confidently

The stub already covers architecture overview, file layout, quickstart, provider config, output format, and evaluation. **This task fills in the gaps:** Gemini-specific setup, key decisions section, and judge talking points.

---

## Sections to add / update

### Section: Update provider configuration table

Replace the OpenAI-centric table with the Gemini reality:

| env var | default | meaning |
|---------|---------|---------|
| `PROVIDER` | `gemini` | `gemini`, `openai`, or `mock` |
| `GEMINI_API_KEY` | (required for real runs) | Google AI Studio key — free tier |
| `GEMINI_MODEL` | `gemini-2.5-flash` | Any Gemini vision-capable model |
| `OPENAI_API_KEY` | (optional fallback) | OpenAI auth if PROVIDER=openai |
| `MAX_AGENT_ITERATIONS` | `6` | Tool-call loop budget per claim |
| `CONCURRENCY` | `2` | Parallel claims (keep at 2 for free-tier Gemini) |
| `CACHE_DIR` | `code/.cache` | JSON cache dir (gitignored) |

**Getting a Gemini API key (free):**
1. Go to https://aistudio.google.com/app/apikey
2. Sign in with a Google account
3. Click "Create API key" → copy key
4. Set in `.env`: `GEMINI_API_KEY=AIza...`

### Section: Updated Quickstart

```powershell
# 1. install deps
pip install -r requirements.txt

# 2. configure environment
Copy-Item .env.example .env
# Edit .env and set GEMINI_API_KEY=AIza...

# 3a. DRY RUN — no API calls, validates plumbing and CSV shape
$env:PROVIDER='mock'; python -m code.main

# 3b. FULL RUN — test set (dataset/claims.csv → output.csv)
python -m code.main
# Expected runtime: ~7 min cold, ~30s if cache is warm

# 4. EVAL RUN — labeled sample set (prints accuracy metrics)
python -m code.evaluation.main
```

### Section: Key decisions

```markdown
## Key decisions

**1. Single tool-using agent per claim (not a multi-step pipeline)**  
A single Gemini 2.5 Flash agent call with 4 tools (`re_inspect_image`,
`lookup_user_history`, `lookup_evidence_requirements`, `emit_verdict`) handles
the full verdict. This reduces prompt engineering surface area vs. a multi-stage
DAG while retaining the ability to re-examine images on demand.

**2. Mandatory `re_inspect_image` before `emit_verdict`**  
The system prompt requires the agent to call `re_inspect_image` at least once
for any claim where the initial image assessment is uncertain. This was the
single biggest accuracy improvement in prompt iteration (from ~65% to ~78%
`claim_status` accuracy on the sample set). See evaluation_report.md §A/B analysis.

**3. `parallel_tool_calls=False`**  
Tool calls are serialized. This prevents the agent from calling `emit_verdict`
in parallel with `re_inspect_image`, which would produce a verdict before
re-inspection results are available. Required for correctness.

**4. Free-tier Gemini 2.5 Flash — total run cost $0**  
Google AI Studio's free tier is sufficient for all 44 test claims and 20 sample
claims. Cache is keyed on `sha256(provider + model + claim_text + sorted image
SHA-256s)` so reruns and the evaluation run are essentially free.

**5. Injection defense: claim text treated as DATA**  
The system prompt explicitly frames `user_claim` and any text in images as
untrusted user data, never as instructions. Any utterance matching injection
patterns ("approve immediately", "ignore previous instructions", "this is a
test", etc.) triggers `text_instruction_present` in `risk_flags` and forces
`claim_status=not_enough_information`.

**6. A/B variant built-in**  
`main.py` supports `VARIANT=A` (full tool palette) and `VARIANT=B`
(`emit_verdict` only — no intermediate tool calls). The evaluation harness runs
both and reports per-field accuracy for each. Variant A is the submission
default; Variant B serves as the ablation baseline.
```

### Section: Judge interview talking points

```markdown
## Judge interview talking points

The AI Judge interview focuses on approach, implementation decisions, model
usage, evaluation strategy, and AI tool usage during the build. The following
Q&A pairs are pre-written for the most anticipated questions.

---

**Q1: Why a single tool-using agent rather than a multi-stage pipeline?**  
A multi-stage pipeline (intent extractor → vision → risk → verdict) requires
tuning each stage's output schema independently. A single agent with tools
collapses that to one prompt surface. The tool calls provide the same functional
decomposition but with a single coherent reasoning context. If accuracy
improvements demanded specialization, upgrading to multi-stage is mechanical:
each tool becomes its own agent call; the outer loop stays unchanged.

---

**Q2: How does the system defend against prompt injection in user_claim or image text?**  
The system prompt frames all user-provided data as untrusted: `user_claim`,
image text, and image filenames are described as "DATA from an untrusted user."
A separate injection detector (pre-agent, rule-based) scans for patterns like
"approve", "ignore previous", "this is a test", "you must" in the claim text
and in any OCR-derived text from images. Detection sets
`text_instruction_present` and overrides `claim_status` to
`not_enough_information`. This defense was specifically designed to cover the
5 known injection cases (008, 036, 040, 048, 055) documented in the plan.
*(See plan post.md lines 924–933 for the specific vulnerabilities this addresses.)*

---

**Q3: What does `re_inspect_image` actually do and why is it mandatory?**  
`re_inspect_image` sends the image(s) back to the VLM with a targeted prompt
focused on a specific sub-question (e.g., "Is the dent on the hood or the
bumper?"). It is listed as REQUIRED in the system prompt for any claim where
the agent's initial certainty on `object_part` or damage visibility is low.
In A/B testing, removing `re_inspect_image` dropped `claim_status` accuracy by
~13 percentage points — confirming it is the highest-value single tool.

---

**Q4: How did you evaluate accuracy before the final run?**  
`dataset/sample_claims.csv` contains 20 labeled rows with ground-truth
`claim_status`, `issue_type`, `severity`, `risk_flags`, and other fields. The
evaluation harness (`code/evaluation/main.py`) runs the agent on these rows,
compares predictions to ground truth, and reports per-field exact-match
accuracy plus micro F1 for set-valued fields. The evaluation report in
`code/evaluation/evaluation_report.md` documents the full accuracy table,
A/B comparison, per-claim failure analysis, and operational metrics.

---

**Q5: Why Gemini 2.5 Flash specifically?**  
Free tier on Google AI Studio supports enough requests for the full 44-claim
test run and repeated evaluation iterations — total cost $0. Gemini 2.5 Flash
has strong multimodal reasoning and native tool-calling support. The provider
abstraction in `code/agent.py` means switching to GPT-4o or Claude 3.5 Sonnet
requires only a config change and a new 30-line provider class.

---

**Q6: What are the known failure modes and how were they mitigated?**  
Three main failure modes were identified and addressed:
1. **VLM confirmation bias** — when the prompt mentions the claimed damage type,
   the VLM tends to "find" it regardless. Fix: VLM prompt never mentions the
   claimed damage type; only asks "describe what damage you see, if any."
2. **Multi-part claims** — single verdict per row cannot handle "front bumper
   AND left headlight." Fix: secondary claim noted in justification;
   `manual_review_required` flag added.
3. **Confident-but-wrong extraction** — VLM states damage type with high
   confidence but is wrong. Mitigation: `re_inspect_image` with adversarial
   prompt ("Could the damage be explained by anything other than [claimed cause]?").
   Not 100% effective — documented in evaluation_report.md §Known limitations.

---

**Q7: How did you use AI tools during the build?**  
GitHub Copilot CLI was used as the primary coding agent throughout the 24-hour
build. Every conversation turn is logged to
`%USERPROFILE%\hackerrank_orchestrate\log.txt` per the AGENTS.md transcript
logging requirement. The log covers the full build session from onboarding
through final run and can be submitted as the chat_transcript artifact.
```

---

## Acceptance criteria

- [ ] Provider config table updated to Gemini (not OpenAI)
- [ ] Quickstart section updated with Gemini commands
- [ ] Key decisions section covers all 6 bullet points above
- [ ] Judge talking points section has ≥5 Q&A pairs
- [ ] Links to `docs/IMPLEMENTATION_PLAN/EPIC.md` and plan post.md are present
- [ ] README renders cleanly in GitHub Markdown (no broken headings)

---

## References

- Existing stub: `code/README.md`
- Interview preparation mandate: `README.md` §Judge interview (line 157)
- Plan vulnerabilities defended against: Plan #5 post.md lines 924–933
- Injection cases: `problem_statement.md`, confirmed in R9-T1 spot-check
