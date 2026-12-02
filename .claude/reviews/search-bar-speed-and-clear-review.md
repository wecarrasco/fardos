# Local Review: the search bar stops freezing, and gets a clear button

**Reviewed**: 2026-12-01
**Branch**: main
**Decision**: APPROVE

Typing or backspacing in the main search bar stalled. It was not network:
search runs on the loaded index. A short query ("s") draws up to 2000 rows,
and every row asked `betterDealFor`, which scanned the whole catalogue
(~8.5k cards) per call. Measured against the real index: 593 ms per keystroke
before, 4.8 ms after (index build included).

## Findings

### CRITICAL / HIGH
None.

### MEDIUM
1. **Root cause fixed in the shared code** -- `otherDecksWithCard` now reads a
   `printingKey -> Map(deck -> copies)` table built once per index object and
   held in a `WeakMap`, so a freshly fetched index gets a fresh table and the
   old one is collected. Nothing in `web/` mutates `index.decks` or a deck's
   `cards` after load (grepped), so the cache cannot go stale. Both callers,
   the search rows (`betterDealFor`) and the preview, get the speed-up with no
   signature change.

2. **Behaviour preserved** -- Map iteration keeps deck order, the existing
   stable sort by discount runs after it, and decks totalling zero copies are
   still skipped, as before. `test/discount.test.ts` passes unchanged; full
   suite 380/380.

### LOW
1. **Clear button** -- a real `<button>` with `aria-label`, hidden while the
   box is empty, shown again when `?q=` pre-fills it. Clicking it reuses the
   existing `input` (debounced search, which falls back to browse-all) and
   `change` (URL) handlers rather than duplicating them, then returns focus.
   The native WebKit cancel glyph is hidden on `#q` only, so there are not two
   X's; the wishlist field keeps its native one.

2. **Not verified in a browser** -- the local preview was not run this
   session. Worth a look at the button's vertical centring on a phone.
