# TyrantAPICommander

**Python-based automation tool for Tyrant Unleashed**  
Communicates directly via the official game API — no game client required.

> November 2026 — v6.1

---

## Requirements

| Component | Details |
|-----------|---------|
| Python | 3.8+ (no external libraries required) |
| `settings_N.json` | Account config: `request_data` (`user_id`, `password`, `syncode`, `kong_id`, `kong_token`, `kong_name`, …), `url`, `user_agent` |
| `tuo.exe` | Custom-compiled TUO executable with hand-state patch (see Chapter 8); in parent folder (`../tuo.exe`) |
| `arenagauntlet.txt` | Known opponent defense decks (`data/` folder) |
| `attackdecks.txt` | Known attack decks for Brawl gauntlet (`data/` folder, auto-generated) |
| `cards_section_*.xml` | Card database (`data/` folder) |
| `missions.xml` | Mission database (`data/` folder) |
| `fusion_recipes_cj2.xml` | Fusion recipe database (`data/` folder) |
| `achievements.xml` | Achievement database (`data/` folder) |
| `items.xml` | Items database (`data/` folder) |
| `codex.xml` | Codex data, downloaded with the XML update (`data/` folder) |
| `battleground_effects.xml` | Global BGE definitions with active time windows (`data/` folder) |
| `updates.xml` | Game news/event announcements (`data/` folder) |
| `events.xml` | Game event definitions (`data/` folder) |
| `battle_events_h52.xml` | Brawl event schedule with start/end timestamps (`data/` folder) |
| `raids_x42.xml` | Raid event schedule with start/end timestamps (`data/` folder) |
| `faction_wars_fp3.xml` | Guild War schedule with start/end timestamps (`data/` folder) |
| `event_box.xml` | Event box definitions (`data/` folder) |
| `conquest.xml` | Conquest event data (`data/` folder) |
| `campaigns_f22.xml` | Campaign definitions (`data/` folder) |
| `mini_packs_36i.xml` | Mini pack definitions (`data/` folder) |
| `assetbundles5_4_2.xml` | Asset bundle index (`data/` folder) |
| `assetbundles4_6.xml` | Asset bundle index legacy (`data/` folder) |
| `database.yml` | TUO database file (auto-managed, max ~310 MB) |

> **Important:** All XML files must be kept up to date using **F→1 (Update XML Files)**. The event XMLs (`battle_events_h52.xml`, `raids_x42.xml`, `faction_wars_fp3.xml`) are read by D→28/29 for automatic event detection — they typically contain future events, so a single download suffices until a new event cycle begins.

---

## How to Start (EXE)

Step-by-step set-up for the compiled `TyrantAPICommander.exe`. Nothing has to be installed (no Python needed). Running the plain Python script instead is described at the end of this chapter (optional).

### Step 1 – Folders

Create the layout below. `tuo.exe` (the simulator) lives in the **parent** folder of `data/`; the EXE and everything it reads or writes (settings, XMLs, logs, exports) live in `data/`.

```
TUO-Live/
├── tuo.exe
└── data/
    └── TyrantAPICommander.exe
```

> If Windows or a virus scanner blocks the (unsigned) EXE on first start, allow it once. Start it by double-click, or from `cmd` / PowerShell inside `data/` so the window stays open after an error.

### Step 2 – Add the first account (Settings Generator)

On the very first start no `settings_*.json` exists yet. At the account selection enter **`998`** (Settings Generator). It builds the settings file from data you copy out of the browser:

1. Open the game in your browser and log in.
2. Open the developer tools (`F12`) → tab **Network**, then reload the game so requests appear.
3. Pick one of the game's API requests (its payload contains `password=…&user_id=…&syncode=…&kong_id=…&kong_token=…`). Copy it in one of these formats:
   - right-click → **Copy → Copy as cURL (cmd)** (recommended),
   - the URL-encoded **Payload** (request body),
   - or the JSON response.
4. Paste it into the console and press **Enter twice**. Type `esc` on an empty line to cancel.
5. Enter a name when asked. The file is saved as `settings_<name>.json` next to the EXE.

The generator needs `user_id`, `password`, `kong_id` and `kong_token` (`syncode` and `kong_name` are read as well). Fixed client values (`unity`, `client_version`, `device_type`, …) are set automatically and must not be changed. Option **`999`** (Settings Help) shows the file format and an example conversion. Repeat step 2 for every further account — one `settings_<name>.json` per account.

### Step 3 – Check the accounts

At the account selection enter **`997`** (Check API for all accounts). Every account that answers is ready. To work with one account, select its number in the list; the main menu `A–F` opens.

### Step 4 – Download the game data

Main menu **F → 1 (Update XML Files)**. This downloads all XML files (cards, missions, events, raids, Guild War schedule, …) into `data/`. Repeat it after every game update; the automatic event detection (D→28 / D→29) reads the event XMLs from there. Optional: **F → 3** (`database.yml`, the TUO card database; auto-managed).

### Step 5 – First test

Use something harmless first:

| Menu | What it does |
|------|--------------|
| D→13 | Claim the daily reward of the current account |
| D→6 | Live Sim Battle (Arena) for the current account – needs `tuo.exe` and the XMLs from step 4 |

If `tuo.exe` is missing, older than the patched sources (it answers `Unknown option`) or the XMLs are missing, the console says so.

### Step 6 – Run all accounts

The multi-account options (D→14 to D→26, D→28, D→29) appear as soon as more than one account exists. After choosing one, pick the account range and run mode (chapter *Multi-Account Range & Loop Selection*): all accounts once or in a loop, halves or quarters. Typical routines:

- **D→19** Arena for all accounts (asks for combat log y/n; target mode is always *Focus on unknown decks*).
- **D→28** unattended routine: daily bonus → active event (Raid/Brawl) → quest mission → Arena.

Stop a loop with `ESC` / `Ctrl+C`.

### Step 7 – Several instances in parallel (optional)

Start the EXE several times and give every instance its own slice of the accounts (quarters/halves in the range menu) so that no account is touched by two instances. All instances share the files in `data/`.

If the game server throttles ("please wait a moment", also visible in the browser), the EXE writes `PLEASE_WAIT.lock` into its folder and **all instances in that folder stop** with a message. Wait until the browser works again, then **delete `PLEASE_WAIT.lock` by hand** and start again. The lock is per folder / PC; a second PC with another public IP is not affected.

### Optional files

| File | Needed at the start? |
|------|----------------------|
| `arenagauntlet.txt` | No – filled by the script from battles (`WIN_`/`LOSS_`) and guild syncs (`GUILD_`) |
| `attackdecks.txt` | No – auto-generated |
| `outdatedIDs.txt` | Only for the salvage functions |
| `combatlog/`, `export/`, `energylog/`, … | Created automatically while the tool runs |

### Optional – run the Python script instead of the EXE

Install Python 3.8 or newer (no extra packages needed), put `TyrantAPICommander.py` (and, if wanted, `check_combat_log.py`) into `data/` instead of the EXE and start it with `python TyrantAPICommander.py`. Steps 2 to 7 are identical. To build your own EXE from the script, use the standard PyInstaller call (`pyinstaller --onefile TyrantAPICommander.py`); the script detects the EXE mode and then uses the folder of the EXE as its data folder.

---

## File Structure

```
TUO-Live/
├── tuo.exe
└── data/
    ├── TyrantAPICommander.py        ← Main script
    ├── check_combat_log.py          ← Combat log validator (standalone)
    ├── check_suspicious_losses.py   ← Suspicious loss filter (standalone)
    ├── generate_war_html.py         ← Standalone Guild War HTML generator
    ├── settings_1.json              ← Account configuration
    ├── settings_2.json
    ├── settings/                    ← Alternative: settings files in subfolder
    ├── arenagauntlet.txt            ← Defense deck database
    ├── attackdecks.txt              ← Attack deck database (auto-generated)
    ├── outdatedIDs.txt              ← Card IDs to salvage (shared)
    ├── import/                      ← Drop *.txt files here for D→18
    ├── ownedcards/                  ← Export target (all accounts)
    ├── export/                      ← Gauntlet + challenge output
    │   ├── api_errors.log             ← Network/API errors per account (retries, init, mission failures)
    │   ├── outdatedIDs_log.txt        ← Changes to outdatedIDs.txt (manual / auto)
    │   ├── pvp_challenge_issues.txt   ← Challenge build/deck failures (all types)
    │   └── challenge_analysis.txt     ← Per-battle challenge log + PROGRESS lines (for diagnosis)
    ├── combatlog/                   ← Combat logs per account (Arena + Brawl)
    ├── combatlog_archiv/            ← Optional: old combat logs moved here (not deleted); read by the log analysis reports F→6, ignored by the other scans
    │   └── suspicious/             ← Auto-copied suspicious loss logs
    ├── guild_member_cache/          ← Name→ID cache per guild (6 h TTL)
    ├── energylog/                   ← Hourly energy snapshots
    ├── guildwar_stats/              ← Guild War JSON + HTML snapshots
    ├── logo/                        ← Optional logos for GW HTML snapshots
    ├── gw_bges_<Guild>.txt          ← BGE per match for GW Auto-Pipeline (one name per line)
    ├── missions.xml
    ├── achievements.xml
    ├── items.xml
    ├── battleground_effects.xml
    ├── updates.xml
    ├── events.xml
    ├── battle_events_h52.xml
    ├── raids_x42.xml
    ├── faction_wars_fp3.xml
    ├── event_box.xml
    ├── conquest.xml
    ├── campaigns_f22.xml
    ├── mini_packs_36i.xml
    ├── assetbundles5_4_2.xml
    ├── assetbundles4_6.xml
    ├── cards_section_*.xml
    ├── fusion_recipes_cj2.xml
    └── database.yml
```

---

## Menu Structure

Main menu: **A–F** submenus, `99` = back to account selection, `0` = exit. At account selection: `997` Check API for all accounts, `998` Settings Generator, `999` Settings Help. References in this document use the form **Submenu→Option** (e.g. D→28).

| Submenu | Category | Options |
|---------|----------|---------|
| **A** | Information | 7 |
| **B** | Inventory & Card Management | 24 |
| **C** | Sim Preparation & Export | 14 |
| **D** | Automation & Battle | 29 |
| **E** | Guild Management | 4 |
| **F** | Settings & Maintenance | 5 |

Options marked *multi* are only shown when more than one account is configured.

### A – Information

| # | Name | Description |
|---|------|-------------|
| A→1 | Player Info | Account overview |
| A→2 | Active Events & Activities 🎯 | Active events incl. Guild War section |
| A→3 | Guild Members with Rating |  |
| A→4 | Energy Overview – All Accounts |  |
| A→5 | Energy Tracker (hourly log – Brawl/Mission/Arena) | Auto-detects Raid/Brawl/Guild Brawl; logs to `energylog/` |
| A→6 | Quests & Achievements |  |
| A→7 | PvP Challenge Overview (All Accounts) | Progress table; all challenge types; detects stagnation |

### B – Inventory & Card Management

| # | Name | Description |
|---|------|-------------|
| B→1 | Update Deck (Edit slot + Set Attack/Defense) |  |
| B→2 | Buy Packages |  |
| B→3 | Salvage All Commons |  |
| B→4 | Salvage All Rares |  |
| B→5 | Salvage Base Epics (keep X) |  |
| B→6 | Workflow: Buy + Commons + Rares + Base Epics |  |
| B→7 | Buy Back Card |  |
| B→8 | Build Card (Fusion Recipe & SP-Costs) |  |
| B→9 | Build Dominion (Auto-Build) |  |
| B→10 | Salvage Outdated (Manage outdated cards) |  |
| B→11 | Unlock All Cards | Unlocks all locked cards |
| B→12 | Unlock Commander | Unlocks the commander |
| B→13 | Use Shards (Epic / Legendary / Vindicator) |  |
| B→14 | Salvage Base Epics (keep X) – All Accounts |  |
| B→15 | Change Attack/Defense Deck – All Accounts |  |
| B→16 | Optimize Mission Deck -> Slot 6 (this account) |  |
| B→17 | Optimize Mission Deck -> Slot 6 – All Accounts |  |
| B→18 | Update Deck from Import File (TUO result → all accounts) |  |
| B→19 | Salvage Outdated – All Accounts |  |
| B→20 | Use Shards – All Accounts |  |
| B→21 | Fuse All Maxed Cards (Epic+, Tier 0/1, Level 6) | Fuses all maxed Epic+ cards (Tier 0/1, Level 6) |
| B→22 | Fuse All Maxed Cards – All Accounts |  |
| B→23 | Fill SP to Cap (Buy + Salvage loop) | Buy + Salvage loop until SP cap reached |
| B→24 | Fill SP to Cap – All Accounts |  |

### C – Sim Preparation & Export

