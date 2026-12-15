# Nav -- z_a3_base (Act 3 map: base site and surroundings)

**status:** research-integrated
**last_reconciled:** 2026-12-15
**research_run:** P2 (2026-12-09)

**Type:** main-story zone
**Linear?:** yes (with optional branches)
**Chapter:** Act 3

Reference numbers `[n]` on `_source:` lines that start `p2 research` are source numbers from the P2 research run; the numbered list is not part of this guide. Every line in this file is late-game or story content except where marked.

## Entry

Day 53; the base is parked at the rendezvous point.
_source: p2 research 2026-12-09 [62][30] · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Confirmed: 2 sources, 2 languages]

At Act 3 start the Alter chosen by the Act 2 treatment decision attacks and three Alters leave in the TUR.
_source: p2 research 2026-12-09 [62][30] · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Confirmed: 2 sources, 2 languages]

## Exit

Point of no return 1 at the Interal Tree (`z_a3_tree.md`), then point of no return 2 at the Base Navigation console (`z_base.md`). There is no further Journey.
_source: p2 research 2026-12-09 [1][2][34][30] · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Confirmed: 3 sources, 2 languages]

## Outgoing edges

| Edge | Type | Condition | Point of no return | tier |
|---|---|---|---|---|
| (z_a3_base, z_a3_rebel) | optional-branch | task "The Aftermath", with the Luminator and batteries, before the storms | missable-trigger | late-game |
| (z_a3_base, z_a3_tree) | story-gate | Materializer + Fragmenting Device built; Earth call answered; start in the morning | chapter-bound (temporary, until the device is placed) | late-game |
| (z_a3_base, z_oasis) | conditional | Scientist's coordinates (see `z_oasis.md`) | point-of-divergence | story |
| (z_a3_base, ending) | one-way | via `z_base.md` final sequence | permanent (PONR 2) | late-game |

_source: p2 research 2026-12-09 [33][50][51][61][68][1][2][34][30][42] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:editorial-en]

## Entry tips (3 max)

1. Craft the Beacon (about 4 in-game hours) and place it at the cliff by the ocean at the eastern end of the map before exploring or linking outposts; if the signal is blocked, return to base and research "Beacon Blockade".
2. Metal is scarce and deposits are few: place Automatic Outposts early. You need not collect outposts at the end of this act.
3. Anomalies respawn after each storm, so do not clear everything early.

_source: p2 research 2026-12-09 [30][37][61] · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Confirmed: 2 sources, 2 languages]

## Sequential gates

| # | Gate | Notes | tier |
|---|---|---|---|
| 1 | Contact Earth | | late-game |
| 2 | Craft the Beacon (about 4 in-game hours); place it at the Narrow Cliff, the "cliff by the ocean" at the eastern end of the map | go east before exploring or linking outposts | late-game |
| 3 | Day 55 in one run: signal interference blocks the placement; return to base | see Common confusions | late-game |
| 4 | Place Automatic Outposts at the south Organics deposit, the metal deposits, the north Enriched Metals deposit and the Minerals deposit, plus a ledge pylon near the "large tree-like structure" | Act 3 has fewer deposits and metal is scarce | late-game |
| 5 | Research "Beacon Blockade"; expose three interference sources with the Luminator (the Organics deposit; the field leading to the rebel base; one farther out) | | late-game |
| 6 | Materializer Module research, craft the Fragmenting Device, answer the Earth call | then point of no return 1 (`z_a3_tree.md`) | late-game |
| 7 | After point of no return 1: activate the beacon, then the final sequence in `z_base.md` | | late-game |

_source: p2 research 2026-12-09 [30][37][61][34][41] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:editorial-en]

Character-linked gate: the Earth contact is Agatha Wilson or Maxwell, depending on the Act 2 choice.
_source: p2 research 2026-12-09 [37] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · entity: agatha,maxwell · entity-status: friendly,friendly_ [Single source -- verify · class:community-wiki]
> see npcs/agatha.md for full summary
> see npcs/maxwell.md for full summary

> **Cross-system dependency** -- see `dependencies.md` DEP-018: the Beacon is placed at Narrow Cliff; interference is cleared by the Beacon Blockade research and the Luminator, and the beacon activates after the Interal Tree climb.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_

> **Cross-system dependency** -- see `dependencies.md` DEP-022: the Act 2 route fixes the corporate partner and the Act 3 Earth contact: Lena and Agatha on the Implants route, Maxwell on the Tabula Rasa route.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_

## Optional branches / shortcuts

- The rebels' hideout (`z_a3_rebel.md`).
- Wood and the Sculptor: a strange rock near the Rapidium deposit.
  _source: p2 research 2026-12-09 [30] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: late-game_ [Single source -- verify · class:editorial-en]

## Common confusions

- Beacon at first placement: the wiki describes a cutscene in which the beacon activates and then fails, after which the Scientist theorises a barrier; Into Indie Games has signal interference stopping the placement on Day 55. The order may differ by run or branch.
  _source: p2 research 2026-12-09 [37][30] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · entity: jan_scientist · entity-status: party_ [Contradicted across sources -- see notes]
  > see npcs/jan_scientist.md for full summary
- The beacon is on "Narrow Cliff" (east); the rebels' shelter is described as east, south or "in the direction you first face", depending on the writer (see `z_a3_rebel.md`).
  _source: p2 research 2026-12-09 [37][61][33][50][51] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Contradicted across sources -- see notes]

## Soft-lock warnings

- Anomalies respawn after each storm (a storm in 3 to 4 nights restores them), so do not clear everything early; PPE says you need not collect outposts in this act because the game ends here.
  _source: p2 research 2026-12-09 [61] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:editorial-non-en]

## Saves and travel

Saves as before, plus the free-update saves on exit and at crucial story moments; fast travel through Automatic Outposts and pylons, with the Hub Pylon research for range.
_source: p2 research 2026-12-09 [57][22][30] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:official-pr]

## Sources

Fandom wiki Act 3 task pages; Into Indie Games Act 3 walkthrough; PPE.pl Act 3 pages (Polish); GamePressure 1, 2, 22; Steam news (2025-12-08 update).
