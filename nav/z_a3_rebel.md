# Nav -- z_a3_rebel (the rebels' hideout; base game, not the expansion)

**status:** research-integrated
**last_reconciled:** 2026-12-15
**research_run:** P2 (2026-12-09)

**Type:** main-story zone (optional)
**Linear?:** no
**Chapter:** Act 3

Every line in this file is late-game or story content. Reference numbers `[n]` on `_source:` lines that start `p2 research` are source numbers from the P2 research run; the numbered list is not part of this guide. The wiki's planet list names an "Underground Base", which is an expansion area; this zone is the base game's rebels' hideout, not that place.
_source: p2 research 2026-12-09 [39] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:community-wiki]

## Entry

Optional task "The Aftermath". From the base follow the TUR's tire tracks, through misty anomaly-filled ground; at the first screen-distorting (prism) anomaly take the passage where one exists, since rocks block the main road (PPE).
_source: p2 research 2026-12-09 [30][68] · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game · achievement: I Found You · achievement-hidden: no · trigger_type: progression_ [Confirmed: 2 sources, 2 languages]

## Exit

Back to the base; place pylons at the northern link points (PPE).
_source: p2 research 2026-12-09 [68] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:editorial-non-en]

## Outgoing edges

- `(z_a3_rebel, z_a3_base)` -- fast-travel if pylon-linked, otherwise on foot.
  _source: p2 research 2026-12-09 [30][33] · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Confirmed: 2 sources, 1 language]

## Entry tips (3 max)

1. Go early: the rebels are a missable-trigger; follow the TUR's tire tracks rather than a compass direction (sources disagree on it).
2. Bring the Luminator for the prism anomaly and batteries for exploring; a Supply Package must be crafted and delivered.
3. Treat the first screen-distorting anomaly on the way as a sign you are on the right track.

_source: p2 research 2026-12-09 [30][68][50][51] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game · missable: yes_ [Single source -- verify · class:editorial-en]

## Sequential gates

| # | Gate | Notes | tier |
|---|---|---|---|
| 1 | Find the tire tracks, then the camp | | late-game |
| 2 | A suitcase with the movie "Aliens Have Finally Responded" at the camp, and a "Self Made Mug" in a suitcase on a ledge above | personal items and a movie, missable | late-game |
| 3 | Craft a Supply Package and deliver it | | late-game |
| 4 | On the way: a prism anomaly (destroy its three cores), a Time Dilation anomaly, and a rock blockade guarding the deepest part of a metal deposit that needs a drill, outposts and pylons | | late-game |

_source: p2 research 2026-12-09 [33][30][46][68] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game · missable: yes_ [Single source -- verify · class:editorial-en]

Finding the camp unlocks the achievement "I Found You".
_source: p2 research 2026-12-09 [33][51] · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game · achievement: I Found You · achievement-hidden: no · trigger_type: progression_ [Confirmed: 2 sources, 1 language]

Character-linked gates:

- Only Jan Technician speaks to you at the camp.
  _source: p2 research 2026-12-09 [33][30] · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · entity: jan_technician · entity-status: party_ [Confirmed: 2 sources, 1 language]
  > see npcs/jan_technician.md for full summary
- Path-dependent: with implants chosen, Lena can disable tracking, the rebels return and the achievement "Reunited" unlocks.
  _source: p2 research 2026-12-09 [33][30][68] · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · entity: lena · entity-status: friendly · achievement: Reunited · achievement-hidden: yes · trigger_type: branch · missable: yes_ [Confirmed: 2 sources, 1 language]
  > see npcs/lena.md for full summary
- Path-dependent: with Tabula Rasa chosen, the Technician refuses to return and asks for a pylon link (task "The Longest Day": 120 Metals, 80 Minerals, 40 Rapidium and a Drill Cartridge in the Into Indie run).
  _source: p2 research 2026-12-09 [33][30][68] · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · entity: jan_technician,tabula_rasa · entity-status: party,party · entity-hidden: no,yes_ [Confirmed: 2 sources, 1 language]
  > see npcs/jan_technician.md for full summary
  > see npcs/tabula_rasa.md for full summary

> **Cross-system dependency** -- see `dependencies.md` DEP-023: only the Implants route lets the rebels return; on the Tabula Rasa route the Technician refuses even when helped.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_

## Optional branches / shortcuts

- None; the whole zone is optional.

## Common confusions

- Direction: east ("easternmost end of the map, directly east of your main base; exit and take the route southwest, a climbing spot, an area of distortions, keep moving east"; "rotate the map so your base is on the west end, then go east"), south ("go south"; "south of the map, shelter"), southeast (tire tracks, then a prism anomaly), or "in the direction you first face when exiting the base, through a set of tunnels; climb the tree structure and from the top of the ramp see lights south past the Organics area". Follow the tire tracks and the in-game marker.
  _source: p2 research 2026-12-09 [50][51][61][67][30][33] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Contradicted across sources -- see notes]
- Deadline: before the second Act 3 storm (deltiasgaming, PPE); shortly after the second storm (gamesfuze); after the first storm with the next in 5 to 6 days (PPE); Into Indie Games finds them on Day 54 before the first Act 3 storm on Day 57; a Hard run found them with "two days until the radiation storm". Story choices change anomaly counts, so the window depends on your progress.
  _source: p2 research 2026-12-09 [51][61][50][68][30][74] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game · missable: yes_ [Contradicted across sources -- see notes]
- Deadline, the three-storm rule: with three storms the rebels cannot survive (gamesfuze).
  _source: p2 research 2026-12-09 [51][61][50][68][30][74] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · missable: yes_ [Contradicted across sources -- see notes]
- The movie "Ask Me Something Only I Would Know": PPE puts it at the containers beside the shelter entrance, guides4gamers near the wrecked cargo pod.
  _source: p2 research 2026-12-09 [67][46] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Contradicted across sources -- see notes]

## Soft-lock warnings

- The Alters at the camp die if they are not reached and supplied before the storms.
  _source: p2 research 2026-12-09 [50][51] · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · missable: yes_ [Confirmed: 2 sources, 1 language]

> **Cross-system dependency** -- see `dependencies.md` PON-004: the rebels' hideout must be reached and supplied before the storms or its Alters die (the deadline storm is disputed, limitations.md).
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_

## Saves and travel

Saves as in `z_a3_base.md`. Return on foot, or through a pylon link built for the Technician's request; fast travel only after a pylon link. No hub access point at the camp.
_source: p2 research 2026-12-09 [30][33] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Confirmed: 2 sources, 1 language]

## Sources

Fandom wiki The Aftermath; Into Indie Games Act 3 walkthrough; gamesfuze and deltiasgaming rebel-base guides; PPE.pl "Konsekwencje" and Act 3 pages (Polish); guides4gamers Alien Planet map; ODEEN "REBELS" Part 17 (YouTube captions).
