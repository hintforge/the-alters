# The Alters -- Limitations & Blocked Sources

**status:** research-integrated
**last_reconciled:** 2026-12-15

Sources I found that look useful but couldn't fully fetch -- paywalls, Cloudflare, age gates, video-only content, etc. URLs preserved so the player (or another contributor) can open them in a real browser.

## How to read this file
- Each entry: topic, URL, block type, what I could glean, best alternative I did get to.
- Each per-topic file (in `puzzles/`, `[areas]/`, `items/`, `sections/`) also lists its own blocked sources at the bottom -- the player rarely needs to come hunting here.
- This file is the catch-all for sources that didn't fit a specific topic.

## Block types
- **paywall** -- content gated behind a subscription or article limit
- **cloudflare** -- Cloudflare bot challenge / 403 / 503 from WebFetch
- **video-only** -- YouTube or other video where the answer is shown visually; no readable text equivalent
- **age-gate** -- content blocked behind age verification
- **cookie-wall** -- popup or consent flow that broke the fetch
- **search-snippet-only** -- search engine returned a snippet but the page itself wasn't reachable
- **dead-link** -- URL was in another source but no longer resolves

- **robots-restriction** -- the external research runtime reports a robots access restriction
- **terms-restriction** -- a stated retrieval restriction was reported; preserve the actual evidence
- **javascript-dependent** -- useful content requires page execution the available tool did not perform
- **login-required** -- a signed-in session is required
- **access-not-checked** -- no content/access check was performed; never call this robots-blocked

## Companion tools

Found by one combined search on 2026-12-09 (`The Alters interactive map collectible tracker`); none was supplied by the owner. The list is not exhaustive. Access results below are from the first research phase (P1, 2026-12-09); none of these tools gives per-marker coordinates in text, so no collectible location below is confirmed at coordinate level (`[location inventory incomplete]`).

- **guides4gamers interactive map** -- https://guides4gamers.com/the-alters/maps/ -- page text readable; the map itself is client-rendered (javascript-dependent). Text gives marker counts: Damaged Chips 3, collectible containers 12, Movies 9, Interal veins 10, Planetary Samples 10, Rapidium 12, Metals 25, Enriched Metals 4, Organics 14, Minerals 11, 302 markers in all. Use: open in a browser for a location view.
- **guides4gamers collectibles list** -- https://guides4gamers.com/the-alters/pois/collectibles/ -- readable; 18 personal items by Alter in 12 containers (Prologue 2, Act 1 3, Act 2 4, Act 3 3); map links need javascript. Wider-spoiler warning: lists by act.
- **GamePressure interactive map** -- https://www.gamepressure.com/the-alters/interactive-map/z5119df -- text intro only (javascript map; sign-in needed to save points). Categories listed: anomaly, base, climbing wall, collectible, energy wall, enriched metals, movie, metals, minerals, organics, planetary samples, point of interest, quest, radiation, rapidium, rock blockade, task.
- **VGTimes interactive map guide** -- https://vgtimes.ru/guides/128348-interaktivnaya-karta-the-alters-klyuchevye-mesta-i-lokacii-v-igre.html -- readable Russian text: how to use the map and the icon legend; the map is embedded.
- **PPE.pl per-act collectible pages (Polish)** -- Act 1, 2 and 3 pages at https://www.ppe.pl/poradniki/370910/ (chips, personal items, movies in text, no coordinates). Found by the P1 researcher.
- **IntoIndieGames gifts and damaged-chip guides** -- https://intoindiegames.com/walkthroughs/tips-tricks/the-alters-all-gifts-location-guide/ -- owner per item per act; locations are images. Found by the P1 researcher.
_source: p1 research 2026-12-09 [65][81][82][83][91][100] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en]

P2 re-check (2026-12-09), for new coverage only: the guides4gamers map page gained a readable sub-page, https://guides4gamers.com/the-alters/maps/alien-planet/ (marker totals by type and a named list per act, no coordinates; the map itself stays client-rendered), and the collectibles list gained https://guides4gamers.com/the-alters/pois/energy-walls/ (Energy Walls, relative locations). The GamePressure and VGTimes map pages were not re-fetched; their P1 copies were re-read. VGTimes (Russian) says the map then covered only the Prologue and "Path I" (Act 1), with a legend of 14 icon types, and opens gradually from the airlock terminal or on leaving the base. GamePressure requires sign-in (Google, Facebook, Steam, Discord, Twitch, Reddit) to save points. No sign-in was attempted and no map client was driven. Still no per-marker coordinates in text, so every collectible location stays `[location inventory incomplete]`.
_source: p2 research 2026-12-09 [46][47][72][25] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en]

