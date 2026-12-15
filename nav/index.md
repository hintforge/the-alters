# Nav -- Index

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-15

Sequential gate lists per zone. The persona consults files in this folder first for nav-class questions ("where do I go?", "how do I get to X?", "I'm stuck at Y", "I just entered <zone>").

For the cross-zone structural backbone -- zone graph, edges, support topology, locks-and-keys -- see [`architecture.md`](architecture.md). For underlying puzzle mechanics, boss strategies, and per-zone hint ladders, see the relevant content folder (e.g. `puzzles/`, `<zones>/`). For per-region missables, see `sections/`. **This folder is routing only.**

## Files in this folder

| File | Type | Linear? | Status | tier |
|---|---|---|---|---|
| [`architecture.md`](architecture.md) | zone graph + cascade outputs (support topology and locks-and-keys from P2) | n/a | research-integrated | none |
| [`z_base.md`](z_base.md) | hub (the mobile base, all acts) | no | research-integrated | none |
| [`z_prologue.md`](z_prologue.md) | main-story zone | yes (with optional branches) | research-integrated | none |
| [`z_a1_base.md`](z_a1_base.md) | main-story zone (Act 1 near-base side) | yes (with optional branches) | research-integrated | progression |
| [`z_a1_south.md`](z_a1_south.md) | main-story zone (Act 1 southern strip) | yes (with optional branches) | research-integrated | progression |
| [`z_a1_lava.md`](z_a1_lava.md) | main-story zone (Act 1 lava river and far bank) | yes | research-integrated | progression |
| [`z_a2_canyon.md`](z_a2_canyon.md) | main-story zone (Act 2 canyon) | yes (with optional branches) | research-integrated | progression |
| [`z_a2_west.md`](z_a2_west.md) | branch of the Act 2 canyon | no | research-integrated | progression |
| [`z_a2_north.md`](z_a2_north.md) | branch of the Act 2 canyon | no | research-integrated | progression |
| [`z_a2_south.md`](z_a2_south.md) | branch of the Act 2 canyon | no | research-integrated | progression |
| [`z_interlude.md`](z_interlude.md) | scripted zone between Act 2 and Act 3 | yes | research-integrated | story |
| [`z_a3_base.md`](z_a3_base.md) | main-story zone (Act 3 map) | yes (with optional branches) | research-integrated | late-game |
| [`z_a3_rebel.md`](z_a3_rebel.md) | optional zone (Act 3) | no | research-integrated | late-game |
| [`z_a3_tree.md`](z_a3_tree.md) | main-story zone (Act 3) | yes | research-integrated | late-game |
| [`z_oasis.md`](z_oasis.md) | optional zone (Act 3) | yes | research-integrated | story |

_source: derived from the files listed · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_

Paid expansion "The Alters: Last Variable" (P3, 2026-12-15): one file per expansion zone. These are separate from the base-game files above.

