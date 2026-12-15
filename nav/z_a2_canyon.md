# Nav -- z_a2_canyon (Act 2 canyon map; umbrella for three side branches)

**status:** research-integrated
**last_reconciled:** 2026-12-15
**research_run:** P2 (2026-12-09)

**Type:** main-story zone
**Linear?:** yes (with optional branches)
**Chapter:** Act 2

Reference numbers `[n]` on `_source:` lines that start `p2 research` are source numbers from the P2 research run; the numbered list is not part of this guide. Branches: `z_a2_west.md`, `z_a2_north.md`, `z_a2_south.md`. The act's umbrella task is "The Great Anomaly". Act 2 introduces high climbing walls (Hook Upgrade), Energy Walls and Time Anomalies.
_source: p2 research 2026-12-09 [38][7][14][15] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 1 language]

## Entry

Journey 2 ends and the base stops again in front of flying rocks (the Great Anomaly) east of the base; walk up to the rocks, then talk to the Scientist.
_source: p2 research 2026-12-09 [38][59] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · entity: jan_scientist · entity-status: party_ [Confirmed: 2 sources, 2 languages]
> see npcs/jan_scientist.md for full summary

## Exit

Journey 3 from the Base Navigation console (Day 50 in the Into Indie run), followed by the Interlude (`z_interlude.md`).
_source: p2 research 2026-12-09 [29][35] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 1 language]

## Outgoing edges

| Edge | Type | Condition | Point of no return | tier |
|---|---|---|---|---|
| (z_a2_canyon, z_a2_west) | hub-spoke | none stated | none | progression |
| (z_a2_canyon, z_a2_north) | conditional | Hook Upgrade (high walls); Energy Gates need batteries or the Inversion research | none | progression |
| (z_a2_canyon, z_a2_south) | conditional | Hook Upgrade; an Energy Gate; the southern Rapidium has no pylon link | none | progression |
| (z_a2_canyon, canyon top) | conditional | Hook Upgrade and three high climbs; sensor and towers | none | progression |
| (z_a2_canyon, z_interlude) | one-way story-gate | towers built, four Alters on shifts, Organics in the tank | chapter-bound | progression |

_source: p2 research 2026-12-09 [29][44][15][7][70][38] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en]

The edge to the Interlude is also a point of divergence: the choice made in Act 2 shapes who leaves the base and which endings exist, on top of the chapter-bound loss.
_source: p2 research 2026-12-09 [38][7][33][62] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · entity: tabula_rasa · entity-status: party · entity-hidden: yes_ [Single source -- verify · class:editorial-en]
> see npcs/tabula_rasa.md for full summary

## Entry tips (3 max)

1. Craft the Gravity Sensor and the Hook Upgrade before you climb; high walls cost 3 energy each (Cheaper Climbing halves it), so carry batteries.
2. The sensor interaction fails outside the Alters' working hours (shifts start at 9:00), so assign the four Alters before you try it.
3. Check Organics against Base Mass before using the sensor and leaving the canyon.

_source: p2 research 2026-12-09 [7][44][22][29][38] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 1 language]

## Sequential gates (trunk)

| # | Gate | Notes | tier |
|---|---|---|---|
| 1 | Walk to the anomaly (task "The Great Anomaly") and talk to the Scientist | | progression |
| 2 | Craft a Gravity Sensor: 50 Metals + 20 Minerals, 2 hours of game time | | progression |
| 3 | Research and craft the Hook Upgrade (gear item, 120 Organics) | high walls cost 3 energy each; Cheaper Climbing halves it | progression |
| 4 | Climb route to the canyon top: out of the base, an immediate high climb beside the base, a second high climb, follow the path straight, a third high climb to the top | Energy Walls interrupt parts of the ascent | progression |
| 5 | Two possible sensor spots (purple X markers); reaching either is enough; a large round icon on the ground marks the spot; place it from the radial menu like an outpost | | progression |
| 6 | Research "Neutralizer Tower" (unlocked by the filter conversation) | | progression |
| 7 | Build two Neutralizer Towers (160 Metals + 160 Minerals each) and install both by returning to the same two high spots | | progression |
| 8 | Assign four Alters (Jan excluded) to the towers; the sensor reports an error until they are on shift | shifts start 9:00 | progression |
| 9 | Check Organics against Base Mass, then "Use the Gravity Sensor and leave the canyon" | | progression |

_source: p2 research 2026-12-09 [38][7][44][22][70][71][29][59] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en]

Character-linked gates:

- The Maxwell conversation starts the cure thread; the Scientist's filter conversation unlocks the tower research.
  _source: p2 research 2026-12-09 [29][59] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · entity: maxwell,jan_scientist · entity-status: friendly,party_ [Confirmed: 2 sources, 2 languages]
  > see npcs/maxwell.md for full summary
  > see npcs/jan_scientist.md for full summary
- The Scientist suggests the Gravity Sensor after you approach the anomaly.
  _source: p2 research 2026-12-09 [38][7] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · entity: jan_scientist · entity-status: party_ [Confirmed: 2 sources, 1 language]
  > see npcs/jan_scientist.md for full summary

> **Cross-system dependency** -- see `dependencies.md` DEP-009: leaving the Act 2 canyon needs the Gravity Sensor used, two Neutralizer Towers, four Alters on shift from 9:00, and Organics at least equal to the Base Mass.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

## Optional branches / shortcuts

- `z_a2_west.md` (cave and Enriched Metals), `z_a2_north.md` (forest, Holo Chip, north Rapidium), `z_a2_south.md` (vehicle area, southern Rapidium).
- Polish guide (PPE): the north approach to the canyon top climbs onto a rock to the north (batteries), then east twice destroying anomalies; the south approach is harder.
  _source: p2 research 2026-12-09 [59] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-non-en]

## Common confusions

- The "canyon top" is reached by climbing; there is no separate load. The Great Anomaly is east of the base.
  _source: p2 research 2026-12-09 [70][59] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 2 languages]
- The rebels' later settlement is on the Act 3 map, not here.
  _source: p2 research 2026-12-09 [59][33] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Confirmed: 2 sources, 2 languages]

## Soft-lock warnings

- Time Anomalies speed up the clock inside them.
  _source: p2 research 2026-12-09 [14] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en]
- The sensor interaction fails outside the Alters' working hours.
  _source: p2 research 2026-12-09 [7] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en]

> **Cross-system dependency** -- see `dependencies.md` DEP-006: Energy Walls drain the suit: carry spare Suit Batteries, detour, or research the Inversion (it needs Suit Upgrade II and its two samples).
> **Cross-system dependency** -- see `dependencies.md` DEP-008: high climbs need the Hook Upgrade and cost 3 energy each; Cheaper Climbing and Free Climbing reduce that.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

## Saves and travel

Autosave on sleep. A Travel Pylon next to the gravity-sensor top is recommended, and one near the north side for recharging; recharge stations sit at outposts and pylons. Pylon chains must go around Energy Gates.
_source: p2 research 2026-12-09 [70][29][6][15] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 2 languages]

## Sources

Fandom wiki Act 2 task and research pages; GamePressure 6, 7, 14, 15, 22; Into Indie Games Act 2 walkthrough; xboxplay.games gravity sensor guide (English and Spanish copies); PPE.pl Act 2 pages (Polish).
