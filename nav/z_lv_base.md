# Nav -- z_lv_base (the Underground Base, paid expansion "The Alters: Last Variable")

**status:** research-integrated
**last_reconciled:** 2026-12-15
**research_run:** P3 (2026-12-15)

**Type:** hub (the expansion's fixed base)
**Linear?:** no
**Chapter:** Last Variable (the paid expansion; it has cycles, not acts)

This file covers the base of the paid expansion only. It is not the base game's mobile base (`z_base.md`), and it does not move or Journey. Zone ids in the expansion are the guide's own labels, matched to the names the wiki and walkthroughs use. Reference numbers `[n]` on `_source:` lines that start `p3 research` are source numbers from the P3 research run; the numbered list is not part of this guide.
_source: p3 research 2026-12-15 [1][69][24] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable_ [Confirmed: 3 sources, 1 language]

## Entry

The start of the expansion, after the first cutscene.
_source: p3 research 2026-12-15 [63][59] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable_ [Confirmed: 2 sources, 1 language]

## Exit

The airlock to the surface (`z_lv_surface_base.md`).
_source: p3 research 2026-12-15 [59][63][12] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable_ [Confirmed: 3 sources, 1 language]

The way down to the final level is built late and is one-way; see the last row of the table of outgoing edges.
_source: p3 research 2026-12-15 [46][59][62] · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: dlc:last-variable_ [Confirmed: 2 sources, 1 language]

## Outgoing edges

| Edge | Type | Condition | Point of no return |
|---|---|---|---|
| `(z_lv_base, z_lv_surface_base)` | hub-spoke, two-way | the airlock; outside only in the Cold Phase; structures are dismantled before cryosleep | none |

_source: p3 research 2026-12-15 [59][63][12] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable_ [Confirmed: 3 sources, 1 language]

| Edge | Type | Condition | Point of no return |
|---|---|---|---|
| `(z_lv_base, z_lv_depths)` | one-way | after the generator is switched on: build the Elevator Section, then descend (final conversation and the ending choice) | permanent |

_source: p3 research 2026-12-15 [46][59][62] · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: dlc:last-variable_ [Confirmed: 2 sources, 1 language]

## Entry tips (3 max)

1. Repair the Research Lab first (a Repair Kit costs 10 Metal at the Workshop): the Quantum Computer stays locked until then.
2. Build the Cryosleep Chamber before the first sunrise; the exact last safe day is disputed (see `../limitations.md`, C-P3-1).
3. At the end of every cycle, dismantle the structures you built outside before you sleep.

_source: p3 research 2026-12-15 [59][63][58][30] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable_ [Single source -- verify · class:editorial-en]

## Sequential gates

| # | Gate | Notes |
|---|---|---|
| 1 | Talk to the dying elder Jan; contact JanBot in the Comms Room | |
| 2 | Explore the modules: the Captain's Cabin journal, the locked Quantum Computer, the damaged Research Lab | |
| 3 | Make a Repair Kit (10 Metal, Workshop) and fix the Research Lab | task New Home |
| 4 | Research New Branching Procedure (2 h, 20 Rapidium) | opens the Quantum Computer |
| 5 | Build the Cryosleep Chamber (50 Metals + 65 Rapidium) before the first sunrise | missing it is a game over; see Soft-lock warnings |
| 6 | Quantum Computer: create the first Alter | |
| 7 | Build the Sample Analyzer Module, "SAM" (60 Metals + 50 Rapidium + 60 Organics) | |
| 8 | Command Center building menu: Infirmary, Greenhouse, Social Room, Gamer's Den and storage tanks | |
| 9 | End of every cycle: dismantle structures outside, then use the Cryosleep Chamber | |

_source: p3 research 2026-12-15 [59][63][58][30][32][34][1] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable · missable: yes_ [Single source -- verify · class:editorial-en]

Optional rooms: the Contemplation Room, the Dormitory and the Refinery.
_source: p3 research 2026-12-15 [59][63] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable_ [Single source -- verify · class:editorial-en]

Late in the expansion the Command Center menu also offers the Elevator Section, and the final level sits below it.
_source: p3 research 2026-12-15 [46][59][62] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: dlc:last-variable_ [Confirmed: 2 sources, 1 language]

## Common confusions

- "Cryo Chamber" (ShowGamer) and "Cryochamber" (Into Indie Games, forum) are the Cryosleep Chamber.
- "SAM" is the Sample Analyzer Module, a base module; it is not the Research Lab.
_source: p3 research 2026-12-15 [10][59][63][72][14] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable_ [Confirmed: 4 sources, 1 language]

## Soft-lock warnings

- Forgetting the first sunrise ends the run in a game over (Hotfix 2.2.1 made this a proper game over; a save made after a sunrise now ends the game at once).
  _source: p3 research 2026-12-15 [4][30][31] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable · missable: yes_ [Confirmed: 2 sources, 1 language]
- No Infirmary before the Geologist and Physicist quests, and no Social Room before the Chemist's movie, can stall those quests.
  _source: p3 research 2026-12-15 [47][48][49][59][65] · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:last-variable · missable: yes · entity: jan_geologist,jan_physicist,jan_chemist · entity-status: party,party,party · achievement: Caring after all · achievement-hidden: no · trigger_type: collection_ [Confirmed: 2 sources, 1 language]
  > see npcs/jan_geologist.md for full summary
  > see npcs/jan_physicist.md for full summary
  > see npcs/jan_chemist.md for full summary

## Saves and travel

Save and exit at any time and an autosave exists (one editorial review); the base airlock is the hub access point. Fast travel back to the base is possible from outposts (two walkthroughs).
_source: p3 research 2026-12-15 [69][59][63] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable_ [Confirmed: 3 sources, 1 language]

> **Cross-system dependency** -- see `dependencies.md` DEP-027.
> **Cross-system dependency** -- see `dependencies.md` PON-009.
> **Cross-system dependency** -- see `dependencies.md` SEQ-016.
> **Cross-system dependency** -- see `dependencies.md` SEQ-017.
> **Cross-system dependency** -- see `dependencies.md` SEQ-018.

## Sources

Fandom wiki (base, module and task pages), ShowGamer walkthrough (English edition), Into Indie Games walkthrough parts 1 to 4, Steam news posts, Loot Level Chill review. Fetched 2026-12-15.
