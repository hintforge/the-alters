# The Alters -- Paths (choices, consequences, points of no return)

**status:** research-integrated
**last_reconciled:** 2026-12-15
**research_run:** P1 (2026-12-09); P3 (2026-12-15)

Hub for the branching of the story: the significant choices, where they occur, what they lock out, and which are points of no return (PONR). Everything below the first table is spoiler-gated. Files: `act2_fork.md` (the Act 2 route choice), `alter_storylines.md` (per-Alter storylines, lessons and fates), `../endings/index.md` (endings). Reference numbers `[n]` are source numbers from the P1 research run; the numbered list is not part of this guide.

## Significant choices

PONR types: permanent, chapter-bound, missable-trigger, point-of-divergence (same meaning as in `nav/architecture.md`).

| # | Choice (act, situation) | Options | Consequences | PONR type | tier |
|---|---|---|---|---|---|
| E1 | Prologue and Act 1: which Alters to create at the Quantum Computer | Technician and Scientist are forced; others from the free slots | irreversible; fixes lessons, storylines and achievements; 6 slots at most | permanent (per created Alter) | progression |
| E2 | Act 1: build the first Rapidium Ark (Maxwell asks); later optional Arks asked by Lucas ("Is One Enough?") | build 1 to 5 Arks | Ark quests stay in the journal until the game ends; more Arks improve Lucas's goodwill; each Ark has mass 32, so building the later ones in Act 3 at base level 4 avoids fuel limits | missable-trigger only if the base is too small; no deadline | progression |
| E3 | Act 1: after the first magnetic storm the Scientist proposes 2 days of crunch | agree or refuse | agree: every Alter's mood drops, unlocks lesson Pragmatism | chapter-bound | story |
| E4 | Acts 1 to 2: Miner's painkillers and amputation | painkillers, refuse, consult the Doctor; serum or prosthetic | painkillers risk an overdose; serum plus Contemplation Room gives Vulnerability and is a prerequisite for "Remaking Himself" | chapter-bound | story |
| E5 | Acts 1 to 2: the Refiner and Ben | tell the Refiner Ben is alive, or drop it | only telling continues his story (lesson Optimism) | missable-trigger | story |
| E6 | Act 2: Molly dies, MRI, task "A Thread of Hope" | Tabula Rasa or Implants (see `act2_fork.md`) | the first major fork; both can be prepared, you choose at the kitchen meeting in "The Clock Is Ticking". Decides who leaves, the corporate partner, whether rebels return, which endings exist and five or more achievements. Back up that day's save | point-of-divergence | story |
| E7 | Act 2: the Worker refuses the Implant | honour it or implant him asleep | honour: he dies a few days later; asleep: he is furious and rebels, and needs a later soup with the Refiner | permanent | story |
| E9 | Act 2: the Guard and the food theft | use the surveillance system | lesson Shrewdness | chapter-bound | story |
| E10 | End of Act 2: the rebels leave (the Technician always) | help or not in Act 3 | they build a hideout under the huge tree; in Act 3 you can connect pylons and persuade them to return only on the Implants route; unhelped they die in the next magnetic storm | permanent for Tabula Rasa; chapter-bound for Implants | story |
| E11 | Act 3: help the rebels ("I Found You", "Reunited") | deliver supplies, connect pylons, persuade | "Reunited" needs Implants; after the Tabula Rasa sacrifice the Technician will not return | missable-trigger | story |
| E12 | Act 3: climb the Interal Tree (PONR 1) | prepare 5 Suit Batteries and 10 Repair Kits, start in the morning | return, exploring, fast travel and outposts are blocked until the Fragmenting Device is placed | chapter-bound | late-game |
| E13 | Act 3: Final Preparations (research and build the Ark Sarcophagus; prepare at least one solution each for the rescue team and the takeover) | see `../endings/index.md` | the tasks then lock; PONR 2 at the Base Navigation console | permanent | story |
| E14 | End of Act 3: the Botanist swap (needs Implants and the Botanist storyline) | accept or decline | accept: the final scene is played as the Botanist | point-of-divergence | story |
| E15 | Meeting the rescue team: act dumb, or convince them with a Lesson Learned; then plant sleeping gas, blow up the base, or do nothing; then hack the ship with the autopilot or the RAT | see `../endings/index.md` | decides the trial, Lucas's role and achievements | point-of-divergence | story |

