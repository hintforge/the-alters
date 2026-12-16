# The Alters -- Abilities (Alter roles, creation rules, work bonuses)

**status:** research-integrated
**last_reconciled:** 2026-12-15
**research_run:** P1 (2026-12-09); P3 (2026-12-15) for the expansion section

Each Alter is also Jan: "Jan" plus a role. The original Jan Dolski is the only one who goes outside. Personal storylines, lessons and fates are in `paths/alter_storylines.md` (spoiler-gated); this file holds how each Alter is made and what it does at the base. Reference numbers `[n]` are source numbers from the P1 research run; the numbered list is not part of this guide.

## Creation rules (all Alters)

- The player starts with 3 Alter slots at the Quantum Computer ("Lifepaths" screen). Each Qubit Level adds one slot, to a maximum of 6 at Qubit Level 4. Creating an Alter is irreversible.
  _source: p1 research 2026-12-09 [18][33] · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]
- Sequence: Quantum Computer, pick a life path, pay 20 Rapidium, wait a few hours, collect the new Alter in the Womb module. Every Alter whose page lists a cost shows 20 Rapidium; the Miner's page lists none.
  _source: p1 research 2026-12-09 [25][4][34][36][37][39][40][41][42][32] · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]
- Technician and Scientist are the two mandatory story Alters, so only one optional slot exists until the first Qubit upgrade.
  _source: p1 research 2026-12-09 [18][33] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 1 language]
- Prerequisites: Doctor, Guard and Shrink need Qubit Level 3; the Shrink also needs the Doctor created first; the Worker needs the Refiner created first. The wiki places Refiner, Worker, Miner and Botanist in Act 1 (after the first Qubit Chip) and Guard, Doctor and Shrink in Act 2; a Gamepressure page agrees Guard and Shrink come late.
  _source: p1 research 2026-12-09 [5][16][36][37][38][39][40][41][42][30] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 1 language]
- Which Alters cannot coexist: only the slot cap and the two prerequisites are stated. With Technician and Scientist fixed, at most four of the seven optional roles fit in one run. Creating every possible Alter ("All by myselves") needs several playthroughs, and the game remembers earlier ones.
  _source: p1 research 2026-12-09 [18][3] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · achievement: All by myselves · achievement-hidden: no · trigger_type: collection_ [Single source -- verify · class:editorial-en]
- The sources read describe no player choice that edits a created Alter's personality: the life path fixes it, so "which choices decide personality" resolves to which role you create. This is a negative claim no source states directly.
  _source: p1 research 2026-12-09 [33][34] · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Hypothesis -- unverified]
- If an Alter is not created: no Refiner means no Worker; no Doctor means no Shrink. A dead Alter cannot be re-created.
  _source: p1 research 2026-12-09 [3][4][24] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en]
- No Tabula Rasa means only the Implants route exists.
  _source: p1 research 2026-12-09 [3][4][24] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · entity: tabula_rasa · entity-status: party · entity-hidden: yes_ [Single source -- verify · class:editorial-en]

> **Cross-system dependency** -- see `dependencies.md` DEP-003: the Doctor, Guard and Shrink need Qubit Level 3; one walkthrough disagrees on the level for the Doctor and Guard (limitations.md, C6).
> **Cross-system dependency** -- see `dependencies.md` DEP-004: the Worker needs the Refiner created first and the Shrink needs the Doctor first.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

## The roster: role, availability, work bonus

### Jan Technician (Senior Technician)
Available from the start: always the first Alter, created in the Prologue with the Quantum Computer and Womb; the Technician must be created to repair the Machinery module. 20 Rapidium. Work bonus: +50% efficiency doing base maintenance.
_source: p1 research 2026-12-09 [3][34][33] · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · entity: jan_technician · entity-status: party_ [Confirmed: 2 sources, 1 language]
> see npcs/jan_technician.md for full summary

### Jan Scientist (Scientist)
Mandatory second Alter, available in Act 1 after a Qubit Chip and the Research Lab (the order of the lab and the Scientist is disputed, see `../limitations.md`). 20 Rapidium. Can research; only he can use the Research Lab.
_source: p1 research 2026-12-09 [3][35][25] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · entity: jan_scientist · entity-status: party_ [Confirmed: 2 sources, 1 language]
> see npcs/jan_scientist.md for full summary

