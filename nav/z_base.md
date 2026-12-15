# Nav -- z_base (the mobile base, hub of every act)

**status:** research-integrated
**last_reconciled:** 2026-12-15
**research_run:** P2 (2026-12-09)

**Type:** hub
**Linear?:** no
**Chapter:** all (Prologue to Act 3); the Act 3 finale sequence is the last table below

Reference numbers `[n]` on `_source:` lines that start `p2 research` are source numbers from the P2 research run; the numbered list is not part of this guide. The base is a circular structure "akin to a bicycle wheel", and the Command Center holds both the build menu and the Base Navigation console.
_source: p2 research 2026-12-09 [36][27] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

## Entry

From the surface through the airlock or the entrance panel; inside are the lift, Command Center, Comms Room, Machinery, QC room, Womb, Workshop and Kitchen. Every parked base is a fast-travel point.
_source: p2 research 2026-12-09 [27][36][5] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

## Exit

To the surface (airlock), or on a Journey from the Command Center (one-way, Base Navigation console).

## Outgoing edges

| Edge | Type | Condition | Point of no return | tier |
|---|---|---|---|---|
| (z_base, current act surface zones) | hub-spoke | airlock; outposts linked by pylons give fast travel | none | none |
| (z_base, next act's z_base) | one-way (Journey) | Organics in the tank at least equal to Base Mass | chapter-bound (the old map and what you did not carry are lost) | none |
| (z_base, ending) | story-gate | at least one solution for the final-preparation tasks; Ark Sarcophagus; Base Navigation console | permanent (PONR 2) | late-game |

_source: p2 research 2026-12-09 [5][36][20][21][1][41][30] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Confirmed: 2 sources, 1 language]

## Entry tips (3 max)

1. Keep the Machinery radiation barrier on and a Radiation Filter in stock (one filter per day), or radiation rises inside the base.
2. Watch Base Mass against the Organics Tank before every Journey: if Base Mass exceeds the tank the next Journey cannot start, and removing modules is the way to cut mass.
3. A save is made when you end the day in the captain's cabin; see `architecture.md` Support Topology for the save table.

_source: p2 research 2026-12-09 [18][27][20][36][4] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

## Sequential gates

| # | Gate | Notes | tier |
|---|---|---|---|
| 1 | Machinery: turn on the radiation barrier and keep filters stocked | one filter per day | none |
| 2 | Command Center right-hand panel starts the engines (Prologue); later the "Base Navigation" console starts each Journey | | none |
| 3 | Base Mass versus Organics Tank decides whether the engines start | see `architecture.md` Locks and Keys L-18 | none |
| 4 | Base expansion tiers: Tier 2 costs 60 Metals + 40 Minerals (tank 450), Tier 3 120 + 100 (tank 700), Tier 4 240 + 200 (tank 800); tank is 300 at the start | tank gains +150, +250, +100; values may vary by patch | none |

_source: p2 research 2026-12-09 [18][27][8][29][20][21][36][28] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

Five failed modules shut life support down.
_source: p2 research 2026-12-09 [36] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

Design note (zipper, 2026-12-09): gate 4 repeats the per-tier expansion costs and tank sizes from `../items/upgrades.md` on purpose, so the hub file answers "can I leave yet" on its own; `../items/upgrades.md` is the file to correct first.

> **Cross-system dependency** -- see `dependencies.md` DEP-017: one Radiation Filter per day keeps radiation down inside the base.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

### Final sequence (Act 3, after the Interal Tree climb)

| # | Gate | Notes | tier |
|---|---|---|---|
| F1 | Activate the beacon (the signal now goes through) | after the climb | late-game |
| F2 | Final Preparations: at least one solution for each of the two final tasks (The Rescue Team: explosive charges or sleeping gas; The Takeover: autopilot or the RAT) | the tasks lock afterwards | story |
| F3 | Research the Ark Sarcophagus, then build it (the build costs 40 Rapidium) | | late-game |
| F4 | Base Navigation console in the Command Center: point of no return 2 | blocks exploring, quests and base management and stops time; hold the "finalize preparations" option to start the sequence | late-game |
| F5 | Last Goodbyes (remaining Alters) | | story |
| F6 | Comms call, step outside through the airlock to the rescue team, epilogue | | story |

_source: p2 research 2026-12-09 [41][30][1] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:community-wiki]

The Base Navigation console is the trigger of point of no return 2.
_source: p2 research 2026-12-09 [1][41][30] · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Confirmed: 3 sources, 1 language]

> **Cross-system dependency** -- see `dependencies.md` DEP-018: the Beacon is placed at Narrow Cliff; interference is cleared by the Beacon Blockade research and the Luminator, and the beacon activates after the Interal Tree climb.
> **Cross-system dependency** -- see `dependencies.md` PON-006: using the Base Navigation console ends exploring, research, the Workshop and Earth contact, and stops time.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_

> **Cross-system dependency** -- see `dependencies.md` DEP-019: the Ark Sarcophagus and one solution for each final task must be ready before the Base Navigation console is used.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_

## Optional branches / shortcuts

- Carry Mining Outposts and Pylons on the Journey only as far as storage capacity allows; those left behind lose the resources spent.
  _source: p2 research 2026-12-09 [3][28][63] · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · missable: yes_ [Confirmed: 3 sources, 2 languages]

> **Cross-system dependency** -- see `dependencies.md` PON-001: starting a Journey leaves the old map and every outpost or pylon not carried behind.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

## Common confusions

- "Command Center" holds both the build menu and the Navigation console; the console in the last scene is a point of no return, not an ordinary Journey.
  _source: p2 research 2026-12-09 [1][36] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Confirmed: 2 sources, 1 language]

## Soft-lock warnings

- Removing modules is the only way to reduce mass when the tank is too small.
  _source: p2 research 2026-12-09 [21][36] · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]
- Removing the Research Lab once broke an Act 2 main quest (fixed in Patch 1.1.0).
  _source: p2 research 2026-12-09 [79] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:official-pr]
- Starting a Journey with an active rebellion could freeze the start of the next Act, and resources could stay reserved if production was running (both fixed in Patch 2.2.0).
  _source: p2 research 2026-12-09 [80] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:official-pr]

> **Cross-system dependency** -- see `dependencies.md` DEP-016: low morale from hunger, crunch time and too few beds or too little entertainment leads to rebellion, and a Journey during one could freeze the next act (fixed in Patch 2.2.0).
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

## Sources

GamePressure (pages 1, 4, 5, 8, 18, 20, 21), Into Indie Games walkthroughs 27-29, Fandom wiki base and late-game task pages, patch notes 1.1.0 and 2.2.0 (Steam news).
