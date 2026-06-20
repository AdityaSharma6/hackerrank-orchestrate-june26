# R1-T4: Implement code/llm_client.py — Gemini wrapper + mock + retry

**Parent requirement:** R1 - Project scaffolding & shared infrastructure
**Estimated effort:** 25 minutes
**Depends on:** R1-T1, R1-T2

## Context

Every DAG node (intent parser, image extractor, verdict agent) calls the LLM. Rather
than import `google.generativeai` directly in each module, all LLM calls go through
`code/llm_client.py`. This is the single integration point for the Gemini SDK, retry
logic, usage logging, and the `mock` provider used in dry runs. The client exposes three
methods: `text_call()` (text-in, text/JSON-out), `multimodal_call()` (text + images,
JSON-out), and `function_call()` (text + tools, returns the first tool invocation as a
dict). The `mock` provider returns pre-canned stub dicts for each method so that
`python -m code.main --dry-run` runs end-to-end without any API key. Retry is handled
by `tenacity` wrapping each Gemini API call; 429 and 503 errors trigger exponential
backoff using the `RETRY_BACKOFF` constants from `code.config`. Usage (input tokens,
output tokens, model name) is logged at `DEBUG` level after every real call.

## Files to create / modify

- `code/llm_client.py` — new (was stub from R1-T1) — full implementation
- `code/tests/test_llm_client.py` — new — pytest tests for mock provider

## Acceptance criteria

- `LLMClient(provider="mock")` instantiates without error and without needing `GEMINI_API_KEY`
- `client.text_call(prompt="hello")` returns a `dict` with at least key `"raw_text"`
- `client.multimodal_call(prompt="describe", image_paths=["dataset/images/sample/case_001/img_1.jpg"], claim_object="car")` with `provider="mock"` returns a dict with keys matching the VLM extractor schema shape
- `client.function_call(prompt="...", tools=[...], messages=[...])` with `provider="mock"` returns a dict with keys `"tool_name"` and `"arguments"`
- With `provider="gemini"` and `GEMINI_API_KEY` set, a real `text_call` works and logs usage at `DEBUG` level
- 429 retry fires: inject a mock that raises `google.api_core.exceptions.ResourceExhausted` twice then succeeds; verify the result is the success dict and a WARNING is logged for each retry
- `python -m pytest code/tests/test_llm_client.py -q` passes all tests with `PROVIDER=mock`

## Verification

- **Tests:**
  ```powershell
  $env:PROVIDER='mock'; python -m pytest code/tests/test_llm_client.py -v
  # Expected: all tests pass, no API calls made
  ```

- **Manual:**
  ```powershell
  $env:PROVIDER='mock'
  python -c "
  from code.llm_client import LLMClient
  c = LLMClient(provider='mock')
  r = c.text_call('test prompt')
  print('text_call ok:', list(r.keys()))
  r2 = c.function_call('test', tools=[], messages=[])
  print('function_call ok:', r2.get('tool_name'))
  "
  # Expected: text_call ok: ['raw_text']   function_call ok: emit_verdict
  ```

- **Reviewer check:** Read the retry wrapper; confirm it catches `ResourceExhausted` (429)
  and `ServiceUnavailable` (503) but NOT `InvalidArgument` (400 — fast-fail); confirm
  usage logging uses `logging.debug`, not `print`

## Notes / pitfalls

- **`parallel_tool_calls`:** Gemini does not have an explicit flag. Achieve single-tool-per-turn by extracting only `response.candidates[0].content.parts[0].function_call` (the first part). Document this in a docstring comment: `# Gemini: no parallel_tool_calls flag; we take only first function_call part`.
- **`tool_config` mode:** When tools are provided, set `tool_config={"function_calling_config": {"mode": "ANY"}}` to prevent the model from returning plain text instead of a tool call. Use `mode="AUTO"` for text calls with no tools.
- **Image encoding:** `multimodal_call` should accept `image_paths: list[str]` and internally call `tools.encode_image_b64()` + `tools.image_mime()` to build `{"inline_data": {"mime_type": mime, "data": b64}}` parts. This keeps the Gemini-specific encoding inside `llm_client.py`.
- **`genai.configure` call site:** Call `genai.configure(api_key=...)` inside `__init__` of `LLMClient`, not at module import time. This prevents `KeyError` on import when `PROVIDER=mock`.
- **Mock stub shapes:** The mock `multimodal_call` return dict must have the same keys as the real VLM extractor will return (see Plan #5 §Per-Image VLM Extractor). Use `"unknown"` for enums and `false` for booleans. This is the dict that `image_extractor.py` (R3) will parse.
- **tenacity import:** `from tenacity import retry, stop_after_attempt, wait_exponential, retry_if_exception_type`. Wrap with `@retry(...)` decorator inside a private `_call_with_retry()` helper.
- **Logging:** `import logging; log = logging.getLogger(__name__)`. Log pattern: `log.debug("[LLM] provider=%s model=%s in_tokens=%d out_tokens=%d", ...)`.

## llm_client.py public interface

```python
class LLMClient:
    def __init__(self, provider: str = "gemini", model: str | None = None): ...

    def text_call(
        self,
        prompt: str,
        system: str | None = None,
        response_schema: dict | None = None,
    ) -> dict:
        """Returns {"raw_text": str, "usage": {"input": int, "output": int}}"""

    def multimodal_call(
        self,
        prompt: str,
        image_paths: list[str],
        claim_object: str,
        system: str | None = None,
        dataset_root: str = "dataset",
    ) -> dict:
        """Returns VLM extraction dict (image_id, issue_type, severity, etc.)"""

    def function_call(
        self,
        prompt: str,
        tools: list[dict],
        messages: list[dict],
        system: str | None = None,
    ) -> dict:
        """Returns {"tool_name": str, "arguments": dict, "usage": {...}}"""
```