## Entries

### PCGamesN -- "all Alters best" character guide
- Source: https://www.pcgamesn.com/the-alters/all-alters-best
- Block type: cloudflare (HTTP 403 "Just a moment" from both the plain fetch and the headless browser, 2026-12-09)
- Why I think it has the answer: it is the only English page found that profiles each Alter's temperament and role.
- What I could glean before the block: a search snippet only -- the player starts with the Technician, and not every Alter can be unlocked in one playthrough.
- Best alternative I did get to: a Wikipedia summary covering only the Technician and Scientist in any detail (used for `persona.md`).

### VGTimes -- achievements list (partial reading)
- Source: https://vgtimes.ru/games/the-alters/achievements-and-trophies/
- Block type: javascript-dependent (secret entries are hidden behind a "show secrets" toggle that was not clicked)
- What I could glean: the names of the 9 secret entries came from a summarizing fetch of the page text, not from the toggle; they are marked `verify` in the Stage 0 achievement stub list (a working file, not part of the guide).
- Best alternative I did get to: the platform's own Steam page (not fetched) should settle these in a real browser.

### P1 blocked or unread sources (2026-12-09)
Each is a source the P1 research run could not read; open in a normal browser, or save the page and read it by hand.
- **Gamers Heroes endings guide** -- https://www.gamersheroes.com/game-guides/the-alters-endings-guide-all-endings-explained/ -- block: cloudflare / HTTP 403. Would settle the ending count.
- **PCGamesN best Alters** -- already listed above; still blocked.
- **SteamDB patch notes** -- https://steamdb.info/patchnotes/19461212 -- block: HTTP 403. Would give the exact Steam build id.
- **MP1st 2.0.1 patch notes** -- https://mp1st.com/title-updates-and-patches/the-alters-last-variable-update-version-2-0-1-new-content-patch-1-000-015 -- HTTP 403.
- **TrueAchievements** -- https://www.trueachievements.com/a550474/the-ultimate-builder-achievement -- HTTP 403.
- **Epic achievements** -- https://store.epicgames.com/achievements/the-alters-5df5b6 -- HTTP 403.
- **Reddit r/TheAlters (all threads)** -- https://www.reddit.com/r/TheAlters/ -- reader unavailable, old.reddit login wall, .json 403, archive.ph unreachable (all four rungs tried once, 2026-12-09). `[Reddit source unreachable -- canonical URL: reddit.com/r/TheAlters]`. Community consensus on builds and endings is therefore missing.
- **gry-online.pl endings page** -- https://www.gry-online.pl/poradniki/the-alters/ -- block type: access-not-checked beyond the index (Polish "Wszystkie zakończenia" page exists; not fetched, context limits).
- **rutab.net endings (Russian)** -- https://rutab.net/b/games/2025/06/27/kak-poluchit-vse-koncovki-v-the-alters-podrobnyy-gayd.html -- block type: javascript-dependent (about 760 bytes, empty shell).
- **Gamepressure sub-pages** (anomalies, scanner, sun, minerals, samples, holo chip, fast travel, campaign) -- HTTP 429 rate limit in P1; read in P2 (resolved).
- **Steam Community guides** -- https://steamcommunity.com/app/1601570/guides/ -- none surfaced by two searches; not fetched.
- **Steam achievements page, live recount** -- https://steamcommunity.com/stats/1601570/achievements -- renders 26 of the 54 non-hidden names in one fetch (14 in the browser render); the remaining names were not shown. The recount is partial: see the header of `achievements.md`.

### P2 blocked or unread sources (2026-12-09)
Each is a source the P2 research run could not read or chose not to read; open in a normal browser, or save the page and read it by hand. Access checks were made on 2026-12-09. A page's address can name a later area or boss.
- **Gamers Heroes rebel-base route guide** -- https://www.gamersheroes.com/game-guides/where-to-find-the-rebel-base-in-the-alters/ -- listed as blocked by P1 and the P2 brief; not retried. Use: compare its route wording with the disagreeing direction claims in `nav/z_a3_rebel.md`.
  _source: p2 research 2026-12-09 (blocked-sources list) · capture: derived · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_
