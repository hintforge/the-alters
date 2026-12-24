# The Alters -- Support items (personal items, gifts, movies, chips)

**status:** research-integrated
**last_reconciled:** 2026-12-24
**research_run:** P1 and P2 (2026-12-09)

Personal items are collectibles found on the planet; each "fits" one Alter and can be given in conversation. A gift always gets a positive reaction and there is no wrong gift. The achievement "Not Just An Object" needs at least one item given to every Alter. Everything on an act's map is lost at that act's Journey, so collect before leaving. Reference numbers `[n]` are source numbers from the P1 research run; the numbered list is not part of this guide.

## What exists

Expected totals: 18 personal items in 12 containers (Prologue 2 containers, Act 1 3, Act 2 4, Act 3 3; contents randomised per run, locations fixed), 9 movies (watched in the Social Room), 3 Damaged Qubit Chips (1 in Act 1, 2 in Act 2) and 10 Interal veins that give Planetary Samples. All coordinates are missing from the text sources: `[location inventory incomplete]`.
_source: p1 research 2026-12-09 [91][65][81][82][83][100] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: progression · achievement: Not Just An Object · achievement-hidden: no · trigger_type: collection · missable: yes_ [Confirmed: 3 sources, 2 languages]

The Fandom wiki has item pages named: Acoustic Guitar, Band T-shirt, Bong, Book, Chisel, Class Photo, Lucky Key Chain, Rubber Duck, Scout Badge, Self-Made Mug, Skipping Rope, Soccer Ball, Marked Cards, Night Sky Projector, Pierogi (names only; the items span several acts).
_source: p1 research 2026-12-09 [33][65] · capture: browser_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: late-game · missable: yes_ [Single source -- verify · class:community-wiki]

Design note (zipper, 2026-12-09): the expected totals above are repeated on purpose in the zone-keyed tables of `../nav/architecture.md`. This file holds the collectibles by kind, act and owner; that file keys the same collectibles to their parent zones. Neither copy replaces the other.

> **Cross-system dependency** -- see `dependencies.md` DEP-015: movies are watched only in the Social Room and are lost at the Journey if left on a map.
> **Cross-system dependency** -- see `dependencies.md` SEQ-005: personal items and movies must be collected before each act's Journey.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

## Located by text, by act (names from the Polish guide pages; not complete)

| Act | Items and finds named | tier |
|---|---|---|
| Act 1 | lava lamp, multitool, trading card, yerba kit, a Damaged Chip, a movie | progression |
| Act 2 | two Damaged Chips, projector, rubber duck, toy car, movie, keychain, watch, mug, hoodie, calendar, more movies | progression |
| Act 3 | jump rope, bongo, book, a movie, the Scout Badge (the Worker's pin), an item found at the rebel base | late-game |

_source: p1 research 2026-12-09 [81][82][83] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: late-game · missable: yes_ [Single source -- verify · class:editorial-non-en]

## Where sources disagree

Soccer Ball: the Miner's gift (the wiki and guides4gamers; IntoIndieGames, which names the Worker, is the odd one out). Skipping Rope: the Refiner's gift on the wiki, found in the Prologue (IntoIndieGames' Day 2 walk passes the capsule that holds it; one Polish guide says Act 3). Lava Lamp and Multitool belong to the Technician in every source.
_source: p1 research 2026-12-09 [65][91][99][83] ; https://the-alters.fandom.com/wiki/Collectibles (read 2026-12-24) · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: progression · entity: jan_miner,jan_worker,jan_technician · entity-status: party,party,party_ [Confirmed: 2 sources, 1 languages]

## Key story items

- Holo Chip (Act 2): finding it unlocks the Park with Bench module; it is in a chest among the hologram trees in the Act 2 north area (`nav/z_a2_north.md`). missable: yes.
  _source: p1 research 2026-12-09 [3][32] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: progression · achievement: The Ultimate Builder · achievement-hidden: no · trigger_type: collection · missable: yes_ [Confirmed: 2 sources, 1 language]
- Scout Badge (Act 3): a pin on the planet surface that the Worker wants. missable: yes.
  _source: p1 research 2026-12-09 [3][37] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: late-game · entity: jan_worker · entity-status: party · achievement: A place in people's hearts · achievement-hidden: no · trigger_type: branch · missable: yes_ [Confirmed: 2 sources, 1 language]
  > see npcs/jan_worker.md for full summary
- Damaged Qubit Chips: missing one caps your Qubit Level, Alter count and research. missable: yes.
  _source: p1 research 2026-12-09 [100][81][82][91] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · achievement: Who else is there? · achievement-hidden: no · trigger_type: progression · missable: yes_ [Confirmed: 3 sources, 2 languages]
- Planetary Sample veins: the wiki gives each act two magnetic storms (one Act 2 run records only one) and more veins appear after each storm or when the sun is dangerously close; leaving the map early loses them. missable: yes.
  _source: p1 research 2026-12-09 [61][64]; p2 research 2026-12-09 [46][11][40][29] · capture: browser_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · missable: yes_ [Contradicted across sources -- see notes]

> **Cross-system dependency** -- see `dependencies.md` DEP-002: each Damaged Chip becomes a Qubit Chip that raises the Qubit Level, Alter slots and research; a missed chip caps all three.
> **Cross-system dependency** -- see `dependencies.md` SEQ-004: Interal Veins must be used before the Journey, and more appear after storms.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

> **Cross-system dependency** -- see `dependencies.md` SEQ-014: the Act 3 Scout Badge leads to the Worker's last achievement.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_

## Sources

Fandom wiki Collectibles page; guides4gamers collectibles list; PPE.pl act 1, 2 and 3 collectible pages (Polish); IntoIndieGames gifts and chips guides. Fetched 2026-12-09.
