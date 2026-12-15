# The Alters -- Architecture

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-15
**research_run:** P1 (2026-12-09), P2 (2026-12-09) and P3 (2026-12-15)

The paid expansion "The Alters: Last Variable" is mapped in its own sections at the end of the zone graph, the optional content, the support topology and the locks tables (zone ids starting `z_lv_`); the base game's tables above them are unchanged except where P3 settled a gap.

Cross-zone structural primitives. The persona reads this file for all cross-zone reasoning -- lookahead warnings (Rule 2), backtrack queries (Rule 3), reachability checks (Rule 4), locks-and-keys notifications (Rule 5). Per-zone gate lists live in `nav/<zone>.md` and reference this file's graph by edge ID. Drift between this file and per-zone files is a bug; run a consistency pass after each ingestion. Reference numbers `[n]` on `_source:` lines that start `p1 research` are source numbers from the P1 research run; on lines that start `p2 research` and `p3 research` they are source numbers from the P2 and P3 runs (Fandom wiki pages, ShowGamer, Into Indie Games, GameRant, Steam news); the numbered lists are not part of this guide.

## Hintforge manifest

<!-- Read by the reader at session start (see docs/corpus-format.md §3). Bump corpus-core-version only when a change to docs/corpus-format.md would break an older reader; see the Versioning subsection in that doc. game-version-* fields describe the game build the corpus was authored against (player-supplied at setup; required as of v3); they are orthogonal to corpus-core-version (which is the schema axis). -->

```
corpus-core-version: 6
game-version: "Hotfix 2.2.1 (2026-09-10)"
game-version-platform: "PC / Steam"
game-version-as-of: 2026-12-09
vector-extensions: npcs, endings, paths, optional_zones
```

Version note (P1, 2026-12-09): the player answered "latest" at setup. The P1 research read the Steam news feed on 2026-12-09: the newest dated patch is Hotfix 2.2.1 (2026-09-10), after Patch 2.2.0 (2026-08-18), Patch 2.1.0 (2026-07-30), Hotfix 2.0.2 (2026-07-23), Hotfix 2.0.1.182 (2026-07-17) and the Last Variable launch (2026-07-13). The press name "2.0.1" is the first post-expansion build, not the newest. The exact Steam build id (depot or buildid) could not be read without SteamDB, which blocks automated fetches. A legacy Steam beta branch `last_variable_2.0.1` exists for rollback with save compatibility.

Paid expansion (P3, 2026-12-15): "The Alters: Last Variable" (Steam app 3237520, released 2026-07-13) is covered by this corpus. Every patch from 2.0.1 to 2.2.1 was re-read on the Steam news feed; Hotfix 2.2.1 (2026-09-10) is still the newest. The expansion has no acts: it plays in cycles (`../mechanics.md`).
_source: p3 research 2026-12-15 [1][2][3][4][5][6] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:official-pr]

## Vector extensions

<!-- Wizard populates from Step 7 conditional-creation decisions. One entry per extension created. Reader uses this list to route topical questions to the right folder. Semantics are one line each; folders may be absent if the game does not need them. -->

- `npcs/` -- named individual NPCs (any `entity-status`: hostile, friendly, convertible, party, neutral), indexed by `npcs/index.md`. At `corpus-core-version: 5` and later this replaces the legacy `enemies/` folder; hostility is a state via `entity-status: hostile`, not a class identity. Generic-mob combat content continues to route via the `enemy` vector to `mechanics.md` (no folder needed for that). For this game the Alters are the main entries, with `entity-status: party` (including four specialists of the paid expansion), plus four Earth contacts (`friendly`).
- `endings/` -- multiple-endings files indexed by `endings/index.md`
- `paths/` -- branching-narrative path files indexed by `paths/index.md`
- `optional_zones/` -- side content keyed to parent zone IDs from the zone graph

## Zone Graph

**Game-type label:** hub-and-spoke-with-dungeons: the mobile base is the hub and each act is a new surface map with outposts, anomalies and a few set-piece climbs; there is no return to old maps. Inside an act the player roams freely and fast travels. It is not dungeon-linear.
**Localization-mechanism class:** map-system: a hologram/exploration map shows deposits and obstacles; fast travel runs through Mining Outposts and Pylon-connected points.
_source: p1 research 2026-12-09 [7][13][31][29] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:editorial-en]

**Entry node:** z_prologue (the Prologue map; the opening is a prologue before the base is moving)
**Hub nodes:** z_base (the mobile base)
**Source-language set:** Polish (developer country) plus Russian, German, Spanish. The game's supported languages include English, Simplified Chinese, French, German, Japanese, Korean, Polish, Brazilian Portuguese, Russian, Spanish, Turkish and Ukrainian.
_source: p1 research 2026-12-09 [52] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

No public zone graph exists (the wiki has no map page; the guides4gamers and GamePressure maps list markers per act, not edges). The graph below is built from the sources cited per zone file. Zone ids are the researchers' own labels (the game's own name where a source gave one); the base game gives few named sub-areas and no coordinates: `[unlock-chain incomplete -- container/tier unknown]`. P2 added `z_a1_south`, `z_a2_west`, `z_a2_north`, `z_a2_south` and `z_interlude`; `ending` is the last node, reached from `z_base`.
_source: p2 research 2026-12-09 [46][25][72] · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

**Nodes:**

| Zone id | Name | Act | What it contains | tier |
|---|---|---|---|---|
| z_prologue | Prologue map | Prologue | crash capsule, base, comm room, first scanner and organics, outposts, 2 collectible containers | none |
| z_a1_base | Act 1 map, near-base side | 1 | base position, metal and Rapidium deposits, the lava river approach, Damaged Chip repair | progression |
| z_a1_south | Act 1 southern strip | 1 | rock blockades, anomalies, shallow and deep Minerals, the first Damaged Chip container | progression |
| z_a1_lava | Lava river and far bank | 1 | bridge anchors, planetary-sample glowing anomaly beyond the river | progression |
| z_a2_canyon | Act 2 canyon | 2 | energy walls, gravity sensor on the canyon top, high climbing walls (Hook Upgrade), Neutralizer Towers | progression |
| z_a2_west | Act 2 west and cave side | 2 | cave with a time anomaly, Enriched Metals, the first Act 2 Damaged Chip | progression |
| z_a2_north | Act 2 north | 2 | forest of hologram trees (Holo Chip chest), north Rapidium, Interal Vein | progression |
| z_a2_south | Act 2 south | 2 | Organics depot, Surface Exploration Vehicle, southern Rapidium | progression |
| z_interlude | Interlude | between Acts 2 and 3 | scripted walk | progression |
| z_a3_base | Act 3 map | 3 | full map, beacon site at the eastern cliff, deep Organics, mountain trail | late-game |
| z_a3_tree | Interal Tree (top and branches) | 3 | Prism Anomaly cores, Fragmenting Device spot, slide-down exit | late-game |
| z_a3_rebel | Rebels' hideout (base game) | 3 | supplies, pylon link; direction on the map is disputed | late-game |
| z_oasis | The Oasis | 3 | the Scientist's marked path (base game); the paid expansion's own Oasis is `z_lv_oasis` below | story |
| z_base | Mobile base (interior) | all | the modules; hub for all acts; the final sequence | none |

