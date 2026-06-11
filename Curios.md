# Curios & Puzzle Boxes

**Curios** and **Curio Puzzle Boxes** are loot containers earned from combat, weekly events, quests, and other high-value activities. They provide a steady stream of resources, runes, keys, and rare endgame materials.

Access with `/curios` (only works if you have at least one Curio or Puzzle Box in your inventory).

## Regular Curios

Curios are the more common variant. Opening one (or multiples) rolls from a weighted drop table:

| Reward Category          | Weight | Details |
|--------------------------|--------|---------|
| Boss Key                 | 22     | Random boss key (Dragon, Angel, Soul Core, Void Fragment, or Balance Fragment) |
| Gold (various tiers)     | 58     | 50k / 100k / 250k / 500k gold |
| Runes                    | 14     | Refinement, Potential, Shattering, or Imbuing runes (1 each) |
| Essence                  | 2      | Random normal or corrupted essence |
| Guild Ticket             | 2      | 1 ticket for the Partner Guild |
| Settler Material         | 1      | Random Magma Core, Life Root, or Spirit Shard |
| Pinnacle Key / Antique Tome / Elemental Key | 0.5 each | High-value endgame items (rare) |

You can open 1, 10, or all at once. Results are summarized in a loot log.

Curios are primarily obtained from:
- Normal combat drops
- Maw rewards
- Quest turn-ins and check-ins
- Various other progression rewards

## Curio Puzzle Boxes

Puzzle Boxes are rarer and more valuable. They appear as top-3 rewards in the weekly Maw, from certain quests, or other special sources.

Each Puzzle Box contains **three distinct reward slots** (no duplicates). Rewards are drawn from:

- Potential / Refinement / Shattering Runes
- Guild Tickets
- Gold (random amount up to 10M)
- Essences (random types and quantities)
- Elemental Keys (random Bismuth / Sprig / Carp)
- Pinnacle Keys
- Antique Tomes
- Settler Materials (Magma Core / Life Root / Spirit Shard)

The interface lets you reveal the three slots one by one (or all at once in some flows) before claiming the combined rewards. This adds a small "gacha reveal" flavor compared to regular Curios.

## Tips

- Save Puzzle Boxes for when you need specific high-end resources (e.g., before a big upgrade session or endgame push).
- Bulk-opening regular Curios is efficient for rune and gold farming.
- Many systems feed Curios indirectly — consistent Maw participation and questing are the best long-term sources.
- Puzzle Boxes from Maw top-3 are a major incentive to push high damage contribution each week.

Curios and Puzzle Boxes serve as a flexible "wildcard" loot layer that smooths out resource acquisition across the entire game.

---

**Open wisely. The best loot often hides in the unexpected.**

*Last updated: May 2026* (sourced from `cogs/curios.py`, `core/curios/logic.py`, `core/curios/puzzle_box_logic.py`, `core/curios/views.py` + `puzzle_box_views.py`, CLAUDE.md Curios section, and cross-referenced systems like Maw, combat drops, and quests)