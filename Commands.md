# Commands Reference

All gameplay in **Idleology** is driven by Discord **slash commands** (`/command`). Most systems use rich interactive views with buttons, selects, and pagination.

Use the in-game `/help` command at any time for the latest categorized list. This wiki page expands on it with context, unlock requirements, and cross-links.

## Essential Utility Commands

| Command          | Description                                                                 |
|------------------|-----------------------------------------------------------------------------|
| `/help`          | Full categorized command list (the source of truth inside Discord)          |
| `/mod_details`   | **Highly recommended.** Detailed info on monster modifiers, weapon/armor/accessory/glove/boot/helmet passives, companion passives & mastery, slayer emblems & tree, codex tomes, essences, partner skills, paradise jewels, and hematurgy passives. |
| `/getstarted`    | Quick in-game onboarding tips (complements this wiki)                       |
| `/cooldowns`     | View all your active timers (combat, gathering, etc.)                       |
| `/card`          | Quick profile card                                                          |
| `/stats`         | Detailed character statistics                                               |
| `/sheet`         | Full character sheet                                                        |
| `/journey`       | View level milestone rewards and claim one-time progression bonuses         |
| `/redeem_code`   | Redeem an admin-issued code for currencies, runes, keys, curios, etc.       | Ephemeral result |

## Character & Progression

| Command            | Description                                      | Notes / Unlock      |
|--------------------|--------------------------------------------------|---------------------|
| `/register`        | Create your adventurer profile                   | One-time only       |
| `/unregister`      | Permanently delete your character                | Use with caution    |
| `/passives`        | Allocate passive points                          | —                   |
| `/allocate_stats`  | Spend stat points (if available)                 | —                   |
| `/leaderboard`     | Server hiscores                                  | —                   |
| `/ideology`        | View server ideologies                           | —                   |
| `/propagate`       | Spread your ideology                             | —                   |
| `/prestige`        | Prestige hub: cosmetics, titles, flairs, avatars, monuments | Endgame cosmetic system |
| `/hallofirsts`     | Bot-wide firsts hall (who claimed each legend)   | Read-only           |

## Combat & Endgame

| Command     | Description                                      | Unlock          |
|-------------|--------------------------------------------------|-----------------|
| `/combat`   | Core turn-based monster fights (every ~10 min)   | —               |
| `/inner_sanctum` | Permanent combat mastery tree (Vice / Recovery / Deicide) | Level 25+ |
| `/ascent`   | Tower of Ascension (endless floors + permanent bonuses) | Level 100+ |
| `/codex`    | Wave-based challenge with chapters, boons, and tomes | Level 80+ (Antique Tome) |
| `/uber`     | Challenge Uber bosses for engrams and rare materials | Level 70+      |
| `/maw`      | Weekly world boss (Maw of Infinity)              | —               |
| `/apex`     | Apex Hunt lobby (dangerous zones, soul stones, imprints) | Level 90+ |
| `/soul`     | Direct access to your Soul Stone (Apex imprints) | Level 90+      |
| `/rite`     | The Rite of Convergence — ultimate endgame raid (5 keys) | Level 100+ (keys) |
| `/duel`     | PvP gold duel against another player             | —               |
| `/dojo`     | Risk-free training dummy for build testing and DPS | —            |

## Equipment & Inventory

| Command       | Description                                      |
|---------------|--------------------------------------------------|
| `/inventory`  | Full inventory (list view + mass discard)        |
| `/gear`       | Unified tabbed view of all gear slots (6 equipment + Artefact) |
| `/weapons`    | Manage weapons (forge, refine, voidforge, engrams) |
| `/armor`      | Manage armor (temper, reinforce, imbue, engrams) |
| `/accessory`  | Manage accessories (potential, void engrams)     |
| `/gloves`     | Manage gloves                                    |
| `/boots`      | Manage boots                                     |
| `/helmets`    | Manage helmets (note plural in command)          |
| `/essences`   | View and manage stored essences (including corrupted) |

**Tip:** Most upgrades happen from the item detail screen inside `/inventory` or `/gear`.

## Skills & Activities