_source: p1 research 2026-12-09 [3][13][15][29][30][34][35][61][81][82][91][92]; p2 research 2026-12-09 [28][29][33][34][35][37][38][39][43] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:editorial-en]

**Edges:**

| From | To | Type | Direction | Condition | Point of no return | Notes | tier |
|---|---|---|---|---|---|---|---|
| z_base | each act map (current act's surface zones) | hub-spoke | two-way inside an act | airlock; fast travel via outposts and pylons linked to the base, not through Energy Gates | none | free fast travel | none |
| z_base | z_base of the next act | one-way (Journey) | forward | Organics in the tank at least equal to Base Mass | chapter-bound | | none |
| z_prologue | z_a1_base | story-gate | one-way | end of the Prologue: first Journey; Organics at least base mass; engines fired from the Command Center | permanent (map lost) | | none |
| z_a1_base | z_a1_south | optional | two-way | Vertara Drill for rock blockades; Climbing Hook for ledges | none | | progression |
| z_a1_south | z_a1_base | fast-travel / hub-spoke | two-way | after pylons are linked | none | | progression |
| z_a1_south | z_a1_lava | conditional | two-way | via the plane items and the anomaly field | none | | progression |
| z_a1_base | z_a1_lava | story-gate | two-way after the bridge | four Bridge Anchors (Polymers, Rapidium Ark 1, the blueprint call) | none | | progression |
| z_a1_base | z_a2_canyon | story-gate | one-way (Journey 2, started from the base) | Organics at least base mass (450 at Tier 2) | chapter-bound | | progression |
| z_a1_lava | z_a2_canyon | story-gate | one-way (Journey 2) | Organics at least base mass; the sunrise comes after the second storm of the act | chapter-bound (Act 1 collectibles, Interal Vein samples, outposts not carried) | | progression |
| z_a2_canyon | z_a2_west | hub-spoke | two-way | none stated | none | | progression |
| z_a2_west | z_a2_canyon | hub-spoke | two-way | none stated | none | | progression |
| z_a2_canyon | z_a2_north | conditional | two-way | Hook Upgrade (high walls); Energy Gates need batteries or the Inversion research | none | | progression |
| z_a2_north | z_a2_canyon | conditional | two-way | as above | none | | progression |
| z_a2_canyon | z_a2_south | conditional | two-way | Hook Upgrade; an Energy Gate; the southern Rapidium has no pylon link | none | | progression |
| z_a2_south | z_a2_canyon | conditional | two-way | as above | none | | progression |
| z_a2_canyon | canyon top | conditional | two-way | Hook Upgrade and three high climbs; sensor and towers (a sub-area of z_a2_canyon, not a node) | none | | progression |
| z_a2_canyon | z_interlude | story-gate | one-way | towers built, four Alters on shifts, Organics in the tank | chapter-bound | | progression |
| z_interlude | z_a3_base | story-gate | one-way | wake in the Womb; the Scientist re-tunes navigation | chapter-bound | | story |
| z_a3_base | z_a3_tree | story-gate | forward until the device is placed | Materializer and Fragmenting Device built; Earth call answered; start in the morning | chapter-bound (PONR 1; temporary: blocks base return, exploring, fast travel and outposts until the device is placed) | | late-game |
| z_a3_tree | z_base | one-way | forward (slide down) | Fragmenting Device placed | none (restores functions) | | late-game |
| z_a3_base | z_a3_rebel | optional | two-way after finding it | task "The Aftermath", before the storms, with the Luminator and batteries | missable-trigger | | late-game |
| z_a3_rebel | z_a3_base | fast-travel / on foot | two-way | pylon-linked, otherwise on foot | none | | late-game |
| z_a3_base | z_oasis | conditional | two-way | the Scientist's private research allowed in Act 2 and Polymers in Act 3 | point-of-divergence | | story |
| z_oasis | z_a3_base | on foot | two-way | the Scientist's marked path | none | | story |
| z_base | ending | story-gate | one-way | Base Navigation console in the final sequence (at least one solution for each final task; Ark Sarcophagus) | permanent (PONR 2: research, workshop and Earth contact end; time stops) | | story |

_source: p1 research 2026-12-09 [3][7][13][15][19][31][34][88]; p2 research 2026-12-09 [5][28][29][33][34][35][38][50][51][1][2][41] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:editorial-en]

The edge z_a2_canyon to z_interlude is also a point of divergence: the choice made in Act 2 shapes who leaves the base and which endings exist.
_source: p2 research 2026-12-09 [38][7][33][62] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:editorial-en]

**Edge types:**
- `story-gate` -- passing this edge advances the story; usually one-way at time of passing
- `one-way` -- direction is permanently fixed
- `optional` -- player's choice; access is permanent
- `hub-spoke` -- connection between hub node and a dungeon/zone; usually bidirectional
- `fast-travel` -- fast-travel network edge
- `conditional` -- access depends on a flag (item, story progress, NG+)

**Point-of-no-return subtypes:**
- `permanent` -- passing locks out the source zone forever
- `chapter-bound` -- access ends at chapter transition, may resume later
- `missable-trigger` -- passing locks out a missable item or quest in another zone
- `point-of-divergence` -- choice gate; alternative branch becomes unreachable

### Last Variable zone graph (paid expansion, P3)

The expansion is a separate campaign with its own fixed underground base, so this graph has no link to the base game's graph above. No public zone graph exists; the nodes are the wiki's region names, and the zone ids (starting `z_lv_`) are this guide's own labels. The wiki lists eight regions that take a Terraformer; the ninth arena the store text counts is read here as the Oasis itself, which is the guide's reading, not a source statement.
_source: p3 research 2026-12-15 [9][12][15][59][7] · capture: web_fetch · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable_ [Hypothesis -- unverified]

**Nodes (early):**