| # | Name | Description |
|---|------|-------------|
| C→1 | Export Starterdecks Arena (Slot 1, active accounts) |  |
| C→2 | Export Starterdecks Brawl (Slot 2, active accounts) |  |
| C→3 | Export Starterdecks Arena Defense (Slot 3, active accounts) - unlock costs 100 WB | Unlock costs 100 WB |
| C→4 | Export Starterdecks Brawl Defense (Slot 4, active accounts) - unlock costs 150 WB | Unlock costs 150 WB |
| C→5 | Export Starterdecks Raid (Slot 5, active accounts) |  |
| C→6 | Export Starterdecks Mission (Slot 6, active accounts) |  |
| C→7 | Export Inventory (NAME.txt / currentdecks_NAME.txt) |  |
| C→8 | Export Inventory – All Accounts -> ownedcards/ |  |
| C→9 | Export Guild Decks |  |
| C→10 | Export Specific Guild Decks (from arenagauntlet.txt) |  |
| C→11 | Sync All Guild Decks (defense + attack → arenagauntlet.txt + attackdecks.txt) |  |
| C→12 | Merge arenagauntlet.txt (from import folder) |  |
| C→13 | Build Brawl Gauntlet – last brawl  (defense + attack) |  |
| C→14 | Build Brawl Gauntlet – current brawl  (defense + attack) |  |
| C→15 | Build Gauntlet with last Previous_Brawl.txt — keeps the player order of `export/Previous_Brawl.txt`, replaces the decks with those from `arenagauntlet.txt` (GUILD > WIN > LOSS, exact name+guild first). For use after a Guild Brawl, when C→13/14 deliver unusable decks. Players without an entry stay as comment lines; backup in `export/backup/`. |  |

### D – Automation & Battle

| # | Name | Description |
|---|------|-------------|
| D→1 | Claim Rewards | Auto-detects and claims current event reward |
| D→2 | Attack Next Free Player (Arena, no TUO) | Arena attack without TUO; skip-guild filter |
| D→3 | Play Highest Mission (auto+skip, loop) | 3-star grind until energy empty |
| D→4 | Play Quest Missions (loop until energy empty) | Quest-linked missions until energy depleted |
| D→5 | Play Raid (auto+skip, loop) | Raid battles until battle energy empty; auto Slot 5 |
| D→6 | Live Sim Battle (Arena) | TUO reorder; flexible auto; `effect` for global BGE |
| D→7 | Live Sim Battle (Brawl) | TUO `brawl` mode; `effect` for global BGE |
| D→8 | Live Sim Battle (Guild War) | TUO `surge` mode; `yeffect`/`eeffect`/`effect` for BGE |
| D→9 | Optimize Deck vs Guild Defense (TUO) | TUO anneal (500 iter) vs all guild defenses |
| D→10 | Guild War Stats Tracker | Polls every 30 min; JSON + HTML snapshot |
| D→11 | Guild War Summary from JSON files | Generates summary HTML per guild+event group |
| D→12 | Guild War Auto-Pipeline 🚀 | Unattended GW run: 15-min countdown + Sync All Guild Decks; Q1 = TUO anneal vs own-guild gauntlet (one account at a time, all TUO threads); Q2+Q3 = build missing cards, set Slot 2, Live Sim GW (background, overlaps next Q1). BGEs activated at T-2:00 from `gw_bges_<Guild>.txt` |
| D→13 | Claim Daily Reward | Claims daily bonus for current account |
| D→14 | Claim Rewards – All Accounts | For all `play_enabled` accounts |
| D→15 | Play Highest Mission – All Accounts | Same for account range |
| D→16 | ↳ Clear Mission Blacklist (all accounts) | Clears skipped mission IDs for all accounts |
| D→17 | Play First Quest Mission – All Accounts | Per account: first quest mission until energy=0 |
| D→18 | Play Raid – All Accounts | Same for account range |
| D→19 | Multi-Account: Arena | Live Sim Arena; Loyal Challenge deck applied + restored per account |
| D→20 | Multi-Account: Brawl | Live Sim Brawl for account range |
| D→21 | Multi-Account: Guild War | Live Sim Guild War for account range; GW prep-phase guard |
| D→22 | Multi-Account: Raid + Quest Mission + Arena | Raid → Quest → Arena; Loyal Challenge deck applied + restored |
| D→23 | Multi-Account: Quest Mission + Arena | Quest → Arena; Loyal Challenge deck applied + restored |
| D→24 | Multi-Account: Brawl + Quest Mission + Arena | Brawl → Quest → Arena; Loyal Challenge deck applied + restored |
| D→25 | Energy Tracker (hourly log – Brawl/Mission/Arena) | Auto-detects Raid/Brawl/Guild Brawl; logs to `energylog/` |
| D→26 | Claim Daily Reward – All Accounts | Claims for all `play_enabled` accounts |
| D→27 | Refill Arena Stamina | Buys stamina refill token for current account |
| D→28 | Auto: Event + Quest Mission + Arena | Auto-detects Raid/Brawl from XML per loop pass; Brawl always logged; PvP Challenge deck for Arena; GW prep-phase guard |
| D→29 | Auto: Event + Quest Mission + Arena  (GW Pipeline) | GW phase prepended when `_gw_in_active_phase()` is True; then delegates to F→28 |

### E – Guild Management

| # | Name | Description |
|---|------|-------------|
| E→1 | Send Guild Message | Sends a message to the guild chat |
| E→2 | Leave Guild | Leaves the current guild |
| E→3 | Invite Player to Guild | Invites a player by name |
| E→4 | Accept Guild Invite | Accepts a pending guild invite |

### F – Settings & Maintenance

| # | Name | Description |
|---|------|-------------|
| F→1 | Update XML Files | Downloads all game XMLs (cards, missions, events, raids, …) and bges.txt |
| F→2 | TUO Threads |  |
| F→3 | database.yml |  |
| F→4 | Clear Old Gauntlet Entries (>7 days) | Removes arenagauntlet entries older than 7 days |
| F→5 | Scan Combat Logs for Unknown sim.cpp Flags | Scans combat logs for flags unknown to sim.cpp |
| F→6 | Log Analysis Reports | Submenu with the combat log evaluations (also reachable by the old numbers F→7/F→8/F→9 as hidden shortcuts) over all combat logs (`combatlog/` + `combatlog_archiv/`, `suspicious/` skipped, duplicate file names counted once). Every parameter is asked in the menu (Enter = default). **1** Win rate trends: by day, hour, script version and TUO build, partly known enemy decks, first-turn forecast, same-account comparisons (earlier days vs latest day, newest TUO build vs predecessor) and opponent-strength proxy. **2** Forecast calibration: Brier score (shown vs reorder) and forecast bucket vs real win rate, split by turn range, enemy deck knowledge and mode. **3** Deck changes: accounts whose deck changed (win rate per deck, in time order) and the most played decks. **4** Sim ranking vs real win rate: compares the account ranking of your attack sim files (`import/*ARENA*random*.txt`, `import/*BRAWL*random*.txt`; defense sims are ignored) with the real win rates (Spearman correlation, sim-value thirds). Reports are printed and saved as `export/report_*.txt` **5** Check Suspicious Combat Logs: LOSS with TUO win% ≥ 95 % or WIN with TUO win% ≤ 5 % in ≥ 3 consecutive turns or in turn 9; copies hits to `combatlog/suspicious/` **6** Win Rate per Mode and Account: Overall wins/losses/win rate from all combat logs (`combatlog/`, `suspicious/` skipped): per mode, per account and per account+mode **7** Brawl Opponent Match Log Analysis: Evaluates `export/brawl_matchlog.jsonl` (one line per assigned Brawl opponent): repeat rates, estimated opponent pool size, the own-guild rule, guild and time-of-day distribution, win rate and every numeric field the game sends with the match. Printed and saved as `export/brawl_matchlog_report.txt`. Purpose: find out whether the Brawl opponent assignment follows a pattern |

Settings (`F`) are part of the main menu; all submenus return with `0`.

---

## Deck Slots

| Slot | Label | Unlock Cost | Auto-switch |
|------|-------|-------------|-------------|
| 1 | Arena | — | Live Sim Arena, Multi-Account Arena |
| 2 | Brawl | — | Live Sim Brawl, Multi-Account Brawl |
| 3 | Arena Defense | 100 WB | — |
| 4 | Brawl Defense | 150 WB | — |
| 5 | Raid | 200 WB | Play Raid (all variants) |
| 6 | Mission | 250 WB | Play Quest Mission (all variants), Optimize Mission Deck |

---

## Multi-Account Range & Loop Selection

All multi-account options offer 14 run modes (plus 0 = cancel). The account list is split into halves and quarters (rounded so every slice is non-empty); the menu prints the accounts of each slice before you choose.

| Choice | Behaviour |
|--------|-----------|
| 1 | All accounts, once |
| 2 | All accounts, loop (until ESC/Ctrl+C) |
| 3 | First half (Q1+Q2), once |
| 4 | First half (Q1+Q2), loop (until ESC/Ctrl+C) |
| 5 | Second half (Q3+Q4), once |
| 6 | Second half (Q3+Q4), loop (until ESC/Ctrl+C) |
| 7 | First quarter (Q1), once |
| 8 | First quarter (Q1), loop (until ESC/Ctrl+C) |
| 9 | Second quarter (Q2), once |
| 10 | Second quarter (Q2), loop (until ESC/Ctrl+C) |
| 11 | Third quarter (Q3), once |
| 12 | Third quarter (Q3), loop (until ESC/Ctrl+C) |
| 13 | Fourth quarter (Q4), once |
| 14 | Fourth quarter (Q4), loop (until ESC/Ctrl+C) |

---

## Key Features

### PvP Challenge System (D→19/22/23/24/28/29, A→7)

Automatically adapts Slot 1 deck for the active PvP Challenge step before arena battles, then restores the original deck. Runs fully unattended across all accounts.

**Challenge priority:**
1. Living Mirrors PVP Challenge (15 steps, Oct 27 – Nov 24, 2026 — only while `end_time` is in the future; time-limited, always first)
2. Forever Loyal PVP Challenge *(LEGACY — Aug 2026 one-time event)*
3. Extreme PVP Challenge (28 steps across 6 faction streams)
4. Enter the Arena PVP Challenge (8 steps)
5. Orbo Underground PVP Challenge (12 steps, Mythic Orbo required)
6. Dominate the Arena PVP Challenge (9 steps)
7. Progenitor Requiem PVP Challenge (13 steps)
8. Master the Arena PVP Challenge (8 steps)
9. Cutlass Unleashed PVP Challenge (4 steps)

**How it works:**

1. Detects the current challenge step via `getPvpChallengeData`
2. Checks if required commander is owned; auto-builds via `build_card(id)` if not
3. Builds required cards (upgrades via `build_card` if needed; skips if insufficient SP — logs issue, deck unchanged)
4. Builds pool cards in **priority order** (the pool list is sorted by importance): all missing copies of the first card are taken first (inventory first, then build / buyback of materials via `build_card`); only when no further copy of it is possible does the next card follow, until `pool_min` is reached
5. Assembles the deck: copies of challenge cards already in the start deck are removed first, the challenge cards are added, and no card id is sent more often than `num_owned` (the server rejects the **whole** deck otherwise)
6. Writes the deck via `setDeckCards` and compares the returned cards with what was sent — any difference aborts the challenge deck and writes `pvp_challenge_issues.txt` (including the server `result_message`)
7. Re-activates the slot and prints a `[VERIFY]` line: commander and cards as actually stored on the server
8. Runs arena battles (`live_sim_battle`); card order is decided by the TUO flexible sim only (`play_first` keys in the tables have no effect)
9. Restores the original deck via `_restore_challenge_deck` (always, via `finally` block); the restore is verified the same way

**Abort conditions** (deck left unchanged):
- Required card cannot be built (SP/gold insufficient) → `return None, None` before any deck modification
- Server does not store the sent deck (card comparison fails) → issue logged, battles continue with the normal deck

Fewer than `pool_min` pool cards available → logged as issue, proceeds with the cards that are available.