- **The Filibuster Blog, Act One, Two and Three walkthroughs** -- https://thefilibusterblog.com/complete-guide-and-walkthrough-for-the-alters-act-one/ , .../complete-guide-and-walkthrough-for-the-alters-act-two/ , .../complete-guide-and-walkthrough-for-act-three-of-the-alters/ -- block: cloudflare (direct GET HTTP 403; the local anti-bot browser fetch also stopped at the challenge, verdict blocked). A search snippet gives one unverified Act 3 crafting cost; it is not written as a claim. Use: read in a browser; it would test the Act 3 rescue-package cost and day claims.
- **Rutab.net Act 2 walkthrough (Russian)** -- https://rutab.net/b/games/2025/06/21/polnoe-prohozhdenie-the-alters-akt-2-stroitelstvo-bazy-lechenie-alterov-i-pobochnye-kvesty.html -- block: bot-check page ("bot activity from your IP subnet"); not worked around. Use: a browser read adds a Russian Act 2 source.
- **LootLevelChill storm guide** -- https://lootlevelchill.com/guides/the-alters-how-to-deal-with-magnetic-storms/ -- block: TLS handshake error.
- **TrueAchievements walkthrough** -- https://www.trueachievements.com/game/The-Alters/walkthrough -- block: HTTP 403 in P1; not retried (the P1 achievement page above is the same site).
- **Epic Games store tips article** -- https://store.epicgames.com/news/the-alters-guide-essential-tips-for-base-building-resources-and-character-development -- block: Epic blocked in P1; not retried.
- **Let's Play Index, ODEEN "Hard" series list** -- https://www.letsplayindex.com/video/ending-the-alters-hard-challenging-gameplay-walkthrough-VsFgXFB9Umo -- not fetched; not needed once the video list was read another way. Use: find other parts of the series.
- **GRYOnline.pl endings page** -- https://www.gry-online.pl/poradniki/the-alters/wszystkie-zakonczenia/z51e555 -- not fetched (outside the P2 brief); P1 listed only the guide index. Use: read for ending-gate wording.
- **Reddit r/TheAlters** -- the reader tool returned "unavailable / not_found" for four title searches and three web searches found no thread to open, so there is no canonical thread to cite. `[Reddit source unreachable -- canonical URL: none found; subreddit https://www.reddit.com/r/TheAlters/]`.
- **SteamDB, MP1st, PCGamesN, Epic achievements** -- same blocks as the P1 list above; not retried.

### Research gaps (after P2)
- Per-act day limit as a number: no source states it. P2 recorded observed day ranges and storm days (`mechanics.md`).
- Save rules after the 2025-12-08 system beyond the official post: whether manual saves, slots or Secure Save still exist is unknown; no editorial source has been revised for it.
- Mask Upgrade key; the Technician's exact flag for the Act 2 build research; saves and fast travel in the two scripted or optional late areas; names of Act 1 and Act 2 sub-areas as used in game (sources give only directions); exact coordinates of any marker; the Oasis route in detail.
- German-language navigation source: the German search found no game pages; P1's giga.de page covers achievements only.
- Whether fast travel advances the clock: P1 said it does not; P2 could not re-confirm it (`[Hypothesis -- unverified]` in `nav/architecture.md`).
- Exact FOV, motion-blur and sharpness settings and the exact in-game menu tab names: not found in text (PCGamingWiki states were icons). `settings.md` is organised by the tabs the sources named, flagged unverified.
- Recommended control remaps and accessibility rebinds: none found. Whether controls can be remapped is disputed.
- Datamined formulas (Nexus Mods, modder Discords): not searched.
- Whether Tabula Rasa uses one of the six Alter slots: not found.
  _source: derived from `items/abilities.md` · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_
- The Last Variable expansion (13 July 2026) was researched in P3 (2026-12-15); its 7 achievements are resolved. Its own gaps are listed under "Research gaps (after P3)" below.
- Answered in P2 and removed from the gap list: per-level Base Expansion costs (`items/upgrades.md`), the storage research path, one collectible's location, minerals in Act 1 and the Spanish-language source (one Spanish page found; it mirrors the English page, so it counts as one publication) (`nav/` files).