| Zone id | Name | What it contains |
|---|---|---|
| z_lv_base | The Underground Base | the fixed base: Comms Room, Research Lab, Quantum Computer, Cryosleep Chamber, SAM, Command Center |
| z_lv_surface_base | Base arena (surface around the entrance) | organics deposit, geyser, a Tier I Terraformer site, storage and anomalies |
| z_lv_oasis | The Oasis | Rapidium deposit, three Electric Algae, a permanent Phased Rapidium extractor site |
| z_lv_rocky_valley | Rocky Valley | first Metals deposit and outpost, the first Terraformer tree |
| z_lv_narrow_cliff | Narrow Cliff | Tier I Terraformer, Enriched Metal deposit |

_source: p3 research 2026-12-15 [9][24][59][63][15][36] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable_ [Single source -- verify · class:editorial-en]

**Nodes (mid to late):**

| Zone id | Name | What it contains |
|---|---|---|
| z_lv_misty_gorge | Misty Gorge | Tier II Terraformer, the second Field Lab platform |
| z_lv_volcano | Volcano | Mineral deposit, a geyser |
| z_lv_remnants_hollow | Remnants Hollow (ShowGamer: Remains Hollow) | Mineral deposit, the ruined old base, Tier II Terraformer |
| z_lv_waterfall | Waterfall | Tier III Terraformer, outposts, the lower level toward the Lost Journal |
| z_lv_remote_hill | Remote Hill (ShowGamer: Far Hill) | Tier III Terraformer, the third Field Lab site |

_source: p3 research 2026-12-15 [15][59][61][53][2] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:last-variable_ [Single source -- verify · class:editorial-en]

| Zone id | Name | What it contains |
|---|---|---|
| z_lv_depths | The lower levels (the guide's label) | the final conversation and the ending choice |

_source: p3 research 2026-12-15 [46][59][62] · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: dlc:last-variable_ [Hypothesis -- unverified]

The wiki describes the same map as the base game's starting area in its final task; that these are the same map file is not confirmed.
_source: p3 research 2026-12-15 [46] · capture: web_fetch · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: dlc:last-variable_ [Hypothesis -- unverified]

**Edges (early):**

| From | To | Type | Direction | Condition | Point of no return | Notes |
|---|---|---|---|---|---|---|
| z_lv_base | z_lv_surface_base | hub-spoke | two-way | the airlock; outside only in the Cold Phase | none | structures are dismantled before cryosleep |
| z_lv_surface_base | z_lv_rocky_valley | hub-spoke | two-way | open from the start (first Metals deposit, outposts) | none | Rocky Valley is also where the first Terraformer goes; the research result typed this edge story-gate, which contradicts its own condition |
| z_lv_surface_base | z_lv_oasis | conditional | two-way | climb a wall (6 Suit Battery energy) after finding the path past the Rapidium deposit; first done in task Where It All Started | none | getting down needs energy too |
| (any) | (any) | fast-travel | two-way | Mining Outposts give fast travel (to the Metal Outpost, to the base) | none | |

_source: p3 research 2026-12-15 [59][63][12][36] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable · achievement: Space Gardener · achievement-hidden: no · trigger_type: progression_ [Confirmed: 2 sources, 1 language]

**Edges (mid to late):**

| From | To | Type | Direction | Condition | Point of no return | Notes |
|---|---|---|---|---|---|---|
| z_lv_rocky_valley | z_lv_narrow_cliff | conditional | two-way | Terraformer placed; roots or rocks cleared with the Drill upgrade | none | Narrow Cliff has an Enriched Metal deposit |
| z_lv_rocky_valley / z_lv_surface_base | z_lv_misty_gorge | conditional | two-way | Tier II Terraformer placed in Misty Gorge; some routes need a root-barrier drill | none | the Field Lab 2 platform appears only after terraforming |
| (newly opened routes; origin not stated) | z_lv_volcano, z_lv_remnants_hollow | conditional | two-way | root-barrier drills; energy barriers need Suit Batteries | none | both have Mineral deposits |
| z_lv_oasis | z_lv_waterfall | conditional | two-way | drill the wall between the Oasis and the Waterfall | none | a first Electric Algae sits behind the wall |
| z_lv_waterfall | z_lv_remote_hill | conditional | two-way | destroy the next barrier | none | the pink suitcase and Lost Journal route starts in the Waterfall's lower level |

_source: p3 research 2026-12-15 [59][61][53] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:last-variable_ [Single source -- verify · class:editorial-en]

**Edges (final task):**

| From | To | Type | Direction | Condition | Point of no return | Notes |
|---|---|---|---|---|---|---|
| z_lv_base | z_lv_depths | one-way | one-way | after the generator: build the Elevator Section; descend | permanent | final conversation and ending choice |

_source: p3 research 2026-12-15 [46][59][62] · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: dlc:last-variable_ [Confirmed: 2 sources, 1 language]

Edges that change later options: the first Terraformer placement opens the terraformed Rocky Valley; each Field Lab assignment is irreversible and adds an Alter slot.
_source: p3 research 2026-12-15 [36][22][13][61][67] · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:last-variable_ [Confirmed: 3 sources, 1 language]

The generator activation is the point of no return (the wiki and ShowGamer agree); one low-reliability site names the Elevator Section instead (see `../limitations.md`, C-P3-8).
_source: p3 research 2026-12-15 [45][59][74] · capture: web_fetch · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: dlc:last-variable · missable: yes_ [Contradicted across sources -- see notes]

## Chapter ↔ Zone Mapping

The campaign is a Prologue and three acts. Acts 1 and 2 are the largest and Act 3 is the shortest and leads to the ending; a wiki task page also lists an "Interlude" before Act 3. The end-of-act Journey (moving the base) divides the acts, and each act is a new map. Tasks below are the wiki's names and a Polish guide's index.
_source: p1 research 2026-12-09 [7][33][88] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 2 languages]

| Chapter | Zones | Mission notes | tier |
|---|---|---|---|
| Prologue | z_prologue, z_base | Is Anyone Home?, Escape the Sun, First Things First (Organics Matter: scanner, first outpost), A Square Meal (Womb, kitchen), Quantum Computer (the Technician), the first Journey | none |
| Act 1 | z_a1_base, z_a1_south, z_a1_lava, z_base | Common Ground, Radio Silence, Unknown Contact, Find a Way Out (route, hook, drill), The Lava River (Research Lab, bridge anchors, Scientist), The Path Ahead (Rapidium Ark, bridge); first magnetic storm after first Luminator use; Qubit Chip task "A Mysterious Device" | progression |
| Act 2 | z_a2_canyon, z_a2_west, z_a2_north, z_a2_south, z_base | The Great Anomaly (canyon, energy walls, gravity sensor), Neutralizer Towers, and the Journey that ends the act | progression |
| Act 2 (story beats) | z_a2_canyon, z_base | The Value of Life, Something You Should Know, A Thread of Hope, The Clock Is Ticking, Alter Rebellion, and the end-of-act exodus | story |
| Interlude | z_interlude | a scripted walk between Journey 3 and Act 3 | progression |
| Act 3 | z_a3_base, z_a3_tree, z_a3_rebel, z_oasis, z_base | Cleaning Up the Mess, The Womb, Notice the Light, The Way Back (transmitter and beacon), Sky's the Limit (Materializer, Fragmenting Device, Interal Tree climb) and Final Preparations | late-game |
| Act 3 (story beats) | z_oasis, z_base | Last Goodbyes and Jan Dolski's Return - Final Decisions | story |

