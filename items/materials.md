# The Alters -- Materials (resources, mining, storage, production)

**status:** research-integrated
**last_reconciled:** 2026-12-15
**research_run:** P1 and P2 (2026-12-09)

Reference numbers `[n]` are source numbers from the P1 research run; the numbered list is not part of this guide. Costs of modules are in `upgrades.md`; recipes for crafted items are in `consumables.md`.

## Resources: cross-checked by two publications

| Resource | Where it comes from (container level) | Rate, use and limit | tier |
|---|---|---|---|
| Organics | Organics Deposit Areas (blue smoke on the map). Scan for the deepest point; the water-drop icon shows where the outpost goes; build an outpost plus pylons, then fast travel to the outpost and mine by hand or assign an Alter | 14 Organics per cycle (1:00 on Standard economy, 1:40 on Challenging). Fuel for the Journey, cooking mush and crafting. Kept in a separate Organics Tank that does not count against storage; the tank grows only with Base Expansion (250 early example, 800 at level 4) | none |
| Rapidium | Rapidium deposits. In Act 1 scan the deep deposit in the central part of the map; shallow deposits may not be enough | 6 per cycle at an outpost. Every Alter costs 20; Rapidium Ark 120; Radiation Repulsor 30; Greenhouse 20 | progression |
| Enriched Metals | Enriched Metal deposits: radioactive, shown yellow on the map; staying on one fills the radiation bar; advanced outposts need research | 6 Enriched Metals plus 6 Metals per 1:00 cycle. The Refinery turns 5 Enriched Metals into Metals and Organics (surplus is lost if the tank is full) | none |
| ALX (Alchemic Resources) | Not mined. Dropped when an anomaly is destroyed with the Luminator | The Refinery converts it to Organics (research "ALX-Organics Conversion", after the Luminator), later to Metals and Minerals. The "ALX conversion efficiency" research lowers the ALX cost to 7 | none |
| Planetary Samples | Interal veins. In Act 1: the green glowing anomaly beyond the lava river. Use the Luminator to reveal an Interal trail, follow it, destroy the glowing core with the Luminator. More veins appear after each magnetic storm | Rare. Needed for Suit Upgrade II (2), Radiation Repulsor, Free Climbing, Automatic Outpost, Food Farm and Large Storage. There are not enough for every project: some research is missable | progression |

_source: p1 research 2026-12-09 [20][19][59][6][62][30][55][28][60][61] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 1 language]

Two later costs paid in this resource sit apart because each names a late item.

| Resource | Where it comes from | Later costs | tier |
|---|---|---|---|
| Later costs | the same deposits | Ark Sarcophagus 40 (Act 3 module); each Implant 20 (Act 2 route item) | story |

_source: p1 research 2026-12-09 [20][19][59][6][62][30][55][28][60][61] · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Confirmed: 2 sources, 1 language]

> **Cross-system dependency** -- see `dependencies.md` DEP-013: the Luminator destroys anomalies for ALX, reveals Interal trails, and the first storm follows its first use.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

## Resources: one publication only

| Resource | Where it comes from | Rate and use | tier |
|---|---|---|---|
| Metals | Metal deposits. Place scanners (3 or more needed; a Scanner costs 2 Metals each) to see the underground, send a Scan Wave (1 suit energy) to find the deepest point, build a Mining Outpost (30 Metals) there and link it to the base with Pylons | Outpost cycle: 8 Metals per 1:00 (0:40 with the Miner assigned) on Standard economy, 1:40 on Challenging. Used for nearly all crafting and modules | none |
| Minerals | Shallow and deep deposits. In Act 1 a shallow deposit lies beside the anomaly group in the south strip and a deep deposit sits on a higher shelf behind it (`nav/z_a1_south.md`) | 6 per cycle at an outpost | none |
| Polymers | Made in the Refinery (the Greenhouse can also produce them once unlocked); each Bridge Anchor costs 20 Polymers | Act 1 bridge | progression |
| Polymer delivery | Asked for by the Scientist in Act 3 if Private Research was allowed in Act 2; the amount was not found | Scientist storyline item | story |

_source: p1 research 2026-12-09 [74][58][35]; p2 research 2026-12-09 [28][63][10] · capture: browser_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:community-wiki]

> **Cross-system dependency** -- see `dependencies.md` DEP-025: allowing the Scientist's Private Research leads to his Polymer request in Act 3 and the marked path to the Oasis.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_