### Unresolved conflicts between sources (P1, kept as conflicts, neither value picked)
Each conflict is also written at the claim in the corpus with `[Contradicted across sources -- see notes]`.
- **Number of endings.** Gamepressure: 6 main endings (two corporate partners times two finale options, plus a Botanist-swap branch). Sportskeeda and a Russian guide (search snippets): "six main endings, each with variations". Fandom Final Decisions page: about 14 outcome rows. VGTimes (Russian): about 8 named endings. Where: `endings/index.md`.
  _source: derived from the endings claims in `endings/index.md` · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_
- **Rapidium Arks needed for the best Rapidium outcome.** Sportskeeda and Critical Hits (Portuguese): at least 3 Arks. VGTimes (Russian): 5 or more, and fewer than 5 gives food riots. Polish PPE guide: build all 5 (page title says 6, text says 5), the last three best in Act 3 at base level 4. Where: `endings/index.md`, `paths/index.md`.
  _source: derived from the Rapidium Ark claims in `endings/index.md` and `paths/index.md` · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_
- **Who leaves in the Act 2 exodus.** Implants: Technician, Worker, Miner, Shrink (Gamepressure) versus Technician, Miner, Shrink (one guide); Tabula Rasa: Technician, Refiner, Doctor, Botanist. Fandom says the Technician rebels "regardless".
  _source: derived from `paths/act2_fork.md` and `paths/alter_storylines.md` · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_
- **Gym module cost.** Fandom Modules table 40 Metals + 60 Minerals; a Gamepressure page 70 Metals + 70 Minerals. Where: `items/upgrades.md`.
  _source: derived from the module-cost claims in `items/upgrades.md` · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_
- **Sentence length after gas without Lucas.** VGTimes 10 to 15 years; Fandom 12 to 18 months (with the RAT). Where: `endings/index.md`.
  _source: derived from the endings claims in `endings/index.md` · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_
- **Does Rapidium reach the corporation on all Implants endings.** Gamepressure yes; Sportskeeda diverted to startups if Lucas helps.
  _source: derived from the endings claims in `endings/index.md` · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_
- **Key bindings and remapping.** Prima says controls cannot be remapped; Magic Game World and Ludo say they can. Several keys disagree (Alters panel T versus R, task panel Y versus T, tool wheel G versus Q). Where: `controls.md`.
  _source: derived from the claims in `controls.md` · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_
- **Collectible owners and acts.** Soccer Ball: Miner's gift (Fandom, guides4gamers) versus Worker's (IntoIndieGames). Skipping Rope: Prologue (IntoIndieGames) versus Act 3 (Polish guide). Where: `items/support_items.md`.
  _source: derived from the claims in `items/support_items.md` · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_
- **Best first Alters.** Gamepressure Technician, Scientist, Refiner, Worker, Doctor; PCGamesN (snippet only) Miner and Scientist; Gamesfuze Scientist and Botanist; Prima Scientist second. Opinion, not fact; kept in `items/builds.md`.
  _source: derived from the claims in `items/builds.md` · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_
- **Achievement count wording.** The community wiki sentence says 6 expansion achievements but lists 7; the Steam page and the global-percentage API settle it at 63 (56 base plus 7 expansion).
  _source: derived from the header of `achievements.md` · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

### Unresolved conflicts between sources (P2, kept as conflicts, neither value picked)
Each is also written at its claim in the corpus with `[Contradicted across sources -- see notes]`. The ten numbers are the P2 result's own log (C1 to C10).
- **C1 Night radiation clock.** A warning at 20:00 gives one minute to return (GamePressure); PPE: after 20:00 you cannot be outside, and by 19:00 after a storm; the wiki: deadly between 21:00 and 6:00 and the airlock locks. Handling: 20:00 is the safe rule. Where: `nav/architecture.md`, `items/materials.md`.
  _source: p2 research 2026-12-09 [18][60][32] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]
  Storms move the night clock earlier.
  _source: p2 research 2026-12-09 [18][60][32] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Contradicted across sources -- see notes]
- **C2 Save timing.** Save at the end of the day on sleeping (several guides) versus autosave at the start of each day (one guide) versus exit and story-moment saves after 2025-12-08 (official post). Likely both views of the same event plus the new system. Where: `nav/architecture.md`, `mechanics.md`.
  _source: p2 research 2026-12-09 [4][54][85][19][57] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]
- **C3 Rebel base direction.** East (gamesfuze, deltiasgaming); south (PPE); southeast (Into Indie Games); "in the direction you face leaving the base" (wiki). The descriptions depend on orientation; follow the tire tracks and the in-game marker. Where: `nav/z_a3_rebel.md`.
  _source: p2 research 2026-12-09 [50][51][61][67][30][33] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Contradicted across sources -- see notes]
