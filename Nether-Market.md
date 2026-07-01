# Nether Market

The **Nether Market** is a self-contained economy and PvP mini-game. Players buy, sell, and hold whimsical "curiosities" (flavor items with no impact on combat or other systems) whose prices rotate hourly. You can also browse other players and NPC vendors on your server and attempt to **plunder** a portion of their holdings by cracking a 4-digit Mastermind code. Successful plunders earn **Nether Marks**, which are spent on a mastery tree to improve your offense, defense, or holdings capacity.

Access with `/nether`. The system unlocks at **Level 10**.

## How It Works

1. **Visit the Market** — Speak with Vex, the fence. Three offers are always active: one Cheap, one Medium, and one Expensive.
2. **Buy Low, Sell High** — Prices fluctuate around a hidden "true value." Buy when an item is cheap relative to its true value, hold it, and sell when the rotation makes it expensive.
3. **Manage Holdings** — You have a limited number of item slots (starts at 200). Your total holdings value determines your public **Wealth Tier**.
4. **Browse Targets** — See a list of other players (who have holdings) and 6 NPC vendors. Each shows their wealth tier and when they were last plundered.
5. **Plunder** — Spend one of your plunder charges to attack a target. Crack their random 4-digit code within a limited number of guesses. Success steals a cut of their curiosities (plus 1 Nether Mark). Failure only costs the charge.
6. **Invest Marks** — Unlock nodes in the mastery tree to hold more, see true values, plunder better, or become harder to plunder.

Everything is scoped per server. Rotations are shared across the entire server.

## The Market (Buy & Sell)

- Only **three items** are tradeable at any time (one per price tier).
- Each item has a fixed **true value**. The **listed price** is rolled in a range roughly 55%–155% of true value (clean 5% steps) and changes every hour.
- The deviation percentage is always shown (e.g. "+42%" or "-18%").
- You can only **sell** an item back if it is currently one of the three active offers.
- With the **Market Sense** mastery node, true values are revealed alongside listed prices.

Your current gold, holdings count (vs cap), wealth tier, and Nether Marks are displayed on the hub.

## Holdings & Wealth Tiers

Your holdings are a collection of curiosities. Total value is calculated live against the current rotation (or true value for items not currently offered).

**Wealth Tiers** (publicly visible when browsing):

| Tier | Holdings Value     | Name       |
|------|--------------------|------------|
| T1   | < 100,000          | Threadbare |
| T2   | 100,000 – 999,999  | Modest     |
| T3   | 1M – 4.9M          | Comfortable|
| T4   | 5M – 9.9M          | Affluent   |
| T5   | 10M – 49.9M        | Wealthy    |
| T6   | 50M – 99.9M        | Opulent    |
| T7   | 100M+              | Magnate    |

The **Holdings** button shows a full breakdown of everything you own (including items that have rotated out of the active offers).

## Browsing & Plundering

The **Browse Targets** list shows:
- Other players on the server who currently hold curiosities.
- 6 NPC vendors (one for each tier T2–T7).

Each entry shows the target's **Wealth Tier** and **Last Plundered** time (or shield status).

### Plunder Charges
- You start with 3 charges.
- 1 charge regenerates every 8 hours (improved by Cutpurse mastery).
- Each plunder attempt consumes 1 charge.

### The Mastermind Game
- A fresh random 4-digit code (0-9, repeats allowed) is generated for the session.
- You get a number of guesses that depends on the target's tier (richer targets are harder):
  - T1 (Threadbare): 17 attempts
  - T7 (Magnate): 5 attempts
- Mastery nodes and the defender's tree further modify the attempt count and shield duration.
- After each guess you receive standard Mastermind feedback: black pegs (correct digit + position) and white pegs (correct digit, wrong position).
- At the end of the session (success or failure) the actual code is revealed.

### Resolution
- **Success**: Steal a random 10–30% cut of each stack in the target's holdings (modified by mastery). The amount you can carry is limited by your remaining holdings cap slots — overflow is automatically sold to the market at true value for gold. You gain **1 Nether Mark**. The defender receives a temporary shield.
- **Failure**: You lose only the spent charge. No shield is granted to the defender.

## Mastery Tree ("Tricks of the Trade")

Spend Nether Marks to improve your capabilities. There are three branches:

### Stash (Shared)
- **Bigger Pockets I–IV**: +25 holdings cap each (up to +100 total).
- **Market Sense**: Reveals true values in the buy/sell interface.

### Cutpurse (Offense)
- **Steady Hands I/II**: +2 then +3 attempts per plunder session.
- **Quick Fingers I/II**: Reduces charge regen time (8h → 6h → 4h).
- **Bigger Haul**: Raises the maximum plunder percentage you can roll.

### Strongbox (Defense)
- **Reinforced Lock I/II**: Reduces attacker attempts against you (-1 then -2 more).
- **Vigilant Ward I/II**: Extends the shield you receive after being successfully plundered.
- **Tight Grip**: Lowers the maximum percentage an attacker can steal from you.

Nodes have prerequisites and increasing costs.

## NPC Vendors

Six static NPC targets guarantee interesting plunder opportunities even on low-population servers:

| Tier | Name              | Flavor |
|------|-------------------|--------|
| T2   | Penny Loafer      | A jittery pawnbroker who never quite trusts the scale. |
| T3   | Old Otto          | Keeps his "good stuff" in a coat with too many pockets. |
| T4   | Lady Fenwick      | Collects curiosities purely to outbid rivals at auction. |
| T5   | The Ironmonger    | Trades in bulk, trusts no one, counts everything twice. |
| T6   | Countess Vaelora  | Buys things she'll never use, just to say she has them. |
| T7   | The Hoarder       | Nobody's actually seen inside their vault. |

NPCs do not hold real transferable items — successful plunders against them award fixed Nether Marks + gold.

## Curiosities (Example Items)

Items are purely flavor curiosities. Examples:

**Cheap Tier**
- Chocolate Dipped Pears (5,000)
- Jar of Suspicious Pickles (2,500)
- Crate of Rubber Ducks (4,000)
- ... and others

**Medium Tier**
- Crate of Perfumes (60,000)
- Case of Counterfeit Watches (90,000)
- Ornate Birdcage (No Bird) (70,000)
- ...

**Expensive Tier**
- Gilded Music Box (400,000)
- Bottle of "Ancient" Wine (900,000)
- Sealed Crate Labeled "DO NOT OPEN" (1,200,000)
- ...

Full lists rotate in and out of the active offers.

## Tips

- Check in regularly — the hourly rotation creates real arbitrage opportunities.
- Don't hoard everything. Sell when an item you hold rotates in at a high price.
- Wealth tier is visible to everyone. High tiers make attractive targets but are also harder to crack.
- Invest early in the mastery tree. Even small improvements (extra attempts or faster regen) compound over time.
- NPCs are excellent practice targets and reliable sources of Marks when real players are scarce or well-defended.
- Shields protect recently plundered targets for several hours — timing matters.
- Your holdings value (and thus tier) can swing dramatically when items you own rotate in or out at extreme prices.

The Nether Market is a pure sandbox economy. Nothing here affects combat power or the main item economy.

---

**Mind the rotation. Watch your back. Mind the fence.**

*Last updated: 2026-07-01*