_source: p1 research 2026-12-09 [3][13][15][25][33][54][73][88]; p2 research 2026-12-09 [35][37][38] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Confirmed: 2 sources, 2 languages]

The paid expansion has no acts. Its 21-task main chain and its optional tasks are listed in `../sections/last_variable.md`; the zones are the `z_lv_` nodes in the zone graph above.
_source: p3 research 2026-12-15 [12][63][59] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable_ [Confirmed: 3 sources, 1 language]

## Optional Content

Collectibles and optional builds; locations by text only, no coordinates. Totals from the guides4gamers tool and Polish act pages: 3 Damaged Chips, 12 collectible containers holding 18 personal items, 9 movies, 10 Interal veins / planetary samples.
_source: p1 research 2026-12-09 [65][81][82][83][91][100][99] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: progression_ [Confirmed: 3 sources, 2 languages]

| Name | Unlock condition | Access window | Parent zone | Recommended chapter | Failure mode | tier |
|---|---|---|---|---|---|---|
| 3 Damaged Chips | explore; fix in the Workshop (needs the Technician's instruction) | the act where found | z_a1_south (1), z_a2_west (1 and the second one's description), z_a2_north (see the contradiction in `z_a2_west.md`) | the act where found | missable | progression |
| 18 personal items in 12 containers (Prologue 2, Act 1 3, Act 2 4, Act 3 3 containers) | contents randomised per run, locations fixed; each item fits one Alter | before the act's Journey | all acts | each act | missable `[location inventory incomplete]` | progression |
| 9 movies | watch in the Social Room (6 free slots) | before the act's Journey | all acts | each act | missable | progression |
| 10 Interal veins / planetary samples | use the Luminator, follow the trail, destroy the core | more appear after each magnetic storm | z_a1_lava onward | each act, after storms | missable, limited | progression |

_source: p1 research 2026-12-09 [65][81][82][83][91][100][99]; p2 research 2026-12-09 [46][31][29][66] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: progression · missable: yes_ [Confirmed: 3 sources, 2 languages]

| Name | Unlock condition | Access window | Parent zone | Recommended chapter | Failure mode | tier |
|---|---|---|---|---|---|---|
| Rapidium Arks 2 to 5 | Lucas's call "Is One Enough?" | until the game ends | z_base | Acts 2 to 3 | always available | progression |
| Holo Chip, then Park with Bench | find the Holo Chip (hologram trees in `z_a2_north`) | Act 2 | z_a2_north | Act 2 | missable | progression |
| Scout Badge (the Worker's pin) | a surface item (northwest near a hill and a radiated metals outpost) | Act 3 | z_a3_base | Act 3 | missable | late-game |
| Gamer's Den, card game, "Jan Detective" | free Dec 2025 update; research | any time | z_base | any | always available | none |
| Relax Mode | free Dec 2025 update | any time | settings | any | always available | none |

_source: p1 research 2026-12-09 [6][84][3][49]; p2 research 2026-12-09 [29][9][67] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: late-game_ [Single source -- verify · class:editorial-en]

### Enumerable collectibles by type (P2)

| Item | Expected total | Located | Notes | tier |
|---|---|---|---|---|
| Damaged Chips | 3 (Act 1: 1; Act 2: 2) | 3 | Act 1: next to a crashed cargo pod near the deep Minerals deposit (task "A Mysterious Device"); Act 2 first: white cargo box on a small rise near the Enriched Metals deposit west of the base; Act 2 second: cargo box on the ground with a pulsating anomaly nearby (north per PPE, forest per Into Indie Games). Missable once the base leaves | progression |
| Collectible containers | 12 (Prologue 2, Act 1 3, Act 2 4, Act 3 3) holding 18 items | 12 listed by act with contents | most locations are relative to a nearby feature `[location inventory incomplete]` | progression |
| Movies | 9 (Prologue 1; Act 1 2; Act 2 3; Act 3 3) | 9 named | "Secret Message from Earth" is awarded with the last of eight others; Act 2 "Mind Wipe" is beside the Surface Exploration Vehicle `[location inventory incomplete]` | progression |
| Interal Veins / Planetary Samples | 10 (Act 1: 2; Act 2: 5; Act 3: 3) | 10 listed | Act 1 second one appears when the sun is dangerously close; Act 2 numbers 2 to 4 after the storm ends, number 5 when the sun is close; samples are research currency, not collectibles | progression |
| Energy wall markers | 6 (Act 2: 4; Act 3: 2) | 6 listed without coordinates | | progression |
| Prism anomaly markers | 3 map markers | 3 listed, no coordinates | Act 3 only; the Interal Tree climb counts them differently (see `z_a3_tree.md`) | late-game |

_source: p2 research 2026-12-09 [31][46][66][29][67][11][47][14][34][2] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: late-game · missable: yes_ [Single source -- verify · class:editorial-en]

Marker totals on guides4gamers: Climb Spots High 17, Medium 53; Collectible containers 12; Damaged Chips 3; Energy Walls 6; Enriched Metals 4; Following Anomalies 35; Interal Veins 10; Metals 25; Minerals 11; Movies 9; Organics 14; Planetary Samples 10; Prism Anomalies 3; Pulsating 12; Rapidium 12; Rock Blockades 28; Static Anomalies 62; Task Related 17; Tasks 60; Time Anomalies 9.
_source: p2 research 2026-12-09 [46] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:editorial-en]

### Planetary samples of the paid expansion (P3)

Sample types (wiki / ShowGamer names): Electro Algae, Polymer Gas, Obsidian Crystal, Old Tech Remains / Old Technology Debris, Fungi / Mushroom. Samples are not used up by experiments and accumulate. A location-organised list exists only in ShowGamer (no map); the counts below are a tally of its text, and no coordinates exist in any source (`[location inventory incomplete]`).
_source: p3 research 2026-12-15 [14][59] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: dlc:last-variable_ [Confirmed: 2 sources, 1 language]

| Region | Algae | Polymer Gas | Obsidian | Old Tech | Fungi |
|---|---|---|---|---|---|
| Oasis | 3 | | | | |
| Rocky Valley | | 3 | 1 | | |
| Base | | 1 | | 4 | |
| Narrow Cliff | 1 | 2 | | 1 | |