- **C4 Rebel deadline.** Before the second Act 3 storm; after the second storm; after the first storm with the next in 5 to 6 days; Day 54 before the first storm. The window depends on the player's progress and choices. Where: `nav/z_a3_rebel.md`.
  _source: p2 research 2026-12-09 [51][61][50][68][30] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game · missable: yes_ [Contradicted across sources -- see notes]
- **C5 Prologue Organics deposit.** Climbing Hook needed (Into Indie Games) versus a roundabout route without it (GamePressure); possibly two different deposits. Where: `nav/z_prologue.md`.
  _source: p2 research 2026-12-09 [27][13] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]
- **C6 Doctor and Guard Qubit level.** Level 3 (Day 14 text of one walkthrough and GamePressure) versus all five early Alters at level 1 (the same walkthrough's Day 12 text). Wiki-style rule: level 3. Where: `nav/architecture.md` (L-7).
  _source: p2 research 2026-12-09 [23][28] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Contradicted across sources -- see notes]
- **C7 Storms per act.** Two per act (wiki) versus one in Act 2 in the Into Indie Games run; storms 2 and 3 of the Act 2 map were not seen. Where: `mechanics.md`.
  _source: p2 research 2026-12-09 [40][29] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Contradicted across sources -- see notes]
- **C8 Act 2 second Damaged Chip.** North (PPE) versus the forest on the right (Into Indie Games); possibly the same chip described twice. Where: `nav/z_a2_west.md`.
  _source: p2 research 2026-12-09 [59][66][29] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Contradicted across sources -- see notes]
- **C9 The Oasis.** The base game reaches it as an Act 3 waypoint (Into Indie Games, wiki Jan Scientist page) while the wiki's Oasis page is an expansion database entry; both are true. Where: `nav/z_oasis.md`.
  _source: p2 research 2026-12-09 [30][42][43] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Contradicted across sources -- see notes]
- **C10 Beacon at first placement.** The wiki describes a cutscene with activation then failure; Into Indie Games has signal interference stopping placement on Day 55; the order may differ by run or branch. Where: `nav/z_a3_base.md`.
  _source: p2 research 2026-12-09 [37][30] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Contradicted across sources -- see notes]
- **Research Lab and the Scientist, which comes first.** Two early guides say the Scientist becomes available after a Qubit Chip and the Research Lab; one other guide says the Research Lab module can only be built after the Scientist exists, which is created once Rapidium is in stock (7 hours). The guide keeps both wordings and names the dispute at each place. Handling: unresolved, neither order picked. Where: `nav/z_a1_base.md`, `items/abilities.md`, `npcs/jan_scientist.md`.
  _source: p1 research 2026-12-09 [3][35][25]; p2 research 2026-12-09 [28] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Contradicted across sources -- see notes]
- **Other P2 conflicts, in the zone files:** the movie "Ask Me Something Only I Would Know" (PPE versus guides4gamers) in `nav/z_a3_rebel.md`; the Prism Anomaly counts (map markers versus the climb) in `nav/z_a3_tree.md`.
  _source: p2 research 2026-12-09 [67][46][34][2] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Contradicted across sources -- see notes]

### Unresolved conflicts between sources (P3, the paid expansion; kept as conflicts, neither value picked)
Each is also written at its claim in the corpus with `[Contradicted across sources -- see notes]`. The eleven numbers are the P3 result's own log (C-P3-1 to C-P3-11). Reference numbers are source numbers from the P3 research run; the numbered list is not part of this guide.
- **C-P3-1 First sunrise.** The wiki says the Forced Dormancy limit matches the first cycle's sunrise and Time to Sleep's limit starts at 3 days left; Into Indie Games says 14 days; ShowGamer says use the chamber "during the evening or night of the last day"; a forum poster failed on the day before sunrise and says cryosleep was needed 2 days before. Handling: start cryosleep at least 2 days before sunrise, unverified. Where: `mechanics.md`, `sections/last_variable.md`.
  _source: p3 research 2026-12-15 [30][31][63][72][59] · capture: web_fetch · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable · missable: yes_ [Contradicted across sources -- see notes]
