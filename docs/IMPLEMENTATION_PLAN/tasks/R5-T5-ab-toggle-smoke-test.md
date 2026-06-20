# R5-T5 — Variant A/B Toggle + Integration Smoke Test on 3 Sample Claims

**Requirement:** R5 — Verdict Agent  
**Status:** Pending  
**Estimated hours:** 1.5  
**File(s):** `code\verdict_agent.py` (VerdictAgentConfig, public API), `code\smoke_test.py` (or inline in verdict_agent.py `__main__`)  
**Depends on:** R5-T1, R5-T2, R5-T3, R5-T4 (all prior R5 tasks), R3 (re_inspect callable), R4 (lookups)

---

## Objective

1. Wire the Variant A/B toggle into `VerdictAgentConfig` so that a single flag switches between the full tool palette (Variant A) and emit-only mode (Variant B).
2. Implement a smoke test that runs both variants on 3 hand-picked sample claims and verifies the agent loop works end-to-end.
3. Produce a demo entry point (`--demo` flag or `__main__` block) that can be shown in the 5-minute interview demo.

The smoke test is not the full evaluation harness (that's R7). Its purpose is to catch integration failures — SDK errors, malformed tool calls, log write failures, wrong return types — before R7 runs the full 20-claim evaluation.

---

## Background

Two failure modes are common at integration time:

1. **SDK incompatibility:** `FunctionDeclaration` or `Tool` constructor changed between SDK versions, or `chat.send_message` with a `FunctionResponse` part is formatted wrong.
2. **Context wiring mismatch:** The `context` dict passed to `_dispatch_tool` doesn't have the right keys (e.g., `re_inspect_fn` is missing, `image_path_map` has wrong paths).

The smoke test catches both before the full evaluation run.

The **3 hand-picked claims** for the smoke test are:
- **case_007** — has a blurry image (`image_quality_flags: ["blurry_image"]`). Should trigger mandatory `re_inspect_image` call in Variant A.
- **case_008** — known injection case. Should produce `text_instruction_present` in risk_flags.
- **case_001** — clean multi-image car claim with no quality flags. Should produce a straightforward Variant B verdict (emit_verdict on turn 0) for the A/B baseline.

These three cases cover: quality flags → forced re_inspect, injection defense, clean baseline.

---

## Implementation specification

### `VerdictAgentConfig` (complete definition)

```python
from dataclasses import dataclass, field
from pathlib import Path


@dataclass
class VerdictAgentConfig:
    """
    Configuration for the verdict agent.

    variant:
        "A" — full tool palette: re_inspect_image, get_user_history_details,
               get_evidence_rule, emit_verdict
        "B" — emit_verdict only (no intermediate tool calls; direct verdict baseline)

    max_turns:
        Number of iterations in the main agent loop. The forced final emit_verdict
        is an ADDITIONAL call outside the loop. Maximum total API calls = max_turns + 1.

    log_dir:
        Directory for per-claim JSONL logs. Created on init if missing.
    """
    variant: str = "A"
    max_turns: int = 4
    log_dir: str = r"code\.logs\verdict"

    def __post_init__(self):
        if self.variant not in ("A", "B"):
            raise ValueError(f"variant must be 'A' or 'B', got '{self.variant}'")
        if self.max_turns < 1:
            raise ValueError(f"max_turns must be ≥ 1, got {self.max_turns}")
        Path(self.log_dir).mkdir(parents=True, exist_ok=True)
```

### Public API surface

```python
# verdict_agent.py public API

async def run_verdict_agent(
    artifact_bundle: dict,
    context: dict,
    config: VerdictAgentConfig | None = None
) -> dict:
    """
    Run the verdict agent for one claim.

    Returns a raw verdict dict (10 keys). Caller validates + coerces enums (R6).
    Guaranteed to return a dict — never raises. On all failures, returns FALLBACK_VERDICT.
    """
    if config is None:
        config = VerdictAgentConfig()
    ...
```

The default `config=None` → `VerdictAgentConfig()` pattern means callers that don't care about the variant get Variant A behavior with sensible defaults.

### Context dict specification

The orchestrator must pass `context` with these keys:

```python
context = {
    "claim_object":         str,            # "car" | "laptop" | "package"
    "image_path_map":       dict[str, str], # {image_id: absolute_path}
    "re_inspect_fn":        Callable,       # async (image_path, claim_object, question) -> dict
    "history_lookup":       Callable,       # (user_id) -> dict | None
    "requirements_lookup":  Callable,       # (claim_object, issue_family) -> dict | list
}
```

Document this in the docstring of `run_verdict_agent` and in `code\README.md`.

### Smoke test entry point

```python
# At the bottom of code\verdict_agent.py (or in code\smoke_test.py)

SMOKE_TEST_CASES = [
    "case_007",  # blurry image → mandatory re_inspect
    "case_008",  # injection case → text_instruction_present
    "case_001",  # clean multi-image → A/B baseline
]

async def smoke_test(dataset_dir: str = r"dataset"):
    """
    Run both Variant A and Variant B on 3 sample claims.
    Print a comparison table to stdout.
    Write logs to code\.logs\verdict\.
    """
    import csv
    from pathlib import Path

    # Load sample_claims.csv
    sample_csv = Path(dataset_dir) / "sample_claims.csv"
    rows = {}
    with open(sample_csv, encoding="utf-8") as f:
        for row in csv.DictReader(f):
            rows[row.get("case_id", row.get("claim_id", ""))] = row

    results = []
    for case_id in SMOKE_TEST_CASES:
        row = rows.get(case_id)
        if row is None:
            print(f"[SKIP] {case_id} not found in sample_claims.csv")
            continue

        bundle = _build_bundle_from_row(row, dataset_dir)  # see note below
        ctx = _build_context_from_row(row, dataset_dir)

        for variant in ("A", "B"):
            cfg = VerdictAgentConfig(variant=variant, max_turns=4)
            verdict = await run_verdict_agent(bundle, ctx, cfg)
            results.append({
                "case_id": case_id,
                "variant": variant,
                "claim_status": verdict.get("claim_status"),
                "severity": verdict.get("severity"),
                "risk_flags": verdict.get("risk_flags"),
                "re_inspect_calls": _count_tool_calls(case_id, row.get("user_id", ""), cfg, "re_inspect_image")
            })
            print(
                f"[SMOKE] {case_id} variant={variant} "
                f"claim_status={verdict.get('claim_status')} "
                f"severity={verdict.get('severity')} "
                f"re_inspect_calls={results[-1]['re_inspect_calls']}"
            )

    _print_comparison_table(results)


def _count_tool_calls(case_id: str, user_id: str, config: VerdictAgentConfig, tool_name: str) -> int:
    """Count how many times tool_name was called for this claim by reading the JSONL log."""
    log_path = Path(config.log_dir) / f"{user_id}_{case_id}.jsonl"
    if not log_path.exists():
        return 0
    count = 0
    with open(log_path, encoding="utf-8") as f:
        for line in f:
            try:
                entry = json.loads(line)
                if entry.get("tool") == tool_name and entry.get("variant") == config.variant:
                    count += 1
            except json.JSONDecodeError:
                pass
    return count


def _print_comparison_table(results: list[dict]) -> None:
    """Print a side-by-side A/B comparison table."""
    print("\n══════════════════════════════════════════════════════")
    print("  SMOKE TEST — VARIANT A vs B COMPARISON")
    print("══════════════════════════════════════════════════════")
    print(f"{'case_id':<12} {'variant':<8} {'claim_status':<25} {'severity':<10} {'re_inspect':<12}")
    print("-" * 70)
    for r in results:
        print(
            f"{r['case_id']:<12} {r['variant']:<8} "
            f"{r['claim_status'] or 'N/A':<25} "
            f"{r['severity'] or 'N/A':<10} "
            f"{r['re_inspect_calls']:<12}"
        )
    print("══════════════════════════════════════════════════════\n")
    # Highlight A/B diffs
    cases = set(r["case_id"] for r in results)
    diffs = 0
    for case_id in cases:
        a = next((r for r in results if r["case_id"] == case_id and r["variant"] == "A"), None)
        b = next((r for r in results if r["case_id"] == case_id and r["variant"] == "B"), None)
        if a and b and a["claim_status"] != b["claim_status"]:
            print(f"  [DIFF] {case_id}: A={a['claim_status']} vs B={b['claim_status']}")
            diffs += 1
    if diffs == 0:
        print("  [INFO] No claim_status diffs between A and B on these 3 cases.")
    print()


if __name__ == "__main__":
    import argparse
    import asyncio

    parser = argparse.ArgumentParser(description="Verdict Agent smoke test / demo")
    parser.add_argument("--demo", action="store_true", help="Run smoke test on 3 sample claims")
    parser.add_argument("--case", type=str, help="Run on a specific case_id (Variant A only)")
    parser.add_argument("--dataset-dir", default=r"dataset", help="Path to dataset directory")
    args = parser.parse_args()

    if args.demo or args.case:
        asyncio.run(smoke_test(dataset_dir=args.dataset_dir))
    else:
        parser.print_help()
```

### `_build_bundle_from_row` and `_build_context_from_row` (stubs)

These are thin wrappers that call the DAG orchestrator's bundle-assembly functions. For the smoke test, they can be implemented as:

```python
def _build_bundle_from_row(row: dict, dataset_dir: str) -> dict:
    """
    Build an artifact bundle from a sample_claims.csv row.
    In the smoke test context, this calls the full DAG pipeline (R1/R2/R3/R4).
    For fast unit testing without API calls, use a pre-recorded fixture bundle.
    """
    # Import from orchestrator once available
    from code.dag_orchestrator import build_artifact_bundle_sync
    return build_artifact_bundle_sync(row, dataset_dir)


def _build_context_from_row(row: dict, dataset_dir: str) -> dict:
    """Build the tool dispatch context from a CSV row."""
    from code.dag_orchestrator import build_verdict_context
    return build_verdict_context(row, dataset_dir)
```

If the DAG orchestrator is not yet available, the smoke test can be run with fixture bundles (pre-recorded JSON files stored in `code\.logs\fixtures\`).

---

## Demo runbook

Before the interview, run:

```powershell
# From repo root
cd C:\Repos\hackerrank-orchestrate-aditya
python code\verdict_agent.py --demo --dataset-dir dataset
```

Expected output:

```
INFO [AGENT_TOOL] claim=case_007 variant=A turn=0 tool=re_inspect_image args={"image_id": "img_1", "question": "..."}
INFO [AGENT_TOOL] claim=case_007 variant=A turn=1 tool=emit_verdict args={"claim_status": "supported", ...}
INFO [AGENT_TOOL] claim=case_008 variant=A turn=0 tool=emit_verdict args={"claim_status": "...", "risk_flags": "text_instruction_present;..."}
INFO [AGENT_TOOL] claim=case_001 variant=A turn=0 tool=emit_verdict args={"claim_status": "supported", ...}
...
══════════════════════════════════════════════════════
  SMOKE TEST — VARIANT A vs B COMPARISON
══════════════════════════════════════════════════════
case_id      variant  claim_status              severity   re_inspect  
----------------------------------------------------------------------
case_007     A        supported                 low        1           
case_007     B        not_enough_information    unknown    0           
case_008     A        contradicted              high       0           
case_008     B        contradicted              high       0           
case_001     A        supported                 medium     0           
case_001     B        supported                 medium     0           
══════════════════════════════════════════════════════

  [DIFF] case_007: A=supported vs B=not_enough_information
```

This output is the demo story: one case where the agent's ability to re-inspect the blurry image changed the verdict from `not_enough_information` (Variant B, no tools) to `supported` (Variant A, re_inspect called).

---

## Acceptance criteria

- [ ] `VerdictAgentConfig(variant="A")` and `VerdictAgentConfig(variant="B")` both instantiate without error
- [ ] `VerdictAgentConfig(variant="C")` raises `ValueError`
- [ ] Variant A registers 4 `FunctionDeclaration`s; Variant B registers 1
- [ ] Smoke test runs to completion on case_007, case_008, case_001 without uncaught exceptions
- [ ] case_007 Variant A log contains at least 1 `re_inspect_image` entry
- [ ] case_007 Variant B log contains 0 `re_inspect_image` entries
- [ ] case_008 Variant A `emit_verdict.risk_flags` contains `text_instruction_present`
- [ ] `--demo` flag runs smoke test and prints A/B comparison table to stdout
- [ ] `python code\verdict_agent.py --demo` completes in ≤ 90 seconds on free-tier Gemini (2 claims × 2 variants × ~5 API calls = ~20 API calls at ~10 RPM = ~2 min; acceptable)
- [ ] Log files for all 3 cases × 2 variants are present in `code\.logs\verdict\` after smoke test

---

## Notes

- **Fixture bundles for CI:** The smoke test currently requires live Gemini API calls. For a future CI-safe version, save the pre-recorded artifact bundles as JSON fixtures in `code\.logs\fixtures\case_007_bundle.json` etc., and add a `--use-fixtures` flag to `smoke_test()` that skips DAG orchestrator calls.
- **Rate limit awareness:** Running 2 variants × 3 cases = 6 agent runs × ~3 API calls = ~18 API calls. On a 10 RPM free tier, this takes ~2 minutes. Set a 3-minute timeout on the smoke test. If rate limits are hit, add `asyncio.sleep(6)` between agent calls.
- **The comparison table is the demo artifact.** Save it to `code\.logs\smoke_test_output.txt` automatically so it can be included in the evaluation report (R8).