_source: p3 research 2026-12-15 [59] · capture: derived · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: dlc:last-variable_ [Single source -- verify · class:editorial-en]

| Region | Algae | Polymer Gas | Obsidian | Old Tech | Fungi |
|---|---|---|---|---|---|
| Misty Gorge | | 1 | 2 | 2 | |
| Volcano | | 1 | 4 | | 1 |
| Remnants Hollow | | 1 | | 3 | 1 |
| Waterfall | 2 | 1 | 1 | | 1 |
| Remote Hill | 2 | | 1 | | 2 |
| Total (all nine regions) | 8 | 10 | 9 | 10 | 5 |

_source: p3 research 2026-12-15 [59] · capture: derived · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: dlc:last-variable_ [Single source -- verify · class:editorial-en]

Expected total 42 by that tally; one low-reliability site says 30 unique planetary samples (C-P3-10). Samples in a region are reachable only once the region is terraformed, except the Oasis and the first Rocky Valley pickups. No sample is stated to be missable: the Hot Phase wipes structures, not samples. Access conditions per sample are in ShowGamer's text and are not copied here.
_source: p3 research 2026-12-15 [59][74] · capture: derived · confidence: low · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: dlc:last-variable_ [Contradicted across sources -- see notes]

Design note (zipper, 2026-12-09): the collectible totals in the tables above are repeated on purpose in `../items/support_items.md`, which holds them by kind, act and owner; this file keys them to parent zones. Neither copy replaces the other.

## Support Topology

Per-zone save, return and fast-travel facts are in the per-zone files (Support sections) and in the table below; the game-wide rules are here.

### Save rules (game-wide)

Before the free update of 2025-12-08 (all rows rest on pages dated June to July 2025):

| Rule | Statement | tier |
|---|---|---|
| Autosave at day end | Progress is saved when the player sleeps in the captain's cabin ("End the day"); the game saves at the end of each day | none |
| No manual or quick save | "You cannot manually save the game. No manual or quick saves are provided." | none |
| Quitting mid-day | Quitting does not save; progress since the last day-end autosave is lost | none |

_source: p2 research 2026-12-09 [4][53][54][55][56][85] · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 5 sources, 1 language]

| Rule | Statement | tier |
|---|---|---|
| Secure Save | The save list is limited and the game overwrites the oldest saves; a "Secure Save" button at the top right of the load screen keeps the chosen save, so it works as the practical manual save (whether it survived the 2025-12-08 rework is not stated in any source read) | none |
| Load screen | Each save lists date, unlocked Alters, supplies and active tasks; loadable from the main and pause menus; days can be replayed | none |

_source: p2 research 2026-12-09 [4][53][54][55] · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 3 sources, 1 language]

Autosave at day start: "The game auto-saves at the start of each day"; the morning save is the recovery point for the late-game climb. This reads differently from the day-end rule and probably describes the same save from the other side of the sleep.
_source: p2 research 2026-12-09 [19][1][2] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]

Update of 2025-12-08: "Saving just got simpler. You can now save automatically upon exiting the game, and during crucial story moments." Playtest saves do not transfer. A pre-release post says autosave now triggers after dialogues with other Alters; Gematsu repeats "a new save system" without detail; a Steam year-in-review post lists an "overhauled save game system".
_source: p2 research 2026-12-09 [57][82][58][83] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:official-pr]

Manual save after the update: no source read describes a manual save, a slot count or Secure Save in the post-update build: `key: unknown` (check the in-game menu). No editorial source read has been revised for the new system.
_source: p2 research 2026-12-09 [85][86] · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:editorial-en]

What a failed day loses:

| Event | Result | tier |
|---|---|---|
| Fainting from radiation | the next day starts at 10:00 in the infirmary | progression |
| Sunrise before the Journey | the campaign is lost; load an earlier save | none |
| Hotfix 2.2.1 | fixed "sunrise wouldn't cause a proper game over"; a save made after a sunrise now causes an instant game over | none |

_source: p2 research 2026-12-09 [17][8][81] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en]

Settled in P3 (2026-12-15): the failed-sunrise rule rests on the official Hotfix 2.2.1 post (2026-09-10): before it, a sunrise did not cause a proper game over; since it, loading an invalid save file created after a sunrise causes an instant game over. The post does not say which campaign it concerns.
_source: p3 research 2026-12-15 [4][30][31] · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

In the expansion, failing the Forced Dormancy or Time to Sleep task is a game over (`../sections/last_variable.md`).
_source: p3 research 2026-12-15 [4][30][31] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable_ [Confirmed: 2 sources, 1 language]

Saves in the paid expansion (P3): an expansion review reports the post-update engine rule as "limited saves return, though you can save and exit at any time now, not just at the start of a new day" (one editorial source; whether the 2025-12-08 manual-save rule works this way in the base game is not tested). This is the only wording found for the manual-save gap.
_source: p3 research 2026-12-15 [69] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:editorial-en]

### Returning to base and fast travel (game-wide)

- Fast travel unlocks in the prologue with the first Mining Outpost; each outpost has a panel; the base has a panel in front of its entrance and an airlock inside; it is free and unlimited, and the destination is chosen in the map window.
  _source: p2 research 2026-12-09 [5][32][64] · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 3 sources, 2 languages]
- A Travel Pylon can sit anywhere but must be linked to the base through more pylons (green lines).
  _source: p2 research 2026-12-09 [5][13] · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]
- Pylon connections cannot run through Energy Walls or narrow passages.
  _source: p2 research 2026-12-09 [13][47] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 1 language]
- Fast travel back to base is not always possible: it needs a pylon chain, and Act 2's southern Rapidium cannot be connected.
  _source: p2 research 2026-12-09 [29] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en]
- Point of no return 1 blocks fast travel, base return and outposts until the Fragmenting Device is placed; point of no return 2 blocks them for good.
  _source: p2 research 2026-12-09 [1] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:editorial-en]
- Whether fast travel advances the clock was not re-confirmed in P2; Into Indie Games shows fast travel used mid-day.
  _source: p2 research 2026-12-09 [27] · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Hypothesis -- unverified]
- Evening: a warning at 20:00 gives 1 minute to return to base, so look for fast-travel points; PPE says after a storm return by 19:00 and after 20:00 you cannot be outside; the wiki says radiation is deadly 21:00 to 6:00 and the airlock locks in those hours. Use 20:00 as the safe rule.
  _source: p2 research 2026-12-09 [18][60][32] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]
- Storms move the evening return time earlier.
  _source: p2 research 2026-12-09 [18][60][32] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Contradicted across sources -- see notes]
