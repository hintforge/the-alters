# Nav -- z_a1_base (Act 1, near-base side)

**status:** research-integrated
**last_reconciled:** 2026-12-15
**research_run:** P2 (2026-12-09)

**Type:** main-story zone
**Linear?:** yes (with optional branches)
**Chapter:** Act 1

Reference numbers `[n]` on `_source:` lines that start `p2 research` are source numbers from the P2 research run; the numbered list is not part of this guide. The Act 1 map has three parts here: this file (the base's own surroundings), `z_a1_south.md` (southern strip) and `z_a1_lava.md` (lava river and far bank).

## Entry

Journey 1 ends and Act 1 starts at Day 8; the base is parked at a fixed spot.
_source: p2 research 2026-12-09 [3][25] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 1 language]

## Exit

South and east routes (below), or Journey 2 from here after the bridge is built.

## Outgoing edges

| Edge | Type | Condition | Point of no return | tier |
|---|---|---|---|---|
| (z_a1_base, z_a1_south) | optional-branch | Vertara Drill for rock blockades; Climbing Hook for ledges | none | progression |
| (z_a1_base, z_a1_lava) | story-gate | four Bridge Anchors | none | progression |
| (z_a1_base, z_a2_canyon) | one-way (Journey 2) | Organics at least equal to Base Mass | chapter-bound (Act 1 collectibles, planetary-sample veins and outposts not carried are lost) | progression |

_source: p2 research 2026-12-09 [12][28][63][3] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 2 languages]

## Entry tips (3 max)

1. Turn the radiation filters on first, then build up Metals (north deposit, reached with the Climbing Hook), Organics (south) and Rapidium outposts linked by pylons.
2. The southern strip has rock blockades that need the Vertara Drill; the first one belongs to the task "Find a Way Out".
3. Uncollected collectibles are lost when the base leaves, so sweep the south strip before Journey 2.

_source: p2 research 2026-12-09 [28][12][3] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en]

## Sequential gates

| # | Gate | Notes | tier |
|---|---|---|---|
| 1 | Radiation filters on; talk to the first Alter; the Workshop and base-building menu gain items | | progression |
| 2 | Create the second Alter (7 hours) once Rapidium is in stock; one source says the Research Lab module can only be built after he exists, while others list the Research Lab before the Scientist (sources disagree; see `../limitations.md`) | | progression |
| 3 | The north-side metal deposit is reached with the Climbing Hook; the Enriched Metals nearby are highly radioactive | | progression |
| 4 | Mining Outposts: Metals (north), Organics (south, Day 10), Rapidium; linked with Pylons | | progression |
| 5 | East of the base a lava river blocks the path (tasks "Find a Way Out", then "The Lava River") | continues in `z_a1_lava.md` | progression |
| 6 | The first rock blockade to the south needs the Vertara Drill (50 Metals + 20 Organics, one use; cartridges 20 Metals each) | continues in `z_a1_south.md` | progression |
| 7 | Fix the Damaged Chip (20 Metals + 20 Minerals) and install it at the Quantum Computer for Qubit level 2 | | progression |
| 8 | Rapidium Ark (120 Rapidium) unlocks a call that brings the Bridge Anchor blueprints; the Rapidium deposit is south of the base on a rock near a drop-off | | progression |

_source: p2 research 2026-12-09 [28][12][23][63] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en]

Character-linked gates:

- Rapidium Ark 1 (120 Rapidium) unlocks the call to Maxwell, who sends the Bridge Anchor blueprints.
  _source: p2 research 2026-12-09 [28][63] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · entity: maxwell · entity-status: friendly_ [Confirmed: 2 sources, 2 languages]
  > see npcs/maxwell.md for full summary
- One source says the Research Lab is only buildable after the Scientist exists (created once Rapidium is in stock; 7 hours); other guides list the lab first (see `../limitations.md`).
  _source: p2 research 2026-12-09 [28] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · entity: jan_scientist · entity-status: party_ [Single source -- verify · class:editorial-en]
  > see npcs/jan_scientist.md for full summary

> **Cross-system dependency** -- see `dependencies.md` SEQ-006: Rapidium Ark 1 brings the Bridge Anchor blueprints, and four anchors then cross the lava river.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

## Optional branches / shortcuts

- The southern strip (`z_a1_south.md`) for minerals, anomalies and the first chip.

## Common confusions

- "Organics deposit south" and "Rapidium deposit south" are different sites.
  _source: p2 research 2026-12-09 [28][63] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 2 languages]

## Soft-lock warnings

- Uncollected collectibles are lost when the base leaves.
  _source: p2 research 2026-12-09 [3] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · missable: yes_ [Single source -- verify · class:editorial-en]

## Saves and travel

Autosave on sleep; fast travel through pylon-linked outposts and Travel Pylons at rock barriers; the airlock panel is the hub access point.
_source: p2 research 2026-12-09 [5][28] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 1 language]

## Sources

Into Indie Games Act 1 walkthrough; GamePressure 3, 5, 12, 23, 25; PPE.pl Rapidium Ark and Maxwell page (Polish).
