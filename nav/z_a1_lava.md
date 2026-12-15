# Nav -- z_a1_lava (Act 1 lava river and far bank)

**status:** research-integrated
**last_reconciled:** 2026-12-15
**research_run:** P2 (2026-12-09)

**Type:** main-story zone
**Linear?:** yes
**Chapter:** Act 1

Reference numbers `[n]` on `_source:` lines that start `p2 research` are source numbers from the P2 research run; the numbered list is not part of this guide.

## Entry

Reach the river bank east of the base.
_source: p2 research 2026-12-09 [28] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en]

## Exit

Journey 2 (one-way), started from the base, not from the far bank.

## Outgoing edges

- `(z_a1_lava, z_a2_canyon)` -- one-way story-gate, chapter-bound: needs mass at or below the tank (450 at Tier 2) and the sunrise still ahead (it comes after the second storm of the act). Act 1 collectibles, Interal Vein samples and outposts not carried are lost.
  _source: p2 research 2026-12-09 [28][63][3] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · missable: yes_ [Confirmed: 2 sources, 2 languages]

## Entry tips (3 max)

1. Four Bridge Anchors are needed: two before the lava and two on the far side (installation points glow on the map).
2. Anchors cost Polymers, which come from the Refinery; make the Polymers before you start placing.
3. Pick up the detour items before crossing, then gather Organics for the Journey and dismantle modules if the mass is too high for the 450 tank.

_source: p2 research 2026-12-09 [28][63] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 2 languages]

## Sequential gates

| # | Gate | Notes | tier |
|---|---|---|---|
| 1 | "The Lava River" opens after the research "Crossing the Lava River" is finished; then "The Path Ahead" | | progression |
| 2 | Build Rapidium Ark 1 (120 Rapidium); the call brings unfinished Bridge Anchor blueprints; the research "Bridge Anchor" takes 10 hours | | progression |
| 3 | Polymers (Refinery; the Greenhouse can also produce them once unlocked) feed the anchors: each costs 20 Metals + 20 Polymers; four are needed | | progression |
| 4 | Two anchors are placed before the lava, two on the far side | installation points glow on the map | progression |
| 5 | Detour before crossing for the Band T-shirt and the Night Sky Projector; then install the last anchors and cross the light bridge | personal items, missable | progression |
| 6 | Beyond the bridge, gather Organics for the Journey; the Tier 2 tank is 450, so dismantle modules to cut mass | | progression |
| 7 | Journey 2 starts from the base: "due to limited storage capacity you'll be forced to leave behind several Pylons and Outposts" | | progression |

_source: p2 research 2026-12-09 [28][63] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · missable: yes_ [Confirmed: 2 sources, 2 languages]

Character-linked gates:

- The Scientist finishes "Crossing the Lava River" research, then researches "Bridge Anchor"; Maxwell sends the unfinished blueprints after Rapidium Ark 1.
  _source: p2 research 2026-12-09 [28][63] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · entity: jan_scientist,maxwell · entity-status: party,friendly_ [Confirmed: 2 sources, 2 languages]
  > see npcs/jan_scientist.md for full summary
  > see npcs/maxwell.md for full summary
- Polymer production in the Greenhouse is unlocked by a call from Lena.
  _source: p2 research 2026-12-09 [28] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · entity: lena · entity-status: friendly_ [Single source -- verify · class:editorial-en]
  > see npcs/lena.md for full summary

> **Cross-system dependency** -- see `dependencies.md` SEQ-006: Rapidium Ark 1 brings the Bridge Anchor blueprints, and four anchors then cross the lava river.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

## Optional branches / shortcuts

- The detour for the Band T-shirt and the Night Sky Projector before crossing.

## Common confusions

- GamePressure's drill page places the first blockade in "Find a Way Out"; the lava river is a different obstacle.
  _source: p2 research 2026-12-09 [12] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en]

## Soft-lock warnings

- The two Act 1 planetary samples are tied to Interal Veins that appear later (one only when the sun is dangerously close), so they are missable if the base leaves; one is spent by the "Advanced Non-Metals Outpost" research in the walkthrough.
  _source: p2 research 2026-12-09 [46][11][28] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · missable: yes_ [Confirmed: 3 sources, 1 language]

> **Cross-system dependency** -- see `dependencies.md` SEQ-004: Interal Veins must be used before the Journey, and more appear after storms.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

## Saves and travel

Saves and fast travel as in `z_a1_base.md`; pylons and outposts left behind at the Journey must be rebuilt.
_source: p2 research 2026-12-09 [5][28] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 1 language]

## Sources

Into Indie Games Act 1 walkthrough; GamePressure 11, 12; PPE.pl Rapidium Ark and bridge page (Polish); guides4gamers map.
