# The Rite of Convergence

The **Rite of Convergence** is Idleology’s ultimate endgame raid. You spend **five Rite keys** to face five **Reborn** god-bosses, rest between wings under the Arbiter’s eye, then fight a multi-phase **Arbiter** finale for Devotion-scaled loot and permanent **Artefacts**.

Access with `/rite` (Level **100+** recommended — keys only drop at 100+).

> **There is no save.** Leaving mid-run (or dying out of attempts) forfeits the keys, progress, and any temporary Respite buffs. Keys are only consumed when you confirm entry.

## Entry Requirements

You must hold **all five** Rite keys at once. They are fully **tradeable**.

| Key | Thematic link |
|-----|----------------|
| **Apex of Dreams** | Aphrodite Reborn |
| **Corruption of Memories** | Lucifer Reborn |
| **Scales of Judgment** | Gemini Reborn (Castor & Pollux) |
| **Devoid of Thoughts** | NEET Reborn |
| **Zenith of Nightmares** | Evelynn Reborn |

### How keys drop

- Drop from **level 100+** combat (any eligible combat kill).
- Each of the five keys rolls **independently**.
- Base rate is **0%** — chance is driven entirely by **Special Drop** pool (modifier difficulty + Special Rarity), same family of bonuses as other endgame keys.
- Stack Special Rarity (gear, passives, [[Inner Sanctum|Inner Sanctum]] Vice) to farm keys faster.

Confirm entry in the lobby only when ready. All five keys are deducted **atomically** on start.

## Run Structure

```
Entry → [Writs*] → Wing select → Fight → Respite → …
         (×5 wings, any order) → Arbiter reveal → Multi-phase finale → Loot
```

\* Writs unlock after your **first full clear**.

### Lives (attempts)

- Default: **3 attempts** for the entire run.
- Death in a wing restores you to **room-entry HP** and spends one life; you return to the wing hub.
- Fleeing returns to the wing hub (also consumes the attempt in failure cases when no lives remain).
- At **0 lives**, the run ends.

### The five wings

Wings can be cleared in **any order**. Boss level scales with `player level + ascension + 20`. Signature mechanics:

| Wing | Boss | Test | Signature mechanic |
|------|------|------|--------------------|
| Dreams | **Aphrodite Reborn** | Defense / sustain | **Unbreakable** — gains 1 charge per turn; at **150** charges, deals full HP + Ward as true damage |
| Memory | **Lucifer Reborn** | Offense / pressure | **Judgment** — gains 1 charge per hit you take; at **50** charges, deals ~99% of HP + Ward as true damage. Extreme difficulty overlay |
| Judgment | **Castor & Pollux Reborn** | Sustain | **True Reckoning** — **80%** of every hit is unconditional true damage (bypasses PDR, FDR, Ward). Writ can raise this to **90%** |
| Thoughts | **NEET Reborn** | Attrition | **Void Drain** — drains **1.5%** of your ATK/DEF every round (writ: **3.0%**). Extreme difficulty overlay |
| Nightmares | **Evelynn Reborn** | Full modifiers | Every combat modifier active, **Nightmarish** difficulty (writ: **Delirious**) |

### The Arbiter’s Aid (Respite)

After each wing clear you pick **one** aid (unless a writ removes an option):

| Choice | Effect |
|--------|--------|
| **Power** | Permanent **+30% ATK and DEF** for the rest of the run (stacks) |
| **Respite** | Heal ~**40%** HP, gain **2** potions, and permanent **+30% Max HP** for the rest of the run (stacks) |
| **Emergency** | Full HP restore + **8** potions |

Buffs from Power / Respite are **cumulative** and reapplied at the start of every remaining wing and Arbiter phase.

### The Arbiter (finale)

After all five wings, you face the Arbiter across **seven** phases with equal HP pools on phases 1–6 (phase 7 doubles HP). Phases escalate modifiers and difficulty; the final forms use **Delirious** scaling and the full modifier wall.

Example phase names include *Left Wing of the Heavens*, *Right Wing of the Nine Hells*, through *Arbiter, the Last Edict* and *The Arbiter, Unbound*.

Clearing the finale grants loot, **+15 Inner Sanctum Points**, and an Artefact roll (if eligible). The **first** full clear on an account also unlocks Writs for future runs (and can claim Hall of Firsts “Absolute Cinema” if still unclaimed bot-wide).

---

## Writs of Devotion

Unlocked after your **first full clear**. Selected at the start of a run. Each writ adds **Devotion Points (DP)** that scale rewards and open higher Artefact tiers.

