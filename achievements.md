# The Alters -- Achievements

**status:** research-integrated
**last_reconciled:** 2026-12-15
**research_run:** P1 and P2 (2026-12-09); P3 (2026-12-15) for the seven expansion entries
**stub_source:** Steam (the achievements list as mirrored by VGTimes at Stage 0; checked on 2026-12-09 against Steam's own page https://steamcommunity.com/stats/1601570/achievements and its global-percentage API)
**stub_fetched:** 2026-12-09
**stub_count:** 63 (56 base game plus 7 for the paid expansion "The Alters: Last Variable"; Steam states "63 achievements", 27 rare, 54 shown and 9 hidden)
**recount:** partial -- 26 of the 54 shown names seen on the live Steam page on 2026-12-09 and again on 2026-12-15 (the page renders only the 26 most-unlocked names, so none of the 7 expansion names appears), and all 26 match the corpus names; the 28 other shown names and the 9 hidden ones could not be seen. Coverage reads: partially verified against live platform list (26 of 54), live total 63 equals corpus total 63.
**completeness check:** done at ingestion against the Stage 0 achievement list (the check's working file is not part of the guide)

Reference numbers `[n]` in the `source` fields are source numbers from the P1 research run, except the seven paid-expansion entries (each marked `spoiler: dlc:last-variable` below), whose numbers are from the P3 research run; the numbered lists are not part of this guide. Trigger text is paraphrased; names are verbatim. Steam percentages are global unlock rates read on 2026-12-09.

Coverage outcome: 63 resolved (56 base game from P1 and P2, 7 paid-expansion entries resolved in P3 on 2026-12-15), 0 deferred, 0 unreachable. The expansion entries' hidden flags (`no` for six, `yes` for one) rest on the Stage 0 mirror; no P3 source states a hidden flag, so they are not independently confirmed. The free updates added no achievement entries: patches 1.1.0, 1.3.0 and 2.1.0 only repaired existing ones. The Steam list's top achievement matches the PlayStation top trophy in idea. The earlier press count of 56 equals the base list; the 7 expansion entries arrived on 2026-07-13.

Hidden flags: the 9 entries marked secret below came from the Stage 0 mirror and match Steam's count of 9 hidden. `hidden: no` for an entry seen on the live Steam page is confirmed; for the others it rests on the mirror. A hidden achievement's name is itself a spoiler, so those entries carry the tier of the name.

Some entries are mutually exclusive (see the Branch section), so full completion needs more than one playthrough: at least two, and more for the two collection entries ("every Alter" and "every achievement"), because six slots cap the Alters per run.
_source: derived from the entries below · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

Two pairs of entries are mutually exclusive, each pair following the Act 2 fork (`paths/act2_fork.md`), and most storyline and lesson achievements need the Implants route.
_source: derived from the Branch section below and `paths/act2_fork.md` · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_

## Progression

### The survivor
- **id:** the_survivor
- **hidden:** no
- **trigger_type:** progression
- **trigger:** reach the base in the Prologue
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** none (story)
- **vector-binding:** `sections/prologue.md`
- **enemy-tier:** 0
- **puzzle-tier:** 0
- **spoiler:** none
- **source:** [3][47]
- **capture-method:** web_fetch
- **confidence:** high
- **notes:** Steam 96.0%. [Confirmed: 2 sources, 1 language]

### Two of us
- **id:** two_of_us
- **hidden:** no
- **trigger_type:** progression
- **trigger:** create the first Alter (the Technician) with the Quantum Computer and Womb in the Prologue
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** none (story)
- **vector-binding:** `items/abilities.md` (Jan Technician)
- **enemy-tier:** 0
- **puzzle-tier:** 0
- **spoiler:** none
- **source:** [3][47]
- **capture-method:** web_fetch
- **confidence:** high
- **notes:** Steam 82.7%. [Confirmed: 2 sources, 1 language]

### Dig Deeper
- **id:** dig_deeper
- **hidden:** no
- **trigger_type:** progression
- **trigger:** set up the first Mining Outpost on a deep Organics deposit (scanner tutorial, Prologue)
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** none (story)
- **vector-binding:** `items/materials.md` (Mining process)
- **enemy-tier:** 0
- **puzzle-tier:** 0
- **spoiler:** none
- **source:** [3][47]
- **capture-method:** web_fetch
- **confidence:** high
- **notes:** Steam 86.4%. [Confirmed: 2 sources, 1 language]

### Let's roll
- **id:** lets_roll
- **hidden:** no
- **trigger_type:** progression
- **trigger:** finish the Prologue
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** none (story)
- **vector-binding:** `sections/prologue.md`
- **enemy-tier:** 0
- **puzzle-tier:** 0
- **spoiler:** none
- **source:** [3][47]
- **capture-method:** web_fetch
- **confidence:** high
- **notes:** Steam 81.4%. [Confirmed: 2 sources, 1 language]

### The Bridge
- **id:** the_bridge
- **hidden:** no
- **trigger_type:** progression
- **trigger:** build the energy bridge over the lava river: produce Bridge Anchors and place two on each bank (Act 1 main task "The Path Ahead")
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** story; the Scientist's anchors
- **vector-binding:** `sections/act_1.md`
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression
- **source:** [3][47]
- **capture-method:** web_fetch
- **confidence:** high
- **notes:** Steam 54.7%. [Confirmed: 2 sources, 1 language]

### Nothing's gonna stop us
- **id:** nothings_gonna_stop_us
- **hidden:** no
- **trigger_type:** progression
- **trigger:** finish Act 1
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** none (story)
- **vector-binding:** `sections/act_1.md`
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression
- **source:** [3][47]
- **capture-method:** web_fetch
- **confidence:** high
- **notes:** Steam 53.1%. [Confirmed: 2 sources, 1 language]

### Into the storm
- **id:** into_the_storm
- **hidden:** no
- **trigger_type:** progression
- **trigger:** finish Act 2
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** none (story)
- **vector-binding:** `sections/act_2.md`
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression
- **source:** [3]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 33.7%. [Single source -- verify · class:editorial-en]

### Time to go home
- **id:** time_to_go_home
- **hidden:** no
- **trigger_type:** progression
- **trigger:** finish Act 3
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** none (story)
- **vector-binding:** `sections/act_3.md`
- **enemy-tier:** 2
- **puzzle-tier:** 2
- **spoiler:** late-game
- **source:** [3]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 27.3%. [Single source -- verify · class:editorial-en]

### I Found You
- **id:** i_found_you
- **hidden:** no
- **trigger_type:** progression
- **trigger:** find the rebel base in Act 3 by the path from the deep metal deposits toward the large tree; sources disagree on the map direction (east, south or southeast), so follow the TUR's tire tracks (`nav/z_a3_rebel.md`)
- **missable:** not stated
- **ponr-window:** Act 3; the rebels must have left in Act 2 (they leave on both routes)
- **prereqs:** Act 3; rebels left in Act 2
- **vector-binding:** `sections/act_3.md`, `nav/architecture.md` (z_a3_rebel), `nav/z_a3_rebel.md`
- **enemy-tier:** 2
- **puzzle-tier:** 2
- **spoiler:** late-game
- **source:** [3][82][47]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 30.2%. Optional exploration, so discovery is the alternative type. The map direction of the base is contradicted across sources (P2). [Contradicted across sources -- see notes]

### Who else is there?
- **id:** who_else_is_there
- **hidden:** no
- **trigger_type:** progression
- **trigger:** upgrade the Quantum Computer: craft a Qubit Chip (damaged chip found near a mineral deposit and anomalies in Act 1, task "A Mysterious Device") and install it
- **missable:** yes, if the Act 1 damaged chip is missed
- **ponr-window:** before the Journey that ends Act 1
- **prereqs:** Act 1
- **vector-binding:** `sections/act_1.md`, `items/consumables.md` (Qubit Chip)
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression
- **source:** [3][16][47]
- **capture-method:** web_fetch
- **confidence:** high
- **notes:** Steam 62.4%. [Confirmed: 2 sources, 1 language]

### Look at all this new space!
- **id:** look_at_all_this_new_space
- **hidden:** no
- **trigger_type:** progression
- **trigger:** expand the base for the first time (Base Expansion research, Command Center left terminal)
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Qubit Level 2
- **vector-binding:** `items/upgrades.md` (Base expansion)
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression
- **source:** [3][17][47]
- **capture-method:** web_fetch
- **confidence:** high
- **notes:** Steam 56.8%. [Confirmed: 2 sources, 1 language]

### Jan's Moving Village
- **id:** jans_moving_village
- **hidden:** no
- **trigger_type:** progression
- **trigger:** expand the base to the maximum, level four
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Base Expansion research; Qubit levels
- **vector-binding:** `items/upgrades.md` (Base expansion)
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression
- **source:** [3][17][47]
- **capture-method:** web_fetch
- **confidence:** high
- **notes:** Steam 27.0%. Could also be read as mastery or threshold. [Confirmed: 2 sources, 1 language]

### Advanced industry
- **id:** advanced_industry
- **hidden:** no
- **trigger_type:** progression
- **trigger:** produce the first batch of resources at the Refinery (the Refiner is the best operator)
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Refinery built
- **vector-binding:** `items/materials.md`
- **enemy-tier:** 0
- **puzzle-tier:** 0
- **spoiler:** none
- **source:** [3][47]
- **capture-method:** web_fetch
- **confidence:** high
- **notes:** Steam 62.4%. [Confirmed: 2 sources, 1 language]

### We Made It Together
- **id:** we_made_it_together
- **hidden:** no
- **trigger_type:** progression
- **trigger:** survive the first magnetic storm in Act 1
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** story
- **vector-binding:** `sections/act_1.md`
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression
- **source:** [3][47]
- **capture-method:** web_fetch
- **confidence:** high
- **notes:** Steam 62.4%. [Confirmed: 2 sources, 1 language]

### Space Gardener
- **id:** space_gardener
- **hidden:** no
- **trigger_type:** progression
- **trigger:** place the first Terraformer (the expansion's task The Great Gardener; its wiki task page calls the achievement "the Great Gardener achievement", while the wiki's achievement list names Space Gardener)
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** the Terraformer research and 50 Phased Rapidium; the expansion's Rocky Valley
- **vector-binding:** `sections/last_variable.md` (task 10) and `items/last_variable.md` (the first Terraformer)
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** dlc:last-variable
- **source:** [29][36]
- **capture-method:** mediawiki_parse
- **confidence:** medium
- **notes:** Paid expansion. The hidden flag `no` rests on the Stage 0 mirror, as for the other expansion entries. [Contradicted across sources -- see notes]

### Mastering Rapidium
- **id:** mastering_rapidium
- **hidden:** no
- **trigger_type:** progression
- **trigger:** start production of Phased Rapidium (also described as completing the task Advanced Infrastructure)
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** the Phased Rapidium research, a Tank, an Extractor, a Phaser and pipelines
- **vector-binding:** `sections/last_variable.md` (task 9) and `items/last_variable.md`
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** dlc:last-variable
- **source:** [29][35]
- **capture-method:** mediawiki_parse
- **confidence:** medium
- **notes:** Paid expansion. [Single source -- verify · class:community-wiki]

### Mix and match
- **id:** mix_and_match
- **hidden:** no
- **trigger_type:** progression
- **trigger:** start production of Proxylium
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** after the first Field Lab's cryosleep cycle and a JanBot conversation
- **vector-binding:** `sections/last_variable.md` (task 14) and `items/last_variable.md`
- **enemy-tier:** 2
- **puzzle-tier:** 2
- **spoiler:** dlc:last-variable
- **source:** [29][20]
- **capture-method:** mediawiki_parse
- **confidence:** medium
- **notes:** Paid expansion. [Single source -- verify · class:community-wiki]

### Substance Genius
- **id:** substance_genius
- **hidden:** no
- **trigger_type:** progression
- **trigger:** start production of Megafluid
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** at least 2 Field Labs; sources differ on the rest of the chain
- **vector-binding:** `sections/last_variable.md` (task 17) and `items/last_variable.md`
- **enemy-tier:** 2
- **puzzle-tier:** 2
- **spoiler:** dlc:last-variable
- **source:** [29][16]
- **capture-method:** mediawiki_parse
- **confidence:** medium
- **notes:** Paid expansion. The Megafluid chain differs between the wiki and ShowGamer (C-P3-7). [Single source -- verify · class:community-wiki]

### The reason I stayed
- **id:** the_reason_i_stayed
- **hidden:** no
- **trigger_type:** progression
- **trigger:** finish the expansion (either ending counts; unlocking one is enough)
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** the expansion's final task
- **vector-binding:** `endings/index.md` (the paid expansion's endings)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** dlc:last-variable
- **source:** [29][68][74]
- **capture-method:** web_fetch
- **confidence:** high
- **notes:** Paid expansion. [Confirmed: 3 sources, 1 language]

## Branch

### Corporate Plug (secret)
- **id:** corporate_plug
- **hidden:** yes
- **trigger_type:** branch
- **trigger:** start the Implants treatment at the Act 2 kitchen meeting
- **missable:** scenario-locked
- **ponr-window:** before the kitchen meeting in "The Clock Is Ticking"; keep that day's save
- **prereqs:** Act 2; excludes Bold Science
- **vector-binding:** `paths/act2_fork.md`
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 24.2%. branch-excludes: Bold Science. [Single source -- verify · class:editorial-en]

### Bold Science (secret)
- **id:** bold_science
- **hidden:** yes
- **trigger_type:** branch
- **trigger:** start the Tabula Rasa treatment at the Act 2 kitchen meeting
- **missable:** scenario-locked
- **ponr-window:** before the kitchen meeting in "The Clock Is Ticking"
- **prereqs:** Act 2; excludes Corporate Plug
- **vector-binding:** `paths/act2_fork.md`
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 19.8%. branch-excludes: Corporate Plug. [Single source -- verify · class:editorial-en]

### Her last wish
- **id:** her_last_wish
- **hidden:** no
- **trigger_type:** branch
- **genre:** social
- **trigger:** finish the Technician's storyline: find the Holo Chip, build the Park with Bench (Act 2), choose Implants, return the rebels, contact Lena in Act 3 and let him tell his mother's story
- **missable:** yes
- **ponr-window:** Implants route; rebels helped and returned in Act 3
- **prereqs:** Technician created; Implants
- **vector-binding:** `paths/alter_storylines.md` (Jan Technician)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][34][47]
- **capture-method:** web_fetch
- **confidence:** high
- **notes:** Steam 26.9%. [Confirmed: 3 sources, 1 language]

### Hidden truth
- **id:** hidden_truth
- **hidden:** no
- **trigger_type:** branch
- **genre:** social
- **trigger:** finish the Scientist's storyline: in Act 3 find the rebel base, deliver supplies, connect pylons, then do his short quest at once
- **missable:** yes
- **ponr-window:** Act 3 late; the safe point is not stated
- **prereqs:** Scientist created (mandatory)
- **vector-binding:** `paths/alter_storylines.md` (Jan Scientist)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][35]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 13.8%. Not marked secret despite the name. [Confirmed: 2 sources, 1 language]

### Keeping him safe
- **id:** keeping_him_safe
- **hidden:** no
- **trigger_type:** branch
- **genre:** social
- **trigger:** finish the Refiner's storyline about Ben: Gym built, tell him, then Act 3 "Saving Ben" with Lena
- **missable:** scenario-locked
- **ponr-window:** Refiner created; Implants route; Act 3
- **prereqs:** Refiner created; Implants
- **vector-binding:** `paths/alter_storylines.md` (Jan Refiner)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][24]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 7.5%. [Single source -- verify · class:editorial-en]

