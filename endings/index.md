# The Alters -- Endings

**status:** research-integrated
**last_reconciled:** 2026-12-24
**research_run:** P1 and P2 (2026-12-09); P3 (2026-12-15) for the expansion

Every line in this file is a spoiler. The choices and points of no return are in `../paths/index.md`. Reference numbers `[n]` are source numbers from the P1 research run; the numbered list is not part of this guide.

## How many endings (sources disagree)

Gamepressure organises the finale as two corporate partners (Implants gives Lena and Agatha; Tabula Rasa gives Maxwell) times {take over the rescue ship, do nothing}, plus a third Implants branch (the Botanist swap) that also has {take over, do nothing}: 6 main endings. Sportskeeda and a Russian guide (search snippets) say "six main endings, each with variations". The Fandom Final Decisions page lists outcome rows by {Implants or Tabula Rasa} x {original Jan or Botanist} x {gas, explosives, do nothing} x {autopilot or RAT}: about 14 distinct rows. VGTimes (Russian) sorts by Rapidium result and method: about 8 named endings. No count is picked here.
_source: p1 research 2026-12-09 [1][2][79][67] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · entity: lena,agatha,maxwell,jan_botanist · entity-status: friendly,friendly,friendly,party_ [Contradicted across sources -- see notes]

> see npcs/lena.md for full summary
> see npcs/agatha.md for full summary
> see npcs/maxwell.md for full summary
> see npcs/jan_botanist.md for full summary

## How the finale works

- The Act 2 choice fixes the corporate partner and which method options appear: Implants brings Lena and Agatha's help; Tabula Rasa brings Maxwell.
  _source: p1 research 2026-12-09 [1][4][67][2] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · entity: lena,agatha,maxwell · entity-status: friendly,friendly,friendly_ [Confirmed: 3 sources, 1 language]
- Final Preparations (Act 3): reactivate the beacon after the Prism Barrier is destroyed; research and build the Ark Sarcophagus (4x2, 30 Metals and 40 Rapidium; needs free slots, so remove modules if needed); prepare at least one solution for the rescue team and one for the takeover. You may prepare every one and pick at the end.
  _source: p1 research 2026-12-09 [1][66][80] · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Confirmed: 3 sources, 2 languages]
- Last Goodbyes: say goodbye to each Alter (six slots, seven with Tabula Rasa) before they hide in the Sarcophagus. The Botanist's swap request appears here on the Implants route when his storyline is done.
  _source: p1 research 2026-12-09 [68][80] · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · entity: jan_botanist,tabula_rasa · entity-status: party,party · entity-hidden: no,yes_ [Confirmed: 2 sources, 2 languages]
