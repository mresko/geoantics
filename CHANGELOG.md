# Changelog

All notable changes to GeoAntics. Versions follow `MAJOR.MINOR.PATCH`
(see [CLAUDE.md](CLAUDE.md) for the rules). Each released version has a git tag `vX.Y[.Z]`.

## [0.7] - 2026-11-30
- Ants move at 60% of the old speed, so the eating is easier to follow.
- Finding a key is now a clear event: a gold burst on the map, the key flies to its colony, the padlock opens when it lands with a gold glow, and a gold banner names the freed colony and its column.
- Keys are never on the padlocked colony's own colour. Italy, Egypt, Madagascar, Africa, Japan, Sri Lanka and Asia rebuilt for this rule at their targets.
- Sri Lanka made easier: bot win rate target raised from 12% to 25%.
- New world: South America (Colombia, Peru, Brazil, Argentina, boss South America). 20 levels in four worlds; the menu scrolls on phones.
- Daily puzzle: a new colony layout every day on one of the maps, checked winnable in the browser. Sundays and Wednesdays are fog days.
- Undo the last tap, up to 3 times per attempt, also from the "Out of moves" card.
- Hint button: finds a winning line from the current position and highlights the next colony (+15 s).
- Stars per level: clear it, clear it without hints or undo, beat the par time.
- "Out of moves" now says why: which padlock and key, which tied partner, or full slots.
- Hover or press and hold a colony to preview the blocks it would eat; after a tap its blocks are outlined.
- Speed toggle (1x or 2x) on the menu.
- Padlocked colonies show the colour of their key's block, numbered when a level has several keys.
- The Cities swatch in the legend is now visible.
- Iceland rebuilt: its first key sat on the last city block while the only free city colony was too small to reach it. New rule: every key must be reachable in the worst case (builder and daily puzzle). Italy, Europe, Egypt, Kenya, Madagascar, Africa, Sri Lanka, Mongolia, Asia, Colombia, Argentina and South America rebuilt for it.
- Fixed: a zero-size canvas (hidden or resizing frame) could stop the game loop for good.

## [0.6] - 2026-11-22
- Added the level pipeline in `tools/` (builder, data download, level splicer, stored solutions, replay test) and `.gitignore` for the source data. Added `tools/probe.py` for quick difficulty tests and per-level tuning in `levels.py`.
- CLAUDE.md now holds the full project notes from the claude.ai chat plus the versioning rules.
- New eating rule: ants eat the exposed block of their colour nearest the bottom centre of the map, so maps are eaten from the bottom up. Same rule in the game and the level builder.
- All 15 levels rebuilt and rebalanced for the new rule. Maps are unchanged; colonies and their order are new.
- Fairer padlocks: none in the first 3 rows, never two close together, no tied colonies right under a padlock, and no extra padlocks added by the balancer.
- Fixed: test and bot wins were saved as the player's cleared levels and best times. Scripted play now sets `AUTOPLAY` and never touches saved progress.
- Iceland, Europe, Egypt, Kenya and Sri Lanka rebuilt to reach their difficulty targets, with padlock keys on rare colours and a longer search.
- Every level must be won by the naive bot at least 3 times in 60 games, so no level depends on one narrow solution.

## [0.5] - 2026-11-22
- Baseline version moved from Cowork into this repo (`index.html`).
- 15 maps in three worlds (Europe, Africa, Asia), each ending in a boss map.
- Added version number: `VERSION` constant, `<meta name="version">` and a "v0.5" label on the menu.