### Remaking Himself
- **id:** remaking_himself
- **hidden:** no
- **trigger_type:** branch
- **genre:** social
- **trigger:** finish the Miner's storyline: serum, Contemplation Room, Implants, return the rebels, help his Act 3 project
- **missable:** scenario-locked
- **ponr-window:** Miner created; Implants; Act 3
- **prereqs:** Miner created; Implants
- **vector-binding:** `paths/alter_storylines.md` (Jan Miner)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][38]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 15.7%. [Confirmed: 2 sources, 1 language]

### The Other Man
- **id:** the_other_man
- **hidden:** no
- **trigger_type:** branch
- **genre:** social
- **trigger:** finish the Botanist's storyline: create him in Act 1, get permission to talk to Lena, choose Implants, return the rebels, and he offers the swap
- **missable:** scenario-locked
- **ponr-window:** Botanist created in Act 1; Implants; end of Act 3
- **prereqs:** Botanist created; Implants
- **vector-binding:** `paths/alter_storylines.md` (Jan Botanist)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][39]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 18.5%. The name hints at the swap ending. [Confirmed: 2 sources, 1 language]

### You gotta be smart
- **id:** you_gotta_be_smart
- **hidden:** no
- **trigger_type:** branch
- **genre:** social
- **trigger:** finish the Guard's storyline: let him investigate the food theft; in Act 3 back his data idea in the argument with the Scientist
- **missable:** scenario-locked
- **ponr-window:** Guard created (Qubit Level 3); Act 3
- **prereqs:** Guard created
- **vector-binding:** `paths/alter_storylines.md` (Jan Guard)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][41]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 3.7%. [Confirmed: 2 sources, 1 language]