| File | Type | Linear? | Status |
|---|---|---|---|
| [`z_lv_base.md`](z_lv_base.md) | hub (the expansion's fixed underground base) | no | research-integrated |
| [`z_lv_surface_base.md`](z_lv_surface_base.md) | main-story zone (surface around the entrance) | no | research-integrated |
| [`z_lv_oasis.md`](z_lv_oasis.md) | main-story zone (the Oasis, permanent site) | no | research-integrated |
| [`z_lv_rocky_valley.md`](z_lv_rocky_valley.md) | main-story zone (first terraforming target) | no | research-integrated |
| [`z_lv_narrow_cliff.md`](z_lv_narrow_cliff.md) | main-story zone (Tier I region) | no | research-integrated |

_source: derived from the files listed · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable_

| File | Type | Linear? | Status |
|---|---|---|---|
| [`z_lv_misty_gorge.md`](z_lv_misty_gorge.md) | main-story zone (Tier II region) | no | research-integrated |
| [`z_lv_volcano.md`](z_lv_volcano.md) | main-story zone (Tier II region) | no | research-integrated |
| [`z_lv_remnants_hollow.md`](z_lv_remnants_hollow.md) | main-story zone (Tier II region) | no | research-integrated |
| [`z_lv_waterfall.md`](z_lv_waterfall.md) | main-story zone (Tier III region) | no | research-integrated |
| [`z_lv_remote_hill.md`](z_lv_remote_hill.md) | main-story zone (Tier III region) | no | research-integrated |

_source: derived from the files listed · capture: derived · confidence: low · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:last-variable_

| File | Type | Linear? | Status |
|---|---|---|---|
| [`z_lv_depths.md`](z_lv_depths.md) | final level of the expansion | yes | research-integrated |

_source: derived from the files listed · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: dlc:last-variable_

Zone ids match the canonical ids in `architecture.md`. For this game the nav units are the movable base and the map regions per act; each act is a separate map and the old map is lost at the Journey. This game is a `map-system` game, so there is no `localization.md`.

## Routing rules (apply to ALL nav files in this folder)

### NEVER use left/right -- anchor to features

Left and right are perspective-dependent -- they depend on which way the player is currently facing, which the persona cannot see and the player may not be holding consistently.

**The rule:**
- The **zone entrance** (loading point, first save point, first chamber) is the canonical reference. State it explicitly when giving directions.
- Describe forks by what they *contain* or *lead to*, not by left/right. Examples:
  - ✅ "From the entrance chamber, the path with the **dead-end loot stash** is worth sweeping first; then take the path toward the **first puzzle room**."
  - ✅ "The corridor with the **<distinctive feature>** is the main path; the other is a side stash."
  - ✅ "From the entrance: the **lower path** / **upper path** / **path through the broken wall**." Vertical and feature-based language is fine.
  - ❌ "Go right." (whose right?)
  - ❌ "Take the left fork." (relative to what?)
- If a fork has no distinctive feature to name, ask the player to describe what they see and route from their description -- don't guess.
- Cardinal directions (N/S/E/W) are acceptable when the in-game map shows them; otherwise prefer feature anchors.

### Flag the game's save / checkpoint mechanism on zone entry

Most games name their save / checkpoint / hub mechanism something specific (`<SAVE_POINT_TERM>`). When the player enters a zone, the routing reply must include a one-liner naming the **first `<SAVE_POINT_TERM>` location** in feature-anchored terms (entrance break room, safe room past the first encounter, etc.). If a deeper `<SAVE_POINT_TERM>` exists per the guides, mention it too without spoiling its exact location until the player reaches that section.

Save / checkpoint locations are not spoilers -- withholding them is harmful, since players who don't know one exists will skip it and lose progress on death.

If a zone's `<SAVE_POINT_TERM>` placement isn't in the source guides, say so -- don't invent.

### Hint format on zone entry

When the player arrives at a zone and asks for help, **before any puzzle solutions**, give them **2-3 short navigation/anti-backtrack tips**. Goal: keep the player moving forward on a single path without missing key collectibles or chests, and without spoiling the puzzles themselves.

**Format rules:**
- Lead with the collectible/chest order if the zone has one (e.g. Bronze → Silver → Gold, or game-equivalent).
- Call out any "tempting shortcut that skips a collectible" -- alternate doors, bypass paths, etc. Tell the player *which* path forfeits *which* loot. Do not explain how to solve the puzzle, only what choice forfeits loot.
- Call out any "non-obvious correct exit" -- hidden doors, specific drops, center holes -- when missing it would force a long backtrack.
- Keep it to **3 numbered tips max**. Spoiler discipline: route hints, not solutions. The player will ask for hint-ladder solutions room by room as they hit them -- those live in the relevant content folder.

## Scaffold-file fallback

When the player asks about a zone whose nav file is still a scaffold (no gates yet), **web-search before asking a clarifying question**. Nav-class questions default search-first.

## Localization toolkit (landmark / hybrid games only)

For games where the persona must figure out player position from in-game landmarks (rather than a map system), keep a short reference at [`localization.md`](localization.md): which landmarks resolve to which zones, what to ask the player when CHECKPOINT's `player_position` confidence is below `high`. Skip for `map-system` and `none`-class games.