- Fainting: Jan "will be transferred to the base by the alters" and wakes the next day in the infirmary at 10:00.
  _source: p2 research 2026-12-09 [17][18] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:editorial-en]

> **Cross-system dependency** -- see `dependencies.md` DEP-007: pylon links cannot pass Energy Walls or narrow passages, and the southern Rapidium in Act 2 cannot be linked, so there is no fast travel back from it.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

### Save stations (per-zone support table)

| Zone | Saves | Return to base | Fast travel | Hub access point | tier |
|---|---|---|---|---|---|
| z_prologue | autosave on sleep; load the day start if wasted; no timer during Journey 1 | walk, or fast travel after the first outpost | after the first Mining Outpost plus three pylons | airlock, lift, entrance panel | none |
| z_a1_base / z_a1_south / z_a1_lava | same | pylon-linked outposts; Travel Pylon at rock barriers | outposts and Travel Pylons | airlock panel | progression |
| z_a2_canyon (and west, north, south) | same | Travel Pylon next to the gravity-sensor top and near the north side; recharge stations at outposts and pylons | Travel Pylons; chains must go around Energy Gates | airlock panel | progression |
| z_interlude | `unknown` (nothing read) | n/a (scripted walk) | `unknown` | n/a | story |
| z_a3_base | same; the update adds exit and story-moment saves | fast travel by outposts and pylons; Hub Pylon research for range | Automatic Outposts and pylons | airlock panel | late-game |
| z_a3_rebel | same | on foot, or by a pylon link built for the Technician's request | only after a pylon link | none | late-game |
| z_a3_tree | the morning autosave is the retry point | blocked until the Fragmenting Device is set; then the game returns Jan into the base | blocked | none | late-game |
| z_oasis | `unknown` | on foot (the Scientist's marked path) | `unknown` | none | story |
| ending (Command Center) | the last save is before the console; "when ready proceed" | none needed | blocked, time stopped | the console itself | late-game |

_source: p2 research 2026-12-09 [8][5][13][27][28][70][29][6][15][57][22][30][33][1][2][34][41] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:editorial-en]

### Last Variable support table (P3)

| Zone | Save | Return to base | Fast travel | Hub access point |
|---|---|---|---|---|
| all surface zones (`z_lv_surface_base` onward) | save and exit at any time (one editorial source); an autosave exists | fast travel back to the base is possible from outposts (two walkthroughs); behaviour at night or in radiation is not described | Mining Outposts (30 Metal); the Pylon Enhancement analysis raises pylon range | the base airlock |
| z_lv_oasis | same | walk back down; fast travel from the Rapidium outpost (walkthrough) | outpost | the airlock |

_source: p3 research 2026-12-15 [69][59][63] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable_ [Confirmed: 3 sources, 1 language]

| Zone | Save | Return to base | Fast travel | Hub access point |
|---|---|---|---|---|
| z_lv_depths | the latest autosave replays the final conversation (so both endings can be seen) | n/a | none | the lift |

_source: p3 research 2026-12-15 [69][59][62] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: dlc:last-variable_ [Confirmed: 3 sources, 1 language]

A "last autosave before the final descent" is named by one low-reliability site, which also advises a manual save before the Elevator Section step; the other sources say only that the latest autosave returns to the final conversation (C-P3-11).
_source: p3 research 2026-12-15 [74][59][62] · capture: web_fetch · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: dlc:last-variable_ [Contradicted across sources -- see notes]

### Fast-travel network

Mining Outposts and Pylon-linked points; every parked base is a fast-travel point. The network is rebuilt on each act's map: pylons and outposts you do not carry are lost at the Journey.
_source: p2 research 2026-12-09 [5][25][28][3] · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 3 sources, 1 language]

### Hub access

Expeditions leave from and return to the base through the Airlock; the airlock also locks at night (see the evening rule above).
_source: p2 research 2026-12-09 [32][5] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 2 languages]

## Locks and Keys

Every row has a key and a reference, or `key: unknown`. "Visible" means visible before the key is held. Notes carry the row's reference numbers (P2 result).
_source: derived from the table below · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