### Happy Sisyphus
- **id:** happy_sisyphus
- **hidden:** no
- **trigger_type:** branch
- **genre:** social
- **trigger:** finish the Doctor's storyline: Doctor and Shrink created, Implants, and the Act 3 tattoo mini-quest after consulting the Shrink
- **missable:** scenario-locked
- **ponr-window:** Qubit Level 3; Doctor then Shrink; Implants; Act 3
- **prereqs:** Doctor; Shrink; Implants
- **vector-binding:** `paths/alter_storylines.md` (Jan Doctor)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][40]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 16.6%. [Confirmed: 2 sources, 1 language]

### Take it easy, Dude
- **id:** take_it_easy_dude
- **hidden:** no
- **trigger_type:** branch
- **genre:** social
- **trigger:** finish the Shrink's storyline: special tea in Act 2, Implants, rebels back in Act 3, then meet him in the Captain's Cabin after 20:00 in Final Preparations
- **missable:** scenario-locked
- **ponr-window:** Shrink created; Implants; Act 3
- **prereqs:** Shrink; Implants
- **vector-binding:** `paths/alter_storylines.md` (Jan Shrink)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][42]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 5.6%. [Confirmed: 2 sources, 1 language]

### A place in people's hearts
- **id:** a_place_in_peoples_hearts
- **hidden:** no
- **trigger_type:** branch
- **genre:** social
- **trigger:** finish the Worker's storyline: Refiner then Worker created, Implants forced while he sleeps, the soup with the Refiner, rebels back in Act 3, give him the pin (Scout Badge)
- **missable:** scenario-locked
- **ponr-window:** Worker needs the Refiner first; Implants; Act 3
- **prereqs:** Refiner; Worker; Implants
- **vector-binding:** `paths/alter_storylines.md` (Jan Worker)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][37]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 6.8%. [Confirmed: 2 sources, 1 language]