### Jan Refiner (Refinery operator)
Act 1, after the first Qubit Chip. 20 Rapidium. +50% efficiency refining Enriched Metals. Must exist before the Worker.
_source: p1 research 2026-12-09 [24][36][3] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · entity: jan_refiner · entity-status: party_ [Confirmed: 2 sources, 1 language]
> see npcs/jan_refiner.md for full summary

### Jan Worker (Union Representative)
Act 1, needs the Refiner created first. 20 Rapidium. +50% efficiency in the Workshop.
_source: p1 research 2026-12-09 [3][37] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · entity: jan_worker · entity-status: party_ [Confirmed: 2 sources, 1 language]
> see npcs/jan_worker.md for full summary

### Jan Miner (Demolitions Expert)
Act 1, after the first Qubit Chip. Cost not listed on its wiki page. +50% efficiency mining metals.
_source: p1 research 2026-12-09 [23][38][3] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · entity: jan_miner · entity-status: party_ [Confirmed: 2 sources, 1 language]
> see npcs/jan_miner.md for full summary

### Jan Botanist
Act 1, after the first Qubit Chip. 20 Rapidium. +100% efficiency growing crops in the Greenhouse.
_source: p1 research 2026-12-09 [3][39][1] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · entity: jan_botanist · entity-status: party_ [Confirmed: 2 sources, 1 language]
> see npcs/jan_botanist.md for full summary

### Jan Doctor (Physician)
Act 2, Qubit Level 3. 20 Rapidium. Heals 8 times faster in the Infirmary and cooks faster.
_source: p1 research 2026-12-09 [3][40][5] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · entity: jan_doctor · entity-status: party_ [Confirmed: 2 sources, 1 language]
> see npcs/jan_doctor.md for full summary

### Jan Guard (security guard)
Act 2, Qubit Level 3. 20 Rapidium. Disciplines Alters in the Contemplation Room (reduces rebellion, not mood).
_source: p1 research 2026-12-09 [3][41] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · entity: jan_guard · entity-status: party_ [Confirmed: 2 sources, 1 language]
> see npcs/jan_guard.md for full summary

### Jan Shrink (Therapist)
Act 2, Qubit Level 3 and the Doctor created first. 20 Rapidium. Comforts Alters in the Contemplation Room.
_source: p1 research 2026-12-09 [3][42] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · entity: jan_shrink · entity-status: party_ [Confirmed: 2 sources, 1 language]
> see npcs/jan_shrink.md for full summary

### A hidden Alter from the Act 2 treatment
Created only for the Act 2 choice, after the "QC Hacking" research. 20 Rapidium. Cannot work. Details of the fork are in `paths/act2_fork.md`.
_source: p1 research 2026-12-09 [4][43][3] · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · entity: tabula_rasa · entity-status: party · entity-hidden: yes_ [Confirmed: 2 sources, 1 language]
> see npcs/tabula_rasa.md for full summary

Whether it takes one of the optional Alter slots was not found in any source read.
_source: derived from `limitations.md` · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · entity: tabula_rasa · entity-status: party · entity-hidden: yes_

## The four specialists of the paid expansion (P3)

Expansion only: the Geologist, Biologist, Chemist and Physicist are created at the Quantum Computer once the Research Lab is repaired and "New Branching Procedure" (2 h) is researched; each costs 20 Rapidium and the Quantum Computer starts with 2 slots. They are separate from the base Alters of similar role: the wiki says each shares skills with base roles (Geologist = Miner + Shrink, Biologist = Botanist + Doctor, Chemist = Refiner + Doctor, Physicist = Technician + Worker). Per-entity files: `npcs/jan_geologist.md`, `npcs/jan_physicist.md`, `npcs/jan_chemist.md`, `npcs/jan_biologist.md`.
_source: p3 research 2026-12-15 [63][59][56][25][26][27][28] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable · entity: jan_geologist,jan_physicist,jan_chemist,jan_biologist · entity-status: party,party,party,party_ [Confirmed: 3 sources, 1 language]
> see npcs/jan_geologist.md for full summary
> see npcs/jan_physicist.md for full summary
> see npcs/jan_chemist.md for full summary
> see npcs/jan_biologist.md for full summary

| Alter | Role bonuses | Source |
|---|---|---|
| Geologist | +50% metal mining; accompanies Alters in the Contemplation Room | [27][47][59][63] |
| Physicist | +50% base maintenance and +50% workshop crafting; the only specialist without a PhD or glasses | [28][48][59][63] |
| Chemist | +50% refining of enriched metals; cooks faster | [26][49][59] |
| Biologist | +100% crop growing in the greenhouse; heals Alters 8 times faster at the Infirmary | [25][50][59] |

