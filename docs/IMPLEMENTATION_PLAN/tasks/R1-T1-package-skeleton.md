# R1-T1: Create package skeleton + stub modules

**Parent requirement:** R1 - Project scaffolding & shared infrastructure
**Estimated effort:** 10 minutes
**Depends on:** none

## Context

The existing `code/` folder has `main.py`, `agent.py`, `schemas.py`, and `tools.py`
committed from last night's scaffold. The Plan #5 architecture requires several additional
modules (`dag.py`, `intent_parser.py`, `image_extractor.py`, `history_lookup.py`,
`requirements_lookup.py`, `verdict_agent.py`, `output_validator.py`, `cache.py`,
`llm_client.py`, `config.py`) plus an `evaluation/` sub-package. This task creates the
full folder layout with stub files so that every future requirement (R2–R7) can import
the modules it needs without `ImportError`. Do NOT implement any logic here — only
function signatures with `raise NotImplementedError` bodies and module-level docstrings.
The `evaluation/` folder also needs its own `__init__.py`.

## Files to create / modify

- `code/__init__.py` — modify — ensure it exists (may already exist; add version string `__version__ = "0.1.0"`)
- `code/config.py` — new — empty stub with module docstring; R1-T3 fills content
- `code/llm_client.py` — new — empty stub; R1-T4 fills content
- `code/cache.py` — new — empty stub; R1-T5 fills content
- `code/dag.py` — new — stub with `async def run_dag(row: dict, config) -> dict: raise NotImplementedError`
- `code/intent_parser.py` — new — stub with `async def parse_intent(user_claim: str, claim_object: str, client) -> dict: raise NotImplementedError`
- `code/image_extractor.py` — new — stub with `async def extract_image(image_path: str, claim_object: str, client, dataset_root: str) -> dict: raise NotImplementedError`
- `code/history_lookup.py` — new — stub with `def lookup_history(user_id: str, csv_path: str) -> dict: raise NotImplementedError`
- `code/requirements_lookup.py` — new — stub with `def lookup_requirements(claim_object: str, issue_type: str) -> list: raise NotImplementedError`; also include empty `EVIDENCE_RULE_MAP: dict = {}`
- `code/verdict_agent.py` — new — stub with `async def run_verdict_agent(bundle: dict, client, config) -> dict: raise NotImplementedError`
- `code/output_validator.py` — new — stub with `def validate_and_coerce(raw: dict, row: dict) -> dict: raise NotImplementedError`
- `code/evaluation/__init__.py` — new — empty
- `code/evaluation/main.py` — new — stub with `def main() -> int: raise NotImplementedError` and `if __name__ == "__main__": raise SystemExit(main())`
- `code/tests/__init__.py` — new — empty
- `code/tests/test_config.py` — new — placeholder with `def test_placeholder(): pass` so pytest discovers the file

## Acceptance criteria

- `python -c "import code.config; import code.llm_client; import code.cache; import code.dag; import code.intent_parser; import code.image_extractor; import code.history_lookup; import code.requirements_lookup; import code.verdict_agent; import code.output_validator"` exits 0 with no errors
- `python -c "import code.evaluation.main"` exits 0
- `python -m pytest code/tests/ -q --co` lists at least `test_config.py::test_placeholder` with no collection errors
- Each stub module has a module-level docstring (≥1 sentence) describing its role
- No `import openai` in any newly created file

## Verification

- **Tests:** `python -m pytest code/tests/ -q --co` — expected: collection succeeds, 0 errors
- **Manual:** `python -c "from code import config, llm_client, cache, dag, intent_parser, image_extractor, history_lookup, requirements_lookup, verdict_agent, output_validator; print('all imports OK')"` — expected stdout: `all imports OK`
- **Reviewer check:** Open each stub file; confirm function signatures match what `main.py` and `dag.py` will call; confirm no logic is implemented yet

## Notes / pitfalls

- `code/` may already have `__init__.py`; do NOT overwrite it — just ensure it exists
- `history_lookup.py` is a thin wrapper around `tools.lookup_user_history`; the stub signature must accept `csv_path` (not a pre-loaded dict) so R4 can keep the call-site simple
- `requirements_lookup.py` will eventually contain the hardcoded `EVIDENCE_RULE_MAP` dict (Plan #5 §4); stub it as an empty dict now so R4 can fill it without changing imports
- Windows PowerShell path: use `python -m pytest` not bare `pytest` to ensure the venv's pytest is used
- Do NOT create `code/agent.py` — it already exists (the old OpenAI agent). It will be replaced wholesale in R5; leave it alone in R1