### Assertiveness
- **id:** assertiveness
- **hidden:** no
- **trigger_type:** branch
- **genre:** social
- **trigger:** lesson from the Technician: after the first Rapidium Ark, agree with his views on the corporation, and play beer pong in the Social Room
- **missable:** yes
- **ponr-window:** needs the first Ark built and the corporate-views choice
- **prereqs:** Social Room; first Rapidium Ark; Technician
- **vector-binding:** `paths/alter_storylines.md` (Jan Technician)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][34][47]
- **capture-method:** web_fetch
- **confidence:** high
- **notes:** Steam 56.2%. Early and common, so progression is the alternative type. [Confirmed: 3 sources, 1 language]

### Reliance
- **id:** reliance
- **hidden:** no
- **trigger_type:** branch
- **genre:** social
- **trigger:** lesson from the Botanist: Lucas's call carries Lena's uncomfortable questions; let the Botanist speak to Lena
- **missable:** yes
- **ponr-window:** the call is time-limited and can lapse
- **prereqs:** Botanist created; permission to talk to Lena
- **vector-binding:** `paths/alter_storylines.md` (Jan Botanist)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][45][47]
- **capture-method:** web_fetch
- **confidence:** high
- **notes:** Steam 32.9%. [Confirmed: 3 sources, 1 language]

