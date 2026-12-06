# BUILD_LOG — news-image-20261205

## What was built

- Entry directory: `~/workspace/makefun/news-image-20261205/`
- Repo files: `main.ts`, `entry.png`, `LICENSE`, `README.md`,
  `.makefun/owner.json`, plus `BUILD_LOG.md` and `SUMMARY.md` (documentation,
  not run by the entry).
- Build notes / intermediates (NOT in the repo):
  `~/workspace/makefun/news-image-20261205-build/` — `compose.py` (Pillow
  composition script), the AI-generated hero strip WebP, and the preview PNG.

## Steps

1. Downloaded the kit (no kit dir existed for this slug) and read
   `competition.yaml` in full: gate PNG/JPEG ≤1 MiB, ≤1024×1024,
   deterministic double run, no network; judge z-ai/glm-5.3-flash pairwise,
   feed-less, weighs date-naming first, then breadth, legibility,
   faithfulness, craft. Prize $100 shared by top 50. Closes 2026-12-07T00:00Z.
2. Researched 5 December 2026 world news via web search (news vertical) and
   verified each story's date. Deliberately kept the Kyiv mall strike out as
   a 5 December event (it was 3 December) and used the third straight day of
   strikes instead; the F-16 crash happened Friday but was reported 5 December.
   See SUMMARY.md for the date notes and sources.
3. Generated the six-scene illustration strip with the media image tool
   (text-free prompt, flat editorial style, 2736×912 WebP). Viewed it: clean,
   no text, all six scenes as requested.
4. Composed the final 1024×1024 front page with Pillow (`compose.py`):
   masthead with the date, hero strip resized to 1024×341, six captioned
   columns each with a source line, navy "ALSO TODAY" footer. Visual check:
   all text legible, no garbled text, no overlapping headlines.
5. Wrote `main.ts` (own code, Node 22 stdlib only: copy entry.png to
   $MAKEFUN_OUTPUT_DIR or /output, plus a local gate sanity check that reads
   PNG/JPEG dimensions from the header).
6. Wrote `README.md` (own words, template badges on top), `LICENSE` (MIT,
   holder vanirahma), `.makefun/owner.json` (wallet
   72A3tDGUkFxab64cHsQfrEo1MEG1uRb9Up7kmXDrisTY).

## Verification

- `MAKEFUN_OUTPUT_DIR=/tmp/runN node main.ts` run 5 times → wrote entry.png
  (596,150 bytes) every time; sha256 identical across all runs:
  `52545cdc4e6455a69a5ce916175e06204c1c6e8f97171e94f39145f1b7b55c00`.
- PNG valid: Pillow `verify()` passes; 1024×1024 px; 596,150 bytes ≤ 1 MiB.
- Visual check of the final image: masthead, date, six scenes, six
  headlines/captions/sources, footer all legible, no garbled text, no overlaps.
- No local grade exists for this competition — the server grades every entry.