**Skill must sit on the played card:** for "Activate Overload / Leech … N times" challenges only cards that carry the skill themselves count. Skills of summoned units do not (Pragmatic Zirconix → Pragmatic Ally carries Overload; Nexor's Throne → Nexor's Eye carries Leech) — such cards were removed from the pools (Overload pools in Abunisapphire's Mirror, Extreme – Raider step 15 and Progenitor Prophet; Leech pool in Progenitor Omnipulse). Overload additionally needs a valid target on your side: an active assault that has not acted yet, has no Overload and owns Enfeeble, Jam, Siege, Mortar, Strike or Weaken (Heal, Protect, Enrage and Rally only if an ally is Inhibited).

**Extreme PVP Challenge:** parallel quest strands — sub-challenge detected by type-9 achievement name, not linear step counter. Only names from EXTREME_CHALLENGES table are accepted to avoid false matches with other challenge types.

**Living Mirrors PVP Challenge (Oct 27 – Nov 24, 2026):** 15 steps (`LIVING_MIRRORS_CHALLENGES`), checked before all other challenges while active. Win steps (Mirror 25/50/75/100) use a wins counter; skill steps use support commanders/pools: Octane Optimized (Rally/Entrap), Daedalus Charged (Enrage), Malort Blightfather (Heal), Fortify pool (Experiment Gasher, Gulthrax Scourge, Vitruvian Pioneer, Arcadia Redeemed; 4 copies), Overload pool (Enyo Ruinmaker, Yurich's Observatory, Veles Shapeshifter, Metro Monitor, Yurich's Toeslasher; 3 copies), Progenitor pool for Mirror Vindicated (Pragmatic Zirconix, Zashikinoz, The Mass, Primal Yeren, Leriax Putrefier; 4 copies).

**Issues log:** `export/pvp_challenge_issues.txt` — build failures, rejected decks (with server message), failed restores.

**Challenge analysis log:** `export/challenge_analysis.txt` — one result line per arena battle (complete deck, played cards, verdict, skillcheck, enemy) plus an indented `detail:` line (`copies_in_deck`, `first_in_hand_turn`, `first_played_turn`, pool usage, kills, damage, flags, action tally) and a `PROGRESS` line comparing server-side sub-challenge progress before/after (COUNTED / NOT COUNTED). `first_in_hand_turn=never` means the card was not drawn before the battle ended; in hand but `first_played_turn=never` is a TUO sim decision.

**Challenge Overview (F→24):** shows all accounts with step, sub-challenge name, progress, and end date. Highlights stagnating accounts (+0 between snapshots). Uses `_detect_loyal_challenge_step()` for consistency with battle selection.

### Diagnostic Log Files (`export/`)

| File | Content |
|------|---------|
| `pvp_challenge_issues.txt` | Challenge build/deck failures: missing cards, rejected decks (with server message), pool shortages, failed restores |
| `challenge_analysis.txt` | Per-battle challenge log with PROGRESS lines |
| `api_errors.log` | `timestamp \| account \| API call \| error type \| detail` — NetworkError, EmptyResponse, PleaseWait, InitIncomplete, InitFailed, MissionBlacklisted, MissionFallbackFailed, ArenaBattleFailed |
| `outdatedIDs_log.txt` | Every change to `outdatedIDs.txt` (manually added / manually removed / auto-removed equipped card) |
| `brawl_matchlog.jsonl` | One JSON line per Brawl opponent assignment (`type: match`: time, account, brawl name, opponent, own guild/points, opponent deck and source, all scalar fields of the game's reply) and one per finished fight (`type: result`). Evaluate with menu F→6→7 (repeat rates, pool size estimate, own-guild rule, guild/time distribution, numeric fields) |
| `report_winrate_trends.txt`, `report_forecast_calibration.txt`, `report_deck_changes.txt`, `report_sim_ranking.txt` | Output of the log analysis reports (menu F→6), overwritten on every run |
| `log_index_cache.json` | Cache of the log analysis reports: one small record per combat log (keyed by file name and size) so that only new logs have to be parsed. Safe to delete, it is rebuilt on the next run (first run over thousands of logs takes a few minutes) |

### Auto GBGE Detection (B→16/17)

Mission deck optimization (B→16 single account, B→17 all accounts) automatically reads the active Global Battleground Effect from `battleground_effects.xml`. If an active GBGE is found (current time within `global_start_time`/`global_end_time`), it is applied automatically with a 5-second notice — no manual input required. If no GBGE is active, the optimizer runs without one.

**XML name → TUO flag conversion:** names with spaces are hyphenated by default. Known overrides: `Overcharged` → `Overload all`, `Crackdown` → `Crackdown 2`, `Oath of Loyalty` → `Oath-Of-Loyalty`, `Enduring Rage` → `EnduringRage 2`, etc.

### Brawl & Guild Brawl

Guild Brawls are treated identically to regular Brawls for energy tracking and sim. Score calculation differs (guild sum vs individual) but energy source (`player_brawl_data.energy.battle_energy`) is the same.

**Structure/Summon UID assignment:** Own and enemy structures (uid 52-99, 152-199) are assigned dynamically by matching card names against `own_states`/`enemy_states` from the API turn data. This correctly handles infinite summon chains (e.g., Kozel the Deathless, Industry of Eden). Ambiguous cases fall back to convention (52-99 = enemy, 152-199 = own).

### Hand-State Content (v6.0)

- **Order:** commander (own UID 50 / enemy 150), dominion (51 / 151), then the field cards (assaults, summons, structures). In Brawl Live Sim the own side uses UIDs 150 / 151 (assaults 101–110), the enemy 50 / 51 (assaults 1–10).
- **Commander HP:** the API reports no commander HP, only hits (`skill_id 0`, targets `-1` = attacker commander, `-2` = defender commander). The commander cannot be healed and has no damage-negating buffs, so HP = max HP − sum of hits. Max HP comes from `cards_section_N.xml` (`_get_card_max_hp`; 150 for every commander in `cards_section_1.xml`). Hits are keyed per battle / turn / action (re-reading a turn is idempotent). A commander at full HP has no state and is not listed.
- **Commander states:** runtime states such as `jam_countdown` sit under the internal API UIDs `-1` / `-2` and are merged into UID 50 / 150 (Arena, Brawl, Guild War); the derived commander HP is not overwritten.
- **Permanent values:** `h`, `perm_max_health` and `avenge_attack` are only reported when they change. They are carried over when a later turn mentions the card without them; dead cards (h ≤ 0) are not carried.

### Live Position in TUO (v6.0)

Before v6.0 every TUO call simulated a **fresh game from turn 1**; `hand-state` / `enemy:hand-state` had no effect because they were applied while the field was still empty (so the win% of later turns ignored the real board). Now the sim starts from the real battlefield:

- **New TUO options** (patched `sim.cpp`, `sim.h`, `tyrant_optimize.cpp`, `tyrant_optimize.h`): `played` / `enemy:played` (cards already played, dead or alive — removed from the draw pile) and `field` / `enemy:field` (units currently on the battlefield, in field order). `hand-state` / `enemy:hand-state` are then applied to these units, to the commander (HP, e.g. `jam_countdown`) and to the dominion.
- **Delay:** the API does not report the remaining wait time of a unit. TUO derives it from the order of the `played` list (units played in the last turns still wait) and for the dominion from the number of completed turns.
- **Act first:** with a live position the sim always starts with your move — also in Brawl (`surge`), because the opponent has already moved when you decide.
- **Fallback:** if `tuo.exe` is older than the patched sources it answers `Unknown option`; the script prints a warning once and uses the old method for the rest of the session. Rebuild `tuo.exe` from the patched sources to get the live position.
- **Summoned units:** the API reports no remaining delay for them. The script remembers per battle in which turn each summoned unit appeared (`tokens[]`), its owner and the summoning card (`summon` action) and adds two internal flags to the `hand-state` entry: `summon_turns` (owner turn starts since the summon + 1) and `summon_src` (card id of the summoner). TUO computes the remaining delay from the card's delay and these values; units summoned by a tower (structure with an active Summon) get the usual −1, as in TUO itself. Units with delay 0 are ready at once.
- The TUO command in the logs (`tuo_cmd`) and in the console uses double quotes only, so it can be pasted into `cmd.exe`.

### Live Sim Battle

- **Arena** — flexible mode automatic; own-guild + skip-guild filter (`Predacons` excluded by default); Loyal Challenge deck applied and restored per session
- **Brawl** — Slot 2 fixed; `brawl` mode (maximises brawl score)
- **Guild War** — `surge` mode (workaround; `gw` mode causes failures); `yeffect`/`eeffect`/`effect` for BGE; fort UID detection

### BGE Flags

| TUO Flag | Meaning | Used in |
|----------|---------|---------|
| `effect` | Global BGE (both sides) | Arena, Brawl, global GW BGE |
| `yeffect` | Own faction BGE | Guild War (own faction only) |
| `eeffect` | Enemy faction BGE | Guild War (enemy faction only) |

### Multi-Account Combined Pipelines (F→18/19/20)

Active deck saved before Phase 1 and restored after Arena completes for each account. Loyal Challenge deck applied and restored within the Arena phase. Each phase pre-checks energy and skips gracefully if zero. Quest Mission always uses Slot 6.

### Suspicious Combat Log Filter (F → 6)

Built into the script (Settings & Maintenance, option 6). Recursively scans `combatlog/` (the `suspicious/` folder itself is skipped) and flags:

- **LOSS** where TUO predicted a win% ≥ **95 %** (`SUSPICIOUS_LOSS_MIN_PCT`)
- **WIN** where TUO predicted a win% ≤ **5 %** (`SUSPICIOUS_WIN_MAX_PCT`)
- Counted only if the extreme value appears in **≥ 3 consecutive turns** (`SUSPICIOUS_MIN_STREAK`) **or at least once in turn 9** (`SUSPICIOUS_LAST_TURN`); single earlier spikes are ignored

Per hit it prints account/file, mode, enemy, BGE, max/min win% and the flagged turns with the card played. Hits are copied to `combatlog/suspicious/` (the folder is deleted and rebuilt on every run, so it only ever contains the current result; on a name collision with different content the account name is prefixed). It also writes `combatlog/suspicious/_suspicious_summary.txt`: totals, counts by account and enemy, and one line per battle (result, account, mode, enemy, BGE, extreme win%, flagged turns with card, file name), followed by three indented lines per battle: enemy guild, the **expected** enemy deck (sim input) and the **actual** cards the enemy played, plus a verdict — `KNOWN-DECK MISMATCH` (enemy played cards not in / more often than in the expected deck → stale deck data) or `deck matches (suspect sim)` — compact enough to upload for targeted questions. The standalone `check_suspicious_losses.py` is unchanged (loss only, threshold 99.5 %).

### Combat Log Validator (`check_combat_log.py`)

Standalone script — validates that `api_card_states` in each JSON log matches the `hand-state` string in `tuo_cmd`. Reports mismatches with field-level diff. Handles:
- mimic_skill extraction (before SKIP_FLAGS check)
- Commander state merging (-1/-2 → uid 50/150)
- Extended UID ranges for dominions and structures
- Brawl own/enemy side detection via `enemy:hand` uid matching (priority over deck-name matching)
- Structure disambiguation via mimic_skill extraction in `_acs_to_flag_set`

Since v3 / v3.1 it also validates the complete sim input of every turn (errors per turn; win% jumps are warnings only):
- `HAND SIZE`, `PLAYED NOT IN HAND`, `RECOMMENDED NOT IN HAND`, `AGREED FLAG` — hand size and the played/recommended card against the logged hand
- `MODE`, `BGE` — TUO mode (`pvp` = Arena, `surge` = Brawl) against the file name; log `bge` against the BGE slots in the command (`effect`, `yeffect`, `eeffect` — accepted if it matches any of them; GW uses all three)
- `HAND MISMATCH`, `DECK CONTENT` — `hand` and deck in the command against the logged hand and `my_deck`
- `FREEZE`, `PLAYED PREFIX`, `HAND NOT IN REMAINING DECK` — freeze count and deck prefix against the play history
- `ENEMY:HAND T1`, `ENEMY:HAND MISMATCH` — Arena turn 1 has no `enemy:hand`; otherwise `enemy:hand` must equal the field of the previous round (kill list)
- `ENEMY:PLAYED MISMATCH`, `PLAYED MISMATCH` — live-position commands (v6.0, `enemy:hand` is not used then): `enemy:played` must equal all enemy cards revealed so far (dead or alive), `played` must equal your own play history
- `SUMMON DROPPED` — a summon that is alive in `api_card_states` is missing in `hand-state` / `enemy:hand-state`
- `WIN% JUMP` (warning) — large win% change between two turns, usually caused by big board changes

Each turn of the combat log stores `hand`, `field`, `tuo_win_pct` (since 2026.11.01-15 the flex value of the played card), `forecast` (source, reorder value, flex value, difference, marker), `card_played`, `tuo_recommended`, `tuo_agreed`, `tuo_flex` (value of each hand card from the sim, since 2026.10.31-2), `card_map`, `card_name_map`, `api_card_states` (state before the played card, i.e. the sim input), `own_states` / `enemy_states` and the full `tuo_cmd`. `field` is the state after the round.

Known modelling limit: the Dominion mimic keys `rally` / `weaken` / `besiege` are read by `parse_hand_state` in `tyrant_optimize.cpp` but not evaluated by `sim.cpp` — they are ignored (no input error).

### Energy Tracker (F→21)

Auto-detects active event type each run:
- Raid active → reads `raid_info.energy.battle_energy`, column: `Raid /25`
- Brawl/Guild Brawl active → reads `player_brawl_data.energy.battle_energy`, column: brawl name
- Otherwise → column: `Event /25`

Brawl detected via `active_brawl_data` name + time fields. Brawl not marked active before `start_time`. Guild Brawls detected identically to regular Brawls.

### Build Brawl Gauntlet (B→13 & 14)

**Defense gauntlet** — Smart multi-phase polling engine:
1. **Phase 1a** — Rank discovery (no leaderboard calls)
2. **Phase 1b** — Consensus poll: majority vote per rank; verified ties
3. **Phase 1c** — Coverage top-up for remaining gaps
4. **Gap-fill** — Targeted retry; force-place fallback; `_placed_uids` guard
5. **Phase 2** — Deck lookup from `arenagauntlet.txt`

Guild Brawl active → automatically falls back to `getPreviousBrawlTopLeaderboard`.

**Attack gauntlet** — Built automatically at end of every defense gauntlet run. Substitutes attack decks from `attackdecks.txt`. Output: `export/<brawl_key>_A.txt`.

---

## arenagauntlet.txt

```
//Last seen on: 2026-08-11 09:15
WIN_PlayerName_GuildName: Commander-1, Dominion-6, Card1-6, ...
LOSS_PlayerName_GuildName: Commander-1, Dominion-6, Card1-6, ...
GUILD_PlayerName_GuildName: Commander-1, Dominion-6, Card1-6, ...
```

| Prefix | Meaning | Priority |
|--------|---------|----------|
| `WIN_` | Beaten the player | Newer timestamp wins vs `LOSS_` |
| `LOSS_` | Lost against the player | Newer timestamp wins vs `WIN_` |
| `GUILD_` | Synced from guild roster | Always beats `WIN_`/`LOSS_` |

Post-merge cleanup: `WIN_`/`LOSS_` entries are removed after sync if a `GUILD_` entry exists for the same player.

---

## attackdecks.txt

```
//Last seen on: 2026-08-11 09:15
ATTACK_PlayerName_GuildName: Commander-1, Dominion-6, Card1-6, ...
```

Generated by **B → 11 Sync All Guild Decks** (combined defense + attack pass).

---

## settings_N.json

One file per account, in the `data/` folder. Create it with the **Settings Generator** (account selection → `998`, see *How to Start*); option `999` shows the format and an example conversion.

```json
{
  "request_data": {
    "user_id":        "12345678",
    "password":       "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6",
    "syncode":        "1a2b3c4d5e6f...",
    "kong_id":        "9876543",
    "kong_token":     "z9y8x7w6v5u4...",
    "kong_name":      "AccountDisplayName",
    "unity":          "Unity5_4_2",
    "client_version": "80",
    "device_type":    "Firefox 147.0",
    "os_version":     "Windows 10",
    "platform":       "Web"
  },
  "url":               "mobile.tyrantonline.com",
  "user_agent":        "Mozilla/5.0 ...",
  "play_enabled":      true,
  "mission_blacklist": [2301, 2305]
}
```

| Field | Default | Description |
|-------|---------|-------------|
| `request_data.user_id` | — | Game user ID (required) |
| `request_data.password` | — | Login password hash (required) |
| `request_data.syncode`, `kong_id`, `kong_token`, `kong_name` | — | Account identity from the browser request (required) |
| `request_data.unity`, `client_version`, `device_type`, `os_version`, `platform` | — | Fixed client values, set by the generator (required, do not change) |
| `url` | — | Game server host (required) |
| `user_agent` | — | Browser user agent (required) |
| `play_enabled` | `true` | Skip account in all multi-account operations if `false` |
| `skip_brawl`, `skip_guildwar` | `false` | Skip the account in the multi-account Brawl / Guild War runs |
| `mission_blacklist` | `[]` | Mission IDs permanently skipped by mission grind |

`mission_fail_counts` and `mission_probe_ok` are written by the script (blacklist build-up, D→15). D→16 clears `mission_blacklist` and `mission_probe_ok` of accounts whose blacklist is not empty; it does not reset `mission_fail_counts`.

---

## Changelog

### v6.1 — November 2026 *(current)*

- **FIX** Live Sim — Berserk gains that a card had collected before its last Avenge trigger were still counted, so cards with both skills (above all Nexor's Eye next to Nexor's Throne) attacked with up to 100 more attack in the forecast than in the real game (Eye: 99 instead of 73 → it killed an Armored APC that survives in reality). In the real game an Avenge trigger wipes the Berserk attack gained until then (attack = base + Avenge total + Berserk gained afterwards). The script now sums only Berserk activations that came after the card's last `avenge` event, and the sim applies the same rule to Avenge triggers inside the simulated game. Needs the rebuilt tuo.exe for the in-game part; the import part works with the old one (script version 2026.10.30-12)
- **FIX** Live deck fetch (Brawl) — an enemy without a known guild (a player without a guild, or a guild never seen before) no longer triggers the ~28 s refresh of your own guild's roster. Such an enemy cannot be one of your guild members, so the refresh never found anybody; a name that is already in the cached roster is still used. The message `Live fetch: no guild known – using cached deck` is now an info line (ℹ) instead of a warning (⚠), because the last known deck is the normal case there. Failures with a known guild still show ⚠ (script version 2026.10.31-1)
- **FIX** Live Sim — card choice: in flexible mode TUO picks the card itself during the game but leaves the deck order unchanged, so the script's recommendation (first hand card in the order) was always hand card 1 (100 % of the logged turns since 2026.10.30; the eval of 1615 turns showed the played card was not the best one in 30 % of the turns, mean loss 4.8 points, 8.8 in lost battles). The sim now prints its value for every hand card at the first decision (new env switch TUO_FLEX_PRINT, needs the rebuilt tuo.exe: sim.cpp, sim.h and the new deck.cpp); the script runs one extra game (sim 1, FLEX_PICK_ITER = 500 probe games per card, about 2 s) and plays the best card, ties go to the deck-order card. Console line “Card choice (sim, 500 probes per card): …”; the values are stored in the combat log (key tuo_flex, report line “Card values”), so tuo_agreed is meaningful now. With an old tuo.exe the choice stays ‘first hand card’ and a warning is printed (script version 2026.10.31-2)
- **CHANGE** Live Sim — the number of probe games per hand card of the flexible mode is now set by two constants at the top of the script instead of a fixed 100: `FLEX_SIM_ITER` (inside the forecast simulation, default 100 as before; this is the big time factor because every simulated game decides its cards with it) and `FLEX_PICK_ITER` (single card-choice run of the real turn, default 300 instead of 500). Lower values are faster but noisier (script version 2026.10.31-3)
- **CHANGE** Live Sim — faster live forecast: `FLEX_SIM_ITER` default lowered from 100 to 50 and the number of simulated games of the live forecast per turn (new constant `LIVE_REORDER_N`) from 10000 to 5000. Roughly a quarter of the previous forecast time; the percentages become somewhat noisier, so compare the next logs with the previous ones if forecasts look unstable (script version 2026.10.31-4)
- **CHANGE** Live Sim — `FLEX_PICK_ITER` (probe games per hand card of the single card-choice run) lowered from 300 to 100; faster, the card values become noisier (script version 2026.10.31-5)
- **NEW** Combat log — every turn also stores `tuo_run`: the TUO command that was really started for the forecast, its parsed win% and the raw `Optimized Deck: …` result line of the sim output. Purpose: find out why a logged forecast cannot be reproduced from `tuo_cmd` (script version 2026.10.31-6)
- **NEW** Combat log — each log now also stores `last_game_turn` and `end_reason` (`stall` = LOSS that reached game turn 50, the game's turn limit; `commander_dead` = LOSS before that; `win` = WIN), so stall losses can be told apart from regular losses (script version 2026.10.31-7)
- **NEW** Export Starterdecks (menu C, all slots 1-6) — the export file now ends with a usage summary as comment lines, same layout as the brawl top-100 export: Top 3 Commanders, Top 3 Dominions and Top 10 Cards with the number of decks/copies (script version 2026.10.31-8)
- **FIX** Suspicious-log summary — in brawl logs the own commander and dominion no longer show up under "actual cards played" (and no longer cause false KNOWN-DECK MISMATCH lines): the brawl side is now also recognised from the board (own commander uid 150), not only from the own field, which is empty in the first turns (script version 2026.10.31-9)
- **FIX** Live Sim — the card choice run no longer sets the environment variable TUO_LIVE_DEBUG to "0": the sim only checks whether it is set, so "0" switched the board dumps on and wrote about 7 MB to stderr per card choice (slower, more memory). The variable is now removed for that run; the same fix in eval_choices.py and the test batches (script version 2026.10.31-10)
- **NEW** Combat logs — the file name now contains the mode: `YYYYMMDD_HHMMSS_<arena|brawl|gw>_<WIN|LOSS>_vs_<enemy>.json` (older logs keep their old names; the mode is also stored inside the JSON as before) (script version 2026.10.31-11)
- **FIX** Combat log — `api_card_states` of a turn could show a too high `berserk_attack` (e.g. 43 instead of 29 right after an Enrage-boosted attack): the pre-play snapshot was a shallow copy and the berserk sum was written into the shared card entry afterwards. The snapshot is now a copy per card (arena, brawl, GW). Only the log was affected, the TUO command always had the correct value. check_combat_log.py treats such a value ahead of the berserk events as a warning on the own side too (was enemy side only) (script version 2026.10.31-12)
- **FIX** TUO sim (sim.cpp) — an Avenge trigger inside the simulated game no longer wipes the attack a card gained from Berserk; it only adds its value. The wipe rule added with script version 2026.10.30-12 was wrong for the in-game part: in the real game the Berserk attack stays (HackjuneL log: Nexor's Eye hit with 17 + 314 + 39 = 370 right after its Avenge trigger; 113 of 113 checked Avenge triggers with earlier Berserk gains show the game's `avenge_attack` = earlier total + Berserk gained + Avenge value, none shows a wipe). The game only reports the sum as `avenge_attack`, so the import rule of the script (drop own Berserk sum before the last `avenge` event) stays. Effect: Nexor's Eye next to Nexor's Throne attacked with about 70 instead of 280+ after the first Avenge trigger in the sim, so forecasts against such decks were far too optimistic (HackjuneL T8: 100 % → about 41 % with the same command). Verified with the rebuilt tuo.exe (1000 games each): HackjuneL T8 sim 90.6 % / reorder 47.2 % (old exe: 100 / 100), Ken_Adams T2 reorder 0 %, noninoni753 T8 reorder 0 %, bleederus T8 unchanged (about 95–99 %). Cases with a 100 % forecast and an untouched enemy commander (GreyBand T9, chareganma T9) are not affected by this fix. Needs the rebuilt tuo.exe / tuo-debug.exe (script version 2026.10.31-12 unchanged)
- **FIX** check_combat_log.py — in Brawl, summon units with the same name on both sides (e.g. Gehennic Gigant) could be assigned to the wrong side when their flags tied, which produced a false pair `OWN EXTRA flag` / `ENEMY MISSING flag` (seen on enhance_stasis, Mek0ng log). A tie is now decided by the UID range (152-199 belong to the side whose commander is 150, 52-99 to the other side). On 78 older brawl logs the issue count is unchanged (script version 2026.10.31-12 unchanged)
- **NEW** TUO sim (sim.cpp) and check_combat_log.py — eleven more `enhance_<skill>` state flags are imported / known: absorb, pierce, weaken, rupture, strike, protect, enfeeble, sunder, mimic, revenge, rally. They exist as Enhance targets in the card data (tu_data.json, 2–8 cards each, mostly old event cards such as Jotun, Kilnshops, Darius, Orbolifter) but no log has shown one yet, so the sim would have ignored their Enhance value. Needs the rebuilt tuo.exe / tuo-debug.exe (script version 2026.10.31-12 unchanged)
- **NEW** Brawl opponent match log — every assigned Brawl opponent is appended to `export/brawl_matchlog.jsonl` (minimum: opponent name and brawl name; plus time, account, battle id, own guild / points, cached guild of the opponent, opponent commander and deck with its source, and every scalar field of the `fightBrawlBattle` reply and of the brawl state), and the result of the fight follows as a second line. New menu item F→8 (Brawl Opponent Match Log Analysis) evaluates the file over many brawls: repeat rates, estimated pool size, the known own-guild rule, guild and time-of-day distribution and the numeric fields the game sends; the report is also saved as `export/brawl_matchlog_report.txt`. Purpose: find out whether the opponent assignment follows a pattern or is random (script version 2026.11.01-14)
- **CHANGE** Live Sim — forecast and log: the forecast shown on the console and stored as `tuo_win_pct` is now the flex value of the card that is played, i.e. the sim's own estimate for the exact decision it takes in the real game. It is computed before the card is played, from the state at the start of the round only. The reorder forecast of the same turn is kept in the new per-turn log key `forecast` ({source: flex|reorder, reorder, flex, diff, flag}); `source` is `reorder` when no card-choice run was possible (only one distinct hand card, old tuo.exe). When reorder and flex differ by at least `FORECAST_DIFF_FLAG` (40) points the console shows `⚠ Forecast marker` and `flag` is true. Reason: over 38 logs made with the new TUO build the flex value was closer to the real outcome (Brier score 0.063 against 0.083), and in the turns with a difference of at least 40 points much closer (0.18 against 0.66); small sample, to be re-checked after 150–200 more fights. The test key `enemy_next_revealed` of 2026.11.01-14 / -14b is removed: it was built from the state after the round and only listed the card the enemy had just played, not an advance reveal (script version 2026.11.01-15)
- **FIX** check_combat_log.py — the script version of a log with a letter suffix (e.g. `2026.11.01-14b`) was not recognised, so the checker treated the log like one from before 2026.10.30-7 and expected positive Rally (`attack_boost`) not to be sent. Cards that carry only a positive Rally (e.g. Ikadri Rex, Primal Yeren, Kor Blitz) were then reported as `OWN EXTRA card … (dead or wrong UID range)` — 8 false findings in 6 logs. A single trailing letter is now accepted as the same version number. No change to the script or the sim.
- **NEW** Log Analysis Reports (F→9) — new submenu that bundles the combat log evaluations: win rate trends (day / hour / script version / TUO build, same-account comparisons), forecast calibration (Brier score, forecast vs real win rate), deck changes per account and sim ranking vs real win rate. All parameters are asked in the menu (Enter = default); logs come from `combatlog/` and the optional `combatlog_archiv/` (`suspicious/` skipped); reports are saved as `export/report_*.txt`; a small per-log cache (`export/log_index_cache.json`) keeps repeated runs fast. Only evaluates, nothing in the game logic or the log format changed (script version stays 2026.11.01-15)
- **CHANGE** Menu F: the log evaluations are now all under F→6 (Log Analysis Reports): 5 Check Suspicious Combat Logs, 6 Win Rate per Mode and Account, 7 Brawl Opponent Match Log Analysis come after the four reports. F→5 (Unknown sim.cpp Flags) stays in F. The old numbers F→7, F→8 and F→9 still work as hidden shortcuts (win rates, brawl match log, report submenu); F→6 now opens the submenu
- **CHANGE** Live Sim — `FLEX_PICK_ITER` (probe games per hand card of the single card-choice run) raised from 100 to 200: the evaluation of 1857 lost turns showed the played card equals the best in 91.3 % (mean regret 0.26 points) and the remaining large regrets are mostly the noise of 100 probe games; 200 lowers that noise by about 30 % at roughly twice the time of the card-choice run (script version 2026.11.01-16)

### v6.0 — October 2026


- **FIX** Live Sim now simulates from the **real battlefield** instead of a fresh game: new TUO options `played`, `enemy:played`, `field`, `enemy:field` (patched `sim.cpp`, `sim.h`, `tyrant_optimize.cpp`, `tyrant_optimize.h`). `hand-state` / `enemy:hand-state` were applied before any unit existed and therefore had no effect (also, the enemy hand used the player's states). Result: win% of later turns reflects HP, buffs and summons; lost games no longer show 99–100 %. `tuo.exe` must be rebuilt — an older `tuo.exe` is detected (`Unknown option`) and the script falls back to the old method
- **CHANGE** Console / log TUO command uses double quotes only (cmd.exe compatible)

- **NEW** Check Suspicious Combat Logs (F→6) — integrated filter: LOSS with TUO win% ≥ 99 % and WIN with TUO win% ≤ 1 %; hits copied to `combatlog/suspicious/`; plus `_suspicious_summary.txt` (totals, by account/enemy, one line per battle)

- **FIX** `check_combat_log.py` — ignores the new hand-state hints `summon_turns` / `summon_src` (no more `EXTRA flag` / `EXTRA card` for summoned units)
- **FIX** Live Sim — cached arena enemy decks can be incomplete. Enemy cards seen in play that are missing from (or exceed) the deck string are now added before the TUO call (previously impossible state: win% 0 / jumps 100→0). Checker: new check `ENEMY DECK INCOMPLETE`
- **FIX** Live Sim — board order. Cards now stand in the order they appeared on the field instead of UID order (own hand UIDs are deck slots, tokens have high UIDs). Taken from the turn events (plays, tokens, summon actions), because playCard responses carry no field block: tokens of a card that became active at turn start come before the card played that turn, On-Play and summon-on-death tokens after it. Verified on a complete 24-turn battle: the order matched the target lists of all 234 multi-target skills (UID order would have been wrong in 37). Matters for Fortify, Mend, Avenge, Revenge, Swipe, Hunt. Arena, Brawl and GW. Combat log: new field appear_seq
- **FIX** Live Sim — commander HP. The API never reports commander HP, but every hit on a commander is an action with targets -1 (attacker) or -2 (defender); the damage is summed per battle and passed to TUO as hand-state flag cmd_damage on the commander (tool and sim.cpp; tuo.exe must be rebuilt, an old tuo.exe ignores the flag). Before, both commanders always started the live position with full HP. Only damage seen since the tool joined the battle is counted
- **NEW** Combat log — more data for comparing the real field with the simulator. Each turn now also stores: board (both sides in board order with uid, name, HP and all flags), commander_damage (before/after the turn) and events_after (the raw server events of our play and the opponent's reply, each game turn once). The readable report (same content as the former .txt) is stored inside the JSON under the key `report` (one line per entry) (boards per turn, what happened after the decision). Arena, Brawl and GW
- **NEW** Enemy deck additions are now visible — when the sim has to add an enemy card that was seen in play but is missing from the known deck, the console shows `Gegnerdeck ergänzt: +<card>` and the combat log stores `enemy_deck_added` for that turn (also a line in the `report` section). The calculation itself is unchanged.
- **FIX** Stasis is no longer lost in the live sim — the game API reports a unit's Stasis only for the first turn after it was played or summoned, although the protection stays until the unit activates. The tool now remembers the last Stasis value per unit and passes it on to the sim every turn (an explicit Stasis 0 clears it). Before, units such as Gehennic Gigants started the sim unprotected and died at once, which produced 0 % forecasts in fights that were later won.
- **FIX** Silent ~20 s pause before the proxy login — the own-guild roster lookup (one `getProfileData` call per member) ran silently, and a name missing from the cached roster rebuilt the whole roster again. It now prints `Building roster cache …` / `Roster cache ready (N s)` and `refreshing roster …` / `Roster refreshed (N s)`, and the refresh for a missing name happens at most once per guild and run (script version 2026.10.29-7)
- **FIX** Live Sim — a destroyed dominion came back to life. TUO places the dominion (Alpha / Nexus) at full HP at start-up, and a dead one simply vanished from the reported field, so the sim kept it alive and let it soak up Mortar / Siege hits meant for other structures. A destroyed dominion is now reported explicitly (hand-state flag `dead=1`) and removed in the sim; needs the rebuilt tuo.exe (script version 2026.10.29-8)
- **FIX** Live Sim — the sim fought with weaker enemy units than the real game. (1) Berserk gains were missing: the game API reports no status for an attack that Berserk has raised permanently, only the single `berserk` activations, so the sim used the printed attack (a Barracus' Guard that really hits for 66 was simulated with 24). Forecasts for Berserk / Enrage decks (Nexor's Throne, Pragmatic Zirconix, Nexor's Eye) were too optimistic. The activations are now summed per card (hand-state key `berserk_attack`) and added to its attack. (2) Upkeep-phase effects (Barrier, Enhance, Absorb, Stasis) were not read, so e.g. a Barrier cast at the start of the enemy turn showed as `protect=0`. Needs the rebuilt tuo.exe (script version 2026.10.29-9)
- **FIX** Live Sim — a damaged commander was simulated with far too little HP. The hand-state carried both the remaining commander HP (`h`) and the damage taken so far (`cmd_damage`), and the sim subtracted the damage from the remaining HP a second time (an enemy commander with 79 HP left was simulated with 8, so forecasts jumped to 100 % although one more hit was still needed). Only `cmd_damage` is sent now; works with the existing tuo.exe (script version 2026.10.29-10)
- **FIX** Live Sim — a Rally from an earlier turn was still sent as a permanent attack bonus (a Rex that really hit for 60 was simulated with 76). A positive `attack_boost` expires at the end of the turn it was cast in, so none is active when a turn starts; only the negative value (Weaken) is permanent. Positive values are no longer sent; works with the existing tuo.exe (script version 2026.10.29-11)
- **FIX** Live Sim — temporary effects (Rally, Enrage, Enfeeble, ...) stayed on the cards after they had ended. The server reports the end of an effect in the `end` events of the turn, but the script applied those before the turn's actions, so everything cast in that turn overwrote the reset (a Rex showed Rally 16, an enemy Guardian showed Enrage 55 and Enfeeble 3 at the start of the next turn). The events are now applied in the order begin, upkeep, actions, end; works with the existing tuo.exe (script version 2026.10.29-12)
- **FIX** Live deck fetch — a target in another guild no longer triggers a roster refresh of your own guild first. The direct lookup with your own account (which can never find a name from a different guild) rebuilt your guild's member list (~25 s) before the proxy lookup started; it is now skipped when the target's guild is known and differs from yours (script version 2026.10.30-1)
- **NEW** Deck import (B > Update Deck from Import File) — cards that the import builds into a deck are removed from `outdatedIDs.txt` afterwards (exact card IDs only, logged to `export/outdatedIDs_log.txt`), so a later salvage run does not treat them as outdated. The console lists which cards were taken off the list (script version 2026.10.30-2)
- **FIX** Outdated list — when a card is taken off `outdatedIDs.txt` because it is in use (deck import, or skipped by Salvage Outdated because it is equipped), all six level IDs of that card are removed, exactly as 'Remove card from list' does. Before, only the single ID in the deck was removed and the other levels stayed on the list (script version 2026.10.30-3)
- **NEW** Suspicious-logs summary — each battle now shows how much of the enemy deck was known (e.g. 7/9). An incomplete deck explains optimistic forecasts (script version 2026.10.30-4)
- **FIX** Live Sim — the remaining wait time of a card the enemy (or you) played is now computed from the exact turn it was played (new hand-state flag `played_turns`, needs the matching sim.cpp). Before, the sim guessed it from the list of played cards, which also holds dead cards: when an earlier copy of the same card had died, a living copy was treated as played later, so enemy units seemed to wait longer than in the real game and forecasts got too optimistic (script version 2026.10.30-5)
- **FIX** Live Sim — the Jam/Flurry timers of your own cards ran one turn too early in the forecast: the live snapshot already contains this turn's countdown and the sim counted it down a second time. Enemy units were jammed that were not jammed in the real game, so forecasts got too optimistic (needs the matching sim.cpp, script version 2026.10.30-6)
- **FIX** Live Sim — a Rally that is active when your turn starts (for example from an opponent's On Attacked skill such as Ikadri Dethroned) is sent to the sim again and ends with the owner's turn. Since 2026.10.29-11 every positive `attack_boost` was dropped, so your units hit 24 weaker than in the real game and forecasts were too pessimistic (a won battle showed 0 %). Needs the matching sim.cpp (script version 2026.10.30-7)
- **NEW** Combat log — records where the enemy deck of the forecast came from: keys `enemy_deck_source` (`live` / `gauntlet` / `none`), `enemy_deck_gauntlet` (the arenagauntlet.txt deck at battle time) and `enemy_deck_live_status` (result of the live fetch). The readable report adds a line `Enemy deck source` and warns with `LIVE DECK DIFFERS from arenagauntlet` when fewer than half of the 10 deck cards are equal, or with `LIVE FETCH FAILED` when a live fetch was tried but failed. The suspicious-logs summary shows the same per battle (Arena and Brawl; script version 2026.10.30-8)
- **CHANGE** Suspicious-logs filter — thresholds widened from 99 % / 1 % to 95 % / 5 % (LOSS with a forecast of at least 95 %, WIN with a forecast of at most 5 %), so borderline forecast errors are no longer missed (script version 2026.10.30-9)
- **FIX** Suspicious-logs summary — when you were the brawl defender, the “expected vs. actual enemy deck” comparison read your own commander and first card as enemy cards and reported false KNOWN-DECK MISMATCH hits; it now uses the correct enemy UIDs (script version 2026.10.30-10)
- **FIX** Live Sim — a destroyed dominion (Alpha card) is now also reported as dead=1 in Brawl and Guild War, not only in Arena; before, the sim placed it back at full HP on the enemy side, where it soaked up Mortar hits and made forecasts too optimistic (script version 2026.10.30-11)
- **NEW** Console feedback during the live-deck fetch — the first access to a proxy account in a run now prints `Proxy login <name> (once per run, takes ~15-20 s)` and `Proxy <name> ready (N s)`, so the former silent pause is visible; the arena pre-sim line shows its duration.
- **NEW** TUO build is recorded in every combat log — key `tuo_build` (build time, size, short SHA-256 of tuo.exe, `live_position` = knows played/field/hand-state, `stasis_fix` = contains the live-field stasis patch) and a "TUO build" line in the `report` section. Cached per file; shows at once whether a log was produced with an outdated tuo.exe.
- **CHANGE** One file per match — the readable report is no longer written as a separate .txt; it is part of the combat-log JSON (key `report`, one line per list entry). Older .txt files stay untouched.
- **FIX** Recommended card — the card to play is now read from the part of TUO's optimized order that follows the frozen prefix (commander, dominion, already played cards). Before, a played copy with the same name as a hand card was matched first, so the wrong hand card could be played and the shown win% belonged to a different card (script version 2026.10.29-5)
- **NEW** Script version (`SCRIPT_VERSION`, format `YYYY.MM.DD-N`) is written into every combat log (`script_version`), shown in the `.txt` report and in the suspicious-log scan/summary ("old" = log predates numbering). Raise it with each behaviour change.
- **NEW** Hint when the enemy deck is only partly known — the console shows `Enemy deck only X/N known (N = real enemy deck size `eds` from the API) – forecast from about round N on is rather optimistic` (once per change), the combat log stores `enemy_deck_known` per turn and the `report` section has a line. Commander and dominion are not counted; the calculation is unchanged.
- **FIX** Live Sim (tuo.exe must be rebuilt from the patched sim.cpp) — enemy dominion no longer placed twice, ambiguous Summon token resolved via summon_src (e.g. Jotun's Pantheon), Enhance timer in live mode (Enhance also reaches units whose timer expires this turn); env var TUO_LIVE_DEBUG=1 prints the board dump (turns 1-9)
- **FIX** Live Sim — remaining delay of summoned units is now calculated (new hand-state flags `summon_turns` / `summon_src`, handled in `sim.cpp`) instead of assuming delay 0; `tuo.exe` must be rebuilt, an old `tuo.exe` ignores the flags (summoned units stay ready)
- **NEW** Commander HP in `hand-state` / `enemy:hand-state` — the API reports no commander HP, only hits (`skill_id 0`, targets `-1` / `-2`); HP = max HP − accumulated hits, max HP from `cards_section_N.xml` (`_get_card_max_hp`; 150 for all commanders). Hits are keyed per battle / turn / action (idempotent)
- **CHANGE** Hand-state order — commander (50 / 150) first, then dominion (51 / 151), then the field cards (Arena, Brawl, Guild War)
- **FIX** Permanent values (`h`, `perm_max_health`, `avenge_attack`) are only reported when they change; they are now carried over when a later turn mentions the card without them — previously e.g. a damaged dominion or an avenge-buffed card reached the sim as fresh. Dead cards (h ≤ 0) are not carried
- **FIX** Commander runtime states (internal API UIDs `-1` / `-2`, e.g. `jam_countdown` of Razogoth Immortal) are merged into UID 50 / 150 for Arena and Brawl as well (Guild War already did); the derived commander HP is not overwritten (found by `check_combat_log.py`: `ENEMY MISSING card`)
- **CHANGE** Challenge pool build is strictly priority-ordered: all missing copies of the first pool card (inventory → build / buyback of materials), next card only when no further copy is possible. Pools with repeated names behave as before
- **CHANGE** Overload pool extended by Yurich's Toeslasher (Abunisapphire's Mirror, Extreme – Raider step 15, Progenitor Prophet). Pool now: Enyo Ruinmaker, Yurich's Observatory, Veles Shapeshifter, Metro Monitor, Yurich's Toeslasher; `pool_min` stays 3
- **CHANGE** Overload pools (Abunisapphire's Mirror, Extreme – Raider step 15, Progenitor Prophet): Pragmatic Zirconix removed (its Overload sits on the summoned Pragmatic Ally and is not counted), Veles Shapeshifter added, `pool_min` 2 → 3. Pool: Enyo Ruinmaker, Yurich's Observatory, Veles Shapeshifter, Metro Monitor
- **CHANGE** Progenitor Omnipulse (Leech): Nexor's Throne removed (Leech sits on the summoned Nexor's Eye); pool: Ravenous Scamper, Kraken of Terror, `pool_min` 3
- **CHANGE** Temporary commander debug dump removed
- **CHANGE** Documentation aligned with the script: Living Mirrors Fortify pool, Overload pool, Mirror Vindicated pool; README/documentation updated to v6.0

### v5.9 — October 2026

- **FIX** Hand-state kill list — UIDs can be reused within a battle (a killed enemy card's UID is later assigned to a newly played card); the cumulative killed-UID set wrongly excluded such cards for the rest of the battle. The current field snapshot of the round is now authoritative over the historical kill list (Arena, Brawl, Guild War)
- **FIX** Duplicate card names in `hand-state` / `enemy:hand-state` — built from the ordered field list, so the `#N` index of identical cards follows field position and matches the `sim.cpp` `name_encounter` counter
- **FIX** Brawl — summons/tokens created in the latest round are extracted (`_extract_token_card_map`) before the summon UIDs (52–99 / 152–199) are classified; previously freshly summoned units were missing from `hand-state` / `enemy:hand-state` for one turn (found by the new `SUMMON DROPPED` check)
- **NEW** `check_combat_log.py` v3 / v3.1 — sim-input checks on every turn (hand, played/recommended card, `tuo_agreed`, mode, BGE, deck content, freeze and deck prefix, `enemy:hand` vs. previous field, `SUMMON DROPPED`, win% jumps as warning); see Combat Log Validator
- **NEW** Combat log — each turn stores `hand`, `field`, `tuo_win_pct`, `card_played`, `tuo_recommended`, `tuo_agreed`, `card_map`, `card_name_map`, `api_card_states` (pre-sim state) and `tuo_cmd`, so the exact sim input of every turn can be reproduced and checked
- **NEW** `sim.cpp` — API flags `enhance_corrosive` (→ `Skill::corrosive`) and `enhance_refresh` (→ `Skill::refresh`) mapped to `m_enhanced_value`
- **CHANGE** Known modelling limit: Dominion mimic keys `rally` / `weaken` / `besiege` are parsed but not evaluated by `sim.cpp` (Mimic is re-rolled per activation); no input error
- **CHANGE** README/documentation updated to v5.9; documentation corrected (`protect` → `m_protected`, `enhance_armored` → `Skill::armor`)

### v5.8 — October 2026

- **NEW** Living Mirrors PVP Challenge — `LIVING_MIRRORS_CHALLENGES` (15 steps, Oct 27 – Nov 24, 2026); checked first while `end_time` is in the future; support commanders/pools per skill; win steps via wins counter
- **NEW** Challenge analysis log `export/challenge_analysis.txt` — complete deck, played cards, verdict, skillcheck, detail line (`copies_in_deck`, `first_in_hand_turn`, `first_played_turn`, pool, kills, damage, flags, action tally), PROGRESS lines (server progress before/after, COUNTED / NOT COUNTED)
- **NEW** `[VERIFY]` console line after the deck update — commander and cards as stored on the server
- **NEW** API error log `export/api_errors.log` (`_write_api_error_log`) — network errors (each retry + final), empty responses, "please wait", failed init, mission blacklist/fallback failures, failed arena battle start; format: `timestamp | account | API call | error type | detail`
- **NEW** outdatedIDs change log `export/outdatedIDs_log.txt` — manual add/remove and automatic removal of equipped cards; `outdatedIDs.txt` is now written atomically (`.bak` backup, temp file + `os.replace`) via `_write_outdated_ids_safe`
- **NEW** Arena guild fallback — if only own-guild members remain as targets, their live decks are fetched (`_fetch_enemy_deck_live`) and pre-simmed; best live-deck target is used unless a known-deck target scored higher
- **NEW** Code map — section banners `[S01]`–`[S24]`, `[T01]`–`[T04]`, `[M01]`–`[M02]` and CODE MAP in the module docstring; `# FIX:` comments mark bug fixes
- **FIX** `setDeckCards` success check — commander-only comparison counted a rejected deck as success whenever the commander was unchanged (e.g. Extreme step 8); now sent vs. returned cards are compared, `result_message` logged, challenge deck aborted on mismatch
- **FIX** Challenge card already in the start deck (only 1 owned) was added twice → server answered "You do not have 2 of card X" and discarded the whole deck, so the challenge deck was never active (Rhilfen, Extreme step 8). Copies are now removed from the base deck first; no id is sent more often than `num_owned`
- **FIX** Pool build — per-type copy count capped at the pool list count (previously the first card was taken up to `pool_min` times); second pass tops up additional copies when `pool_min` is not reached; new-copy detection via counter
- **FIX** `_restore_challenge_deck` — success also requires matching cards; failed restore logged as "Deck RESTORE not applied"
- **FIX** `_verify_challenge_deck` — pool-only steps (no commander/required card, e.g. Extreme step 8) were skipped, so the pool check never ran; `pool_min` steps are now included (warning + issue log)
- **FIX** `initialize()` — a response without `user_data` (server overloaded, connection dropped) silently set energy/stamina to 0 and skipped all phases; now the account is skipped with an `InitIncomplete` entry in `api_errors.log`
- **FIX** `_fetch_enemy_deck_live` — stale guild-member cache: on a name miss the roster is re-read once, cache rebuilt, lookup repeated before reporting "left guild"
- **FIX** `play_highest_mission_loop` — fallback mission is never blacklisted; repeated failures stop the session (`MissionFallbackFailed`); blacklist output shortened to a count
- **FIX** `interactive_menu` option 95 — local `import glob as _glob` made `_glob` local for the whole function (UnboundLocalError in settings search)
- **FIX** `optimize_mission_deck` — NameError on auto-detected GBGE (check of a non-existent variable removed)
- **FIX** `get_player_info` — "Account Age" never shown (`date.today()` NameError swallowed); now `datetime.now().date()`
- **CHANGE** `PROGENITOR_REQUIEM_CHALLENGES` step 1 (Progenitor Reactor) — `pool_min` 6 → 4
- **CHANGE** ~50 lines of unreachable dead code removed in `play_first_quest_mission_loop`; 9 bare `except` around `int()` narrowed to `(ValueError, TypeError)` (`show_events`, `_gw_in_active_phase`)
- **CHANGE** `play_first` keys in challenge tables have no effect — card order is decided by the TUO flexible sim only
- **CHANGE** README/documentation updated to v5.8 (duplicate `battleground_effects.xml` row removed, file structure and challenge chapter completed)

### v5.7 — October 2026

- **FIX** Arena auto-target: if no target reaches ≥30% pre-sim win rate, the target with the **highest pre-sim win rate** is now chosen as fallback (previously: first known target from list)
- **FIX** Arena pre-sim threshold lowered from ≥50% to **≥30%** — better matches real performance when PvP Challenge deck (weaker cards) is active
- **FIX** Arena challenge deck applied **before** pre-sim — `_apply_challenge_deck` + `_verify_challenge_deck` now run before the pre-sim loop; correct commander and challenge cards are used in the simulation
- **FIX** `_ch_applied` guard prevents double-application of challenge deck when auto-select runs pre-sim (both auto-select and battle-start blocks guarded)
- **FIX** PvP Challenge Overview (F→24) — type-6 achievements now included; rank-suffix API names matched with `startswith` instead of exact match
- **FIX** `_detect_challenge_step` — same type-6 + `startswith` fix; correctly detects challenge step when API appends rank suffix to challenge name
- **FIX** Raid stale-XML detection — when local XML shows raid ended, `getRaidInfo` API is called to distinguish a still-active raid (leftover energy) from a truly finished one; `end_time` used as arbiter
- **FIX** Arena pre-sim deck built directly from `user_decks[arena_slot]` in `init_data` (after `_verify_challenge_deck` refresh); `flush=True` added to pre-sim progress prints

### v5.6 — September 2026

- **NEW** F→27 Refill Arena Stamina — buys stamina refill token; reads `max_stamina` from `init_data` with fallback 15
- **NEW** F→28 Auto: Event + Quest Mission + Arena — auto-detects Raid/Brawl from local XML per loop pass; Brawl always logged; PvP Challenge deck for Arena phase; GW prep-phase guard; raid drain after event end (leftover energy used)
- **NEW** F→29 Auto: Event + Quest Mission + Arena (GW Pipeline) — GW phase prepended when `_gw_in_active_phase()` is True
- **NEW** `_detect_active_event_from_xml()` — reads `raids_x42.xml` (`<raid>`) and `battle_events_h52.xml` (`<battle_event>`); child-element timestamps via `findtext()`; Raid checked before Brawl
- **NEW** `_gw_in_active_phase()` — reads `faction_wars_fp3.xml` (`<faction_war>`); child-element timestamps
- **NEW** XML downloads: `battle_events_h52.xml`, `raids_x42.xml`, `faction_wars_fp3.xml`, `event_box.xml`, `conquest.xml`, `mini_packs_36i.xml`, `assetbundles5_4_2.xml`, `assetbundles4_6.xml`
- **NEW** Challenge tables: `ENTER_THE_ARENA_CHALLENGES` (8), `ORBO_UNDERGROUND_CHALLENGES` (12, `MYTHIC_ORBO_ID=58573`), `DOMINATE_THE_ARENA_CHALLENGES` (9), `PROGENITOR_REQUIEM_CHALLENGES` (13)
- **NEW** `_AUTO_CONFIRM_INPUT` flag — suppresses `input_with_esc()` and `confirm_action()` prompts during pipeline deck builds; works on Windows (`msvcrt`-based input)
- **COMPLETE** `EXTREME_CHALLENGES` — all 28 steps with `desc`, `pvp`, `commander`, `pool`
- **COMPLETE** `MASTER_ARENA_CHALLENGES` — all 8 steps; `CUTLASS_CHALLENGES` — all 4 steps
- **LEGACY** `LOYAL_CHALLENGES` marked `# LEGACY (Aug 2026 one-time event)`
- **FIX** F→17 GW prep-phase guard added
- **FIX** All event XML parsing — child elements not attributes; correct tags: `<raid>`, `<battle_event>`, `<faction_war>`
- **FIX** `play_raid_loop(silent=True)` in pipeline — no start prompt
- **FIX** BGE: `Overcharged` → `Overload all` in `_api_bge_to_tuo()`
- **FIX** Issues log: `loyal_challenge_issues.txt` → `pvp_challenge_issues.txt`
- **FIX** Helper methods reconstructed after file corruption: `_collect_settings_files()`, `_load_setting()`, `_select_account_range()`
- **FIX** Duplicate menu entry "14. Refill Arena Stamina" removed
- **FIX** `claim_event_rewards` docstring: `claimGuildwarRewards` → `claimFactionWarRewards`

### v5.5 — August 2026


- **NEW** Auto GBGE detection for B→16/17 — reads active Global BGE from `battleground_effects.xml` (unix timestamps); passes `effect 'Crackdown 2'` to TUO automatically; 5-second notice instead of manual prompt
- **NEW** `battleground_effects.xml` and `updates.xml` added to required data files (download via F→1)
- **NEW** Crackdown → Crackdown 2 override in `_api_bge_to_tuo()`
- **FIX** Brawl structure/summon UID assignment — dynamic name-matching against `own_states`/`enemy_states`; correctly handles infinite summon chains (Kozel the Deathless, Industry of Eden)
- **FIX** Guild Brawl detected as regular Brawl for energy tracking (same energy source)
- **FIX** Brawl `start_time` check — brawl not active before `start_time` (3 detection points fixed)
- **FIX** Brawl NameError — `_brawl_card_states` → `_cl_card_states`
- **FIX** Challenge fallback — when Forever Loyal PVP Challenge is completed, Extreme PVP Challenge is correctly used as fallback (both in battle selection and F→24 overview)
- **FIX** Extreme PVP Challenge — deck selection by sub-challenge name (type-9 achievement), not linear step; parallel quest strands supported; type-9 filter accepts only names from EXTREME_CHALLENGES table
- **FIX** F→24 overview — uses `_detect_loyal_challenge_step()` for consistency with battle selection
- **FIX** `Loyal Dominion (16)` → `Loyal Dominion` to match API name
- **FIX** Commander auto-build for Loyal Challenge — checks inventory, builds via `build_card(id)` if not owned
- **FIX** `play_first` override removed — TUO decides card order
- **FIX** mimic_skill handling — real state flags not overwritten by mimic-derived values; trigger field is metadata only; Mimic fires as normal activation
- **FIX** sim.cpp — `enhance_sabotage` → `Skill::sabotage`; `enhance_besiege` → `Skill::mortar` added
- **FIX** check_combat_log — `enemy:hand` uid 1-10 detection moved before deck-name matching; mimic_skill extraction in `_acs_to_flag_set` for structure disambiguation
- **NEW** `codex.xml` added to the XML download list (F→1); version 2026.11.03-18
- **NEW** C→15 Build Gauntlet with last Previous_Brawl.txt (order from file, decks from arenagauntlet.txt); version 2026.11.03-17
- **CHANGE** Live Sim — `FLEX_PICK_ITER` raised from 200 to 300 for all modes: the energy snapshots (2026-11-04, no brawl) show the script spends about 2.5x more energy per hour than regenerates, so there is time headroom; noise of the card values drops by about 18 % (script version 2026.11.04-19)
- **CHANGE** Suspicious logs — forecasts from the late fixed-order fallback (forecast source `reorder` with at most 2 hand cards; stored as `late_fallback` in the combat log, derived for older logs) are ignored in the suspicious check: they jump between 0 and 100 and are not comparable with the flexible forecast (script version 2026.11.04-20)
- **NEW** Menu F > 6 > 8 "Replay Check": starts `replay_check.py` (must lie next to the script, tuo.exe in the parent folder) on `combatlog/suspicious`; asks games, log limit, workers, threads, flex-iter, all turns; resumable; result in `replay_check.txt` / `.csv`.
- **FIX** Menu F > 5 (unknown sim.cpp flags) — the scan only recognised `f.count("x")` / `f.at("x")` in sim.cpp, so flags handled under another variable name (`played_turns`, `summon_turns`, `summon_src`, `cmd_damage`, `dead`) were reported as unknown. Any `.count("x")` / `.at("x")` / `->count(...)` access now counts as known.
- **CHANGE** arenagauntlet.txt (WIN_/LOSS_ export after a fight) — (1) a NEW entry is only written when at least 80 % of the enemy deck cards were seen (was 2/3); (2) an existing entry is compared with the cards seen: the enemy counts as *changed* when the commander or the dominion differs or 3+ seen cards are not in the old deck. A changed deck replaces the entry even below 80 % / with fewer cards (a known-changed partial deck beats a known-outdated full one). An unchanged deck is kept when the old entry is more complete or when < 80 % was seen; only its `//Last seen on:` date is refreshed. GUILD_ entries (live fetch / sync) are not affected. Script version 2026.11.14-26
- **NEW** gauntlet_export_log.jsonl (next to arenagauntlet.txt) — one JSON line per arenagauntlet export decision: `decision` (written_new_player / written_new_file / kept_existing / updated_same_or_better / replaced_changed / skipped_below_80_new_player / skipped_below_80_no_file / skipped_guild_entry_exists), enemy, guild, mode, `visible`/`eds`, card counts, old/new commander and dominion, `mismatched_cards` / `missing_from_new`, and the full old/new deck for `replaced_changed`. Rotated at 10 MB (`.1`). Script version 2026.11.14-27
- **FIX** arenagauntlet export: the 80 % rule now always applies — a detected change (commander/dominion/≥3 cards) no longer replaces an entry when fewer than 80 % of the enemy deck were seen; the old entry is kept and only its date refreshed (logged as `kept_existing`). Script version 2026.11.14-28
- **FIX** gauntlet_export_log.jsonl — `old_cards` now counts only the cards (without commander/dominion), like `new_cards`; before, the two values differed by 2 for identical decks. Outdated code comment corrected. Log only, no change in export behaviour. Script version 2026.11.14-29
- **NEW** arenagauntlet export — fill-up: if an existing WIN_/LOSS_ entry has the same commander/dominion and the new sighting is incomplete (visible < eds) but shows 1-2 cards the entry lacks, and they fit into the free slots (eds − cards in the entry), they are appended to the entry (`merged_complete` in gauntlet_export_log.jsonl, with `added_cards`/`free_slots`). More new cards than free slots, or 3+ new cards = deck changed, no fill-up (below 80 % the old entry is then kept). Script version 2026.11.14-30
- **CHANGE** arenagauntlet export — commander and dominion of an existing WIN_/LOSS_ entry are now always updated when they differ, whatever the number of seen cards; below 80 % (or fewer cards than the entry) the old cards stay as filler (`updated_cmd_dom_cards_kept` in gauntlet_export_log.jsonl). Script version 2026.11.14-31
- **FIX** arenagauntlet export (-31 regression) — the commander/dominion-only update (old cards kept) also fired for sightings of 80 % or more when the new deck was smaller than the entry (ktoon, DenisB89, Tevrip); it now applies only below 80 %. From 80 % a commander/dominion change replaces the whole entry again. Script version 2026.11.14-32
- **NEW** F → 6 → 2 Forecast calibration — new block "fights with a very extreme forecast": same rule as the suspicious-log filter (3+ turns in a row ≥ 95 % / ≤ 5 %, or turn 9), shows real losses (high) / wins (low) against the number expected from the forecast itself, split by mode, enemy deck complete/partial and deck source (live/gauntlet/none), with stall count. Answers whether the suspicious logs are ordinary chance or a sim bias. The log index now also stores deck source and end reason (cache version 2: the first run re-indexes all logs once, which takes a few minutes). Script version 2026.11.15-33
- **FIX** check_combat_log.py — false alarm "EXTRA/MISSING flag h / perm_max_health" when the same card name stands several times on the board (e.g. a dead card plus two summons of the same name, turn 8/9): the pairing of expected and actual hand-state entries of equal names now also penalizes flags that only the actual entry has, so a poor expected entry no longer takes the richer entry of its twin. Checked against 865 combat logs: only the four reported logs change (18 → 0 findings), all others are identical. The sim itself was never affected.
- **CHANGE** Living Mirrors PVP Challenge marked as LEGACY (event Oct 27 – Nov 24, 2026, completed): table `LIVING_MIRRORS_CHALLENGES` and the priority comments are labelled like the Forever Loyal table and kept as a reference for the rules of upcoming challenges. Detection is unchanged (the table is still only used while the event is active). Script version 2026.11.18-34
- **NEW** Inventory menu: new option 27 'Buy Event Box' (buyStorePromoTokens, item_type 8, one call with box_discount_id). Reads the active box from the store data, buys the still-offered one-time deals 1-5 first and then 'Buy x10' (600 WB, repeatable) until the chosen number of boxes is drawn. The goal is counted in cards (cards per box x boxes minus cards already drawn in the current cycle, surplus carries over): fresh box of 28 = deals (19 cards) + 1x Buy x10 (29 cards), afterwards usually 3x Buy x10 per box. Choose this account or all enabled accounts, number of boxes, WB reserve (default 3000); 1.5 s between purchases, 3 s between accounts, stops at 'please wait'; each purchase prints drawn cards, WB left and box progress; summary table for all accounts (script version 2026.12.17-69)
- **FIX** Resolution Assistant / buyback: a buyback is now only counted as successful if the server really booked it (SP lower, store count lower or owned count higher after re-init); otherwise 'Buyback had no effect' plus the raw response is printed and the build is aborted. The restore loop also aborts when a round plans exactly the same restore as the previous one (previously up to 10 identical rounds). Remaining SP is now the real value instead of an estimate (script version 2026.12.15-68)
- **CHANGE** Best Deck from Import File (25): commander and dominion no longer decide whether a deck can be taken. If the source deck's commander / dominion is not owned at the same level, the account's own ones stay - from its line in the file, or (accounts without a line) the ones currently set in the slot, which are substituted when the deck is set. Such decks are marked ~ and 'own kept' in the plan table; the 'Closest decks' list shows missing cards only (script version 2026.11.21-67)
- **CHANGE** Best Deck from Import File (25): near-miss decks (up to 10 % of the cards missing) are now set WITHOUT the missing cards (e.g. 9 of 10) - the filler card from the account's own deck was removed again. Works for accounts without an own line in the file too. Listed under 'Decks set with missing cards', score marked ~ (script version 2026.11.21-66)
- **CHANGE** Best Deck from Import File (25): (1) the Restore tab (buyback) now counts as available - order per card: inventory, then buyback, then fusion; new column 'buy' and the SP need include the buyback cost. (2) Near-miss decks: when a deck of the ranking is missing up to 10 % of its cards (1 of 10), it is still taken - the free slot is filled with a card of the account's own deck from the file that is not in the deck yet (marked ~ in the table, listed under 'Replaced cards'). (3) For accounts that cannot field a better deck (own deck kept or 'nothing buildable') a list 'Closest decks' names the nearest deck of the ranking and the missing cards (script version 2026.11.21-65)
- **NEW** PLEASE_WAIT.lock: Discord notification - the instance that creates the lock file sends one message to a Discord webhook (account, time, API call, server message, PC name, path of the lock file). The webhook URL is read from discord_webhook.txt next to the script (one line, https://...; lines starting with # are ignored). No file = no message. Best effort: 5 s timeout, errors are ignored, a second instance does not send again (script version 2026.11.21-64)
- **CHANGE** Inventory menu 26 "Unlock All Cards - All Accounts": slower pace to avoid a throttle / soft ban - 1.0 s pause per card (menu 11 stays at 0.15 s) and 3 s pause between accounts; at the first "please wait" from the server the run stops, the account is marked INCOMPLETE and the remaining accounts are listed as NOT RUN in the summary (script version 2026.11.21-63)
- **NEW** Inventory menu 26 "Unlock All Cards - All Accounts": runs the same function as 11 (Unlock All Cards) once for every enabled account (multi-account only) and prints a summary at the end - one line per account (OK / INCOMPLETE / FAILED, cards unlocked, cards that were locked, note) and the total. Option 11 is unchanged (script version 2026.11.21-62)
- **FIX** Best Deck from Import File (25) — the deck is now always set. If the commander / dominion of the deck line is not owned at that exact level (this also happened with the account's own line from the file), the commander / dominion currently set in that slot of the account stays instead (no build, no reset); a dominion-less slot stays dominion-less. The change is shown at the run time and in the summary note (cmd/dom kept: X -> Y). INCOMPLETE only remains when the slot's own commander is not usable either (script version 2026.11.21-61)
- **CHANGE** Best Deck from Import File (25) — costs no longer matter - the minimum-gain question is removed. Every account gets the best-ranked deck it can field (fusions / level-ups with SP included); if that deck cannot be built, the next one in the ranking is tried; a deck is only taken when it scores higher than the account's own. Decks with the account's own commander / dominion kept (not owned at the source level) now take part in the same ranking (marked ~, score = estimate) instead of only being a second choice (script version 2026.11.21-60)
- **CHANGE** Best Deck from Import File (25) — commander and dominion of the source deck are only set when the account owns them at exactly the same level; otherwise the account's own commander / dominion from the file stays (nothing is built or reset for them). Decks with all of the source deck's commander/dominion are preferred (verified score); decks with own commander/dominion kept are only used when there is none and are marked with ~ (score = estimate). New column 'own kept' in the plan table. The Resolution Assistant is blocked for commander/dominion in this mode (account is reported as INCOMPLETE, old deck kept) (script version 2026.11.21-59)
- **NEW** Update Deck from Import File (18) and Best Deck from Import File (25) — summary at the very end of the run: one table with every account (result OK / OK (built) / INCOMPLETE / FAILED, in menu 25 also old score, new score and the account the deck comes from) plus a PROBLEMS list with the reason per account (login failed, commander not resolved, API error, could not build with the missing cards, unresolved card names) (script version 2026.11.21-58)
- **CHANGE** Inventory menu 25 "Best Deck from Import File" — (1) asks for a minimum score gain (Enter=3): a deck that needs fusions/level-ups is only taken when it beats the account's own deck by at least that much, decks without effort are always allowed, and no change is planned when nothing beats the own deck; (2) the preview shows the estimated SP need of the level-ups (from levels.xml) next to the SP the account has, with `!` when it is not enough (script version 2026.11.21-57)
- **NEW** Inventory menu 25 "Best Deck from Import File" (All Accounts) — own function next to 18 "Update Deck from Import File" (unchanged: every account gets its own deck from the file). All decks of the TUO result file are ranked by score; every account gets the best deck it can field (commander + dominion owned, cards owned on any level = level-up with SP, or fusable from recipe ingredients, several steps deep; no SP limit). A preview table (old/new score, source account, fusions, level-ups) must be confirmed with Y before anything is set; the existing resolution assistant then builds the deck. Accounts without a buildable deck keep their own deck from the file (script version 2026.11.21-56)
- **FIX** Guild sync / import cleanup — WIN_/LOSS_ entries were deleted when any GUILD_ entry shared the first `_` segment of the player name (e.g. `WIN_Player_1344213366` removed by `GUILD_Player_9348924185_Mexxx`); the fallback now compares the full player name without the guild suffix (also for the duplicate-GUILD_ cleanup of the import merge) (script version 2026.11.21-55)
- **FIX** arenagauntlet export — the guild of an enemy is now written into the key of an existing WIN_/LOSS_ entry in every path (kept / merged / commander+dominion update), not only when the whole entry is replaced (e.g. `WIN_Tomeks72` -> `WIN_Tomeks72_RelentlessOnes`); the entry lookup matches the exact name or `name_guild` instead of any key starting with the name (script version 2026.11.21-55)
- **CHANGE** Play Highest Mission (direct menu, All Accounts, fallback of the quest phase) — pause between mission runs raised from 2 s to 10 s (default of `play_highest_mission_loop(delay=10.0)`), against server throttle / PLEASE_WAIT lock (script version 2026.11.21-54)
- **FIX** D→28 / D→29 Quest Mission phase — the 10 s pause (-52) did not apply when no quest mission is active and the phase falls back to the highest mission (`play_highest_mission_loop`, fixed 2 s pause between runs, 4 runs in a row → server throttle / PLEASE_WAIT lock): the loop has a new parameter `delay` (default 2.0 s), the fallback now passes the 10 s on; the direct menu entries keep 2 s (script version 2026.11.21-53)
- **CHANGE** D→28 / D→29 Quest Mission phase — 10 second pause after each mission run (`play_first_quest_mission_loop(delay=10)`); all other callers keep the 0.5 s default (script version 2026.11.21-52)
- **CHANGE** B → 21 / B → 22 Fuse All Maxed Cards — Gilian Shardkeeper (Vindicator Reactor + 2× Gil's Shard) is now built too: the Reactor rule excluded every fusion result that uses a Vindicator Reactor; new allow list `FUSION_AUTO_ALLOW_RESULTS` with its own step (builds as long as all ingredients are free; Vindicator Reactor stays protected for all other recipes) (script version 2026.11.21-51)
- **NEW** F → 1 Update XML Files — `campaigns_f22.xml` added to the download list (script version 2026.11.21-50)
- **FIX** F→6 Suspicious combat logs — (1) 'actual cards played' / KNOWN-DECK MISMATCH: for GW logs from script 2026.11.21-35 on, the enemy commander/dominion is now fixed to UID 50/51; before, in the last logged turn (own field empty) the layout detection failed and the own dominion (e.g. Alpha Replicant, UID 151) was listed as an enemy card. (2) Turns with an incomplete enemy deck (`enemy_deck_known` known < of, e.g. 1 of 10 cards, no live fetch / no gauntlet entry) are no longer rated (the sim played against a nearly empty deck, so 100 % is meaningless); battles without any rateable turn are skipped and counted in the line 'N battle(s) not rated' (script version 2026.11.21-49)
- **CHANGE** Multi-Account Arena (F→19 / menu 39) — the target-mode prompt (Default / Focus unknown) was removed; the arena always uses 'Focus on unknown decks' like F→28 (script version 2026.11.21-48)
- **CHANGE** Multi-Account Arena (F→19 / menu 39) aligned with the arena phase of F→28 — (1) the Loyal Challenge deck is no longer swapped before `live_sim_battle`; it is applied, verified (session aborts if verification fails) and restored inside `live_sim_battle` right before the first battle, (2) the challenge progress check/analysis is now active (`challenge_step`/`challenge_card_data`/`challenge_table` are passed), (3) stamina = 0 -> arena skipped without any deck swap, (4) failed login (`initialize` returned False) -> account skipped with 'Login failed'. Kept as before: target-mode prompt (Default / Focus unknown), network retry, PleaseWait skip, final summary. Brawl / Guild War branches unchanged (script version 2026.11.21-47)
- **NEW** 'Only build up blacklist' option for Play Highest Mission – All Accounts (menu 32) — after the account range a question `Only build up blacklist? [y]` is asked. Mode y: no deck change (neither switch to slot 6 nor restore), no fallback mission M142, no per-run failure cap; every non-★★★ mission (highest first) is started once per run: it starts fine -> played once (energy is used) and remembered in `mission_probe_ok` of settings_N.json so the next run continues with the rest; it fails -> usual rule (4 attempts 10 s apart, server health check, blacklisted after 3 failed runs on a healthy server) and the run goes on with the next mission. Ends when all missions are tested or the energy is used up. 'Clear Mission Blacklist' (menu 16) also resets `mission_probe_ok` (script version 2026.11.21-46)
- **FIX** Shared lock did not trigger — the server answers a throttled `init` / `startMission` with a bare `result=False` (no 'please wait' text), so `PLEASE_WAIT.lock` was never created and the multi-account loop kept running through all accounts. The lock is now also created when `init` returns no `user_data` for 3 different accounts in a row (reset by any successful init) and when a failed mission is followed by a failed health check (`MissionServerUnhealthy`) (script version 2026.11.21-45)
- **CHANGE** Mission failure cap per run — after 3 failed missions (server healthy) in one 'Play Highest Mission' run of an account, no further candidates are tried; the remaining energy is played on the fallback mission (M142). Value fixed in the script (`_MISSION_MAX_FAILS_PER_RUN = 3`), not a setting; protects Brawl/Arena energy of the other accounts from waiting for hours on dead missions (script version 2026.11.21-44)
- **CHANGE** Mission retry wait — the wait between the 4 `startMission` attempts is a fixed 10 s now (was 10/30/60 s + jitter); blacklisting still needs 3 failed runs on a healthy server (script version 2026.11.21-43)
- **NEW** Shared 'please wait' lock — when any instance gets the server's 'please wait a moment' response it creates `PLEASE_WAIT.lock` next to the script (JSON: time, account, API call, server message; created atomically, first instance wins). Every API call of every instance checks for this file first: while it exists no request is sent, the instance shows who set it and when, waits for ENTER and ends. The file must be deleted manually when the limit is over. Note: in worker threads the exit ends only that thread (script version 2026.11.21-42)
- **CHANGE** Init failure diagnostics — when `init` has no `user_data` the console and `api_errors.log` now show what the server really answered (`result`/`message`/`error`/`error_code`/keys, or 'empty response'), and the account selection waits for ENTER instead of closing at once, so a throttling or temporary ban message can be read (script version 2026.11.21-41)
- **FIX** Mission blacklist during server problems — `startMission` was retried 3x at 2 s intervals (the server throttles that) and then the mission was blacklisted for good, whatever the reason; during the server overload of 2026-11-21 ~150 playable missions of 3 accounts were blacklisted within 5 minutes. Now: 4 attempts with growing waits (10 s / 30 s / 60 s + jitter); after the last failure a health check (`init` with `user_data`) runs — if the server is not healthy the mission is NOT blacklisted and the account's session stops (`MissionServerUnhealthy`); on a healthy server the mission is skipped for this run and only blacklisted after 3 failed runs (counter `mission_fail_counts` in settings_N.json, reset on success; `MissionSkipped` / `MissionBlacklisted` log entries now include the server's error text). Script version 2026.11.21-40
- **FIX** Multi-account summary (Brawl / Guild War) showed invented results — `stats` was not reset per account, so an account skipped with `skip_guildwar` / `skip_brawl` (or one that returned nothing) was added to the summary again with the stats of the previous account. `stats` is reset to None for every account now (script version 2026.11.21-39)
- **FIX** Guild War card map frozen — `_gw_card_map` was only built when it did not exist yet (`vars()` guard), so it kept the card map of the first turn of the first GW battle for all later turns AND battles of the session: enemy uid 1, enemy dominion/forts (uid 51-53) and the own forts of an old battle were sent to the sim, newly revealed enemy cards never appeared in `enemy:field` / `enemy:hand-state`. The map is rebuilt from the current battle data every turn now (script version 2026.11.21-38). `check_combat_log.py`: GW logs from -35 on are checked with the verified layout (own 150/151/101-110/152+, enemy 50/51/1-10/52+; same as Brawl), and ENEMY:PLAYED uses the enemy hand 1-10 for GW
- **FIX** Summon source (`summon_src`) — summons made in the `upkeep` phase (e.g. Death Temple -> Kozel the Deathless) were not recorded as summoned by that card, so the unit lost its `summon_src` hint in hand-state. All phases (actions, upkeep, begin, end) are scanned now (script version 2026.11.21-37). `check_combat_log.py`: a script-summed `berserk_attack` is no longer assigned to the wrong card of two same-named twins (false 'MISSING flag')
- **FIX** Guild War enemy deck — the live deck fetch (`_fetch_enemy_deck_live`) was never called in the Guild War flow, only the name-only cache lookup in arenagauntlet.txt. GW now follows the Brawl order: live fetch (guild from the cache hit) -> last known cache deck -> partial deck built per round. The combat log now records `enemy_guild`, `enemy_deck_source`, `enemy_deck_live_status` and `enemy_deck_gauntlet` for GW (script version 2026.11.21-36)
- **FIX** Guild War live sim — commander/dominion UIDs were crossed: when we are the defender (own hand 101-110) the own commander/dominion are 150/151 and the enemy's are 50/51, but the state ranges used the arena layout (own 50/51). The sim therefore received the enemy dominion (and the damage dealt to it) on our side and our dominion on the enemy side, which made the forecast wrong (e.g. 100 % while our own dominion was being destroyed). Also fixed: own/enemy summon UID ranges (own summons follow our forts at 154+, enemy summons 54+), the commander/dominion UIDs excluded from the partial-deck list, and the real enemy dominion (uid 51) is now taken from the board for the sim deck (it was never applied before because the commander is not in `card_map` in GW). Attacker layout (own = 1-10) unchanged, not verified (script version 2026.11.21-35)
- **FIX** check_combat_log.py — false alarm "BGE: log bge 'X' vs cmd effect 'Furiosity'" in every GW turn: the check compared the logged own BGE only with the global `effect`, but GW passes the own BGE as `yeffect` (enemy BGE as `eeffect`, global BGE as `effect`). The log `bge` is now accepted if it matches any of the three slots. Checker only, no change to the sim command (checker update, no script version change)
- **FIX** Live sim (enemy commander) — a cached arena/gauntlet deck can be outdated (e.g. a guildless player who rebuilt his deck within the 7-day retention; seen: cached commander Cain the Warden, enemy really played Sir Alaric the Swift, the sim used the wrong commander for 7 turns). The enemy commander and dominion (Alpha) slot are visible on the board from turn 1, so the sim now uses the real ones instead of the cached ones (the cached cards stay as filler). Console warning plus new log field `enemy_commander_replaced` ({cached, real, cached_alpha, real_alpha}) and a line in the log report. Script version 2026.11.14-24
- **FIX** Raid (B > 28 and Play Raid) — the raid deck (slot 5) was only switched back at the end of a normal raid session. The early exits (getRaidInfo failed, no active raid, no battle energy, ESC) returned without restoring, so such accounts stayed on slot 5 and the following arena/mission session restored "slot 5" as its previous deck. The previous slot is now restored on every exit. Same fix for the highest-mission loop (slot 6) when there is no energy.
- **CHANGE** Combat log field snapshot — removed redundant fields (`barrier`, `attack_boost`, `corrosion`, `flurry_countdown`, `max_hp`, `hp_pct`); logs now contain only `uid`, `card_id`, `name`, `hp`
- **ADD** `MASTER_ARENA_CHALLENGES` and `CUTLASS_CHALLENGES` tables defined (deck rules TBD)

### v5.4 — August 2026

- **NEW** Forever Loyal PVP Challenge system — fully automated deck management for all Loyal Challenge steps across all multi-account arena pipelines (F→15/18/19/20)
- **NEW** Forever Loyal PVP Challenge Overview (F→24) — progress table with stagnation detection
- **NEW** Suspicious loss filter (`check_suspicious_losses.py`) — scans combat logs for TUO ≥99.5% win predictions that resulted in LOSS; auto-copies to `combatlog/suspicious/`
- **NEW** Combat log validator (`check_combat_log.py`) — validates `api_card_states` vs `hand-state` string per turn
- **FIX** Loyal Challenge — deck restore guaranteed via `try/finally` in all pipeline variants
- **FIX** Loyal Challenge — early `return None, None` before any deck modification when required card unavailable
- **FIX** Loyal Challenge — deck padded to 10 cards before challenge card replacement
- **FIX** Non-interactive mode — `build_card` prompt auto-confirms when no terminal attached
- **FIX** sim.cpp — 8 evolved skill pairs; `siege_evolved_into_mortar`/`siege_evolved_into_besiege` both handled

### v4.9 — May 2026

- **FIX** Sync All Guild Decks — WIN_/LOSS_ cleanup after sync; guild-switch duplicate removal
- **FIX** Active Events — `faction_war_event_info` list handling
- **NEW** Active Events — Placement Brawl dedicated display
- **FIX** Claim Event Rewards — Guild War endpoint corrected to `claimFactionWarRewards`
- **FIX** Guild War Summary — multiple NameErrors resolved

### v4.8 — May 2026

- **FIX** Card state replace semantics (`_update_field_state`)
- **FIX** Field-value merge before sim call
- **NEW** Combat log for Arena in F→19 and F→20
- **NEW** sim.cpp — 8 evolved skill pairs
- **NEW** XML Download — `achievements.xml` and `items.xml` added
- **FIX** `mimic_skill` added to `SKIP_FLAGS`

### v4.7 — May 2026

- **FIX** Sync All Guild Decks — combined defense+attack in single pass (API calls halved)
- **FIX** Build Brawl Gauntlet — attack auto-built at end of every defense run
- **FIX** Menu restructuring — sequential numbering; no gaps
- **NEW** Scan Combat Logs for Unknown sim.cpp Flags (F→5)
- **FIX** sim.cpp — 12 new API flag mappings

### v4.6 — April 2026

*(see full docx changelog)*

### v4.0–v4.5 — April–May 2026

Multi-account pipelines, Energy Tracker, Guild War Stats Tracker, Brawl Gauntlet overhaul, Resolution Assistant, Gold→SP workflow, 6-category menu.

### v3.0 — April 2026

Unlock Commander, Play First Quest Mission – All Accounts, Arena own-guild filter.

### v2.0–v2.9 — February–March 2026

Guild War Stats Tracker, Guild War Summary, Live Sim Guild War, Build Brawl Gauntlet smart polling engine, Resolution Assistant overhaul, 6-category menu structure (A–F).

---

*TyrantAPICommander — October 2026 — v6.0*
