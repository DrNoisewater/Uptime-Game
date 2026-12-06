# Handoff notes

Short status for the next session. Old history goes in HISTORY.md (search it, don't read it whole).

## Status (2026-12-06)
- Repo set up, GitHub Pages serves `main` / root at https://drnoisewater.github.io/Uptime-Game/ (Pages switched on by the owner in Settings; the session proxy blocks the Pages API).
- Work branch: `ccr-fdd265b1-szu9it`. Owner merges to `main`.
- After every merge to `main`, give the owner the play link: https://drnoisewater.github.io/Uptime-Game/

## Batch 1: playtest fixes + owner's list
- Reputation: drains 0.0015/s under 95% uptime (was 0.003), grows 0.002/s over 98% (was 0.0008 over 99%). One-time warning toast when it starts slipping.
- Failures at other sites: always toast with a "Go there" button; tabs say "· 2 down", "· breaker!", "· offline".
- Income/s includes the value of tokens going into contracts (S.inc also feeds offline earnings).
- Goal card and goal sheet say what is blocking you (network cap, full slots, reputation, earnings): `goalHint()`.
- Contract buttons read "Take · +$28". Locked upgrades show price; "Needs X first" moved into the description.
- Max 2 toasts at once. Rival-model event half as likely.
- Phone (<900px): stats in a 5-column grid, meters in a 3-column grid, toasts moved below them.
- Tech tree closes from the same Tech button (dock stays on top of the tree), Escape, or any other dock button.
- AI Lab: "How the AI Lab works" box, "Best move now" advice (`aiAdvice()`), revenue estimates (`estRev()`), "% of launch" on products, one toast when the newest product halves.
- Closet basket is now a slatted plastic laundry basket with clothes.
- Tech tree: 7 eras x 4 columns (`ERA_COLS`), 107 nodes (72 new, existing costs from era 3 up raised 1.3x). Board sized from TECH extents.
- Contracts: `JOBS_T`, about 60 names per location tier, `pickJob()` avoids repeats. Extra upgrades: `UP_EXTRA`, 5 per location (colo network caps toned down to 40k/60k).

## Playtest after batch 1 (bot, 2 runs)
- Balanced: Basement 6.5 min, Garage 20 min, Colo 41 min; rep 4-5 stars; 57 of 107 techs at 50 min.
- Cheap gear: Basement 17 min, Garage 32 min.
- Was: stuck in the Basement in every run. Might now be a bit fast (rep climbs to 5 stars); owner to judge.

## Open ideas
- Tech tree: done (era looks, routed traces). Long wires to far chips can still look busy.
- Save the play bot as tools/playtest.js.

## Testing
- Local play bot lives in the session scratchpad, not the repo (offer to add as tools/playtest.js). It serves Three.js from npm because the session can't reach CDNs.