_source: p3 research 2026-12-15 [27][28][26][25][47][48][49][50][59][63] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable · entity: jan_geologist,jan_physicist,jan_chemist,jan_biologist · entity-status: party,party,party,party_ [Confirmed: 2 sources, 1 language]
> see npcs/jan_geologist.md for full summary

Research speed: a normal scientist needs 6 h for a theory project; the matching specialist needs 3 h 45 min (about 60% faster per the wiki). Which specialist speeds which research is in each entity file; the pairings follow the walkthrough's repeated "most scientists need 6 hours, the X finishes in 3 h 45".
_source: p3 research 2026-12-15 [55][59][61] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable_ [Confirmed: 2 sources, 1 language]

Field Lab research takes 10 h against 6 h 15 min.
_source: p3 research 2026-12-15 [55][59][61] · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:last-variable_ [Confirmed: 2 sources, 1 language]

Specialists do not change the base-game slot cap: each Field Lab assignment raises the Quantum Chip (Qubit) level, opens the next tier of Laboratory research and adds one Alter slot; no new slot can be opened before the fourth cycle (GameRant). Qubit Level IV is referenced by the Attachment Issues task.
_source: p3 research 2026-12-15 [13][61][67][52] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:last-variable_ [Single source -- verify · class:editorial-en]

Duplicates are allowed: the secret achievement for creating the same Alter a second time is the evidence. After an Alter is sent to a Field Lab, the wiki says another version of that branch can be created immediately; GameRant says the assigned Alter "is not supposed to return" and the Quantum Computer shows two empty slots; ShowGamer's Field Lab guide says he can be recreated only if he dies.
_source: p3 research 2026-12-15 [13][29][67][61] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:last-variable · achievement: Wait, you can do that? · achievement-hidden: yes · trigger_type: discovery_ [Contradicted across sources -- see notes]

Specialists' personality choices: dialogue choices with JanBot "do not affect the story". Alter dialogue can lower relationships, but "damaged relationships can be repaired by watching a movie together, letting the Alter rest, or more supportive replies". Creation has no personality-choice step in any source read, and no source describes a lesson per specialist (compare the base Alters above).
_source: p3 research 2026-12-15 [59] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable_ [Single source -- verify · class:editorial-en]

## Needs, mood and what lifts it

Morale shows in the Alters tab (skill, health: injuries, radiation, hunger; an event log of the last 7 days; emotional state). Mental state changes working hours. Conversation bubbles show reactions (red negative, green positive). Low morale gives worse work, more accidents and quarrels, and can end in rebellion or worse. Mood fixes: the Contemplation Room (with Guard or Shrink), Gym, Park with Bench, Social Room (beer pong; movies of about 3 hours at 20:00), gifts (always a positive reaction) and good food or a feast.
_source: p1 research 2026-12-09 [21][26][33] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 1 language]

Rebellion as a mechanic: in Act 2 the "Alter Rebellion" situational task fires from mood, hunger, crunch time and a lack of beds or entertainment (fixes: build a Dormitory and Social Room, feed and rest them). Patches fixing rebellions blocking journeys: 1.1.0, 1.2.0, 1.3.0, Hotfix 1.4.2 and 2.2.0.
_source: p1 research 2026-12-09 [44][49] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 1 language]

After the Act 2 choice, an angry rebel Alter's non-quest dialogue (including gifting) is locked.
_source: p1 research 2026-12-09 [34] · capture: browser_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:community-wiki]

> **Cross-system dependency** -- see `dependencies.md` DEP-016: low morale from hunger, crunch time and too few beds or too little entertainment leads to rebellion, and a Journey during one could freeze the next act (fixed in Patch 2.2.0).
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

> **Cross-system dependency** -- see `dependencies.md` DEP-027.
> **Cross-system dependency** -- see `dependencies.md` PON-007.

Design note (zipper, 2026-12-15): the specialists' creation rules, bonuses and research speeds in the section above are repeated on purpose in the four specialist entity files in `../npcs/`. This file holds the roster side by side and is the one to correct first.

## Sources

Fandom wiki pages for each Alter (English), Gamepressure best Alters, how to increase the Alter limit, Qubit Level and how to unlock research pages (English); fetched 2026-12-09.