_source: p1 research 2026-12-09 [18][3][6][84][35][23][24][4][37][41][34][13][15][80][66][1][2][67] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Confirmed: 2 sources, 1 language]

Each row's `tier` is the tier of what that row reveals. Row E8 (below) is single-source and sits apart.

> **Cross-system dependency** -- see `dependencies.md` DEP-011: Lucas's call opens the optional Arks 2 to 5, which add mass 32 each; the later ones are best built in Act 3 at base level 4.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

> **Cross-system dependency** -- see `dependencies.md` PON-005: interacting at the Interal Tree point blocks return, exploring, fast travel and outposts until the Fragmenting Device is placed.
> **Cross-system dependency** -- see `dependencies.md` PON-006: using the Base Navigation console ends exploring, research, the Workshop and Earth contact, and stops time.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_

> **Cross-system dependency** -- see `dependencies.md` DEP-021: the Ark count and Lucas's goodwill shape the Rapidium outcome and the RAT; how many Arks are needed is disputed (limitations.md).
> **Cross-system dependency** -- see `dependencies.md` DEP-023: only the Implants route lets the rebels return; on the Tabula Rasa route the Technician refuses even when helped.
> **Cross-system dependency** -- see `dependencies.md` PON-003: honouring the Worker's refusal of the Implant means he dies a few days later.
> **Cross-system dependency** -- see `dependencies.md` SEQ-007: agreeing to two days of crunch after the first storm gives lesson Pragmatism and lowers every Alter's mood.
> **Cross-system dependency** -- see `dependencies.md` SEQ-011: the Gym and telling the Refiner about Ben give lesson Optimism.
> **Cross-system dependency** -- see `dependencies.md` SEQ-012: refusing painkillers, the serum and Contemplation Room therapy give lesson Vulnerability.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_

## E8: An Act 2 choice for one Alter (single source)

Act 2, Scientist: allowing "Private Research" means he asks for Polymers in Act 3 and leads on to the Oasis. Chapter-bound.
_source: p1 research 2026-12-09 [35] · capture: browser_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · entity: jan_scientist · entity-status: party_ [Single source -- verify · class:community-wiki]
> see npcs/jan_scientist.md for full summary

> **Cross-system dependency** -- see `dependencies.md` DEP-025: allowing the Scientist's Private Research leads to his Polymer request in Act 3 and the marked path to the Oasis.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_

## E16: An optional task in Act 3

Act 3, optional task "The Meaning of Life": it needs all of the Scientist's previous optional tasks done; in Final Preparations he asks to stay on the planet and the player may refuse. Staying is the ending the paid expansion continues. Whether it is a point of no return is not stated by any source read.
_source: p3 research 2026-12-15 [54][9][1] · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · missable: yes · entity: jan_scientist · entity-status: party_ [Confirmed: 2 sources, 1 language]
> see npcs/jan_scientist.md for full summary

The expansion's own decisions, quests and points of no return are in `last_variable.md`.
_source: p3 research 2026-12-15 [59][62] · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable_

## Other windows that can close

- Side quests can be cancelled by time or progress (for example "The Good Husband" if no Alter who can talk to Lena has been created).
  _source: p1 research 2026-12-09 [12] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · missable: yes_ [Single source -- verify · class:editorial-en]
- Lesson Reliance's call from Lucas is time-limited; lesson Charisma needs 5 clean days (reload the start-of-day save if broken). See `alter_storylines.md`.
  _source: derived from `sections/missables.md` (lesson rows) · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · missable: yes_
- The Interal Tree climb and the Base Navigation console are the two Act 3 points of no return (E12, E13).
  _source: derived from the E12 and E13 rows above · capture: derived · confidence: low · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_

> **Cross-system dependency** -- see `dependencies.md` DEP-012: the Botanist's route needs permission to talk to Lena, and one side quest cancels if no Alter who can talk to Lena exists.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

> **Cross-system dependency** -- see `dependencies.md` SEQ-009: Lucas's time-limited call and permission to talk to Lena give lesson Reliance.
> **Cross-system dependency** -- see `dependencies.md` SEQ-010: five days with the barrier supplied and no crunch give lesson Charisma.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_

> **Cross-system dependency** -- see `dependencies.md` SEQ-019.

## Sources

Gamepressure point-of-no-return, route-choice and ark pages; Fandom wiki finale pages; PPE.pl Polish guide pages on Arks and the finale; Sportskeeda endings guide. Fetched 2026-12-09.
