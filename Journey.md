# Journey (Progression Milestones)

The **Journey** system provides one-time rewards for reaching key character levels. These milestones celebrate your progress and unlock new systems, commands, and powerful starting resources.

Access with `/journey`. The interface lets you browse all milestones, see which are ready to claim, and collect your rewards.

## How It Works

- Milestones are tied to your overall character level.
- Each milestone can be claimed **only once**, once you have reached the required level.
- Rewards are granted immediately upon claiming (items go to your inventory, currencies are added, etc.).
- The view shows a selector to browse milestones, with color-coded status:
  - **Green** — Already claimed.
  - **Gold** — Ready to claim (you meet the level requirement).
  - **Grey** — Locked (reach the required level first).
- A "Claim Rewards" button collects all currently pending milestones at once.

Your current level is always shown in the footer of the embeds.

## Milestones

| Level | Title                  | Reward                                      | Systems Unlocked                          | New Commands                  |
|-------|------------------------|---------------------------------------------|-------------------------------------------|-------------------------------|
| 1     | The Beginning         | Adventurer's Blade (starter weapon) + 20 Potions | Combat, Gathering, Daily Quests, Slayer, Tavern Gambling, Equipment | /combat, /gather, /fish, /chop, /gamble, /gear, /weapons, /armor, /quests |
| 10    | New Connections       | 10 Guild Tickets                            | Partner Guild, Trade, Settlement          | /partner, /trade, /settlement |
| 20    | The Infinite Maw      | 3 Curios + 50,000 Gold                      | Maw of Infinity, Uber Bosses (Aphrodite)  | /maw, /uber                   |
| 30    | Essence & Alchemy     | 3 Essences of Power + 100,000 Gold          | Calcified Monsters, Alchemy, Lucifer Gate | /consume, /gear, /alchemy     |
| 40    | Bonds & Balance       | 3 Random Boss Keys + 150,000 Gold           | Companion System, Gemini Gate             | /companions                   |
| 50    | Blood and Void        | 1 Void Key + 200,000 Gold                   | Hematurgy, NEET Gate, Voidforge           | /hematurgy                    |
| 60    | Elemental Forces      | 1 Capricious Carp + 1 Sparkling Sprig + 1 Blessed Bismuth | Elemental of Elements encounter       | /gather, /fish, /chop         |
| 70    | Veteran's Cache       | 500,000 Gold + 2–4 Random Runes             | —                                         | —                             |
| 80    | The Codex             | 1 Antique Tome                              | Codex (wave survival)                     | /codex                        |
| 90    | The Edge of Everything| 500,000 Gold                                | Apex Hunts, Soul System                   | /apex, /soul                  |
| 100   | Pinnacle              | 1 Pinnacle Key                              | Corrupted Monsters, Ascent Mode, Evelynn Gate | /ascent                    |

## Claiming Rewards

1. Reach the required level through normal play (combat, quests, etc.).
2. Open `/journey`.
3. Use the selector to review a specific milestone (or start at the highest available).
4. Press **Claim Rewards** when any are ready. All pending milestones are granted in one go.
5. A summary embed lists exactly what you received.

Rewards are permanent and cannot be claimed again on the same character.

## Tips

- Check `/journey` regularly after big level-ups — many milestones unlock entire new gameplay loops (e.g., Settlement at 10, Codex at 80, Apex at 90).
- Early milestones are especially valuable for new players (starter gear, tickets, curios, keys).
- Later milestones focus on high-value endgame currencies (tomes, pinnacle keys, elemental materials).
- The systems unlocked column is a great quick reference for what becomes available at each tier.
- Rewards like the starter weapon and initial potions are given automatically at level 1, so you have something to start with even on a fresh character.

Journey is a "set it and forget it" progression tracker that rewards consistent play with both immediate power and long-term access to the game's deeper systems.

---

**Every level is a step on the path.**

*Last updated: May 2026* (sourced from `cogs/journey.py`, `core/journey/rewards.py`, `core/journey/views.py`, `database/repositories/journey.py`, and CLAUDE.md notes)