| ID | Lock (zone: description) | Key required | Key source | Visible before key | Notes | tier |
|---|---|---|---|---|---|---|
| L-1 | z_prologue: Organics deposit on a high ledge | Climbing Hook (120 Organics) [27] | Workshop craft (Day 6) [27] | yes | one guide says a roundabout path reaches the Organics area without a hook (see `z_prologue.md`) | none |
| L-2 | z_a1_base: north metal deposit on a ledge | Climbing Hook (energy 2 per climb) [28][6] | craft at the Workshop [27] | yes | [28][6][27] | progression |
| L-3 | z_a1_south: rock blockades ("Find a Way Out") | Vertara Drill (50 Metals + 20 Organics) + Drill Cartridge (20 Metals each; the drill is one-use at first) [12] | craft at the Workshop once unlocked in task "Find a Way Out" | yes (marked blue grid on the map) | [12][28] | progression |
| L-4 | z_a1_south: deep Minerals deposit on a higher shelf | Climbing Hook + 2 suit energy [10] | craft at the Workshop | yes | [10] | progression |
| L-5 | z_a1_base: Qubit level 2 | Qubit Chip (a Damaged Chip repaired for 20 Metals + 20 Minerals) installed at the Quantum Computer [23] | Damaged Chip in a container near the deep Minerals deposit; also needs a conversation with the first Alter [23][28] | no (task "A Mysterious Device" appears on approach) | [23][46][31] | progression |
| L-6 | z_a1_lava: lava river | 4 Bridge Anchors (each 20 Metals + 20 Polymers); research "Bridge Anchor" 10 hours; blueprints from the call after Rapidium Ark 1 [28][63] | craft at the Workshop, with Polymers from the Refinery and a call unlocking Greenhouse polymer production [28] | yes | [28][63] | progression |
| L-7 | Alter creation: Doctor and Guard | level 3 for the Doctor [23] and for the Guard on the Day 14 line [28], and level 1 to 2 for the Miner, Botanist and Refiner [28] | 3 Damaged Chips in total [46] | yes (lifepath list) | one walkthrough's Day 12 text says level 1 still allows all five of these Alters while its Day 14 text says the Doctor and Guard need level 3 | progression |
| L-8 | z_a2: high climbing walls | Hook Upgrade (research, then Workshop craft 120 Organics); each high wall costs 3 energy; Cheaper Climbing halves it [44][7][22] | the Scientist's research, then crafting at the Workshop | yes (two-arrow marker on the map [7]) | [44][7][70] | progression |
| L-9 | z_a2: Energy Walls (6 on the map: 4 in Act 2, 2 in Act 3) | use Suit Batteries, take an alternative path, or research "Energy Gates Inversion" (Qubit level 4, Suit Upgrade II first, then use the Luminator to destroy 2 cores per wall) [15][47][22] | craft at the Workshop, and 2 Planetary Samples for Suit Upgrade II [15] | yes (levitating stones; the suit warns) | [15][47][22] | progression |
| L-10 | z_a2: Time Anomalies | the Luminator (20 Metals + 20 Rapidium) [14] | craft at the Workshop after the Interal Analysis Tool research | yes | weak cores seen only inside [14] | progression |
| L-10b | z_a3: Prism Anomalies | the Luminator (20 Metals + 20 Rapidium) [14] | craft at the Workshop after the Interal Analysis Tool research | yes | Prism Anomalies exist only in Act 3; weak cores seen only inside [14] | late-game |
| L-11 | z_a2_canyon: top of the canyon, sensor spots | Gravity Sensor (50 Metals + 20 Minerals) + Hook Upgrade [7] | craft at the Workshop, and the Scientist suggests it after you approach the anomaly [38][7] | no (spots appear after the sensor is crafted [7]) | [7][70] | progression |
| L-12 | z_a2_canyon: leaving the canyon | 2 Neutralizer Towers (160 Metals + 160 Minerals each) + 4 Alters assigned on shift [7][29] | craft at the Workshop, and research unlocked after the filter conversation [29] | no | time-of-day lock: shifts start 9:00 [7] | progression |
| L-13 | z_a2_north: Park with Bench build | Holo Chip (collectible) unlocks the research; the Scientist researches it; build costs 40 Metals + 60 Minerals and 5 free slots [9] | Holo Chip: chest among hologram trees near a deep Minerals deposit, Act 2 north [9][29] | no (looks like trees) | the Technician asks for it in the "Green Refuge" task [9][29]; his exact flag: `key: unknown` | progression |
| L-14 | z_base: Large Storage (700) | Planetary Sample (1) consumed by the research; Medium Storage research first [20][22] | Interal Vein core in any act [11] | yes (research list) | samples are scarce: 10 in the game [46] | progression |
| L-15 | z_base: Radiation Repulsor, Suit Upgrade, Free Climbing, Automatic Outpost, Food Farm, Advanced Metals and Non-Metals Outpost | one Planetary Sample each (research consumes it) [11][22][28] | Interal Veins: Act 1 x2, Act 2 x5, Act 3 x3 [46] | yes | the sinks outnumber the 10 samples, so the player must choose [11] | progression |
| L-16 | z_base: Magnetic Storm Analysis research | the first magnetic storm experienced [22] | story or time flag (Act 1) | no | [22][40][69] | progression |
| L-17 | z_base: Mask Upgrade (wiki page "Suit Mask Upgrade") | `key: unknown` | `key: unknown` | `unknown` | the page exists in the wiki's page index [88] but was not read | story |
| L-18 | z_base: the Journey | Organics in the tank at least Base Mass (tank 300 / 450 / 700 / 800 by tier) [36][20][21] | outposts, Refinery (ALX), Recycler; remove modules to cut mass | yes (warning shown) | [3][20][21][36] | none |
| L-19 | z_a3_base: the Beacon | Beacon item (about 4 in-game hours to craft) placed at Narrow Cliff in the east [30][37][61] | craft at the Workshop after the Earth call | yes (on the map) | placement was blocked by "signal interference" on Day 55 in one run [30] | late-game |
| L-20 | z_a3: signal blockade | research "Beacon Blockade"; Luminator on 3 interference sources [30][34] | research started in the Research Lab | no | [30][34][61] | late-game |
| L-21 | z_a3_tree: PONR 1 | Materializer Module + Fragmenting Device built; Earth call answered; start in the morning; 5 Suit Batteries and 10 Repair Kits recommended [1][2][34] | built with the Research Lab and the Workshop | no | [1][2][34] | late-game |
| L-22 | z_a3_rebel: the rebels' hideout | task "The Aftermath" active; prism anomaly passed; Supply Package to talk further; pylon link (Drill Cartridge + many Pylons) for the later task [30][33] | craft at the Workshop | no | direction contradicted, see `z_a3_rebel.md` | late-game |
| L-23 | z_oasis: the Scientist's marked path | the Scientist's Private Research allowed in Act 2 and Polymers handed over in Act 3 (story flag) [30][42] | story | no | [30][42] | story |
| L-24 | ending: Base Navigation console | at least one solution for each of the two final tasks; Ark Sarcophagus research [41][30] | Research Lab (the research); the Ark Sarcophagus then costs 40 Rapidium to build [30] | yes (objective text) | PONR 2 [1] | story |
| L-25 | z_base airlock: night lock | time of day (the airlock locks at night: 21:00 per the wiki, a warning at 20:00 per GamePressure) [32][18] | clock | yes | clock contradicted, see Support Topology | none |
| L-26 | z_a2_south: southern Rapidium deposit | Hook + an Energy Gate crossing; "cannot be connected via pylons" [29] | n/a | yes | [29] | progression |

_source: p2 research 2026-12-09 [27][28][12][10][23][46][31][63][44][7][70][15][47][22][14][38][29][9][20][11][69][36][21][3][30][37][61][34][1][2][33][42][41][32][18][6][88][40] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:editorial-en]

Key notes. Interal Veins: the first appears during "Strange Phenomena" with a purple question mark; later ones appear after storms or when the sun is close. Chips: 3 Damaged Chips in total (1 in Act 1, 2 in Act 2); Into Indie Games calls them missable.
_source: p2 research 2026-12-09 [11][46][31] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · missable: yes_ [Confirmed: 3 sources, 1 language]

Conflicting lock rows: in L-1 one guide needs a Climbing Hook for the high-ledge Organics deposit and GamePressure describes a roundabout route without it (the two may mean different deposits); in L-7 the Day 12 and Day 14 texts of one walkthrough give different Qubit levels for the Doctor and Guard (the wiki-style rule is level 3).
_source: p2 research 2026-12-09 [27][13][28][23] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Contradicted across sources -- see notes]

> **Cross-system dependency** -- see `dependencies.md` DEP-003: the Doctor, Guard and Shrink need Qubit Level 3; one walkthrough disagrees on the level for the Doctor and Guard (limitations.md, C6).
> **Cross-system dependency** -- see `dependencies.md` DEP-005: Planetary Samples come only from the ten Interal Veins, and more research wants a sample than exist.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

### Locks and keys of the paid expansion (P3)

Same rules as above: every row has a key or `key: unknown`. Rows are grouped by how late in the expansion they sit. Reference numbers are source numbers from the P3 research run; the numbered list is not part of this guide.
_source: derived from the tables below · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

