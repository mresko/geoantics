# Changelog

All notable changes to GeoAntics. Versions follow `MAJOR.MINOR.PATCH`
(see [CLAUDE.md](CLAUDE.md) for the rules). Each released version has a git tag `vX.Y[.Z]`.

## [0.7.2] - 2026-12-01
- Holiday cheer: from 1 December to 6 January, strings of twinkling Christmas lights run around the edges of the screen and light snow falls behind the game. Switch them off with the bulb button on the menu or the L key. With "reduce motion" on, the lights shine steadily and there is no snow.

## [0.7.1] - 2026-12-01
- Stamp book: every cleared map adds a postage stamp with a landmark drawing (Tallinn's towers, Pisa, Giza, the Taj Mahal, Machu Picchu and more) and a postmark with the date you cleared it. Tap a stamp to open its page with the map, the fact, your stars and best time, and flip through your stamps. Open it from the "Stamps" button on the menu or the B key. The win card shows the new stamp the first time you clear a map.
- Daily streak: the daily puzzle row on the menu shows your streak and nudges you to keep it. The stamp book has a calendar of solved daily puzzles (browse past months), with current streak, best streak and total solved.
- Share result: the daily puzzle win card has a "Share result" button. It shares or copies the date, map, stars, time, streak and a small emoji picture of the map (no colony spoilers) with the game link.
- Colour-blind safety: every colony, slot, padlock key dot and legend entry shows a terrain icon (fence, tree, furrows, waves, buildings, peaks, dunes, snowflake). New "High contrast" colour option on the menu whose eight colours stay distinct for the common kinds of colour blindness.
- Sound and vibration: tap, blocked tap, ants eating, key found, padlock opening, win and loss. "Sound on/off" toggle on the menu. All sounds are generated in the browser.
- Guided start: the first level points a hand at a good colony for the first three taps, and short tips with a highlight explain slots, fog, padlocks, keys and tied colonies the first time each appears (shown once).
- Pause: tap the timer, press P or Esc, or switch away from the game. The timer stops.
- Bigger board on tall phones, larger legend, larger tap areas for the top buttons, and tie chips under the columns wrap to a second row instead of overlapping.
- Respects the system "reduce motion" setting: no particle bursts, pulses or bounces.
- Keyboard and screen reader: keys 1 to 9 send a column, U undo, H hint, P pause, S read the board, Enter for card buttons and the menu. A live region reads out messages, cards and the board state.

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