### Vulnerability
- **id:** vulnerability
- **hidden:** no
- **trigger_type:** branch
- **genre:** social
- **trigger:** lesson from the Miner: refuse painkillers, take the serum after the amputation, Contemplation Room therapy
- **missable:** yes
- **ponr-window:** during the arm crisis, Acts 1 to 2
- **prereqs:** Miner created
- **vector-binding:** `paths/alter_storylines.md` (Jan Miner)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][38][47]
- **capture-method:** web_fetch
- **confidence:** high
- **notes:** Steam 19.1%. [Confirmed: 3 sources, 1 language]

### Optimism
- **id:** optimism
- **hidden:** no
- **trigger_type:** branch
- **genre:** social
- **trigger:** lesson from the Refiner: dumbbells and the Gym; tell him Ben is alive
- **missable:** yes
- **ponr-window:** the Gym and Ben call in Acts 1 to 2
- **prereqs:** Refiner created; Gym
- **vector-binding:** `paths/alter_storylines.md` (Jan Refiner)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][24][47]
- **capture-method:** web_fetch
- **confidence:** high
- **notes:** Steam 20.3%. [Confirmed: 3 sources, 1 language]

### Integrity
- **id:** integrity
- **hidden:** no
- **trigger_type:** branch
- **genre:** social
- **trigger:** lesson from the Doctor: give the Shrink's alternative tattoo design
- **missable:** scenario-locked
- **ponr-window:** Act 3; Implants; Shrink created
- **prereqs:** Doctor; Shrink; Implants
- **vector-binding:** `paths/alter_storylines.md` (Jan Doctor)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][45]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 2.4%. [Confirmed: 2 sources, 1 language]

### Chill
- **id:** chill
- **hidden:** no
- **trigger_type:** branch
- **genre:** social
- **trigger:** lesson from the Shrink: the special tea and the mushrooms in Acts 2 to 3
- **missable:** scenario-locked
- **ponr-window:** Acts 2 to 3
- **prereqs:** Shrink created
- **vector-binding:** `paths/alter_storylines.md` (Jan Shrink)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][45]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 8.9%. [Confirmed: 2 sources, 1 language]

### Shrewdness
- **id:** shrewdness
- **hidden:** no
- **trigger_type:** branch
- **genre:** social
- **trigger:** lesson from the Guard: use the surveillance system and find the thief
- **missable:** scenario-locked
- **ponr-window:** Act 2 food-theft event
- **prereqs:** Guard created
- **vector-binding:** `paths/alter_storylines.md` (Jan Guard)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][45]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 6.6%. [Confirmed: 2 sources, 1 language]

### Joy of life
- **id:** joy_of_life
- **hidden:** no
- **trigger_type:** branch
- **genre:** social
- **trigger:** lesson from Tabula Rasa: choose Implants, keep Tabula Rasa alive, and talk to it at the airlock window in Act 3
- **missable:** scenario-locked
- **ponr-window:** Act 3
- **prereqs:** Tabula Rasa created; Implants
- **vector-binding:** `paths/alter_storylines.md` (Tabula Rasa)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][43]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 9.2%. The name hints at the Tabula Rasa outcome. [Confirmed: 2 sources, 1 language]

