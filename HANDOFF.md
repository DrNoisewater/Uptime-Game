# Handoff notes

Short status for the next session. Old history goes in HISTORY.md (search it, don't read it whole).

## Status (2026-12-06)
- Repo set up, GitHub Pages serves `main` / root at https://drnoisewater.github.io/Uptime-Game/ (Pages switched on by the owner in Settings; the session proxy blocks the Pages API).
- Work branch: `ccr-fdd265b1-szu9it`. Owner merges to `main`.

## Batch 1: playtest fixes + owner's list
- Reputation: drains 0.0015/s under 95% uptime (was 0.003), grows 0.002/s over 98% (was 0.0008 over 99%). One-time warning toast when it starts slipping.
- Failures at other sites: always toast with a "Go there" button; tabs say "· 2 down", "· breaker!", "· offline".
- Income/s includes the value of tokens going into contracts (S.inc also feeds offline earnings).
- Goal card and goal sheet say what is blocking you (network cap, full slots, reputation, earnings): `goalHint()`.
- Contract buttons read "Take · +$28". Locked upgrades show price; "Needs X first" moved into the description.
- Max 2 toasts at once. Rival-model event half as likely.
- Phone (<900px): stats in a 5-column grid, meters in a 3-column grid, toasts moved below them.
- AI Lab: "How the AI Lab works" box, "Best move now" advice (`aiAdvice()`), revenue estimates (`estRev()`), "% of launch" on products, one toast when the newest product halves.
- Closet basket is now a slatted plastic laundry basket with clothes.
- Tech tree: 7 eras x 4 columns (`ERA_COLS`), board sized from TECH extents. Content (new nodes, tiered contract names, extra upgrades) written by a helper.

## Testing
- Local play bot lives in the session scratchpad, not the repo (offer to add as tools/playtest.js). It serves Three.js from npm because the session can't reach CDNs.