- **C-P3-2 Number of cycles.** About five or six (ShowGamer) versus Cycle 8 and counting (a forum poster). Both come from players. Where: `mechanics.md`.
  _source: p3 research 2026-12-15 [59][72] · capture: web_fetch · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable_ [Contradicted across sources -- see notes]
- **C-P3-3 Terraformer costs.** Tier II Metal 50 (wiki) versus 60 (ShowGamer); Tier III Megafluid 75 (wiki, ShowGamer) versus 90 (one low-reliability site). Where: `items/last_variable.md`.
  _source: p3 research 2026-12-15 [15][59][74] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:last-variable_ [Contradicted across sources -- see notes]
- **C-P3-4 Quantum Computer unlock.** Ask JanBot to remove the lock (ShowGamer) versus JanBot cannot, reprogram it yourself (Into Indie Games) versus the wiki task text "figure out how to unlock the QC". Where: `nav/architecture.md` (LV-7).
  _source: p3 research 2026-12-15 [32][59][63] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable_ [Contradicted across sources -- see notes]
- **C-P3-5 Field Lab Alters recreated.** The wiki says another version can be created at once; ShowGamer says only if he dies; GameRant says the assigned Alter "is not supposed to return". Where: `items/abilities.md`.
  _source: p3 research 2026-12-15 [13][29][67][61] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:last-variable · achievement: Wait, you can do that? · achievement-hidden: yes · trigger_type: discovery_ [Contradicted across sources -- see notes]
- **C-P3-6 Achievement count and names.** The wiki's intro says 6 expansion achievements but its table lists 7 (Steam: 63 minus 56 base entries = 7, which the guide uses); the wiki task page says "Great Gardener" where its list says Space Gardener; "Wait, you can do that?" is worded as "the same Alter a second time" (wiki) versus "re-creating a deceased Alter" (one low-reliability site). Where: `achievements.md`.
  _source: p3 research 2026-12-15 [29][36][74] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:last-variable · achievement: Space Gardener · achievement-hidden: no · trigger_type: progression_ [Contradicted across sources -- see notes]
- **C-P3-7 Megafluid chain.** 2 Mixers (wiki) versus 3 Mixers and two Splitters (ShowGamer); unlock by falsifying the Quantum Biofield hypothesis (wiki) versus a conversation after the second Field Lab's cycle (ShowGamer). Where: `items/last_variable.md`.
  _source: p3 research 2026-12-15 [16][17][59] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:last-variable · achievement: Substance Genius · achievement-hidden: no · trigger_type: progression_ [Contradicted across sources -- see notes]
- **C-P3-8 Point of no return.** The generator (wiki, ShowGamer) versus the Elevator Section (one low-reliability site). Where: `paths/last_variable.md`.
  _source: p3 research 2026-12-15 [45][59][74] · capture: web_fetch · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: dlc:last-variable · missable: yes_ [Contradicted across sources -- see notes]
- **C-P3-9 Who built the underground base.** Builder Jan's group (Into Indie Games) versus rebellious Alters in a bunker (a wiki entry; a base-game rebel beat). Where: `endings/index.md`.
  _source: p3 research 2026-12-15 [63][24] · capture: web_fetch · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: lore · spoiler: dlc:last-variable_ [Contradicted across sources -- see notes]
- **C-P3-10 Total samples.** 42 by a tally of ShowGamer's text versus 30 unique planetary samples (one low-reliability site). Where: `nav/architecture.md`.
  _source: p3 research 2026-12-15 [59][74] · capture: derived · confidence: low · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: dlc:last-variable_ [Contradicted across sources -- see notes]
- **C-P3-11 Final autosave and manual save.** Two editorial pages say the latest autosave after the credits returns to the final conversation; one low-reliability site names a "last autosave before the final descent" and advises a manual save before the Elevator Section step. Where: `nav/architecture.md`.
  _source: p3 research 2026-12-15 [59][62][74] · capture: web_fetch · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: dlc:last-variable_ [Contradicted across sources -- see notes]

### P3 statements the guide holds as unverified (single source, not written as claims)
- "Nothing carries over from a base-game save; no base-game inventory or structures come across": only the low-reliability Last Variable Wiki says this; the Steam forum supports only "does not add to the base game".
  _source: p3 research 2026-12-15 [75][71] · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]
- The research result's own identification of the Oasis as the ninth of the nine arenas, and the proposed `z_lv_` zone ids: the researcher's reading, not a source statement (`nav/architecture.md`, Last Variable zone graph).
  _source: p3 research 2026-12-15 [7][12][76] · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable_ [Hypothesis -- unverified]
