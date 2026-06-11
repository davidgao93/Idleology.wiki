# Slayer Tasks

The **Slayer** system is a task-based progression and combat enhancement layer. Complete assigned hunts to gain XP, points, and rare materials, then use those materials to upgrade powerful **Emblems** that grant permanent combat passives.

Access it with `/slayer`.

## Profile & Basics

Your Slayer profile tracks:
- **Level & XP**: Progresses independently. Higher levels unlock more emblem slots and better boss tasks.
- **Points**: Currency for skipping tasks (15 points to skip current task).
- **Materials**: Violent Essence and Imbued Hearts (used for emblem upgrades).
- **Active Task**: Current hunt target (species + quantity, or a boss task).

Slayer tasks tick automatically during normal combat when you have an active task. Kills of the assigned species (or specific boss) count toward progress.

## Tasks

### Normal Tasks
- Assigned by the Slayer Master.
- Target a monster **species** (pulled from the monster pool in a level-appropriate bracket).
- Quantity scales with the species' frequency in the bracket (typically 5–50).
- On completion: XP (800 per required kill + bonuses), Slayer Points (1 per required kill), and a chance at Violent Essence / Imbued Hearts (chance scales with monster level).

### Boss Tasks
Unlocked progressively by your character level:
- Aphrodite (Level 20+)
- Lucifer (Level 30+)
- Gemini (Level 40+)
- NEET (Level 50+)

These are high-value hunts against Uber-tier bosses. They award significantly more XP (5,000 per kill + 20,000 completion bonus) and help with emblem materials and endgame progression.

You can only have one active task at a time. Completing or skipping clears it so you can request a new one.

## Emblems

Emblems are your main source of Slayer power. You have up to **5 slots** (unlocked every 20 Slayer levels, max 5 at level 80+).

Each slot holds one emblem with:
- A **type** (passive effect)
- A **tier** (1–5, higher = stronger)

### Available Passive Types

| Type                    | Effect (per tier)                                      |
|-------------------------|-------------------------------------------------------|
| Slayer Target Damage    | +5% damage vs your assigned slayer species            |
| Boss Damage             | +5% damage vs bosses                                  |
| Normal Monster Damage   | +2% damage vs normal monsters                         |
| Gold Find               | +3% gold from combat                                  |
| XP Find                 | +3% XP from combat                                    |
| Slayer Target Defense   | +2% defence vs assigned slayer species                |
| Critical Hit Damage     | +5% crit damage multiplier                            |
| Accuracy                | +2 flat accuracy roll                                 |
| Double Task Progress    | 5% chance for a task kill to count twice              |
| Slayer Material Drops   | +5% chance for extra Violent Essence / Imbued Hearts  |
| Corrupted Attunement    | +0.2% corrupted monster spawn chance                  |

Emblems are equipped in the Manage Emblem interface and apply automatically in combat.

## Materials & Upgrades

**Violent Essence** and **Imbued Hearts** drop from completing slayer tasks (higher-level monsters = better chances).

These are used exclusively to **upgrade emblems**:
- Each upgrade attempt has a success chance that decreases with current tier (80% at T1 → 20% at T4).
- Success raises the tier by 1.
- Failure has a chance to downgrade the tier (risk increases with tier).

Upgrades are rolled from the emblem management screen. Higher-tier emblems are significantly stronger, especially the damage and drop-rate passives.

## Leveling

Slayer levels are gained purely through task completion XP. The XP curve is steep at higher levels.

Benefits:
- More emblem slots (1 at L1–9, 2 at L10, 3 at L20, 4 at L50, 5 at L80+).
- Access to higher boss tasks.
- Bragging rights and leaderboard position.

## Tips

- Always have an active task — free passive progress while doing normal combat.
- Prioritize boss tasks when available; they give massive XP and help with Uber content.
- Don't hoard points — skipping a bad task (e.g., a low-value species when you need materials) is often worth 15 points.
- Focus emblem upgrades on high-impact passives first (Slayer Damage, Boss Damage, Double Progress, Material Drops).
- The "Double Task Progress" and "Slayer Material Drops" passives create strong feedback loops for faster leveling and more upgrades.
- Corrupted Attunement is a long-term play for more corrupted encounters (which tie into Consume/Hematurgy and other endgame systems).
- Slayer synergizes heavily with combat passives, gear choices, and endgame bosses.

## Related Systems

- [[Combat System|Combat System]] — Where tasks progress and emblem passives shine.
- [[Uber Bosses|Uber Bosses]] — Boss tasks are direct preparation for pinnacle content.
- [[Quests|Quests]] — Slayer task completions can tick certain quest contracts.
- [[Modifiers|Modifiers]] & [[Passives|Passives]] — Emblem effects are another layer of combat customization.
- [[Gathering|Gathering]] & [[Settlement|Settlement]] — Indirect ties via materials and economy.

Slayer is a steady, combat-native progression path that rewards consistent play and smart emblem investment.

---

**Hunt. Upgrade. Dominate.**

*Last updated: May 2026* (sourced from `cogs/slayer.py`, `core/slayer/mechanics.py`, `core/slayer/views.py`, `database/repositories/slayer.py`, CLAUDE.md notes, and cross-referenced combat/quest/uber systems)