### Pragmatism
- **id:** pragmatism
- **hidden:** no
- **trigger_type:** branch
- **genre:** social
- **trigger:** lesson from the Scientist: accept two crunch days after the first magnetic storm
- **missable:** yes
- **ponr-window:** Act 1, after the first storm
- **prereqs:** Scientist
- **vector-binding:** `paths/alter_storylines.md` (Jan Scientist)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][35][47]
- **capture-method:** web_fetch
- **confidence:** high
- **notes:** Steam 33.3%. Early and common, so progression is the alternative type. [Confirmed: 3 sources, 1 language]

### Awareness (secret)
- **id:** awareness
- **hidden:** yes
- **trigger_type:** branch
- **genre:** social
- **trigger:** an unexpected member stays with the crew: keep Tabula Rasa alive (Implants route)
- **missable:** scenario-locked
- **ponr-window:** end of Act 2; Tabula Rasa alive
- **prereqs:** Tabula Rasa created; Implants
- **vector-binding:** `paths/act2_fork.md`
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 9.7%. [Single source -- verify · class:editorial-en]

### Reunited (secret)
- **id:** reunited
- **hidden:** yes
- **trigger_type:** branch
- **trigger:** convince the rebels to return
- **missable:** scenario-locked
- **ponr-window:** Act 3, before the next magnetic storm
- **prereqs:** Implants; Act 3 help (supplies, pylons, persuasion)
- **vector-binding:** `paths/index.md` (E10, E11), `nav/z_a3_rebel.md`
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][4]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 18.7%. [Single source -- verify · class:editorial-en]

### The Corporate Way (secret)
- **id:** the_corporate_way
- **hidden:** yes
- **trigger_type:** branch
- **trigger:** finish the game with the corporation's help (the Implants route)
- **missable:** scenario-locked
- **ponr-window:** Act 2 Implants choice
- **prereqs:** Implants; excludes Maxwell's Path
- **vector-binding:** `endings/index.md`
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 18.0%. branch-excludes: Maxwell's Path. [Single source -- verify · class:editorial-en]

### Maxwell's Path (secret)
- **id:** maxwells_path
- **hidden:** yes
- **trigger_type:** branch
- **trigger:** finish with Maxwell's help (the Tabula Rasa route; Lena never learns of the Alters)
- **missable:** scenario-locked
- **ponr-window:** Act 2 Tabula Rasa choice
- **prereqs:** Tabula Rasa; excludes The Corporate Way
- **vector-binding:** `endings/index.md`
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][79]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 11.9%. branch-excludes: The Corporate Way. [Confirmed: 2 sources, 2 languages]

### The things we do for love (secret)
- **id:** the_things_we_do_for_love
- **hidden:** yes
- **trigger_type:** branch
- **genre:** social
- **trigger:** accept the Botanist swap, then as the Botanist do nothing at the rescue
- **missable:** scenario-locked
- **ponr-window:** Last Goodbyes (accept or decline)
- **prereqs:** Implants; Botanist created and his storyline done
- **vector-binding:** `endings/index.md` (I-5)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][1]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 3.2%. [Single source -- verify · class:editorial-en]

### It ends in flames
- **id:** it_ends_in_flames
- **hidden:** no
- **trigger_type:** branch
- **trigger:** blow up the base: four Explosive Charges placed, chosen after the goodbyes
- **missable:** scenario-locked
- **ponr-window:** Final Decisions, before PONR 2
- **prereqs:** Implants; the Interal Tree destroyed first (per Gamepressure)
- **vector-binding:** `endings/index.md` (I-4), `items/consumables.md`
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][69]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 7.8%. The name gives away the explosive ending. [Confirmed: 2 sources, 1 language]

### New perspective
- **id:** new_perspective
- **hidden:** no
- **trigger_type:** branch
- **genre:** social
- **trigger:** get the alternative tattoo from the tattoo artist Naranath Bhranthan
- **missable:** scenario-locked
- **ponr-window:** Act 3
- **prereqs:** Implants; Doctor and Shrink created
- **vector-binding:** `paths/alter_storylines.md` (Jan Doctor)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 2.4%. [Single source -- verify · class:editorial-en]

### I deserved this more (secret)
- **id:** i_deserved_this_more
- **hidden:** yes
- **trigger_type:** branch
- **trigger:** return to Earth as the Botanist and choose freely
- **missable:** scenario-locked
- **ponr-window:** the Botanist swap at Last Goodbyes
- **prereqs:** Implants; Botanist swap
- **vector-binding:** `endings/index.md` (I-5, I-6)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 7.2%. [Single source -- verify · class:editorial-en]