| Command        | Description                                      | Notes                     |
|----------------|--------------------------------------------------|---------------------------|
| `/skills`      | Overview of Mining / Fishing / Woodcutting levels and tool upgrades | — |
| `/mining`      | Mining skill dashboard                           | Passive + active gather   |
| `/delve`       | Paid mining expedition mini-game (procedural layers) | — |
| `/fishing`     | Fishing skill dashboard                          | —                         |
| `/fish`        | Active fishing mini-game                         | —                         |
| `/woodcutting` | Woodcutting skill dashboard                      | —                         |
| `/chop`        | Active woodcutting mini-game                     | —                         |
| `/slayer`      | Slayer tasks, emblems, and Mastery Tree          | —                         |
| `/alchemy`     | Alchemy transmutation and potion passives        | —                         |
| `/consume`     | Equip monster parts for permanent Max HP         | —                         |
| `/hematurgy`   | Manage powerful blood-based passives             | Level 50+ (requires Hatchery) |
| `/hatchery`    | Incubate eggs into monsters / ideology workers   | Level 50+ (requires Hatchery building) |
| `/paradise`    | Jewel of Paradise — active combat skill jewels and passives | Endgame |
| `/companions`  | Manage combat companions (passives, active slots, Mastery tree, Ranch cookies) | Level 40+ |

## Social, Economy & Settlement

| Command        | Description                                      |
|----------------|--------------------------------------------------|
| `/settlement`  | Manage your ideology's settlement (buildings, workers, projects, Black Market, research, plots) |
| `/resources`   | View your refined gathering materials + settlement resources |
| `/shop`        | Buy potions and basic supplies                   |
| `/checkin`     | Claim daily rewards                              |
| `/rest`        | Heal at the tavern (cheaper than potions)        |
| `/curios`      | Open curios and puzzle boxes for random rewards  |
| `/redeem_code` | Redeem admin-issued codes for bundles of currencies/runes/keys/etc. | Ephemeral confirmation |
| `/trade`       | Send gold or items to another player             |
| `/nether`      | Nether Market — buy/sell curiosities, browse & plunder targets, mastery tree |
| `/gamble`      | Casino minigames in the tavern                   |
| `/poe`         | Path of Exile trivia game (fun)                  |

## Owner / Admin Commands

These are restricted (owner-only or server setup):

- `/setup_events` — Configure random events channel
- Prefix command `&create_code CODE {json rewards} [--admin] [--max N]` (owner) — generate redeemable codes
- Various `/sync`, `/reload`, `/debug`, etc. (owner cog)

## Special & Highly Recommended

- **`/mod_details <category>`** — The single best command for understanding *why* things happen in combat and progression. Categories include:
  - `monster`, `weapon`, `armor`, `accessory`, `glove`, `boot`, `helmet`
  - `companion`, `partner`, `slayer`, `codex`, `essence`
  - `paradise`, `hematurgy`

Use it constantly while learning gear, planning builds, or pushing endgame.

## Command Tips

- Almost every command opens an interactive view — explore the buttons!
- Many systems have **maxx / auto** buttons for repetitive actions once you have resources.
- Cooldowns are per-command and shown clearly with `/cooldowns`.
- Level gates exist for Inner Sanctum (25/75), Ascent (100), Codex (~80), Apex (90), Uber (70), Hematurgy/Hatchery (50), Rite keys (100+), etc.
- Use `/rest` liberally early on instead of burning potions.

## Where to Go Next

- New player? Start with [[Getting Started|Getting Started]]
- Core loop: [[Combat System|Combat System]] and [[Equipment & Upgrades|Equipment & Upgrades]]
- Deep systems: [[Companions and Partners|Companions and Partners]], [[Consume|Consume]], [[Paradise|Paradise]], [[Inner Sanctum|Inner Sanctum]]
- Endgame: [[Ascent|Ascent]], [[Codex|Codex]], [[Uber Bosses|Uber Bosses]], [[Maw|Maw]], [[Rite of Convergence|Rite of Convergence]]

---

**The full command surface lives in Discord — use `/help` and `/mod_details` in-game for the most up-to-date details.**

*Last updated: 2026-07-16* (Inner Sanctum, Rite of Convergence, Hall of Firsts)