| ID | Lock (zone: description) | Key required | Key source | Visible before key | Notes |
|---|---|---|---|---|---|
| LV-1 | z_lv_base: Research Lab damaged | Repair Kit [59][63][58] | Workshop, 10 Metal | yes | task New Home |
| LV-2 | z_lv_oasis: climb wall | 6 Energy (Suit Battery charge) [63][59] | Suit and batteries | yes | the descent also needs energy |
| LV-3 | surface: first Cryosleep requirement | Cryosleep Chamber built; 50 Organics per Jan present [10][30][59][63] | Cryosleep Chamber (50 Metals + 65 Rapidium) | yes | a game over if late |
| LV-4 | surface: main Mineral deposit | `key: unknown` [59][72] | | no | ShowGamer: "initially inaccessible"; a forum thread asks if it exists |
| LV-5 | z_lv_rocky_valley: the branchless tree | Tier I Terraformer (30 Metal, 50 Rapidium, 50 Phased Rapidium) [15][36][59] | Workshop, after the Terraformer research | yes | the effect shows after cryosleep |
| LV-6 | surface: rock blockades | Drill Cartridge (20 Metal) [59][63] | Workshop | yes | |

_source: p3 research 2026-12-15 [59][63][58][10][30][72][15][36] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable_ [Confirmed: 2 sources, 1 language]

| ID | Lock (zone: description) | Key required | Key source | Visible before key | Notes |
|---|---|---|---|---|---|
| LV-7 | z_lv_base: Quantum Computer locked | `key: unknown` (sources disagree: ask JanBot to remove the lock, or JanBot cannot and you reprogram it yourself); then the research New Branching Procedure (2 h, 20 Rapidium) [32][59][63] | Research Lab | yes | the lock opens only after the Lab is repaired and the research runs (C-P3-4) |

_source: p3 research 2026-12-15 [32][59][63] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable_ [Contradicted across sources -- see notes]

| ID | Lock (zone: description) | Key required | Key source | Visible before key | Notes |
|---|---|---|---|---|---|
| LV-8 | root barriers | Drilling Through Root Barriers research + Drill; only from inside a terraformed region [37][59] | Research Lab (Exploration; the Geologist finishes it in 3 h 45) | yes | |
| LV-9 | energy barriers | Suit Batteries [59] | | yes | named by ShowGamer; key detail not in the wiki |
| LV-10 | Oasis to Waterfall wall | Drill [59] | Workshop | yes | |
| LV-11 | z_lv_misty_gorge: platform of Field Lab 2 | terraform Misty Gorge first [59][61] | Tier II Terraformer | no | |
| LV-12 | z_lv_remote_hill: high tier of Field Lab 3 | terraform Remote Hill first [59][61] | Tier III Terraformer | no | |
| LV-13 | Proxylium line | Proxylium research unlocked by JanBot after the first Field Lab's cycle [59][67][77] | Field Lab conversation | no | |
| LV-14 | extra Alter slots | Field Lab assignment; not earlier than cycle 4 [13][67][61] | | no | the cycle-4 limit rests on GameRant alone |
| LV-15 | the Geologist's and the Physicist's personal quests | Infirmary [47][48][66] | Command Center | yes | |
| LV-16 | the Chemist's movie | Social Room [49][59] | Command Center | yes | |
| LV-17 | Data Storage in Remnants Hollow | Polygonal Scanner Upgrade [49][59] | Research Lab (Exploration) | no | scan behind the old base |
| LV-18 | pink suitcase in Remote Hill | route through the Waterfall's lower level (through the water) [59][53] | none | yes | |

_source: p3 research 2026-12-15 [37][59][61][67][77][13][47][48][66][49][53] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:last-variable · entity: jan_geologist,jan_physicist,jan_chemist · entity-status: party,party,party · achievement: Caring after all · achievement-hidden: no · trigger_type: collection_ [Single source -- verify · class:editorial-en]
> see npcs/jan_geologist.md for full summary
> see npcs/jan_physicist.md for full summary
> see npcs/jan_chemist.md for full summary

| ID | Lock (zone: description) | Key required | Key source | Visible before key | Notes |
|---|---|---|---|---|---|
| LV-19 | Megafluid line | at least 2 Field Labs; the second Field Lab's cycle conversation [16][17][59] | | no | the wiki also says the Quantum Biofield hypothesis must be falsified (C-P3-7) |

_source: p3 research 2026-12-15 [16][17][59] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:last-variable · achievement: Substance Genius · achievement-hidden: no · trigger_type: progression_ [Contradicted across sources -- see notes]

| ID | Lock (zone: description) | Key required | Key source | Visible before key | Notes |
|---|---|---|---|---|---|
| LV-20 | the descent in the final task | Elevator Section (Command Center) [46][59][62] | | no | |
| LV-21 | the generator (late) | Resistor Arrays / Resistor Blocks + the Core Analysis + the Alternator [45][59] | Workshop; SAM; Research Lab | no | point of no return |

_source: p3 research 2026-12-15 [46][59][62][45] · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: dlc:last-variable · missable: yes_ [Confirmed: 2 sources, 1 language]

> **Cross-system dependency** -- see `dependencies.md` DEP-027.
> **Cross-system dependency** -- see `dependencies.md` DEP-028.
> **Cross-system dependency** -- see `dependencies.md` DEP-029.
> **Cross-system dependency** -- see `dependencies.md` DEP-030.
> **Cross-system dependency** -- see `dependencies.md` DEP-031.
> **Cross-system dependency** -- see `dependencies.md` DEP-032.
> **Cross-system dependency** -- see `dependencies.md` PON-007.
> **Cross-system dependency** -- see `dependencies.md` PON-008.
> **Cross-system dependency** -- see `dependencies.md` PON-009.
> **Cross-system dependency** -- see `dependencies.md` SEQ-016.
> **Cross-system dependency** -- see `dependencies.md` SEQ-017.

## Sources

Gamepressure act, point-of-no-return, fast-travel, save, radiation, research and expansion pages; Fandom wiki Alters, The Alters, task, module, Base, Exploration, Magnetic Storms and Planet pages; Into Indie Games walkthroughs; guides4gamers map and collectibles pages; PPE.pl Polish guide pages; GRYOnline.pl; esports.ru and VGTimes (Russian); xboxplay.games gravity sensor guide; Steam news feed. Fetched 2026-12-09. Expansion (P3, fetched 2026-12-15): Fandom wiki expansion pages (modules, Alters, tasks, regions); ShowGamer walkthrough, Field Lab guide and endings guide; Into Indie Games walkthrough parts 1 to 4; GameRant guides; Loot Level Chill review; Steam news posts and Community threads; the Last Variable Wiki (low reliability, corroboration only).