### All By Myself
- **id:** all_by_myself
- **hidden:** no
- **trigger_type:** branch
- **trigger:** leave the Alters to others: do nothing at the end as Jan
- **missable:** scenario-locked
- **ponr-window:** Final Decisions
- **prereqs:** Implants
- **vector-binding:** `endings/index.md` (I-1)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 6.0%. Different achievement from "All by myselves". [Single source -- verify · class:editorial-en]

## Mastery

### Charisma
- **id:** charisma
- **hidden:** no
- **trigger_type:** mastery
- **genre:** social
- **trigger:** lesson from the Worker: keep the radiation barrier supplied and run no crunch for 5 days
- **missable:** yes
- **ponr-window:** if it fails, reload the start-of-day save
- **prereqs:** Worker created (Refiner first)
- **vector-binding:** `paths/alter_storylines.md` (Jan Worker)
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][37]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 9.1%. The self-imposed restriction makes it mastery. [Confirmed: 2 sources, 1 language]

## Collection

### The Ultimate Builder
- **id:** the_ultimate_builder
- **hidden:** no
- **trigger_type:** collection
- **trigger:** build every module type of the base game
- **missable:** yes
- **ponr-window:** before the Base Navigation console (it includes the Act 3 modules, which cannot be built after it)
- **prereqs:** Park with Bench (after the Holo Chip, Act 2); base expansion recommended; includes the Act 3 modules
- **vector-binding:** `items/upgrades.md`
- **enemy-tier:** 2
- **puzzle-tier:** 2
- **spoiler:** late-game
- **source:** [3][32]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 9.3%. [Confirmed: 2 sources, 1 language]

### Not Just An Object
- **id:** not_just_an_object
- **hidden:** no
- **trigger_type:** collection
- **genre:** social
- **trigger:** give each Alter at least one personal item (collectibles found on the planet; each item fits one Alter)
- **missable:** yes
- **ponr-window:** old maps are lost at each Journey, so collect each act's items before leaving it
- **prereqs:** all created Alters; items per act
- **vector-binding:** `items/support_items.md`
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression
- **source:** [3][65]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 2.8%. [location inventory incomplete] [Confirmed: 2 sources, 1 language]

### All by myselves
- **id:** all_by_myselves
- **hidden:** no
- **trigger_type:** collection
- **genre:** social
- **trigger:** create every possible Alter
- **missable:** yes
- **ponr-window:** multiple playthroughs; the game remembers earlier runs
- **prereqs:** six slots cap each run
- **vector-binding:** `items/abilities.md`
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression
- **source:** [3][18]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 2.6%. [Single source -- verify · class:editorial-en]

### Jan Complete
- **id:** jan_complete
- **hidden:** no
- **trigger_type:** collection
- **genre:** social
- **trigger:** learn every lesson (all lesson achievements, to Act 3)
- **missable:** yes
- **ponr-window:** cannot be done in one run; Lessons Learned persist across playthroughs
- **prereqs:** multiple runs
- **vector-binding:** `paths/alter_storylines.md`
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][14][49]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 1.4%. Patch 1.3.0 fixed it unlocking only after opening Lessons Learned in the pause menu. [Confirmed: 2 sources, 1 language]

### A Quantum Singularity
- **id:** a_quantum_singularity
- **hidden:** no
- **trigger_type:** collection
- **trigger:** earn every other achievement
- **missable:** yes
- **ponr-window:** multiple runs needed
- **prereqs:** all others
- **vector-binding:** this file
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story
- **source:** [3][48][49]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 1.1%. Patch 1.1.0 fixed it never triggering. [Confirmed: 2 sources, 1 language]

### Caring after all
- **id:** caring_after_all
- **hidden:** no
- **trigger_type:** collection
- **genre:** social
- **trigger:** finish all four personal quests of the expansion's specialists (Chasing Anomalies, In Need of Assistance, Down Memory Lane, Project Redemption)
- **missable:** yes
- **ponr-window:** each quest has a soft lock: an Infirmary for two of them, a Social Room for one, and Field Lab and random-task losses need a free slot to recreate the Alter
- **prereqs:** all four specialists created (Geologist, Physicist, Chemist, Biologist)
- **vector-binding:** `paths/last_variable.md` (personal quests) and the four `npcs/jan_*` expansion files
- **enemy-tier:** 2
- **puzzle-tier:** 2
- **spoiler:** dlc:last-variable
- **source:** [29][74]
- **capture-method:** web_fetch
- **confidence:** high
- **notes:** Paid expansion. Collection contract: every quest is a claim carrying this achievement in its own home (`paths/last_variable.md`, the four entity files, `nav/z_lv_*.md`). [Confirmed: 2 sources, 1 language]

## Threshold

