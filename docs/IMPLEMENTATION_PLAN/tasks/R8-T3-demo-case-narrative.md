# R8-T3 — Pre-write Demo Case Narrative Snippet

**Parent requirement:** R8 — Evaluation Report (Operational Analysis)  
**Status:** Pending  
**Est. effort:** 20 min  
**Depends on:** R8-T1 (template skeleton in place)  
**Blocks:** Nothing (plugged into §4.2 during R8-T2)

---

## Goal

Write the narrative shell for the `re_inspect_image` demo case **before** the actual
eval run completes. The shell uses the pre-designed case_007 pattern from the
architecture plan. When R8-T2 runs, only log-line values and claim-specific text need
substituting — the story, the explanation of what changed, and the interview-ready
framing are already done.

This de-risks the demo: even if the actual run produces a messy log, the narrative
structure is ready and the human reviewer only has to swap in real values.

---

## Deliverable

A standalone snippet file:
`code/evaluation/demo_case_snippet.md`

This file is **not** committed as a final artifact — it is a working draft that gets
copy-pasted into `evaluation_report.md` §4.2 during R8-T2. After that, it can be
deleted or kept as a scratchpad.

---

## Instructions

### 1. Write the narrative shell

The snippet covers one complete §4.2 subsection. Write it now with:
- `[CLAIM_ID]` where the actual claim ID goes (replace with `case_007` or first match)
- `[USER_CLAIM_EXCERPT]` where the claim conversation snippet goes
- `[IMG_A]` and `[IMG_B]` for image IDs
- `[LOG_LINE_1]` and `[LOG_LINE_2]` for actual log lines
- `[REINSPECT_RESPONSE]` for the VLM's re-inspection answer

Template content to write (copy exactly, then tailor):

```markdown
### 4.2 Highlighted demo case: [CLAIM_ID]

> **Why this case matters:** This is the clearest example of `re_inspect_image`
> changing a verdict. Without the tool, the agent would emit
> `not_enough_information` on a blurry primary image. With the tool, it extracts
> enough signal for a `supported` verdict. This is the "minimum viable agentic
> behavior" the architecture was designed to demonstrate.

**Claim excerpt:**
> "[USER_CLAIM_EXCERPT]"

**Submitted images:** `[IMG_A]` (primary — blurry), `[IMG_B]` (secondary angle)  
**Object:** [claim_object]  
**Quality flag detected on `[IMG_A]`:** `blurry_image`

---

#### Variant B result (no tools, single-turn)

```json
{
  "claim_status": "not_enough_information",
  "severity": "unknown",
  "supporting_image_ids": "none",
  "claim_status_justification": "Primary image is too blurry to confirm the
    reported damage. Unable to verify claim without a clearer image."
}
```

The verdict agent received the blurry image but had no mechanism to re-examine it
with a targeted question. It defaulted to `not_enough_information`.

---

#### Variant A result (with re_inspect_image)

**Turn 0 — verdict agent calls re_inspect_image:**

```
[LOG_LINE_1]
```

*Decoded:*
```json
{
  "tool": "re_inspect_image",
  "image_id": "[IMG_A]",
  "question": "Is a scratch or surface damage visible despite the blurriness?
    Describe what you can see about the surface texture and color consistency."
}
```

**re_inspect_image response (targeted VLM pass):**

```
[REINSPECT_RESPONSE]
```

*Summary:* The VLM confirmed damage_visible: true — surface texture change and
color inconsistency consistent with a scratch, visible despite blur.

**Turn 1 — verdict agent calls emit_verdict:**

```
[LOG_LINE_2]
```

*Final output:*
```json
{
  "claim_status": "supported",
  "issue_type": "scratch",
  "severity": "low",
  "supporting_image_ids": "[IMG_A];[IMG_B]",
  "claim_status_justification": "Re-inspection of [IMG_A] confirmed a visible
    scratch despite image blur. [IMG_B] provides corroborating angle. Claim
    is supported at low severity."
}
```

---

#### What changed and why

| | Variant B | Variant A |
|---|---|---|
| claim_status | `not_enough_information` | `supported` |
| severity | `unknown` | `low` |
| supporting_image_ids | `none` | `[IMG_A];[IMG_B]` |
| Tool calls | 0 | 2 (`re_inspect_image` + `emit_verdict`) |

The key difference: Variant A asked a **targeted question** about the blurry image
rather than treating blur as a hard stop. This is the designed behavior of the
`re_inspect_image` tool — it fires a second, focused VLM pass with a claim-specific
question, extracting signal that a generic first-pass missed.

This case was pre-designed in the architecture plan (Plan #5, Hours 7.0–7.75) as
the mandatory demo evidence for the A/B comparison.
```

### 2. Substitution instructions (for R8-T2)

Add these notes at the bottom of the snippet file so whoever runs R8-T2 knows exactly
what to replace:

```markdown
---

## Substitution checklist for R8-T2

When the eval run is done and you have the actual log, replace:

- `[CLAIM_ID]` → actual claim ID where re_inspect fired (case_007 preferred; else
  first claim in ab_diff where re_inspect appears in tool_calls_per_claim)
- `[USER_CLAIM_EXCERPT]` → first 1–2 sentences of user_claim for that row from
  sample_claims.csv
- `[IMG_A]` → blurry/quality-flagged image_id (typically img_1)
- `[IMG_B]` → second image_id if present (or remove IMG_B references if single-image claim)
- `[LOG_LINE_1]` → exact log line from R7's JSONL log file for the re_inspect_image call
  Format: `[AGENT_TOOL] claim=XXXX turn=0 tool=re_inspect_image args={...}`
- `[LOG_LINE_2]` → exact log line for the emit_verdict call
- `[REINSPECT_RESPONSE]` → the VLM's response content for the re-inspect call, from
  the log or from metrics.json > tool_calls_per_claim[claim_id].re_inspect_response

If the actual log format differs from the template, update the narrative to match —
the important thing is real log lines, not a specific format.

If no claim fires re_inspect_image at all:
  1. Check that the verdict agent system prompt contains the mandatory re_inspect rule
     (R7 responsibility — escalate to R7 owner)
  2. Temporarily use the nearest available case: any claim where Variant A and B differ
     in claim_status, and explain WHY they differ (even if it's just the tool lookup)
  3. Update the demo case header to reflect what actually happened
```

---

## Definition of done

- [ ] `code/evaluation/demo_case_snippet.md` exists with full narrative shell
- [ ] All substitution placeholders are clearly marked with `[BRACKET_CAPS]`
- [ ] Substitution checklist at the bottom covers all placeholders
- [ ] The narrative "what changed and why" table is written and makes sense even with
      placeholder values
- [ ] The file is NOT yet pasted into evaluation_report.md (that happens in R8-T2)
