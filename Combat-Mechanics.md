# Combat Mechanics

This page explains the core rules for how your **stats accumulate** and how **damage multipliers** are calculated in Idleology. Understanding these systems helps you evaluate gear, passives, emblems, partners, and potions correctly.

> **Golden Rule:** Almost all `+%` or "increased damage" bonuses add together before being applied (they don't multiply each other). True "more damage" multipliers (which multiply on top of everything) are rare and usually come from specific monster effects.

---

## 1. Player Stat Accumulation (Attack / Defence)

Your final Attack and Defence stats are built from three main parts that all add together cleanly. No percentage bonuses multiply on top of each other.

**Your base Attack / Defence** comes from your level and all equipped gear (weapon, armor, accessories, gloves, boots, helmet) plus essence bonuses and any barracks workers. This is the "anchor" value.

**Flat bonuses** are then added on top. These include:
- Combat start effects that say "Gain X as bonus Attack" (Transcendence, Void Echo, Gilded Hunger, various partner skills, Soul Stone versions, etc.)
- Companion percentage bonuses (converted into flat numbers)
- Points invested in Attack/Defence stats
- Certain conversions (e.g. Wrath tome turns some of your Defence into Attack)
- The Slayer emblem that gives extra Defence against your current slayer target
- Some weapon and Hematurgy passives that grant flat Attack

**Percentage bonuses** (everything that gives +X% Attack or +X% Defence) are all collected together and applied as one big percentage to your base gear stats.

This means two different +30% Attack sources become +60% total on your base, never 1.3 × 1.3.

**Slayer Mastery Tree bonuses** against your current task target work the same way:
- The Attack option from Slayer's Edge adds +18% Attack to your total Attack stat.
- The Defence option from Hunter's Resolve adds +18% Defence to your total Defence stat.

All of these percentage bonuses stack additively with each other.

---

## 2. Player Damage Bonuses

Your damage starts from a roll based on your final Attack stat. Then various percentage bonuses are applied.

### The Big Additive Damage Bonus Pool
Most sources of "increased damage" or "+X% damage" all add together into one big bonus before being applied to your hit.

Important sources that stack additively with each other:
- Slayer Emblems (extra damage vs normal monsters, bosses, or your current slayer target)
- The damage option from Killing Blow in the Slayer Mastery Tree (+25% damage vs target)
- Piety armor passive (big proc chance for massive damage)
- Sigmund partner signature (proc for extra damage)
- Eclipse alchemy effect (from certain potions)
- Instability (glove) — can be negative or positive
- Obliterate (accessory)
- Frenzy (helmet, based on missing HP)
- Onslaught stacks (built by hitting the same monster repeatedly)
- Soul Stone Piety

**Key point:** Piety + Sigmund + Eclipse all add up. They do **not** multiply each other. If you have two +100% sources, you get +200% total (3× damage), not 4×.

Hematurgy passives and the Paradise Jewel Onslaught now work the same way — they add into your Attack stat or this damage bonus pool instead of multiplying on top.

### Other Damage Effects
- The Marked Prey partner skill adds a flat bonus damage after other calculations.
- Some jewel unleashes (like Wardforge) add flat bonus damage on hit.
- Crit damage has its own set of additive bonuses (from emblems, partners, Hematurgy, Cataclysm jewel, etc.). Reductions like Nullifying on monsters are applied after all the additions.

### Incoming Damage Reductions (to Player)
Several effects reduce damage you take:

- The Defence bonus from Hunter's Resolve (Slayer tree) increases your Defence stat additively.
- The PDR choice from Hunter's Resolve adds +PDR against your current slayer target and respects the normal PDR cap (90% if you have Impregnable, otherwise 80%).
- Painkiller (from alchemy potions), Tenacity (Codex tome), and the tank choice from Killing Blow (Slayer tree vs target) all add together into one combined reduction, capped at 90%. They no longer multiply separately against each other.

### Critical Strikes
Crit chance comes from many additive sources (weapon, accessories, partners, Voracious stacks, Slayer's Edge choices, etc.).

Crit damage multiplier also builds from additive sources (weapon base, essences, emblems, partner skills, Hematurgy, Cataclysm jewel, etc.). Reductions from monsters (like Nullifying) or chapters apply after all bonuses are added.

---

## 3. Monster Damage to You

Monsters have their own damage bonuses that work in two layers:

- Many effects give monsters "**increased damage**". All of these add together (Savage, Enraged, Overwhelming, etc.).
- A few rare effects give "**more damage**" or "less damage". These multiply after the increased damage is calculated.

This is the main place in the game where "increased" and "more" are meaningfully different.

Monsters' Attack and Defence stats are also calculated with base + flat bonuses + percentage bonuses.

---

## 4. Practical Examples

| Situation | How the bonuses combine | Result |
|-----------|-------------------------|--------|
| Multiple +% Attack sources (ascension, soul resonance, Hematurgy, Slayer's Edge ATK) | All added together first, then applied to base | They stack linearly |
| Big damage procs (Piety + Sigmund + Eclipse + Killing Blow damage) | All added into the same damage bonus pool | One combined multiplier |
| Crit damage bonuses (Cataclysm jewel + Hematurgy + emblems) | Added together | Higher total crit multiplier |
| Damage reductions (Painkiller + Tenacity + Killing Blow tank) vs your target | Summed, then one reduction (90% cap) | Much stronger than if they multiplied separately |
| Monster "increased damage" effects | Add together | One big increased amount |
| Monster "more/less damage" effects | Multiply after the increased amount | Scales the final result |

Effects that say "Gain X% of your total Attack as bonus Attack" (like some weapon essences or Transcendence) are different from straight "+X% Attack". They create a flat addition based on your stats at the time they trigger.

---

## 5. In-Game Tools for Verification

- **Training Dojo** (`/dojo`) — best place to test exact damage numbers without risk or cooldown.
- Combat logs (detailed mode in some views) show breakdowns of your final Attack, damage bonuses, and reductions.
- `/mod_details weapon|armor|accessory|...` and `/mod_details monster` for passives and modifier values.
- Profile combat card and various UI elements show current totals.

---

## Related Pages

- [[Combat System|Combat System]] — high-level flow, ward, hit/miss/block/crit, DR, stamina
- [[Modifiers|Modifiers]] — full list of monster modifiers
- [[Passives|Passives]] — gear passive list
- [[Equipment & Upgrades|Equipment & Upgrades]]

*This page explains the rules in player-friendly terms based on how the systems actually work in combat.*

---

*Last updated: 2026-07-01* (rewritten with player-facing names instead of internal codenames)
