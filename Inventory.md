# Inventory

Your **Inventory** is where you store, inspect, equip, and upgrade all your gear. It is one of the most frequently used systems in Idleology.

You can open your inventory with the command:

```
/inventory
```

## Overview

The inventory is split into two main views:

- **List View** — Shows all your items in a paginated list (default view)
- **Gear View** — Unified tabbed view of equipped slots (`/gear`), including the Rite **Artefact** tab

### Item Slots

There are six normal equipment types, plus a seventh endgame slot:

| Slot       | Emoji | Command Shortcut     |
|------------|-------|----------------------|
| Weapon     | ⚔️    | `/weapons`           |
| Armor      | 🛡️    | `/armor`             |
| Helmet     | 🎩    | `/helmets`           |
| Glove      | 🧤    | `/gloves`            |
| Boot       | 👢    | `/boots`             |
| Accessory  | 📿    | `/accessory`         |
| Artefact   | —     | `/gear` → Artefact   |

**Artefacts** drop from the [[Rite of Convergence|Rite of Convergence]]. They are not part of loadouts; inventory cap is 60; only one can be equipped at a time.

## Core Features

### Viewing Items
- Each item shows:
  - Level and name
  - Key stats (Attack, Defence, Rarity, Ward, PDR/FDR, etc.)
  - Any passives or upgrades
  - `[E]` marker if currently equipped

### Item Detail Screen
Clicking any item opens a detailed view with:
- Full stat breakdown
- Current passives / essences / upgrades
- Action buttons:
  - **Equip / Unequip**
  - **Upgrade** (Forge, Refine, Temper, Enchant, Reinforce, etc.)
  - **Discard**

### Mass Discard
From any list or gear view you can use **Mass Discard** to quickly clean out low-level junk. You specify a maximum item level — all unequipped items at or below that level are deleted.

**Tip:** Discarding gear adds Companion XP to your shared **Companion XP pool** (not auto-fed to actives). Distribute it manually from `/companions` to the companions you want to level.

## Upgrading Gear

Every item can be upgraded in multiple ways. The available options depend on the item type:

### Weapon
- **Forge** — Unlock or upgrade a weapon passive
- **Refine** — Improve Attack, Defence, and Rarity
- **Voidforge** — Sacrifice another weapon to steal its passive
- **Infernal Engram** — Apply powerful Infernal passives

### Armor
- **Temper** — Increase PDR or FDR
- **Reinforce** — Boost main stat (Attack or Defence)
- **Imbue** — Grant a standard armor passive
- **Celestial Engram** — Apply powerful Celestial passives

### Gloves / Boots / Helmets
- **Enchant (Potential)** — Level up or unlock passives
- **Reinforce** — Boost main stats
- **Essences** — Apply powerful stat essences (or corrupted essences)

### Accessory
- **Enchant (Potential)** — Level up or unlock passives
- **Void Engram** — Apply powerful Void passives

### Special System: Rune of Mirage
A late-game tool that lets you **copy stats** from one item to another of the same type while preserving passives and essences on the target.

## Tips for Managing Inventory

- Use **Gear View** (`/gear`) when you want to quickly compare your equipped items across all slots.
- Keep your inventory clean — use Mass Discard regularly.
- **Prioritize upgrading your weapon** early — it has the biggest impact on damage.
- Save high-level parts and strong passives — they become extremely valuable later.
- Check `/mod_details` often to understand what different passives actually do.

---

**Your inventory is your power.**

*Last updated: 2026-06-30*