### Provide more
- **id:** provide_more
- **hidden:** no
- **trigger_type:** threshold
- **trigger:** build the second Rapidium Ark
- **missable:** no
- **ponr-window:** Ark quests stay in the journal until the end
- **prereqs:** first Ark built
- **vector-binding:** `paths/index.md` (E2), `items/upgrades.md`
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression
- **source:** [3][6][47]
- **capture-method:** web_fetch
- **confidence:** high
- **notes:** Steam 42.1%. [Confirmed: 2 sources, 1 language]

### We needed that
- **id:** we_needed_that
- **hidden:** no
- **trigger_type:** threshold
- **trigger:** build the third Rapidium Ark
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** second Ark; base level
- **vector-binding:** `paths/index.md` (E2)
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression
- **source:** [3]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 29.7%. [Single source -- verify · class:editorial-en]

### The mission comes first
- **id:** the_mission_comes_first
- **hidden:** no
- **trigger_type:** threshold
- **trigger:** build the fourth Rapidium Ark
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** third Ark
- **vector-binding:** `paths/index.md` (E2)
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression
- **source:** [3]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 23.5%. [Single source -- verify · class:editorial-en]

### Exceed all expectations
- **id:** exceed_all_expectations
- **hidden:** no
- **trigger_type:** threshold
- **trigger:** build the fifth (maximum) Rapidium Ark
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** research higher Qubit levels and expand the base
- **vector-binding:** `paths/index.md` (E2)
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression
- **source:** [3][49]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 19.0%. [Confirmed: 2 sources, 1 language]

### In shield I trust
- **id:** in_shield_i_trust
- **hidden:** no
- **trigger_type:** threshold
- **trigger:** walk into 20 different anomalies while carrying an Anomaly Shield
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Luminator and Anomaly Shields
- **vector-binding:** `items/materials.md` (Hazards)
- **enemy-tier:** 0
- **puzzle-tier:** 0
- **spoiler:** none
- **source:** [3][28]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Steam 41.7%. [Single source -- verify · class:editorial-en]

## Discovery

### Smart Management
- **id:** smart_management
- **hidden:** no
- **trigger_type:** discovery
- **trigger:** start a production uphold in the Production tab
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** none
- **vector-binding:** `items/materials.md` (Storage, refinery and production)
- **enemy-tier:** 0
- **puzzle-tier:** 0
- **spoiler:** none
- **source:** [3][31][47]
- **capture-method:** web_fetch
- **confidence:** high
- **notes:** Steam 63.5%. Common, so progression is the alternative type. [Confirmed: 3 sources, 1 language]

### Baaa!
- **id:** baaa
- **hidden:** no
- **trigger_type:** discovery
- **trigger:** pet Molly the sheep (interact with her) in the Prologue
- **missable:** yes
- **ponr-window:** do it in the Prologue (sources differ: Prologue, Act 1)
- **prereqs:** none
- **vector-binding:** `sections/prologue.md`
- **enemy-tier:** 0
- **puzzle-tier:** 0
- **spoiler:** none
- **source:** [3][47]
- **capture-method:** web_fetch
- **confidence:** high
- **notes:** Steam 82.1%. The latest safe point differs between result sections; pet her in the Prologue. [Confirmed: 2 sources, 1 language]

### Wait, you can do that? (secret)
- **id:** wait_you_can_do_that
- **hidden:** yes
- **trigger_type:** discovery
- **trigger:** create the same Alter a second time (wiki list); one low-reliability site says "re-creating a deceased Alter"
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** depends on the Field Lab slot rule: after an Alter is sent to a Field Lab the wiki says another version can be created at once, GameRant says the assigned Alter is not supposed to return, ShowGamer says he can be recreated only if he dies (C-P3-5)
- **vector-binding:** `items/abilities.md` (the four specialists, duplicates) and `items/last_variable.md`
- **enemy-tier:** 2
- **puzzle-tier:** 2
- **spoiler:** dlc:last-variable
- **source:** [29][74]
- **capture-method:** web_fetch
- **confidence:** medium
- **notes:** Paid expansion. The secret flag rests on the Stage 0 mirror, which recorded this as the one secret expansion entry; the name is a spoiler. [Contradicted across sources -- see notes]

## Genre vocabulary

- **social** -- an Alter's relationship, storyline or lesson (this game's companion-bond pattern).

## Sources

- https://steamcommunity.com/stats/1601570/achievements (English; "63 achievements (27 rare)", 54 shown; fetched 2026-12-09, 26 names visible)
- https://api.steampowered.com/ISteamUserStats/GetGlobalAchievementPercentagesForApp/v2/?gameid=1601570&format=json (global percentages, 2026-12-09)
- https://vgtimes.ru/games/the-alters/achievements-and-trophies/ (Stage 0 mirror used for the names, including the 9 secret marks)
- https://www.gamepressure.com/the-alters/trophies-achievements/z611a30 (triggers); https://the-alters.fandom.com/wiki/Achievements (expansion entries)
