# Architecture Overview

Idleology follows a strict, layered architecture designed for maintainability in a complex Discord bot. Deviating from these patterns creates technical debt. All contributors (and AI agents) must follow the rules exactly.

The authoritative sources for the full details are:
- [AGENTS.md](../AGENTS.md) (portable, agent-optimized guide)
- [CLAUDE.md](../CLAUDE.md) (complete developer reference)

This wiki page provides a high-level overview.

## High-Level Structure

```
cogs/          → Discord command handlers (thin entry points only)
core/          → Game logic, models, UI views, and pure mechanics
  base_view.py → Global base class for ALL Discord views
  models.py    → Dataclass wrappers for DB rows + computed properties
  util.py
  [module]/
    mechanics.py / logic.py  → Pure math and business logic (no I/O)
    views.py                 → Primary discord.ui.View classes (simpler modules)
    views/                   → View subdirectory (preferred for complex modules)
      list_view.py           → Paginated list views
      detail_view.py         → Item/entity detail + action views
      gear_view.py           → Unified multi-slot views
      modals.py              → Modal dialogs
    upgrades/                → Upgrade-flow views (if module has upgrades)
      base.py                → BaseUpgradeView parent
      weapon.py / armor.py / accessory.py
    ui.py / <module>.py      → Stateless embed/component builders
    data.py                  → Asset loading and lookup tables
  items/
    factory.py               → DB tuple → dataclass constructors
    equipment_mechanics.py   → Upgrade logic (forge, refine, temper, imbue, potential)
    essence_mechanics.py     → Essence stat calculation
    essence_views.py         → Essence management UI
database/
  __init__.py  → DatabaseManager (single entry point)
  base.py      → BaseRepository
  repositories/ → All SQL lives here
assets/        → CSV/JSON/TXT game data (monsters, items, exp tables, partners, etc.)
scripts/       → One-off maintenance scripts (image audit, reseed, upload)
```

**Core principle**: Cogs are thin. All business logic lives in `core/`. All SQL lives exclusively in `database/repositories/`.

## BaseView (Mandatory for All Views)

Every `discord.ui.View` **must** extend `core/base_view.py:BaseView`.

```python
class BaseView(ui.View):
    def __init__(
        self,
        bot,
        user_id: str | None = None,
        server_id: str | None = None,
        *,
        parent: "BaseView | None" = None,
        timeout: int = 600,
    )
```

- **Normal init**: Pass `user_id` and `server_id`.
- **Child init**: Pass `parent=...` to inherit `user_id`/`server_id`.
- Provides: `self.bot`, ownership checks via `interaction_check()`, automatic cleanup on timeout (calls `state_manager.clear_active`).
- Always set `view.message = await response...` after sending.
- **Rule**: Never extend `discord.ui.View` directly.

## View Organization (Preferred Pattern)

Complex modules follow the `core/inventory/` model:

- `inventory.py` (or equivalent): Stateless embed/component builders.
- `views/`: Split into focused files (`list_view.py`, `detail_view.py`, `gear_view.py`, `modals.py`).
- `upgrades/`: Use `BaseUpgradeView` as parent; `go_back()` returns to a fresh detail view.
- `__init__.py`: Re-exports the public API.

Settlement follows the same split (e.g. `views/base.py`, `construction.py`, `black_market.py`, `dashboard.py`, etc.).

Split when a single file would exceed ~600–800 lines or when a second distinct sub-feature appears.

## Layer Rules

### Cogs (`cogs/`)
- Thin handlers only. Validate, call into `core/`, render.
- No business logic.
- No raw SQL — always use `self.bot.database.<repository>`.
- Always `await interaction.response.defer()` before DB writes or slow work.
- Check `state_manager.is_active(user_id)` before interactive operations.
- Set/clear active state around long-running features.

### Core (`core/`)
- `models.py`: Pure dataclasses + `@property` computed values. No DB calls.
- `mechanics.py` / `logic.py`: Static methods, pure functions. **No I/O**.
- Views and UI builders: All extend `BaseView`. Stateless parts live outside view classes.
- Use `core/items/factory.py` for all equipment construction (`create_weapon`, `create_armor`, etc.).

### Database (`database/`)
- All SQL lives in `database/repositories/`.
- Access via `bot.database.<repo>` (e.g. `users`, `equipment`, `settlement`, `settlement_materials`, `plots`, `slayer`, `apex`, `alchemy`, `hematurgy`, `quests`, `paradise`, `maw`, etc.).
- Call `await repo.commit()` after every write.
- Full list of repositories (plus internal `eggs`, `tutorials`) is maintained in AGENTS.md / CLAUDE.md.

## Key Models (High-Level)