## Mining process

Scanner or Scan Wave, then a Mining Outpost, then Pylons (power lines; about 45 m maximum spacing; three components per craft; 30 Metals per Pylon Component Package), then either Jan or an assigned Alter works it. Outposts give free fast travel, and fast travel does not advance the clock. Alters can be assigned to outposts in the Assigned Tasks tab.
_source: p1 research 2026-12-09 [31][30][63] · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

An Automatic Outpost (research, Act 2 onward) works alone and counts as 7 hours of work. The Hub Pylon (research) has a longer range, useful for Act 3 hill placement.
_source: p1 research 2026-12-09 [31][30][63] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 1 language]

## Hazards and limits of mining expeditions

- Radiation starts after 20:00 (60-second warning); the wiki instead says radiation is deadly from 21:00 to 6:00, so treat 20:00 as the safe rule (see `limitations.md`, conflict on the night clock). Contaminated Enriched Metal deposits and anomalies raise radiation; an Anomaly Shield blocks one hit per shield. Jan loses consciousness at 100% radiation; an Alter rescues him and the next day starts at 10:00.
  _source: p1 research 2026-12-09 [28][29][30][12]; p2 research 2026-12-09 [18][32][60] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · achievement: In shield I trust · achievement-hidden: no · trigger_type: threshold_ [Contradicted across sources -- see notes]
- Storms move the night radiation lockout earlier.
  _source: p1 research 2026-12-09 [28][29][30][12]; p2 research 2026-12-09 [18][32][60] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Contradicted across sources -- see notes]
- Climbing walls cost energy; the Hook Upgrade, Cheaper Climbing and Free Climbing research help.
  _source: p1 research 2026-12-09 [28][29][30][12]; p2 research 2026-12-09 [7][22] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en]
- From the Act 2 canyon on, energy walls drain the suit to zero but add no radiation. Fixes: carry 2-3 spare Suit Batteries, detour, use fast-travel pylons that avoid the gate, or research Energy Gates Inversion (Qubit Level 4, after Suit Upgrade II and destroying 2 cores with the Luminator).
  _source: p1 research 2026-12-09 [28][29][30] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en]

> **Cross-system dependency** -- see `dependencies.md` DEP-006: Energy Walls drain the suit: carry spare Suit Batteries, detour, or research the Inversion (it needs Suit Upgrade II and its two samples).
> **Cross-system dependency** -- see `dependencies.md` DEP-008: high climbs need the Hook Upgrade and cost 3 energy each; Cheaper Climbing and Free Climbing reduce that.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

## Storage, refinery and production

- Storage capacity: small 120, medium 300, large 700. Organics are excluded. Full storage blocks new items. The Organics Tank holds 300 at the start, 450 at base Tier 2, 700 at Tier 3 and 800 at Tier 4 (the earlier 250 example was an early level).
  _source: p1 research 2026-12-09 [19][20][32]; p2 research 2026-12-09 [20][21][36][28] · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 3 sources, 1 language]
- "Uphold Production" (Production tab) sets a minimum stock and queues items automatically; production still needs a person at the workstation. Reserved resources are held while production is queued (bug fixes in 1.1.0, 2.1.0 and 2.2.0). Recommended: uphold Radiation Filters. The achievement "Smart Management" comes from starting an uphold.
  _source: p1 research 2026-12-09 [31][3][49] · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · achievement: Smart Management · achievement-hidden: no · trigger_type: progression_ [Confirmed: 2 sources, 1 language]
- Shortage consequences: no filter raises radiation in the base; no mush or food causes hunger, lower mood and injuries; with too few Organics the Quantum Computer prohibits the Journey ("evacuation procedure too risky").
  _source: p1 research 2026-12-09 [59][12] · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

Design note (zipper, 2026-12-09): the tank sizes by base tier in the storage line above are a deliberate copy of the per-tier costs in `upgrades.md`, which is the file to correct first.

> **Cross-system dependency** -- see `dependencies.md` DEP-005: Planetary Samples come only from the ten Interal Veins, and more research wants a sample than exist.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

## Sources

Gamepressure how-to pages (English), Fandom wiki resource pages Organics, Metals, Enriched Metals, ALX, Planetary Samples, Mining Outpost, Pylons (English), Ludo guide raw materials page (English); all fetched 2026-12-09. The numbered list is not part of this guide.