- The pairing of each specialist with the research projects he speeds: inferred from the walkthrough's repeated "most scientists need 6 hours, the X finishes in 3 h 45".
  _source: p3 research 2026-12-15 [59][61] · capture: derived · confidence: low · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:last-variable_ [Single source -- verify · class:editorial-en]

### Research gaps (after P3)
- Soil types and the rules for building in the underground base; its construction capacity.
- Crew readiness numbers: what drains it, what restores it.
- Cycle lengths after cycle 1; the exact first-sunrise deadline.
- What happens to the other Alters if a specialist is not created; per-specialist lessons (none found).
- Per-sample coordinates and access conditions per sample; no map exists in text.
- A Polish, German or Spanish expansion guide (none found by two searches each); the Russian edition of ShowGamer was read and counts as one publication with its English edition.
- Reddit r/TheAlters: unreachable again (a login wall; the reader tool reported unavailable). `[Reddit source unreachable -- canonical URL: https://www.reddit.com/r/TheAlters/]`
- Base-game gaps still open after P3: per-act day limits, the Mask Upgrade key, the Park with Bench flag, saves in the Interlude and the Oasis.
  _source: p3 research 2026-12-15 [59][69][4] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:editorial-en]
- Settled by P3: what a failed sunrise loses (Hotfix 2.2.1, see `nav/architecture.md`); the manual-save rule after 2025-12-08 stays at one review sentence.
  _source: p3 research 2026-12-15 [59][69][4] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:last-variable_ [Single source -- verify · class:editorial-en]

### P3 blocked or unread sources (2026-12-15)
Access checks were made on 2026-12-15. A page's address can name a later area or ending.
- **The Last Variable Wiki beginner guide** -- https://www.thealterslastvariable.wiki/guide/The-Alters-Last-Variable-beginner-guide -- fetched (HTTP 200), not read in full; low reliability. Use: read it to check C-P3-1.
- **DLCompare news** -- https://www.dlcompare.com/gaming-news/the-alters-last-variable-a-new-20-hour-survival-journey -- fetched, not read.
- **TechRaptor beginner tips** -- https://techraptor.net/gaming/guides/alters-last-variable-dlc-guide-beginner-tips -- block type: javascript-dependent (about 300 characters). Use: open in a browser.
- **9Puz cycle checkpoints and research route** -- https://9puz.com/3055-the-alters-last-variable-guide/ -- block type: HTTP 403. Use: save by hand; it would help settle the cycle count.
- **GameRant blocked pathways and Obsidian locations** -- the guessed address returned 404 and the Obsidian list page has no address in the fetched text. Use: search by title.
- **YouTube full walkthroughs and ending videos** -- https://www.youtube.com/watch?v=jFpbQQqUwRA , https://www.youtube.com/watch?v=95HOBDyz9x4 , https://www.youtube.com/watch?v=jYIbeNoO5xM , https://www.youtube.com/watch?v=RcERyplcUXA -- caption requests hit HTTP 429 and were not retried. Use: a later pass.
- **Steam Community guides and unread forum threads** -- https://steamcommunity.com/app/1601570/discussions/ -- titles and openers only. Use: open the threads.
- **Reddit r/TheAlters** -- see the gaps above.
- **The launch post's how-to image** for the base-game ending -- https://steamstore-a.akamaihd.net/news/externalpost/steam_community_announcements/1837955055363979 -- an image, text not readable here. Use: view the post in a browser.
  _source: p3 research 2026-12-15 (blocked-sources list) · capture: derived · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:official-pr]
- **Companion tools:** the guides4gamers map and collectibles list, the GamePressure interactive map (its Last Variable page is a database entry only) and the VGTimes map guide were not retried in P3; no new coordinate-level tool was found for the expansion. ShowGamer's text walkthrough is the only readable location-organised source (`nav/architecture.md`, samples).
  _source: p3 research 2026-12-15 (blocked-sources list) · capture: derived · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

## Always-blocked categories

- Randomized or per-save content: none identified yet. Alters differ by which ones the player creates, so some content exists only on some playthroughs; the corpus must record which branch a claim belongs to.
- Version drift: the 2.0 update (2026-07-13) and the 2025-12-08 content update changed the game after most written guides; sources older than those dates may be out of date.