Some writs are **mutually exclusive** (pick at most one per group).

### Independent writs (stack freely)

| Writ | DP | Effect |
|------|----|--------|
| Unyielding Guardian | 10 | Aphrodite Reborn has 30% Damage Reduction |
| Wrathful Reckoner | 10 | Lucifer Reborn deals 30% increased damage |
| Devout's Burden | 20 | Arbiter presents **1 fewer** Respite option |
| Fracture of Balance | 80 | Gemini True Reckoning **80% → 90%** |
| Hungering Void | 80 | NEET Void Drain **1.5% → 3.0%** per round |
| Abyssal Embrace | 150 | Evelynn uses **Delirious** instead of Nightmarish |
| Trial's Drought | 200 | **Cannot use potions** for the whole run |
| Trial's Fury | 200 | All boss base damage is **doubled** |

### Speed (pick one or none)

| Writ | DP | Requirement |
|------|----|-------------|
| Devotion's Walk | 50 | Finish under **400** total turns |
| Devotion's Run | 100 | Finish under **300** total turns |
| Devotion's Sprint | 150 | Finish under **200** total turns |

Speed DP is only granted if you **actually** beat the turn threshold. Selecting a speed writ and missing the deadline costs nothing extra — you just get 0 DP from that writ.

### Attempts (pick one or none)

| Writ | DP | Effect |
|------|----|--------|
| One Last Chance | 100 | Start with **2** attempts instead of 3 |
| No Mercy | 250 | Start with **1** attempt |

---

## Rewards

### Base loot

- Base loot value **300,000** (Black Market–style instant deal roll).
- Above **350 DP**, excess DP adds loot value up to **+65%** (roughly +1% per 10 DP over 350).

### Artefacts

Permanent **7th gear slot** (separate inventory from normal equipment). Manage via **`/gear` → Artefact** tab (equip / unequip / discard). Inventory cap **60**. Only the **equipped** Artefact affects combat.

**Drop chance** (once ≥60 DP): scales from **20%** at the Tier 1 threshold up to **40%** at maximum achievable DP.

| Artefact | Theme | DP to enter pool | Weight | Effect |
|----------|-------|------------------|--------|--------|
| **Blessed Bulwark** | Aphrodite | 60 | 25 | PDR cap **+2–8%** (rolled); cannot be lowered in combat |
| **Brand of Ruin** | Lucifer | 60 | 25 | Weapon’s **infernal** passive is **+15–30%** stronger (rolled) |
| **Seal of Duality** | Gemini | 60 | 25 | On ward break: **+15–35% DEF** for the rest of combat (rolled) |
| **Sad One's Gamble** | NEET | 130 | 10 | Start of combat: d6 — **2–5** Unlucky→Lucky; **6** also Lucky rolls 3×; **1** nothing |
| **Corrupted Insignia** | Evelynn | 130 | 10 | On crit: **50%** chance for on-hit-only passives to also apply |
| **The Final Edict** | Arbiter | 350 | 5 | On hit: **80–100%** chance the whole hit becomes **true damage** (rolled) |

Higher DP both **widens** the pool (tier gates) and **raises** drop odds.

### Other clear rewards

- **+15 Inner Sanctum Points** on a full clear
- Hall of Firsts eligibility for the first bot-wide clear (**Absolute Cinema**)

---

## Tips

- **Farm keys** at 100+ with Special Rarity stacked (Vice tree, accessories, emblems).
- Learn each wing’s fail condition before stacking hard writs — Unbreakable and Judgment are timers; Gemini ignores defenses; NEET shreds your stat pool.
- Early runs: clear with **no writs** to learn timings, then layer DP once you have a first clear.
- Respite **Power** stacks compound hard for later wings and the Arbiter; **Emergency** is often correct when low on potions.
- **Trial's Drought** is a huge DP spike but removes Heal — bring built-in sustain.
- Keep Artefact inventory under the cap so drops are not discarded.
- Rite keys can be traded (`/trade` → Rite Keys) if a friend needs a set.

## Related

- [[Inner Sanctum|Inner Sanctum]] — ISP from clears; Vice helps key farm
- [[Ascent|Ascent]] · [[Codex|Codex]] · [[Uber Bosses|Uber Bosses]] · [[Apex|Apex]]
- [[Inventory|Inventory]] — Artefact slot under `/gear`
- [[Trade|Trade]] — tradeable Rite keys
- [[Hall of Firsts|Hall of Firsts]]
- [[Commands|Commands]]

---

**Five keys. Five faces. One door that does not open twice.**

*Last updated: 2026-07-16*
