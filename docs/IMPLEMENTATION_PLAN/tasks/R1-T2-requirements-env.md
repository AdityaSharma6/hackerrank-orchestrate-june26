# R1-T2: Update requirements.txt + .env.example for Gemini SDK

**Parent requirement:** R1 - Project scaffolding & shared infrastructure
**Estimated effort:** 5 minutes
**Depends on:** none

## Context

The current `requirements.txt` pins `openai>=1.51.0` and the current `.env.example`
references `OPENAI_API_KEY` and `OPENAI_MODEL`. The architecture decision (locked before
coding started) is Google AI Studio / Gemini API via the `google-generativeai` Python SDK.
This task performs the mechanical swap: remove OpenAI, add Gemini + supporting packages.
The existing packages `pydantic>=2.8.0` and `python-dotenv>=1.0.1` must be kept. Two new
packages are added: `pillow>=10.0` (image loading for multimodal calls) and
`tenacity>=8.2` (retry logic in `llm_client.py`). The `.env.example` also needs a
`SEMAPHORE_SIZE` var added (new constant from Plan #5 §Concurrency Model).

## Files to create / modify

- `requirements.txt` — modify — remove `openai>=1.51.0`; add `google-generativeai>=0.8`, `pillow>=10.0`, `tenacity>=8.2`
- `.env.example` — modify — replace OpenAI vars with Gemini vars; add `SEMAPHORE_SIZE`

## Acceptance criteria

- `requirements.txt` contains `google-generativeai` and does NOT contain `openai`
- `requirements.txt` contains `pillow` (any case) and `tenacity`
- `requirements.txt` retains `pydantic>=2.8.0` and `python-dotenv>=1.0.1`
- `.env.example` contains `GEMINI_API_KEY=` and `GEMINI_MODEL=gemini-2.5-flash`
- `.env.example` does NOT contain `OPENAI_API_KEY` or `OPENAI_MODEL`
- `.env.example` contains `SEMAPHORE_SIZE=2` (safe default for free-tier 10 RPM)
- `.env.example` retains all pipeline behavior vars: `MAX_AGENT_ITERATIONS`, `CONCURRENCY`, `CACHE_DIR`, `CLAIMS_CSV`, `SAMPLE_CSV`, `USER_HISTORY_CSV`, `EVIDENCE_REQUIREMENTS_CSV`, `DATASET_ROOT`, `OUTPUT_CSV`
- `pip install -r requirements.txt --dry-run` exits 0 (resolves without conflict)

## Verification

- **Tests:** no automated test — manual verification only
- **Manual (PowerShell):**
  ```powershell
  Select-String -Path requirements.txt -Pattern "openai"
  # Expected: 0 matches (no output)

  Select-String -Path requirements.txt -Pattern "google-generativeai"
  # Expected: 1 match

  Select-String -Path .env.example -Pattern "GEMINI_API_KEY"
  # Expected: 1 match
  ```
- **Reviewer check:** Read the full `.env.example`; verify comments are updated to say
  "Gemini" not "OpenAI"; verify `PROVIDER` default is still present

## Notes / pitfalls

- The `google-generativeai` package name may conflict with `google-genai` (the v1.x rename
  that Google is migrating to). As of mid-2026 both may be installable; pin
  `google-generativeai>=0.8` to stay with the established API surface documented in the plan
- `pillow` is needed by `tools.py` (`encode_image_b64` uses `PIL.Image` for format
  normalization); if `tools.py` already handles raw bytes without PIL, this is still needed
  by R3 (image extractor multimodal path)
- Keep `ANTHROPIC_API_KEY=` as a commented-out line in `.env.example` for the fallback
  provider documentation; do NOT leave it active
- Do NOT add `groq` to `requirements.txt` — the Groq fallback is documented-only in R1
- The `PROVIDER` variable default should change from `openai` to `gemini` in `.env.example`

## Updated .env.example target content

```dotenv
# Copy this file to .env and fill in real values. .env is gitignored.

# Provider: gemini | mock
PROVIDER=gemini

# Google AI Studio (Gemini)
GEMINI_API_KEY=your-key-here
GEMINI_MODEL=gemini-2.5-flash

# Fallback provider (documented only — not wired in R1):
# GROQ_API_KEY=
# GROQ_MODEL=meta-llama/llama-4-scout-17b-16e-instruct

# Pipeline behavior
MAX_AGENT_ITERATIONS=6
CONCURRENCY=4
SEMAPHORE_SIZE=2
CACHE_DIR=code/.cache

# Paths (defaults are relative to repo root)
CLAIMS_CSV=dataset/claims.csv
SAMPLE_CSV=dataset/sample_claims.csv
USER_HISTORY_CSV=dataset/user_history.csv
EVIDENCE_REQUIREMENTS_CSV=dataset/evidence_requirements.csv
DATASET_ROOT=dataset
OUTPUT_CSV=output.csv
```
