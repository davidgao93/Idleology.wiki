# Combat Mechanics

This page explains the core rules for how your **stats accumulate** and how **damage multipliers** are calculated in Idleology. Understanding these systems helps you evaluate gear, passives, emblems, partners, and potions correctly.

> **Golden Rule:** `+%` / `Increased %` / most "bonus damage" sources (including now-updated Hematurgy and Paradise jewels) are **additive** within their pool (ATK% pool, main damage pool, or crit damage pool). True multiplicative behavior ("More"/"Less") is mainly on the monster damage side via `damage_more_mult` and a few post-sum dampeners.

---

## 1. Player Stat Accumulation (ATK / DEF)

Your final Attack and Defence are built in distinct layers. Nothing compounds multiplicatively on already-boosted values.

### Layer 1 — Flat (the anchor)
```
flat_atk = base_attack
         + weapon.attack + accessory.attack + glove.attack + boot.attack
         + essence flat bonuses (glove/boot)
         + barracks contribution (% of the above)
```
Same structure for Defence (includes helmet).

This value is computed once via `compute_flat_stats()` at the start of combat (or after permanent changes) and does **not** change during the fight.

### Layer 2 — Bonus Pool (flat additions)
Flat amounts added on top:
- Combat-start "Gain X as bonus ATK" effects (Transcendence, Void Echo, Gilded Hunger, partner Stat Transfer / Def→Atk, Absorb, etc.)
- Soul Stone equivalents of the above (when not duplicating equipped passive)
- Companion % bonuses (converted to flat using the flat value)
- Stat investment points (0.1% of flat per point)
- Tome conversions (Wrath: % of flat DEF → bonus ATK; Bastion: % of flat ATK → bonus DEF)
- Slayer emblem "slayer_def" vs task targets (converted)
- Certain weapon passives (Sturdy)
- Hematurgy **Counterforce** (flat ATK bonus from % of DEF — uses full DEF stat)

These are pure flat additions to your total.

### Layer 3 — Percentage Pool (Increased % / +% sources)
All percentage-based ATK/DEF increases are collected into a single `pct_pool` and applied **once** against the **original flat**:

```
pct_pool = 0
pct_pool += codex_atk_multiplier - 1.0
pct_pool += ascension_pinnacle_atk_pct / 100
pct_pool += soul_stone_resonance_atk_mult - 1.0
pct_pool += alchemy_atk_boost_pct
pct_pool += Hematurgy Iron Momentum / Soul Fracture / Executioner's Rite (ATK portion when active)
... (and every other "+X% ATK", "increased ATK", etc.)
```

Final formula (simplified):

```
total = flat + bonus_pool + int(flat * pct_pool) - penalties
```

**Key behaviors:**
- Two sources of +30% ATK and +20% ATK become **+50%** of flat, never `1.3 × 1.2`.
- Every % source must be (and is) calculated from `flat`, not from a running total.
- "Gain X% of total/current ATK+DEF as bonus ATK" effects usually snapshot the totals **at the moment they fire** during combat start (order matters for some interactions like Inverted Edge swapping values before conversions).

---

## 2. Player Damage Multiplier Pools

Your attack damage is rolled from a range based on your **final total ATK** (some weapon passives like Burning/Shocking/Adroit adjust the min/max of that range). The roll is then multiplied by the `attack_multiplier`.

### The Main Additive Damage Pool ("Increased % Damage")
All of these are summed into one `add_pool_bonus`. The multiplier is then `1 + add_pool_bonus`.

Sources (all additive with each other):
- Slayer Emblems:
  - `combat_dmg` (+2% per tier vs non-boss)
  - `boss_dmg` (+5% per tier vs bosses)
  - `slayer_dmg` (+5% per tier vs task species) + tree nodes hu_1/hu_3
- **Instability** (glove passive) — random −50% or +50–100%
- **Obliterate** (accessory) — chance for +100%
- **Piety** (armor passive) — 10% chance for +600%
- **Frenzy** (helmet) — scales with % missing HP
- **Onslaught** (monster modifier you build stacks against; also the primed Paradise Jewel Onslaught)
- **Eclipse** (Alchemy potion effect — guaranteed crit strikes with bonus damage)
- **Sigmund** (partner signature) — chance for +100%
- **Soul Stone Piety** (T1 +120% → T5 +600%, 10% proc) — skipped if wearing Piety armor

**Examples:**
- Piety proc (+600%) + Sigmund proc (+100%) + Eclipse (+X%) = `1 + 6.0 + 1.0 + X` = a single big multiplier.
- They **do not** multiply each other.

**Note on Hematurgy and Paradise Jewels:** These no longer provide separate multiplicative "more" layers. Their damage-relevant bonuses have been folded into the same additive stacking systems used by everything else:

- Hematurgy ATK% effects (Iron Momentum stacks, Soul Fracture, Executioner's Rite's ATK portion) and Counterforce (flat) now contribute directly inside `Player.get_total_attack()` (to the `pct_pool` or `bonus_pool`). This increases the base ATK value used to roll your damage range — additive with ascension %, soul resonance, alchemy enrage, stat investment, companions, tomes, etc.
- For crit damage, Hematurgy (Chain Reaction, Executioner's Rite crit share) and the Cataclysm jewel add directly (additively) into the crit multiplier base returned by `get_weapon_crit_multi()`.
- Jewel Onslaught (when primed) adds into the main `add_pool_bonus` (same pool as Piety/Sigmund/Eclipse).
- Other jewel effects like Wardforge add flat bonus damage on hit (not a % multiplier).

The only multiplicative elements that remain for *player outgoing damage* are structural (damage roll × crit_mult if crit × attack_multiplier) plus post-calc dampeners like monster Nullifying or chapter reductions (applied as ×(1 − x) after summing).

Partner `co_curse_taken` ("takes X% more damage") is still applied as a flat additive bonus after all reductions.

### Crit Path
- Crit chance has its own additive sources (weapon tier + infernal, accessory, partner `co_crit_rate`, voracious stacks, slayer tree, etc.).
- Base crit multiplier (from `get_weapon_crit_multi()`) starts at 2.0 and sums additive % contributions: weapon/essence/Insight + emblem + partner `co_crit_damage` + Hematurgy Chain Reaction + Hematurgy Executioner's Rite + Cataclysm jewel bonus.
- Reductions (Nullifying monster mod, certain chapter effects) are applied as multiplicative dampeners *after* the full sum: `crit_mult *= (1 - reduction)`.

---

## 3. Monster Outgoing Damage (Player Receives)

Monsters use a parallel system (see `Monster.damage_increased_pct` and `damage_more_mult`):

```
final_mult = (1 + damage_increased_pct) * damage_more_mult
```

- **Increased %** (Savage, Enraged stacks, Overwhelming, Hell's Fury, Spectral proc, zone boosts, Undying Resolve, Wrathful Retaliation, etc.) all accumulate into the `damage_increased_pct` pool.
- **More / Less** (currently mainly **Inevitable** at 0.5) set or modify `damage_more_mult` and apply after the increased pool.
- This final mult is applied once, before player PDR/FDR and before minion echoes (Commanding).

Monster effective ATK/DEF also follow `(base + flat) * (1 + bonus_pct) - flat_reduction`.

---

## 4. Practical Implications & Examples

| Situation | How it stacks | Result |
|-----------|---------------|--------|
| +30% ATK from ascension + +25% ATK from soul resonance + Hematurgy Iron Momentum | All additive in pct_pool (inside get_total_attack) | +55% + 15% = **+70% of flat** |
| Piety (600%) + Eclipse (say 80%) + Onslaught jewel | Additive in damage pool (attack_multiplier) | 1 + 6.0 + 0.8 + X = single multiplier |
| Cataclysm jewel + Chain Reaction on crit | Additive into crit_mult base | summed then (optionally dampened) |
| Two "increased damage" monster mods | Additive into monster increased pool | Summed before more_mult |
| Monster "more/less" (e.g. Inevitable) | Multiplicative after increased | Scales the (1 + inc) result |
| Nullifying or chapter crit dampener | ×(1 − val) after full additive sum | Reduces the summed crit_mult |

**"Gain X% of total ATK as bonus ATK"** (e.g. Burning weapon essence, Transcendence) are **not** the same as "+X% ATK". They create a flat bonus using the total **at application time**, then that flat participates in later calculations normally.

---

## 5. In-Game Tools for Verification

- **Training Dojo** (`/dojo`) — best place to test exact damage numbers without risk or cooldown.
- Combat logs (detailed mode in some views) show the calc breakdown including the `add_pool[...]` and multiplier steps.
- `/mod_details weapon|armor|accessory|...` and `/mod_details monster` for passives and modifier values.
- Profile combat card and various UI elements show current totals.

---

## Related Pages

- [[Combat System|Combat System]] — high-level flow, ward, hit/miss/block/crit, DR, stamina
- [[Modifiers|Modifiers]] — full list of monster modifiers
- [[Passives|Passives]] — gear passive list
- [[Equipment & Upgrades|Equipment & Upgrades]]

*Details in this page are derived directly from the combat calculation code (`core/combat/calc/`, `core/combat/turns/`, `core/combat/models.py`).*

---

*Last updated: 2026-07-01*
