# R3-T3 — Parallel Extraction Wrapper (asyncio.gather + Semaphore)

**Parent requirement:** R3 — Per-Image VLM Extractor  
**File:** `code/image_extractor.py`  
**Depends on:** R3-T2 (`extract_single_image` must exist)

---

## Goal

Implement `extract_images` — the public entry point that fans out over all image paths in a
claim and runs `extract_single_image` in parallel via `asyncio.gather`, bounded by a shared
`asyncio.Semaphore` to stay within Gemini Free Tier rate limits (~10 RPM).  Also handles
image pre-processing (resize before API call) for large images.

---

## Scope

### `extract_images` signature

```python
async def extract_images(
    image_paths: list[str],           # relative paths, e.g. ["images/test/case_001/img_1.jpg"]
    claim_object: str,
    dataset_root: str,
    semaphore: asyncio.Semaphore,     # shared; capacity 2 recommended
    cache: JsonCache | None = None,
) -> list[VLMExtraction]:
    """Extract all images for one claim in parallel.

    Returns results in the same order as image_paths.
    Cache hits bypass the semaphore (no API call made).
    """
```

### Implementation

```python
async def _bounded_extract(image_path, claim_object, dataset_root, semaphore, cache):
    # Check cache first — bypass semaphore if hit
    if cache is not None:
        abs_path = Path(dataset_root) / image_path
        key = file_sha256(str(abs_path)) + "|" + MODEL + "|" + PROMPT_VERSION
        cached = cache.get(key)
        if cached:
            return VLMExtraction.model_validate(cached)
    async with semaphore:
        return await extract_single_image(image_path, claim_object, dataset_root, cache)

async def extract_images(image_paths, claim_object, dataset_root, semaphore, cache=None):
    tasks = [
        _bounded_extract(p, claim_object, dataset_root, semaphore, cache)
        for p in image_paths
    ]
    return await asyncio.gather(*tasks)
```

### Image resize pre-processing

Inside `extract_single_image` (called by R3-T2), before the Gemini call:

```python
MAX_LONG_SIDE = 1920

img = Image.open(abs_path)
w, h = img.size
if max(w, h) > MAX_LONG_SIDE:
    img.thumbnail((MAX_LONG_SIDE, MAX_LONG_SIDE), Image.LANCZOS)
```

Rationale:
- Dataset images can be ~7 MB / 4000px+; sending raw increases latency and token cost.
- 1920px preserves sufficient detail for damage assessment.
- `Image.thumbnail` is in-place and preserves aspect ratio.
- Resized image is NOT saved to disk — used only for the API call.

### Semaphore placement

The `asyncio.Semaphore` is **created once in `dag.py`** and passed into `extract_images`.
It is shared with the intent parser and other DAG branches that also make API calls.
Capacity: **2** (conservative for free tier; increase to 3 if latency is acceptable).

Do NOT create a new semaphore inside `extract_images` — it would have no effect across
concurrent claim runs.

---

## Input / Output

**Input:**
- `image_paths: list[str]` — ordered list of relative image paths
- `claim_object: str`
- `dataset_root: str`
- `semaphore: asyncio.Semaphore` — shared instance from `dag.py`
- `cache: JsonCache | None`

**Output:** `list[VLMExtraction]` — same length and order as `image_paths`

---

## Implementation notes

1. `asyncio.gather` preserves order — results[i] corresponds to image_paths[i].
2. If any single image extraction raises, `gather` propagates the first exception and cancels
   remaining tasks by default.  For production robustness, consider
   `asyncio.gather(*tasks, return_exceptions=True)` and insert a fallback `VLMExtraction`
   for failed images.  The fallback should have `valid_for_review=False` and
   `grounding_description="Extraction failed."`.
3. The semaphore is `async with`, not `await` — must be inside a coroutine.
4. PIL `Image.thumbnail` mutates in place and doesn't raise on small images (no-op if already
   within bounds).

---

## Acceptance criteria

1. `extract_images(["img_a.jpg", "img_b.jpg"], ...)` returns a list of length 2 in correct order.
2. With `Semaphore(1)` and two images, the two `extract_single_image` calls run sequentially
   (verify via mock timing or call-order assertions).
3. With `Semaphore(2)` and two images, both calls start concurrently (verify via mock).
4. Cache hit for image_a does NOT acquire the semaphore; image_b (cache miss) does.
5. A `gather(return_exceptions=True)` variant: if one image raises, the other still succeeds
   and the failed slot contains a fallback `VLMExtraction`.
6. An image with long side 4200px is resized to ≤1920px before the API call (verify with PIL
   mock or by checking `img.size` before and after).

---

## Estimated effort

~45 min

---

## References

- `R3-T2-vlm-gemini-call.md` — `extract_single_image` implementation
- `R3-vlm-extractor.md` §Provider notes — semaphore capacity reasoning
- `code/tools.py` — `file_sha256`, `JsonCache`
- `plans/05-hybrid-dag-agent/post.md` §Concurrency model — semaphore design
