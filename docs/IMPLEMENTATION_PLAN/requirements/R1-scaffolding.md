# R1 — Project Scaffolding & Shared Infrastructure

**Requirement ID:** R1  
**Owner:** TBD  
**Est. total effort:** ~75 minutes  
**Status:** Planned

---

## Goal

Establish a fully-importable Python package skeleton for the Hybrid DAG + Verdict Agent
pipeline, migrate all provider references from OpenAI to the Gemini SDK, and implement the
two shared infrastructure modules (`code/config.py` and `code/llm_client.py` and
`code/cache.py`) that every other requirement (R2–R7) imports. After R1 is done, running
`python -m code.main --dry-run` must produce a shape-valid `output.csv` row using stub
responses — no API keys required.

---

## Scope

### In scope
- `docs/` layout and this requirements document
- Python package skeleton: all `__init__.py` files, stub module files, folder hierarchy
- `requirements.txt` updated for Gemini SDK (remove `openai`, add `google-generativeai>=0.8`,
  `pillow>=10.0`, `tenacity>=8.2`, keep `pydantic>=2.8`, `python-dotenv>=1.0`)
- `.env.example` updated: replace `OPENAI_API_KEY`/`OPENAI_MODEL` with `GEMINI_API_KEY`,
  `GEMINI_MODEL=gemini-2.5-flash`; keep pipeline behavior and path vars
- `code/config.py` — canonical enums, `OUTPUT_COLUMNS` list, operational constants
  (`MAX_TURNS`, `SEMAPHORE_SIZE`, `RETRY_BACKOFF`), and `OBJECT_PARTS_BY_OBJECT` dict
- `code/llm_client.py` — thin Gemini SDK wrapper: `text_call()`, `multimodal_call()`,
  `function_call()`; tenacity retry on 429/5xx; per-call usage logging; `mock` provider
  for dry runs
- `code/cache.py` — two-tier disk-backed JSON cache (image-hash + verdict-hash keyed);
  idempotent reads/writes; survives process restart
- Smoke test: `$env:PROVIDER='mock'; python -m code.main --dry-run` runs the full
  orchestrator shell, produces at least one shape-valid `output.csv` row

### Out of scope
- Intent parser logic → R2
- VLM per-image extractor logic → R3
- History lookup and evidence requirements lookup → R4 (reuses `code/tools.py`)
- Verdict agent prompts and tool palette → R5
- Output validator (enum coercion, coherence checks) → R6 (extends `code/schemas.py`)
- Evaluation harness → R7
- Actual LLM prompt authoring beyond stub/mock shapes

---

## Architecture context

R1 owns the **Hours 0.0–0.5: Setup & Baseline** slice of the Plan #5 implementation
timeline. The plan's file layout (§Implementation Plan, Hours 0.0–0.5) calls for:

```
code/
├── main.py                   # Orchestrator entry point — keep existing shape
├── dag.py                    # DAG coordinator (stub in R1; R2–R5 fill logic)
├── intent_parser.py          # Stub
├── image_extractor.py        # Stub
├── history_lookup.py         # Stub (reuses tools.py)
├── requirements_lookup.py    # Stub + EVIDENCE_RULE_MAP dict (from plan §4)
├── verdict_agent.py          # Stub
├── output_validator.py       # Stub (R6 fills)
├── cache.py                  # IMPLEMENT in R1
├── llm_client.py             # IMPLEMENT in R1
├── config.py                 # IMPLEMENT in R1
├── schemas.py                # KEEP (existing enums, Verdict model, coerce helpers)
├── tools.py                  # KEEP (CSV lookups, image loader, JsonCache)
└── evaluation/
    ├── __init__.py
    └── main.py               # Stub (R7 fills)
```

The **Artifact Bundle** (plain Python dict assembled in `dag.py`) flows from the four
parallel DAG branches into the Verdict Agent. `llm_client.py` is the single API surface
used by *every* DAG node and by the verdict agent — it abstracts away Gemini SDK details
so that R2–R5 never import `google.generativeai` directly.

The **cache** wraps both `llm_client` call sites: Tier 1 at the per-image extractor
(keyed on `sha256(image_bytes + claim_object)`), Tier 2 at the verdict agent (keyed on
typed/enum fields only, not prose descriptions).

The **config** module is the single source of truth for allowed enum values. It replaces
the scattered inline lists currently spread across `schemas.py` and `agent.py`. After R1,
all other requirements import their enum constants from `code.config`, not `code.schemas`.

---

## Provider notes

| Concern | Decision |
|---------|----------|
| **SDK** | `google-generativeai>=0.8` (Google AI Python SDK). Import alias: `import google.generativeai as genai`. |
| **Auth** | `genai.configure(api_key=os.environ["GEMINI_API_KEY"])` at module load. Raises `KeyError` with a clear message if missing (better DX than silent `None`). |
| **Primary model** | `gemini-2.5-flash` (set via `GEMINI_MODEL` env var; falls back to `"gemini-2.5-flash"`). |
| **Multimodal** | Pass images as `PIL.Image` objects or inline `base64` parts — both supported by the SDK. Use the `inline_data` Part path for consistency with existing `encode_image_b64` in `tools.py`. |
| **Function calling** | Use `genai.protos.FunctionDeclaration` + `genai.GenerativeModel(..., tools=...)`. Set `tool_config={"function_calling_config": {"mode": "ANY"}}` to force tool use when tools are provided. |
| **Rate limits (free tier)** | 10 RPM, 250 RPD, 1M TPM. At concurrency 4 and ~5.4 calls/claim, peak ≈ 22 RPM — **exceeds free tier**. Set `SEMAPHORE_SIZE=2` in config for free-tier runs. Paid tier: 1000 RPM. |
| **Retry strategy** | `tenacity.retry` with `wait_exponential(multiplier=1, min=2, max=60)`, `stop_after_attempt(3)`, `retry` on `google.api_core.exceptions.ResourceExhausted` (429) and `ServiceUnavailable` (503). |
| **Fallback provider** | Groq Llama-4-Scout-17B-16E (multimodal, free tier 30 RPM) — documented here but NOT built in R1. Wire point in `llm_client.py` is the `provider` dispatch branch. |
| **`parallel_tool_calls`** | Gemini does not have an explicit `parallel_tool_calls=False` flag. Achieve single-tool-call-per-turn by setting `tool_config mode="ANY"` and handling only the first tool call in each response. Document in `llm_client.py` docstring. |

