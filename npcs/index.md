# The Alters -- NPCs

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-15
**class:** npcs

## Why this file exists

This file is the corpus's roster for the named entities in this class -- the player-facing index of "who is in this class, and where do I read about each one." For this game the class holds the player's own Alters (named by role, always `party`), four Earth contacts (`friendly`) and, from the paid expansion, four more specialist Alters (`party`). The reader consults this file when the player asks roster-shaped questions ("who can I create", "who calls from Earth"); per-entity detail lives in `npcs/<entity-id>.md`.

## Roster

One row per entity. `missable` is yes (an event or the Alter itself can be lost), no, or scenario-locked (depends on a route choice). One hidden entity has its own row below the table, because its name is a spoiler.

| entity-id | display name | entity-status | status | first-encounter zone | missable |
|---|---|---|---|---|---|
| [jan_technician](jan_technician.md) | Jan Technician | party | research-integrated | z_prologue | no |
| [jan_scientist](jan_scientist.md) | Jan Scientist | party | research-integrated | z_a1_base | no |
| [jan_refiner](jan_refiner.md) | Jan Refiner | party | research-integrated | z_a1_base | yes (optional Alter) |
| [jan_worker](jan_worker.md) | Jan Worker | party | research-integrated | z_a1_base | yes (needs the Refiner) |
| [jan_miner](jan_miner.md) | Jan Miner | party | research-integrated | z_a1_base | yes (optional Alter) |
| [jan_botanist](jan_botanist.md) | Jan Botanist | party | research-integrated | z_a1_base | yes (optional Alter) |
| [jan_doctor](jan_doctor.md) | Jan Doctor | party | research-integrated | z_a2_canyon | yes (optional Alter) |
| [jan_guard](jan_guard.md) | Jan Guard | party | research-integrated | z_a2_canyon | yes (optional Alter) |
| [jan_shrink](jan_shrink.md) | Jan Shrink | party | research-integrated | z_a2_canyon | yes (needs the Doctor) |
| [lena](lena.md) | Lena (Lena Berg) | friendly | research-integrated | z_a1_base | no |
| [maxwell](maxwell.md) | Maxwell | friendly | research-integrated | z_a1_lava | no |
| [lucas](lucas.md) | Lucas (Lucas Peña) | friendly | research-integrated | z_a1_base | no |
| [agatha](agatha.md) | Agatha (Agatha Wilson) | friendly | research-integrated | z_a2_canyon | scenario-locked |
_source: derived from the npcs/ files · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

| entity-id | display name | entity-status | status | first-encounter zone | missable |
|---|---|---|---|---|---|
| [tabula_rasa](tabula_rasa.md) | Tabula Rasa (hidden) | party | research-integrated | z_a2_canyon | scenario-locked |

_source: derived from `npcs/tabula_rasa.md` · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_

Paid expansion "The Alters: Last Variable" (P3, 2026-12-15): four specialist Alters, expansion only. They are created at the Quantum Computer for 20 Rapidium each and are not part of the base game's six-slot roster.
_source: derived from the four npcs/jan_* expansion files · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable_

| entity-id | display name | entity-status | status | first-encounter zone | missable |
|---|---|---|---|---|---|
| [jan_geologist](jan_geologist.md) | Jan Geologist | party | research-integrated | z_lv_base | yes (optional Alter) |
| [jan_physicist](jan_physicist.md) | Jan Physicist | party | research-integrated | z_lv_base | yes (optional Alter) |

_source: derived from the entity files listed · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable · entity: jan_geologist,jan_physicist · entity-status: party,party_

| entity-id | display name | entity-status | status | first-encounter zone | missable |
|---|---|---|---|---|---|
| [jan_chemist](jan_chemist.md) | Jan Chemist | party | research-integrated | z_lv_base | yes (optional Alter; the movie needs a Social Room) |
| [jan_biologist](jan_biologist.md) | Jan Biologist | party | research-integrated | z_lv_base | yes (optional Alter) |

_source: derived from the entity files listed · capture: derived · confidence: low · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:last-variable · entity: jan_chemist,jan_biologist · entity-status: party,party_

Candidates for later entity files, not given one here: JanBot (the expansion's AI companion, present from the first task), Cathy (a simulated person in the Physicist's quest), the dying elder Jan and the Scientist's Lost Journal. A player may ask about JanBot by name; these have no file of their own.
_source: p3 research 2026-12-15 [59][63][65][48] · capture: derived · confidence: low · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:last-variable_

Not given their own file: Molly the sheep, who recur as subjects of storyline rows but are minor.

> **Cross-system dependency** -- see `dependencies.md` DEP-004: the Worker needs the Refiner created first and the Shrink needs the Doctor first.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

## Pointer rules

- Per-entity detail lives in `npcs/<entity-id>.md`. The reader opens those files for entity-shaped questions; this file is the index, not the answer surface.
- Claims about an entity route to their primary-vector destination (`items/abilities.md`, `paths/`, `endings/`, `sections/`); the entity overlay aggregates the claim into the per-entity file in parallel.
- Hidden entities (`entity-hidden: yes`) keep their full content in the per-entity file; read-time tier gating handles concealment.

## Sources

Per-entity source citations live in the primary-vector files the entity files point to.
