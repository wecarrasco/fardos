# Local Review: deck list refresh, 2026-11-30

**Reviewed**: 2026-11-30
**Branch**: main
**Decision**: APPROVE

Data only. `decks.json` recaptured from a saved copy of the seller's Linktree;
no code changed.

## What changed

| | 11 Nov | 30 Nov |
|---|---|---|
| Decks | 72 | **63** |
| At 35% | 43 | 0 |
| At 40% | 1 | **42** |
| At 10% | 27 | 21 |
| With no discount | 1 | 0 |

Forty-two decks moved 35% -> 40%. Nine were retired: SAF/ON THE ROAD, the
standalone 40% deck, Final Fantasy Special Edition, both Ninja Turtles decks,
both Aetherdrift decks, Super Heroes, Spider-Man.

## Findings

### MEDIUM
1. **The first run read a 20-day-old file and nearly got committed.**
   `npm run decks:update` reported `0 added, 0 removed, 0 repriced` and wrote
   only a new `capturedAt`. The file's mtime said 10 November -- the browser
   had not finished writing the new save when the script read it; a check
   minutes later showed it replaced, 697,446 bytes becoming 556,828.
   Committing the first result would have stamped a 20-day-old page as
   captured today, which is worse than not refreshing at all, because the
   staleness would then be invisible.

   `git checkout decks.json` undid it and the script was re-run against the
   finished file. **The standing rule held again: `repriced: 0` after a fresh
   save is a signal to check the file's mtime, not a conclusion.** Second time
   this has bitten; next time check the mtime *before* running.

### LOW
1. **72 -> 63 was verified independently of the parser.** A 12.5% drop could
   equally be a truncated save, and `update-decks.ts` refuses an empty list but
   not a partial one. `grep -o 'manabox\.app/decks/[A-Za-z0-9_-]*' | sort -u`
   over the saved HTML counts exactly **63** links, matching the parse, so the
   decks left the seller's page rather than the download.

2. **Carts and wishlists pointing at the nine retired decks** will list those
   lines under "No longer available" -- `resolveCart` reports them rather than
   dropping them, which is the behaviour that exists for exactly this. Nothing
   to do.

3. **The deploy scrapes.** `decks.json` matches the workflow's scrape
   predicate, so the push runs the full ManaBox pass instead of republishing
   around the old index -- correct, since nine decks must leave the index and
   forty-two discounts must change.

## Validation

| Check | Result |
|---|---|
| Saved file stable before reading | Size and mtime unchanged over 3s |
| Deck links in the raw HTML | 63, matching `decks.json` |
| Every deck discounted | `withDiscount: 63` of 63 |
| Diff scope | `decks.json` only |

## Not done

Did not open the Linktree to confirm the nine retirements against the live
page; the saved copy is the evidence. If the seller republishes a retired
deck, the next capture picks it up.