- **Player**: Central dataclass. Includes stats, equipped gear, active companions/partners, monster parts, alchemy data, codex tomes, ascension unlocks, combat multipliers, transient state (`player.cs`), per-run state (`player.run`), companion mastery fields, slayer tree nodes, settlement buffs, and more.
- **Equipment models**: `Weapon`, `Armor`, `Accessory`, `Glove`, `Boot`, `Helmet` (built via factory).
- **Companion**, **Partner**, **Monster**, **MonsterModifier**, **CodexTome**, **Settlement** / **Building**, **DelveState**, etc.
- Newer progression: Companion Mastery (kinship points + branches), Slayer Mastery Tree (nodes with choices).

Full details and additional models live in CLAUDE.md.

## Combat Architecture (Summary)

`core/combat/` is split into:
- `calc/` — Pure math (hit, damage, crit, ward, passive families).
- `turns/` — Turn processing engine + player/monster turns + passives + jewel logic.
- `mobgen/` — Encounter generation and modifier data.
- `economy/` — Rewards, XP, drops, victory handling (including uber-specific).
- `ui/` — Stateless combat embeds.
- `views/` — All the interactive combat UIs (standard, elemental, uber variants, warnings, etc.).
- `dojo/` — Training dummy.

See AGENTS.md / CLAUDE.md for the full module list, import conventions, state reset matrix (jewels, transients across normal combat / Ascent / Codex / Uber), and rules for adding new modifiers or passives.

## Endgame & Major Systems

- Ascent (floor climbing + permanent bonuses)
- Codex (wave survival + tomes)
- Uber Bosses (pinnacle fights + engrams)
- Maw (weekly world boss)
- Prestige (cosmetics only)
- Consume / Hematurgy (body parts + blood passives + Hatchery)
- Delve (paid mining expeditions)
- Partners (gacha + dispatch + affinity)
- Settlement (buildings, workers, Black Market, projects, events, zeal/DT economy, plots/meta buildings, Uber Shrine, Nursery, Idlem Foundry)
- Slayer (tasks + emblems + Mastery Tree)
- Alchemy (transmutation + distilled potion passives)
- Journey (one-time level milestones)
- PvP Duels
- Apex (zone hunts + Soul Stone imprints + meta shards)
- And supporting systems: Gathering (with Artisan Mastery), Quests, Companion Mastery, etc.

## Adding a New Feature — Checklist

1. **SQL** → `database/schema.sql` + new methods in the appropriate `database/repositories/*.py`.
2. **Model** → Update `core/models.py` (or a scoped dataclass in `core/<module>/mechanics.py`).
3. **Logic** → Pure functions in `core/<module>/mechanics.py`.
4. **UI** → Extend `BaseView`; put stateless builders in `ui.py` or `<module>.py`; split `views/` if complex (follow inventory pattern).
5. **Command** → Thin handler only in `cogs/<module>.py`.
6. **State** → Use `state_manager.set_active` / `clear_active` for interactive features. Upgrade sub-views use `_processing` guard instead of re-checking is_active.
7. **Assets** → Flag new entities for the image audit/upload scripts.
8. **Tests/Docs** → Update relevant documentation (including AGENTS.md / CLAUDE.md when architecture changes).

## Common Patterns & Gotchas

- Fetch player + gear via `database.users.get` + factory functions.
- Child views inherit via `parent=`.
- Every state-mutating button needs a `_processing` re-entry guard.
- `state_manager`: `set_active` on top-level interactive starts; `clear_active` on every explicit exit (no time-based expiry; `BaseView.on_timeout` helps but explicit is required for navigation).
- Combat state resets follow a strict matrix (documented in AGENTS.md).
- See AGENTS.md for full details on Player fields (mastery, slayer tree, etc.), Settlement plots/Zeal, modifier usage (`get_modifier_value`), and repo list.
- Passive and modifier effects must go through the validated registries.
- Image assets are managed centrally — use the scripts.

## What NOT to Do

- No SQL strings in cogs or core.
- No game math in cogs.
- No `wait_for()` — use Views.
- Never extend `discord.ui.View` directly.
- Always defer before slow/DB operations.
- No speculative abstractions.
- Always clear active state on exit paths.
- Do not hardcode modifier values outside the registry.
- No state mutation on buttons without guards.

## Contributing

1. Read [AGENTS.md](../AGENTS.md) and [CLAUDE.md](../CLAUDE.md) in full.
2. Study the reference implementations: `core/inventory/` and `core/combat/`.
3. Make small, focused changes that follow existing patterns.
4. Test interactively.
5. When in doubt, re-read the guides.

See the main [README.md](../README.md) for setup and the "Contributing" section.

---

**Follow the layers. Keep the code clean.**

*Last updated: June 2026* (updated models, systems lists, repos, checklist, common patterns, and state notes for Companion/Slayer Mastery, Settlement depth, etc.; aligned with current AGENTS.md + code)