- Final Decisions: you meet the rescue team at the airlock; they detect organic readings from the Sarcophagus. "Act dumb" (no Lesson chosen) exposes the Alters; choosing a Lesson Learned (for example charisma or optimism, per the Polish guide) makes the team drop it. Then ship options: plant sleeping gas, blow up the base, or do nothing; then hack the ship with the autopilot (Lena's side or Jan alone) or the RAT, the Remote Access Terminal (Lucas helps).
  _source: p1 research 2026-12-09 [67][80][66] · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · entity: lucas,lena · entity-status: friendly,friendly_ [Confirmed: 3 sources, 2 languages]
- Methods: Explosive Charges kill the team ("four murder charges", a harsher trial; achievement "It ends in flames"). Sleeping Gas (research; needs the Suit Mask Upgrade) kills no one. The RAT needs Lucas's goodwill: talk to him each time and build Rapidium Arks. Recipes are in `../items/consumables.md`.
  _source: p1 research 2026-12-09 [66][69][70][71][2][80] · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · entity: lucas · entity-status: friendly · achievement: It ends in flames · achievement-hidden: no · trigger_type: branch_ [Confirmed: 4 sources, 3 languages]
- Rapidium outcome rule (only Rapidium sealed in Rapidium Arks counts): Sportskeeda says build at least three Arks before the Neutralizer Towers and keep Lucas on side to divert Rapidium to startups; VGTimes says five or more and no Maxwell cooperation, and fewer than five brings food riots and blames Ally Corp; the Polish guide says build all five, the last three best in Act 3 at base level 4; Critical Hits (Portuguese) confirms the 3-Ark rule with 5 as the maximum. Both values are kept.
  _source: p1 research 2026-12-09 [2][79][84][93] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · entity: lucas,maxwell · entity-status: friendly,friendly_ [Contradicted across sources -- see notes]

> see npcs/lucas.md for full summary
> see npcs/tabula_rasa.md for full summary

> **Cross-system dependency** -- see `dependencies.md` DEP-019: the Ark Sarcophagus and one solution for each final task must be ready before the Base Navigation console is used.
> **Cross-system dependency** -- see `dependencies.md` DEP-020: each finale method has its own inputs: Sleeping Gas needs the Suit Mask Upgrade, Explosive Charges four planted charges, the RAT Lucas's goodwill.
> **Cross-system dependency** -- see `dependencies.md` DEP-021: the Ark count and Lucas's goodwill shape the Rapidium outcome and the RAT; how many Arks are needed is disputed (limitations.md).
> **Cross-system dependency** -- see `dependencies.md` DEP-026: the Botanist's swap offer at Last Goodbyes needs the Implants route and his finished storyline.
_source: derived from `dependencies.md` · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_

## Ending variants

| Variant | Conditions | What is shown | Last point still reachable | Achievements | tier |
|---|---|---|---|---|---|
| I-1 Corporate hero | Implants; at the rescue meeting do nothing or fail the Lesson check; the Alters are detected | Jan welcomed as a hero; Lena promoted but refuses to talk to him; the Alters are taken by Ally Corp, fates unknown, implied executed | the final scene before leaving the airlock | The Corporate Way; All By Myself (do nothing as Jan) | story |
| I-2 Gas and autopilot | Implants; Sleeping Gas, Suit Mask Upgrade, Autopilot Device; Lucas not used | house arrest and trial; Lena lost her job but stays a friend; Lucas still testifies about "temporary insanity" (wiki); milder sentence for gas than explosives and for Lucas than autopilot (Gamepressure); Alters hidden, Rapidium goes to the corporation | before the Base Navigation console (PONR 2) | The Corporate Way | story |
| I-3 Gas and RAT | as I-2 plus Lucas's help (good relationship, Arks) | house arrest, sentence 12 to 18 months (wiki); Lucas admits he hacked it; Rapidium diverted to independent startups if there are enough Arks | same | The Corporate Way | story |
| I-4 Explosives | Implants; four Explosive Charges placed; the team is killed; autopilot or RAT | harsher trial (wiki: the Botanist version about 2 years) | same | It ends in flames (needs Implants and the Interal Tree destroyed first, per Gamepressure) | story |
| I-5 Botanist swap, do nothing | Implants; Botanist created and his storyline done; accept the swap at Last Goodbyes; as the Botanist choose "do nothing" | the Botanist plays the ending and tells Lena the truth, no romance; the real Jan and the others vanish into the Sarcophagus; Rapidium stays with the corporation | Last Goodbyes (accept or decline) | The things we do for love; I deserved this more; The Corporate Way | story |
| I-6 Botanist swap, take over the ship | as I-5 but gas and hack as the Botanist | the Botanist stands trial, house arrest, "cannot be more than 12 to 18 months"; may get together with Lena; the Alters escape (postcards) | same | I deserved this more; The Corporate Way | story |
| T-2 Takeover, Tabula Rasa | Tabula Rasa; gas or explosives plus autopilot or RAT; Lucas friendly for the best result; 5 Arks | trial; Maxwell is blamed; Lena (head of Rapidium Technologies) testifies for Jan but will not talk to him; Rapidium kept or given to others; rebels stay on the planet | before PONR 2 | none specific found (check the Maxwell's Path flag) | story |

_source: p1 research 2026-12-09 [67][1][2][3] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · entity: lena,agatha,lucas,maxwell,jan_botanist · entity-status: friendly,friendly,friendly,friendly,party · achievement: The Corporate Way, All By Myself, The things we do for love, I deserved this more · achievement-hidden: yes, no, yes, yes · trigger_type: branch, branch, branch, branch_ [Confirmed: 3 sources, 1 language]

## Ending variant T-1

Maxwell revives Project Elah and keeps the Rapidium and the Alters; Jan gets a new identity at Maxwell's secret site and works for him; Lucas leaves and stops answering; Lena is never told about the Alters.
_source: p1 research 2026-12-09 [1][2][67][80][79] · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · entity: maxwell,lucas,lena · entity-status: friendly,friendly,friendly · achievement: Maxwell's Path · achievement-hidden: yes · trigger_type: branch_ [Confirmed: 5 sources, 3 languages]

## Variants one Russian guide describes

- Agatha "leave without Alters": accepting Agatha's offer means promotion, Lena stops talking, and the Alters' fate is unknown.
- Maxwell "new life": accepting Maxwell's offer with Lena not told gives Jan his own ship, declared dead, with the Alters and Rapidium going to Maxwell.
_source: p1 research 2026-12-09 [79] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · entity: agatha,maxwell,lena · entity-status: friendly,friendly,friendly · achievement: Maxwell's Path · achievement-hidden: yes · trigger_type: branch_ [Single source -- verify · class:editorial-non-en]

## Epilogue

Postcards from the Alters appear on the desk in the epilogue when the Alters escaped (a Polish source); in the Agatha branch, just before the credits, Jan receives a cryptic email suggesting some Alters survived (Sportskeeda). No separate after-credits scene was found.
_source: p1 research 2026-12-09 [80][2] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · entity: agatha · entity-status: friendly_ [Confirmed: 2 sources, 2 languages]

The paid expansion "The Alters: Last Variable" continues the ending in which the Scientist stays (the optional Act 3 task "The Meaning of Life", see `../paths/index.md` E16); the wiki adds a safe-shelter remark that applies if all the rebels rejoined the crew. Its own endings are in the next section.
_source: p1 research 2026-12-09 [34][35]; p3 research 2026-12-15 [54][1] · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · entity: jan_scientist · entity-status: party_ [Confirmed: 2 sources, 1 language]

## The paid expansion's endings

One decision matters: the last JanBot conversation in the final task. Earlier choices and dialogue have no consequence. Two endings, no secret ending; either grants the achievement "The reason I stayed" (unlocking one is enough).
_source: p3 research 2026-12-15 [59][62][68][74] · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: dlc:last-variable · entity: jan_scientist · entity-status: party · achievement: The reason I stayed · achievement-hidden: no · trigger_type: progression_ [Confirmed: 3 sources, 1 language]
> see npcs/jan_scientist.md for full summary

- **Create a Successor:** the Scientist creates a younger Alter to continue the work with JanBot (as the 320th iteration; the player does not play it); a closing monologue.
- **Break the Cycle:** JanBot is deactivated forever, its stored findings lost; the Scientist ends his life as the 319th iteration, resting in the Oasis.
_source: p3 research 2026-12-15 [59][62][68] · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: lore · spoiler: dlc:last-variable · entity: jan_scientist · entity-status: party_ [Confirmed: 2 sources, 1 language]
> see npcs/jan_scientist.md for full summary

Seeing the other ending: reload the latest autosave after the credits; it returns to the final conversation. No post-credits scene in either ending, and no New Game Plus.
_source: p3 research 2026-12-15 [59][62][74][68] · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: dlc:last-variable_ [Confirmed: 3 sources, 1 language]

Who built the underground base is unresolved: one walkthrough says Builder Jan's group did; the wiki entry points to rebellious Alters in a bunker, which is a base-game rebel beat (C-P3-9).
_source: p3 research 2026-12-15 [63][24] · capture: web_fetch · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: lore · spoiler: dlc:last-variable_ [Contradicted across sources -- see notes]

## Other disagreements

- Sentence length after the gas: with Lucas's help (the RAT) 12 to 18 months (wiki). Without it the wiki only says "quite a bit of time in jail"; VGTimes puts it at 10 to 15 years. These are two different endings, not a contradiction.
- Whether Rapidium reaches the corporation on every Implants ending: Gamepressure says yes; Sportskeeda says it is diverted if Lucas helps.
_source: p1 research 2026-12-09 [79][67][1][2] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Contradicted across sources -- see notes]

> **Cross-system dependency** -- see `dependencies.md` PON-009.
> **Cross-system dependency** -- see `dependencies.md` SEQ-019.

## Sources

Gamepressure endings page; Sportskeeda endings guide; Fandom wiki finale pages; PPE.pl finale guide (Polish); VGTimes all endings (Russian); Critical Hits (Portuguese). Fetched 2026-12-09.
