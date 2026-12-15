# Nav -- z_a3_tree (Interal Tree top and branches; point of no return 1)

**status:** research-integrated
**last_reconciled:** 2026-12-15
**research_run:** P2 (2026-12-09)

**Type:** main-story zone
**Linear?:** yes
**Chapter:** Act 3

Every line in this file is late-game content. Reference numbers `[n]` on `_source:` lines that start `p2 research` are source numbers from the P2 research run; the numbered list is not part of this guide.

## Entry

Task "Sky's the Limit". Order: build the Materializer Module and the Fragmenting Device, answer the Earth call, then "go to the designated point and call the Scientist (start in the morning)": the end of the upper mountain trail near a deep Organics Deposit Area.
_source: p2 research 2026-12-09 [2][1][34] · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Confirmed: 2 sources, 1 language]

## Exit

Back inside the base: at the top you exit by the opposite end of the highest branch, the interaction slides Jan down, and the game puts Jan back inside the base with functions restored.
_source: p2 research 2026-12-09 [2][34] · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Confirmed: 2 sources, 1 language]

## Outgoing edges

- `(z_a3_tree, z_base)` -- one-way, conditional (Fragmenting Device placed); restores functions.
- `(z_a3_base, z_a3_tree)` -- point of no return, chapter-bound until the device is placed (also a missable-trigger).
  _source: p2 research 2026-12-09 [1][2][34] · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Confirmed: 2 sources, 1 language]

## Entry tips (3 max)

1. Prepare at least 5 Suit Batteries and at least 10 Repair Kits, and start early in the morning (a new autosave is made at the start of the day).
2. Until the Fragmenting Device is set, returning to base, exploring, fast travel and outposts are blocked.
3. Carry the Luminator drawn: anomalies cost an anomaly shield or add radiation, and 100% radiation faints you and fails the task.

_source: p2 research 2026-12-09 [2][1][34] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:editorial-en]

## Sequential gates

| # | Gate | Notes | tier |
|---|---|---|---|
| 1 | Prepare: at least 5 Suit Batteries, at least 10 Repair Kits, an early-morning start | | late-game |
| 2 | Interact at the point: the point-of-no-return notice appears | return, exploring, fast travel and outposts are blocked until the device is set | late-game |
| 3 | The tree is "materialized"; climb the large branches along a linear path with dead ends hidden by prism distortion | two prism anomalies on the path, one at the peak | late-game |
| 4 | Anomalies: touching one costs an anomaly shield or adds radiation; 100% radiation faints and fails the task | carry the Luminator drawn | late-game |
| 5 | Climbing walls cost 1 to several segments of battery each unless Free Climbing is researched | | late-game |
| 6 | At the top destroy 3 blue Prism cores and place the Fragmenting Device on the blue-marked spot next to the crystal tree | | late-game |
| 7 | Exit by the opposite end of the highest branch | the game puts Jan back inside the base | late-game |

_source: p2 research 2026-12-09 [1][2][34] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game · missable: yes_ [Single source -- verify · class:editorial-en]

## Optional branches / shortcuts

- Free Climbing (a Planetary Sample research) is optional.
  _source: p2 research 2026-12-09 [2] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:editorial-en]

## Common confusions

- The map markers show 3 Prism Anomalies, while the climb is described with two prism anomalies on the path and one at the peak (wiki) or "3 blue cores" at the top (GamePressure); the counts are not reconciled.
  _source: p2 research 2026-12-09 [34][2][14][46] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Contradicted across sources -- see notes]

## Soft-lock warnings

- Time limit: "a limited amount of time to climb"; the Into Indie run lists Day 61.
  _source: p2 research 2026-12-09 [34][30] · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Confirmed: 2 sources, 1 language]
- Recovery: load the start-of-day autosave and repeat the last steps.
  _source: p2 research 2026-12-09 [1] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:editorial-en]

> **Cross-system dependency** -- see `dependencies.md` PON-005: interacting at the Interal Tree point blocks return, exploring, fast travel and outposts until the Fragmenting Device is placed.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_

## Saves and travel

The morning autosave is the retry point. Return to base and fast travel are blocked until the Fragmenting Device is set; then the game returns Jan into the base. No hub access point on the tree.
_source: p2 research 2026-12-09 [1][2][34] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:editorial-en]

## Sources

GamePressure "Is there a point of no return?" and "How to climb the Interal Tree"; Fandom wiki Sky's The Limit; Into Indie Games Act 3 walkthrough.