---

## Acceptance criteria

- [ ] `python -m code.main --dry-run` (with `PROVIDER=mock`) exits 0, prints at least one
  `[1/1] userXXX -> not_enough_information (unknown)` line, and writes a valid `output.csv`
  with all 14 columns in correct order.
- [ ] `python -m pytest code/tests/test_config.py -q` passes: verifies all enum lists are
  non-empty, `OUTPUT_COLUMNS` has exactly 14 entries, and `OBJECT_PARTS_BY_OBJECT` covers
  `car`, `laptop`, `package`.
- [ ] `python -m pytest code/tests/test_cache.py -q` passes: verifies a `CacheStore` can
  write and read back a verdict dict without file corruption.
- [ ] `python -m pytest code/tests/test_llm_client.py -q` passes with `PROVIDER=mock`:
  verifies `text_call()`, `multimodal_call()`, and `function_call()` all return
  type-valid dicts and log usage stats.
- [ ] `requirements.txt` contains `google-generativeai` and does NOT contain `openai`.
- [ ] `.env.example` contains `GEMINI_API_KEY` and `GEMINI_MODEL` and does NOT contain
  `OPENAI_API_KEY` or `OPENAI_MODEL`.
- [ ] All stub modules (`dag.py`, `intent_parser.py`, `image_extractor.py`,
  `history_lookup.py`, `requirements_lookup.py`, `verdict_agent.py`,
  `output_validator.py`) are importable without error and expose the function signatures
  expected by `main.py`.

---

## Child tasks

| Task ID | Title | Est min | Depends on | Verifiability summary |
|---------|-------|---------|------------|-----------------------|
| R1-T1 | Create package skeleton + `__init__` files + stub modules | 10 | none | All modules importable; `python -c "import code.config"` exits 0 |
| R1-T2 | Update `requirements.txt` + `.env.example` for Gemini SDK | 5 | none | File diffs; `pip install -r requirements.txt` in clean venv succeeds |
| R1-T3 | Implement `code/config.py` — enums, `OUTPUT_COLUMNS`, constants | 15 | R1-T1 | pytest `test_config.py` passes; `config.OUTPUT_COLUMNS` has 14 entries |
| R1-T4 | Implement `code/llm_client.py` — Gemini wrapper + mock + retry | 25 | R1-T1, R1-T2 | pytest `test_llm_client.py` with `PROVIDER=mock` passes; 429 retry fires on injected failure |
| R1-T5 | Implement `code/cache.py` — two-tier disk + memory cache | 10 | R1-T1 | pytest `test_cache.py` passes; cache hit rate counter increments on repeat call |
| R1-T6 | Wire `code/main.py` + smoke test → shape-valid `output.csv` | 10 | R1-T1 through R1-T5 | `python -m code.main --dry-run` exits 0; `output.csv` has 14 columns; no `openai` import |

---

## Open questions

1. **Free-tier rate limit strategy:** At 10 RPM, even `SEMAPHORE_SIZE=2` may be too
   aggressive during prompt iteration (rapid re-runs). Should we add a per-call sleep
   floor (`MIN_CALL_INTERVAL_MS`) to the mock provider so it's easy to enable in real runs?

2. **`google-generativeai` vs `google-genai`:** The newer `google-genai` package (v1.x)
   has a slightly different API surface. Confirm which package name the Gemini API docs
   recommend for June 2026 — the plan says `google-generativeai>=0.8` but the SDK may have
   been renamed. Check `pip install google-generativeai` resolves correctly before R1-T2.

3. **Image encoding path:** `tools.py` already has `encode_image_b64()` returning a raw
   base64 string. The Gemini SDK `inline_data` Part expects `{"mime_type": ..., "data": <b64>}`.
   Should `encode_image_b64` be extended to return a dict, or should `llm_client.py`
   wrap it? Decision affects R3 (VLM extractor) interface.

4. **`--dry-run` flag vs `PROVIDER=mock`:** The current `main.py` uses `PROVIDER=mock`.
   The acceptance criteria above asks for `--dry-run`. Should we add an argparse flag to
   `main.py` that sets `PROVIDER=mock` internally, or keep it env-var only?

---

## References

- **Plan #5 post.md** — §Hours 0.0–0.5 (skeleton layout), §Cache Layer (two-tier design),
  §Retry Strategy (tenacity config), §Concurrency Model (semaphore sizing)
- **Plan #5 post.md** — §Provider notes: Gemini rate limits, `parallel_tool_calls` equivalent
- **final-recommendation.md** — Scoring matrix; why Plan #5 was chosen; fallback to Plan #3 v0
- **`code/schemas.py`** — existing enum lists and coerce helpers (R1 migrates to `config.py`)
- **`code/tools.py`** — `encode_image_b64`, `JsonCache` (R1 replaces `JsonCache` with `cache.py`)
- **`code/agent.py`** — existing OpenAI tool loop (R1 does NOT touch this; R5 replaces it)
- **`problem_statement.md`** — canonical allowed values for all output fields
