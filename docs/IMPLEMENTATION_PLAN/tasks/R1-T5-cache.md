# R1-T5: Implement code/cache.py — two-tier disk + memory cache

**Parent requirement:** R1 - Project scaffolding & shared infrastructure
**Estimated effort:** 10 minutes
**Depends on:** R1-T1

## Context

Plan #5 §Cache Layer specifies a two-tier cache to avoid repeat API calls across process
restarts and prompt iteration runs. Tier 1 is an **extraction cache** keyed on
`sha256(image_bytes + claim_object.encode())[:16]` — used by the per-image VLM extractor
(R3). Tier 2 is a **verdict cache** keyed on typed/enum fields only (NOT prose
`grounding_description` strings) — used by the verdict agent (R5). Both tiers share the
same backing store: a JSON file on disk under `CACHE_DIR` (default `code/.cache/`). An
in-memory dict layer sits in front of the JSON file for the lifetime of the process.
`cache.py` replaces the simpler `JsonCache` class in `tools.py` (which remains for
backward compat but should not be used in new code). The cache must be idempotent: reading
a missing key returns `None`; writing the same key twice is a no-op after the first write.

## Files to create / modify

- `code/cache.py` — new (was stub from R1-T1) — full implementation
- `code/tests/test_cache.py` — new — pytest tests

## Acceptance criteria

- `CacheStore(cache_dir="code/.cache")` creates the directory if missing
- `store.get("nonexistent_key")` returns `None` without raising
- `store.set("k1", {"foo": "bar"})` followed by `store.get("k1")` returns `{"foo": "bar"}`
- Cache survives process restart: write a key, create a new `CacheStore` pointed at the same dir, get the key — returns the written value
- `make_extraction_key(image_path="dataset/images/test/case_001/img_1.jpg", claim_object="car")` returns a 16-char hex string
- `make_verdict_key(bundle)` returns a 16-char hex string and produces the SAME result when called with a bundle whose only difference is `grounding_description` text (verifies the key excludes prose fields)
- `python -m pytest code/tests/test_cache.py -q` passes all tests
- Cache files are stored under `CACHE_DIR/{tier}/cache.json` where `tier` is `"extraction"` or `"verdict"`

## Verification

- **Tests:**
  ```powershell
  python -m pytest code/tests/test_cache.py -v
  # Expected: all tests pass
  ```

- **Manual:**
  ```powershell
  python -c "
  from code.cache import CacheStore, make_extraction_key
  s = CacheStore('code/.cache')
  key = make_extraction_key('dataset/images/sample/case_001/img_1.jpg', 'car')
  print('key:', key, 'len:', len(key))
  s.set(key, {'issue_type': 'dent', 'severity': 'low'})
  print('hit:', s.get(key))
  s2 = CacheStore('code/.cache')
  print('restart hit:', s2.get(key))
  "
  # Expected:
  # key: <16 hex chars>  len: 16
  # hit: {'issue_type': 'dent', 'severity': 'low'}
  # restart hit: {'issue_type': 'dent', 'severity': 'low'}
  ```

- **Reviewer check:** Confirm `make_verdict_key` hashes only the fields listed in Plan #5 §Cache Layer (`intent_issue_type`, `intent_object_part`, `intent_confidence`, `images_summary` (enum fields only), `history_flags`, `requirement_ids`) and NOT `grounding_description` or `translated_claim`

## Notes / pitfalls

- **File contention:** With `CONCURRENCY=4`, multiple claim coroutines may write to the same JSON file simultaneously. Use `filelock` or a simple try/catch + re-read strategy. A simpler alternative: separate JSON files per tier (`code/.cache/extraction.json`, `code/.cache/verdict.json`) and use Python's `json` module with a class-level threading lock. `threading.Lock` is sufficient (not `asyncio.Lock`) because `json.dump` is fast.
- **`code/.cache/` gitignore:** Verify `.gitignore` already ignores `code/.cache/`. If not, add it. Do not commit cache files.
- **Key length:** Plan #5 uses `sha256(...)[:16]` (16 hex chars). Use `hashlib.sha256(data).hexdigest()[:16]`.
- **`make_extraction_key` reads image bytes from disk:** Use `Path(image_path).read_bytes()` if the file exists. If it does not exist (test environment), fall back to `sha256(image_path.encode())[:16]` so tests can run without real image files.
- **`make_verdict_key` bundle shape:** The bundle passed to it may have keys from the full artifact bundle. Only hash the fields from Plan #5's `make_verdict_cache_key()` snippet — explicitly list them rather than using `bundle.keys()`.
- **`tools.JsonCache` coexistence:** `tools.py` has its own `JsonCache` class used by the existing `main.py`. Do NOT remove it. The new `CacheStore` in `cache.py` is the forward-looking implementation; `JsonCache` stays for backward compat until R6 cleans it up.

## cache.py public interface

```python
class CacheStore:
    def __init__(self, cache_dir: str = "code/.cache"): ...
    def get(self, key: str) -> dict | None: ...
    def set(self, key: str, value: dict) -> None: ...
    def stats(self) -> dict: ...  # {"hits": int, "misses": int, "writes": int}

def make_extraction_key(image_path: str, claim_object: str) -> str:
    """16-char hex key: sha256(image_bytes + claim_object.encode())[:16]"""

def make_verdict_key(bundle: dict) -> str:
    """16-char hex key over typed/enum fields only (excludes prose strings)"""
```
