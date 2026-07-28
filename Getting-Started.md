# Getting Started with Idleology

Welcome to **Idleology** — a deep, text-based idle RPG played entirely inside Discord.

Build your character, gear up with powerful equipment, master combat, and push into challenging endgame systems like the Ascent and Codex. Everything happens through clean slash commands and interactive menus.

## How to Begin

### 1. Register Your Character
Use the command:
```
/register <your name>
```

This creates your adventurer profile. You only need to do this once.

### 2. Check Your Profile
- `/card` — View your profile card (quick overview)
- `/stats` — See detailed statistics
- `/inventory` — Check what you're carrying

### 3. Start Fighting
The core activity in Idleology is **combat**.

Use:
```
/combat
```

Combat uses a **stamina system**:
- You have up to **10 stamina**.
- If you have stamina remaining, fights happen **immediately** (consuming 1 stamina).
- When stamina hits 0, a fixed **10-minute cooldown** applies.
- Stamina regenerates over time. Extra sources:
  - **War Camp** in your Settlement
  - **Speedster** (boots or Soul Stone) — chance on normal combat victory to gain +1 stamina (capped at 10)

Each fight gives you XP, gold, and a chance at equipment drops (plus potential monster parts, essences, etc.).

> [!TIP]
> Combat is the fastest way to level up early on. Manage your stamina and use `/cooldowns` to track timers. Speedster is excellent QoL for frequent fighters — it refunds stamina as you win fights rather than shortening the out-of-stamina cooldown.

## The Core Gameplay Loop

Most players follow this rhythm:

1. **Fight monsters** with `/combat` (stamina-based or 10-min cooldown when out of stamina)
2. **Gear up** using the equipment commands
3. **Upgrade your gear** (forge, refine, temper, add essences, etc.)
4. **Level your skills** (Mining, Fishing, Woodcutting, Alchemy, Slayer)
5. **Manage Companions & Partners** for bonuses
6. **Rest & recover** when needed (`/rest`)
7. **Claim daily rewards** with `/checkin`

As you level up, more systems unlock (Uber at 70, Apex at 90, Ascent/Codex at 100, etc.). Stamina and cooldown management become key.

## Essential Commands

Here are the most important commands grouped by category:

### Character
| Command       | Description                          |
|---------------|--------------------------------------|
| `/register`   | Create your character                |
| `/card`       | View your profile card               |
| `/stats`      | Detailed statistics                  |
| `/inventory`  | View your items                      |
| `/cooldowns`  | Check all your timers                |
| `/passives`   | Allocate passive points              |

### Combat & Progression
| Command     | Description                              |
|-------------|------------------------------------------|
| `/combat`   | Fight monsters (stamina or 10-min CD)    |
| `/ascent`   | Challenge the Tower of Ascension (Lvl 100+) |
| `/codex`    | Enter the Codex (wave survival, Lvl 100+) |
| `/uber`     | Fight Uber bosses                        |
| `/maw`      | Challenge the weekly world boss          |

### Equipment
| Command       | Description                     |
|---------------|---------------------------------|
| `/gear`       | Unified gear management         |
| `/weapons`    | Manage your weapons             |
| `/armor`      | Manage your armor               |
| `/accessory`  | Manage accessories              |
| `/gloves`     | Manage gloves                   |
| `/boots`      | Manage boots                    |
| `/helmet`     | Manage helmets                  |

### Companions & Partners
| Command       | Description                          |
|---------------|--------------------------------------|
| `/companions` | Manage your companion roster         |
| `/partner`    | Recruit and manage partners (gacha)  |

### Skills & Activities
| Command        | Description                          |
|----------------|--------------------------------------|
| `/mining`      | Check ores and upgrade pickaxe       |
| `/delve`       | Mining mini-game                     |
| `/fishing`     | Check fish and upgrade rod           |
| `/fish`        | Fishing mini-game                    |
| `/woodcutting` | Check logs and upgrade axe           |
| `/chop`        | Woodcutting mini-game                |
| `/slayer`      | Manage slayer tasks and emblems      |
| `/alchemy`     | Manage alchemy and potion passives   |

### Social & Economy
| Command        | Description                     |
|----------------|---------------------------------|
| `/shop`        | Buy potions                     |
| `/settlement`  | Manage your settlement          |
| `/checkin`     | Claim daily rewards             |
| `/rest`        | Heal at the tavern              |
| `/leaderboard` | View top players                |
| `/curios`      | Open curios and puzzle boxes    |

### Other Useful Commands
- `/help` — Full categorized command list
- `/mod_details` — View detailed information about **weapon/armor/accessory passives**, **monster modifiers**, **Codex tomes**, and more (highly recommended!)
- `/getstarted` — Quick in-game tips (this page expands on it)

## Early Progression Tips

- **Focus on combat** early — it's your main source of XP and gear. Manage stamina to fight frequently.
- **Don't ignore gear upgrades** — even small improvements to your weapon and armor make a big difference.
- **Use `/rest`** when your HP is low instead of wasting potions.
- **Claim `/checkin`** every day for free resources.
- **Experiment with companions** — they provide strong passive bonuses.
- Save your gold early on. Good gear and upgrades are expensive.
- At **level 25** the [[Inner Sanctum|Inner Sanctum]] opens; **level 70** Uber; **level 90** Apex; **level 100** brings Ascent, Rite keys, and the [[Rite of Convergence|Rite of Convergence]].

## Where to Go Next

- Learn how **Combat** actually works → [[Combat System]]
- Understand **Equipment & Upgrades** (the heart of progression) → [[Equipment and Upgrades]]
- Discover **Companions and Partners** → [[Companions and Partners]]
- Explore endgame systems once you hit level 100

## Need Help?

- Use `/help` in Discord for the full command list.
- Use `/mod_details` to learn exactly what different passives and modifiers do.
- Check the other pages in this wiki as we expand them.

---

**It's all in the mind.**

*Last updated: 2026-07-28 (Speedster stamina refund; fixed 10-min combat cooldown)*