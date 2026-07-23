# Game Economy Design and Balancing — Deep Research

**Date:** 2026-03-21
**Series:** gamedev-55
**Scope:** Economy architecture, mathematical foundations, simulation tools, and testing methodology
**Confidence:** High (multiple peer-reviewed and industry-standard sources cross-referenced)
**Cynefin Domain:** Complicated — established patterns exist but require expert tuning per game

---

## Table of Contents

1. [Spreadsheet Modeling for Game Balance](#1-spreadsheet-modeling-for-game-balance)
2. [Economy Simulation Approaches](#2-economy-simulation-approaches)
3. [Inflation Control](#3-inflation-control)
4. [Dual-Currency Tuning](#4-dual-currency-tuning)
5. [Drop Rate Mathematics](#5-drop-rate-mathematics)
6. [XP Curve Formulas](#6-xp-curve-formulas)
7. [Damage / Health Scaling](#7-damage--health-scaling)
8. [Difficulty Curves](#8-difficulty-curves)
9. [Economy Health Metrics](#9-economy-health-metrics)
10. [Faucet / Sink Analysis](#10-faucet--sink-analysis)
11. [Machinations Tool](#11-machinations-tool)
12. [Gacha and Pity System Math](#12-gacha-and-pity-system-math)
13. [Item Rarity Distribution](#13-item-rarity-distribution)
14. [Player Power Curves](#14-player-power-curves)
15. [Economy Testing Methodology](#15-economy-testing-methodology)
16. [Sources](#16-sources)

---

## 1. Spreadsheet Modeling for Game Balance

Spreadsheets remain the most accessible and widely-used tool for game economy modeling. The core idea: represent every resource flow as rows and columns, calculate derived values via formulas, and iterate until the numbers feel right during playtesting.

### 1.1 Column Organization (Three-Tier System)

A proven spreadsheet methodology uses color-coded columns to separate concerns:

| Color  | Purpose | Change Frequency |
|--------|---------|------------------|
| **Green** | Manually-set input values (base stats, drop rates, costs) | High — tuned often |
| **Yellow** | Distribution adjustment equations applied to normalized ranges | Medium |
| **White** | Formula-driven calculated outputs (final prices, damage, XP) | Low — rarely touched directly |

This separation ensures designers know which cells to tweak and which are downstream calculations.

### 1.2 Normalization

When one stat influences another (e.g., weapon damage affects weapon cost), normalize to a 0-1 range first:

```
Normalized = (Value - MIN) / (MAX - MIN)
```

Track min/max dynamically with global variables:
```
WeaponDamageMax = MAX(Weapons[D:D])
WeaponDamageMin = MIN(Weapons[D:D])
```

This prevents one outlier stat from distorting all downstream calculations.

### 1.3 Distribution Curve Adjustment

Raw normalized values often cluster. Apply mathematical transformations to spread them across the desired range. Example polynomial redistribution:

```
Adjusted = (-6.885*x^5) + (19.885*x^4) + (-18.395*x^3) + (3.825*x^2) + (2.57*x)
```

Where `x` is the normalized value (0-1). Use graphing calculators or easing function generators to visualize before applying.

### 1.4 Weighted Multi-Factor Pricing

When an item's cost depends on multiple attributes (damage, rarity, inventory space), use weighted means rather than simple averages:

```
Cost = CostMin + ((CostMax - CostMin) * ((Factor1 * W1 + Factor2 * W2) / (W1 + W2)))
```

Store weight variables (`W1`, `W2`) in a global parameters table so designers can shift the influence of each factor without rewriting formulas.

### 1.5 Practical Spreadsheet Structure

A minimal economy balance sheet tracks:

| Column | Description |
|--------|-------------|
| Resource Name | Gold, gems, wood, XP, etc. |
| Sources (Faucets) | How earned — quest rewards, drops, daily login |
| Source Rate | Amount per hour/session/action |
| Sinks (Drains) | How spent — upgrades, crafting, shops, taxes |
| Sink Rate | Amount consumed per hour/session/action |
| Net Flow | Source Rate - Sink Rate |
| Time to Accumulate | Target amount / Net Flow |
| Session Target | Expected resource held after N sessions |

The **Net Flow** column is the single most important diagnostic. Positive = inflationary pressure. Negative = player frustration risk. Zero = ideal steady state.

**Source:** [My Approach To Economy Balancing Using Spreadsheets — Gamedeveloper.com](https://www.gamedeveloper.com/design/my-approach-to-economy-balancing-using-spreadsheets)

---

## 2. Economy Simulation Approaches

Spreadsheets model static snapshots; simulations model dynamic behavior over time. The two are complementary.

### 2.1 Monte Carlo Simulation

Run thousands of randomized play sessions to observe statistical distributions of outcomes:

1. Define player archetypes (whale, minnow, grinder, casual)
2. Model each archetype's behavior as probability distributions of actions per session
3. Simulate N sessions (typically 10,000+) per archetype
4. Aggregate currency held, items owned, progression level at each checkpoint
5. Flag outliers: any archetype accumulating >2x or <0.5x the target resource level

Monte Carlo is essential for systems with randomness (drop rates, gacha, crafting success). Spreadsheet averages hide the variance that makes or breaks player experience.

### 2.2 Agent-Based Simulation

Create AI agents that play the game with different strategies:

- **Optimal agent**: Always makes the mathematically best decision
- **Random agent**: Makes uniformly random valid decisions
- **Heuristic agent**: Follows common player patterns (always upgrade cheapest first, hoard currency until forced to spend)
- **Adversarial agent**: Actively tries to exploit economic loopholes

Compare outcomes across agent types. If the optimal agent reaches endgame 10x faster than heuristic agents, the economy rewards knowledge too heavily. If the random agent can still progress, the economy may be too generous.

### 2.3 Feedback Control Systems

Some games implement real-time economic control loops:

```
IF total_currency_in_economy > target_threshold:
    reduce_drop_rates(scale_factor)
    increase_shop_prices(scale_factor)
ELSE IF total_currency_in_economy < target_threshold:
    increase_drop_rates(scale_factor)
    decrease_shop_prices(scale_factor)
```

**Albion Online's "Global Discount"** is a prominent example: it stabilizes the Gold/Silver exchange rate by dynamically adjusting how much Silver is removed from the economy — functioning like a macroeconomic thermostat.

### 2.4 Unity Game Simulation

Unity provides cloud-based simulation infrastructure that:
- Runs game builds headlessly at scale (thousands of parallel instances)
- Uses AI agents to play through content automatically
- Tracks designer-defined metrics (completion time, resource held, deaths per level)
- Supports parameter sweeps (test 100 different values of a drop rate simultaneously)
- Returns results as dashboards for designer analysis

This approach tests changes against actual game code rather than abstract models.

**Sources:**
- [Machinations — What Are Game Simulations](https://machinations.io/articles/what-are-game-simulations-and-why-should-you-care)
- [Unity Blog — Game Simulation](https://unity.com/blog/technology/optimize-your-game-balance-with-unity-game-simulation)
- [Sonamine — Data-Driven Economy Balance](https://www.sonamine.com/blog/achieving-game-economy-balance-through-data-driven-insights)

---

## 3. Inflation Control

Virtual economies are inherently inflationary because currency is created from nothing (killing enemies, selling to NPCs, quest rewards) with no natural physical constraint on supply.

### 3.1 Why Games Inflate

Every player action that generates currency without consuming an equivalent resource adds money to the economy. In multiplayer games, this compounds across the entire player base. The total money supply grows every second the game is live.

**Inflation formula (simplified):**
```
InflationRate = (TotalCurrencyGenerated - TotalCurrencyRemoved) / TotalCurrencyInCirculation
```

If this ratio stays positive over time, purchasing power erodes.

### 3.2 Historical Case Studies

| Game | What Happened | Root Cause |
|------|--------------|------------|
| **Diablo III** | Hyperinflation; gold became worthless | Infinite gold generation, insufficient sinks, real-money auction house amplified farming incentives |
| **Diablo II** | Players abandoned gold entirely, traded Stone of Jordan items | Gold had no meaningful sinks; SoJ had intrinsic crafting value |
| **Asheron's Call** | Secondary barter economy emerged using shards | Gold oversupply; shards required for essential late-game crafting |
| **Gaia Online** | Hyperinflation so severe devs offered $250 charity donations per 15 trillion gold destroyed | Uncontrolled gold generators |
| **EVE Online** | Stable for 15+ years | Sophisticated sink/faucet tracking, player-driven market, ship destruction as primary sink |

### 3.3 Anti-Inflation Mechanisms (Ranked by Effectiveness)

**Tier 1 — Structural (Built into Core Loop)**

1. **Proportional Sink Scaling**: As players earn more, sinks scale proportionally. Coal example: shovel (1/min, free) → steam drill (2/min, costs 100 coal) → dynamite (3/min, costs 500 coal). The ratio of cost-to-output increases, absorbing inflation naturally.

2. **Item Degradation / Destruction**: Equipment wears out or is lost on death. EVE Online's ship destruction is the gold standard — every PvP battle permanently removes assets from the economy.

3. **Crafting Material Consumption**: Crafting consumes multiple inputs to produce one output, acting as a natural resource sink. The ratio of inputs to outputs controls drain speed.

**Tier 2 — Systemic (Economy-wide Mechanisms)**

4. **Transaction Taxes**: Small percentage on every trade, auction, or transfer. WoW's Auction House takes a 5% cut. Even 1-2% on millions of daily transactions removes substantial currency.

5. **Repair / Maintenance Costs**: Equipment degrades and must be repaired. Scales naturally with player wealth since better gear costs more to maintain.

6. **Death Penalties**: Percentage-based gold loss on death. Must be percentage-based, not flat, to scale with wealth.

**Tier 3 — Content-Driven**

7. **Prestige / Cosmetic Sinks**: Ultra-expensive cosmetic items that don't affect gameplay. Players voluntarily remove currency for status.

8. **Seasonal Resets**: Full or partial economy resets each season. Effective in competitive games but controversial in persistent worlds.

9. **Premium Currency Bridge**: Allow players to buy premium currency with soft currency (WoW Token, EVE PLEX). Creates a sink while providing value to both buyers and sellers.

### 3.4 The Pinch Point

The **pinch point** is the moment where a player's demand for a resource is maximized because supply feels scarce but not hopeless. This is the sweet spot for monetization and engagement.

Inflation destroys pinch points by making everything abundant. When gold is worthless, the incentive to buy gems (or earn gold) collapses. Protecting pinch points is the primary economic objective.

**Sources:**
- [Machinations — Game Economy Inflation](https://machinations.io/articles/what-is-game-economy-inflation-how-to-foresee-it-and-how-to-overcome-it-in-your-game-design)
- [Gamedeveloper — Managing Virtual Economies](https://www.gamedeveloper.com/business/managing-virtual-economies-inflation-domination)
- [Gold Sink — Wikipedia](https://en.wikipedia.org/wiki/Gold_sink)
- [1kx Network — Sinks & Faucets](https://medium.com/1kxnetwork/sinks-faucets-lessons-on-designing-effective-virtual-game-economies-c8daf6b88d05)

---

## 4. Dual-Currency Tuning

Most successful F2P games use at least two currencies. The dual-currency system separates engagement currency from monetization currency.

### 4.1 Soft Currency (Earned)

- Earned through gameplay: quest completion, enemy kills, daily login, achievements
- Spent on core progression: upgrades, consumables, basic items
- Primary purpose: maintain engagement loop and teach spending behavior
- Should flow freely enough that players rarely feel stuck but scarce enough to drive decisions

### 4.2 Hard Currency (Purchased)

- Primarily acquired with real money (small amounts earnable in-game to teach value)
- Spent on acceleration, cosmetics, premium items, convenience
- Primary purpose: revenue generation
- Must never gate core progression entirely (pay-to-win perception kills retention)

### 4.3 Exchange Rate Design

The relationship between hard and soft currency is the most sensitive economic lever:

| Approach | Description | Risk |
|----------|-------------|------|
| **Fixed exchange** | 1 gem = 100 gold always | Inflation devalues gems; no market dynamics |
| **Player-driven exchange** | Players set rates (WoW Token) | Volatile; requires large player base for liquidity |
| **No direct exchange** | Currencies serve completely separate purposes | Cleaner but limits monetization flexibility |
| **One-way exchange** | Hard → soft only (not reverse) | Prevents gold farmers from converting to real value |

### 4.4 Tuning Guidelines

- **Soft currency earn rate**: A session should generate enough to make one meaningful purchase every 2-3 sessions
- **Hard currency pricing**: Anchor to real-world value perception ($1 = round number of gems, e.g., 100)
- **Bundle psychology**: Larger gem packs should offer 15-30% more per dollar to incentivize larger purchases
- **First purchase**: Offer a heavily discounted "starter pack" (3-5x normal value) to break the spending barrier
- **Dual sinks**: Both currencies need independent sinks. If only soft currency has sinks, hard currency accumulates and its perceived value drops

### 4.5 Multi-Currency Complexity

Some games use 3+ currencies (e.g., gold + gems + event tokens + guild currency). Each additional currency:
- Adds a tuning lever but also a balancing burden
- Must have clear earning and spending paths
- Risks confusing players if purposes overlap

**Rule of thumb**: If a new currency can be expressed as a subset of an existing currency's functionality, merge them instead.

**Sources:**
- [Machinations — F2P Game Economy Design](https://machinations.io/articles/game-economy-design-free-to-play-games)
- [Medium/JBDev — 11 In-Game Currencies](https://medium.com/ironsource-levelup/11-in-game-currencies-you-need-to-know-about-8775c6724bcb)
- [Gamedeveloper — Types of Game Currencies](https://www.gamedeveloper.com/business/types-of-game-currencies-in-mobile-free-to-play)
- [Kolibri Games — Economy in F2P Part 2](https://www.kolibrigames.com/blog/economy-in-free-to-play-mobile-games-part-2/)

---

## 5. Drop Rate Mathematics

Loot systems are probability engines. Getting the math right determines whether players feel rewarded or cheated.

### 5.1 Weight-Based Loot Tables

The most common system assigns each item a weight rather than a percentage. This makes adding/removing items trivial (no need to rebalance all percentages).

```
Item       Weight    Probability
Sword      10        10/150 = 6.67%
Shield     40        40/150 = 26.67%
Nothing    100       100/150 = 66.67%
TOTAL      150
```

**Probability formula:**
```
P(item) = item_weight / sum(all_weights)
```

Adding a new item (e.g., Helmet, weight 25) automatically reduces all other probabilities without changing their weights:
```
P(Sword) = 10/175 = 5.71%  (was 6.67%)
P(Shield) = 40/175 = 22.86%  (was 26.67%)
P(Helmet) = 25/175 = 14.29%  (new)
P(Nothing) = 100/175 = 57.14%  (was 66.67%)
```

### 5.2 Tiered Loot Systems

Many games roll twice: first for rarity tier, then for specific item within that tier.

```
Step 1: Roll rarity
  Common:    60%
  Uncommon:  25%
  Rare:      10%
  Epic:       4%
  Legendary:  1%

Step 2: Roll item within rarity (uniform distribution)
  If Rare, and there are 20 rare items:
  P(specific rare item) = 0.10 * (1/20) = 0.5%
```

This approach lets designers tune rarity independently from item variety.

### 5.3 Probability of Getting at Least One Drop in N Attempts

The fundamental formula for "how many tries until I get it":

```
P(at least one) = 1 - (1 - p)^n
```

Where `p` = drop rate per attempt, `n` = number of attempts.

| Drop Rate | 10 tries | 50 tries | 100 tries | 200 tries |
|-----------|----------|----------|-----------|-----------|
| 1%        | 9.6%     | 39.5%    | 63.4%     | 86.6%     |
| 5%        | 40.1%    | 92.3%    | 99.4%     | ~100%     |
| 10%       | 65.1%    | 99.5%    | ~100%     | ~100%     |
| 0.1%      | 1.0%     | 4.9%     | 9.5%      | 18.1%     |

### 5.4 Expected Attempts to First Drop

```
Expected attempts = 1 / p
```

A 1% drop rate requires an average of 100 attempts. But due to geometric distribution variance, about 37% of players will need *more* than the expected number.

### 5.5 Sampling Without Replacement (Tetris Method)

Instead of independent rolls, shuffle a pool and draw sequentially. Once drawn, an item is removed until the pool resets.

**Tetris example:** Each batch contains all 7 pieces. Players are guaranteed to see every piece within 7 draws. This dramatically reduces worst-case streaks compared to independent random draws.

Application to loot: Create a loot "deck" of N items. Draw without replacement. When the deck empties, reshuffle. This guarantees even distribution over time while maintaining per-draw randomness.

### 5.6 Statistical Testing of Drop Rates

When validating drop rates from live data:

- **1-sample proportion test**: Compare observed drops to expected rate
  - Example: 4 drops in 90 kills at expected 4.44% → 95% CI: [1.7%, 11%]
  - With 40 drops in 900 kills → tighter CI: [3.28%, 5.99%]
- **Chi-squared test**: Compare distributions across item categories
- **Required sample sizes** (for statistical power):
  - Small effect (w=0.2): ~429 observations
  - Subtle effect (w=0.1): ~1,717 observations

**Sources:**
- [Gamedeveloper — Loot Drop Best Practices](https://www.gamedeveloper.com/design/loot-drop-best-practices)
- [Wintermute Digital — Designing Luck: Loot Distributions](https://wintermutedigital.com/post/probcdf/)
- [Lost Garden — Loot Drop Tables](https://lostgarden.com/2014/12/08/loot-drop-tables/)
- [Gamedeveloper — Defining Loot Tables in ARPG](https://www.gamedeveloper.com/design/defining-loot-tables-in-arpg-game-design)
- [softwareprocess.es — Statistics for Randomized Games](https://softwareprocess.es/homepage/posts/stats-for-games/)

---

## 6. XP Curve Formulas

The XP curve determines how long each level takes and how player power scales through the game. It is the backbone of progression pacing.

### 6.1 Common Curve Types

#### Linear
```
XP(level) = base + (increment * level)
```
Every level requires the same additional XP. Simple but creates a flat middle game — early levels feel slow relative to reward, late levels feel identical to each other.

#### Polynomial (Quadratic)
```
XP(level) = a * level^2 + b * level + c
```
Starts gentle, accelerates. Good for games where endgame should feel earned. Most common choice for single-player RPGs.

#### Exponential
```
XP(level) = a * b^level + c
```
Each level requires a *multiplicative* increase. Creates very steep late-game progression. Used when the level cap is a meaningful barrier.

#### Logarithmic
```
XP(level) = a * log_b(level) + c
```
Rapid early gains that taper off. Good for diminishing returns on stats. Higher base `b` = gentler curve; lower base = steeper sustained growth.

#### Sigmoid (S-Curve)
```
XP(level) = C * (e^(level - a) / (e^(level - a) + 1)) + 1
```
Slow start, rapid middle, slow finish. Natural "learning curve" shape. Excellent for games that want a tutorial ramp, a midgame sprint, and an endgame plateau.

#### Oscillating
```
XP(level) = C * sin(level) + (C + 1)
```
Values fluctuate cyclically. Rarely used for total XP but useful for bonus multipliers or difficulty modulation.

### 6.2 Real Game Formulas

**Dungeons & Dragons (5e approximation):**
```
XP(level) = 500 * level^2 - 500 * level
```
Extremely steep — going from level 19 to 20 requires as much XP as levels 1-10 combined.

**Pokemon (Gen 1, Fast growth group):**
```
XP(level) = (4 * level^3) / 5
```
Cubic growth. Level 50 requires 100,000 XP; level 100 requires 800,000 XP.

**Disgaea:**
```
XP(level) = 0.04 * level^3 + 0.8 * level^2 + 2 * level
```
Gentle polynomial. Designed for a game where everything levels (characters, items, etc.), so per-item curve must be shallow.

**RuneScape:**
```
XP(level) = floor( sum(n=1 to level-1) of floor(n + 300 * 2^(n/7)) / 4 )
```
Recursive exponential sum. Creates dramatic late-game requirements — level 92 is the halfway point to level 99.

**World of Warcraft (legacy):**
```
Delta_XP(level) = ((8 * level) + Diff(level)) * MXP(level) * RF(level)
```
Where `Diff`, `MXP`, and `RF` are level-dependent lookup functions for difficulty scaling, monster XP, and rest factor.

### 6.3 Implementation (C#/Unity)

```csharp
// Exponential XP curve
double GetXPForLevel(int level, float a, float b, float c) {
    double xp = a * Mathf.Pow(b, level) + c;
    return Mathf.Floor((float)xp);
}

// Sigmoid XP curve
double GetXPForLevel(int level, float C, float midpoint) {
    double e = Math.E;
    float p = level - midpoint;
    float powered = Mathf.Pow((float)e, p);
    return Mathf.Ceil((float)((C * (powered / (powered + 1))) + 1));
}

// Logarithmic XP curve
double GetXPForLevel(int level, float logBase, float offset) {
    double xp = Mathf.Log(level, logBase) + offset;
    return Mathf.Ceil((float)xp);
}
```

### 6.4 Choosing a Curve

| Game Type | Recommended Curve | Rationale |
|-----------|-------------------|-----------|
| Short RPG (20-40 hours) | Polynomial (quadratic) | Steady acceleration without extreme endgame |
| MMO | Exponential or RuneScape-style | Endgame should gate content for months |
| Mobile / Casual | Sigmoid | Quick early progress hooks players; plateau prevents runaway |
| Roguelike / Meta-progression | Logarithmic | Diminishing returns prevent permanent power creep |
| Infinite progression | Linear | Consistent effort per level indefinitely |

### 6.5 Data Type Warning

For games with high level caps (100+), XP values can overflow 32-bit integers. Use `long` (64-bit, max ~9.2e18) or `ulong` for safety.

**Sources:**
- [Davide Aversa — GameDesign Math: RPG Level-based Progression](https://www.davideaversa.it/blog/gamedesign-math-rpg-level-based-progression/)
- [Pav Creations — Level Systems and Character Growth](https://pavcreations.com/level-systems-and-character-growth-in-rpg-games/)
- [How To Make An RPG — Levels](https://howtomakeanrpg.com/r/a/how-to-make-an-rpg-levels.html)
- [Mathematics of XP — Only a Game](https://onlyagame.typepad.com/only_a_game/2006/08/mathematics_of_.html)

---

## 7. Damage / Health Scaling

Combat math determines whether fights feel fair, challenging, or broken. The scaling approach chosen affects every aspect of game balance.

### 7.1 Core Damage Formulas

#### Subtractive Defense (Dragon Quest / Fire Emblem)
```
Damage = Attack - Defense
```
Simple and intuitive. Problem: high defense can reduce damage to 0, making tanky enemies invincible. Most games add a minimum damage floor (e.g., `max(1, Attack - Defense)`).

#### Multiplicative / Percentage Defense
```
Damage = Attack * (1 - DefensePercent)
```
Where `DefensePercent` is capped (e.g., 0-90%). Defense never fully negates damage. Scales cleanly across all power levels.

#### Ratio-Based (Pokemon-style)
```
Damage = ((2*Level/5 + 2) * Power * (Atk/Def)) / 50 + 2) * Modifier
```
Where `Modifier` includes type effectiveness, critical hits, random variance (0.85-1.00), and STAB bonus.

#### Armor as Damage Reduction (Diablo-style)
```
DamageReduction = Armor / (Armor + K)
```
Where `K` is a constant that determines the diminishing returns curve. At `K = 100`: 100 armor = 50% reduction, 200 armor = 67%, 1000 armor = 91%. This formula naturally provides diminishing returns without a hard cap.

### 7.2 Stat Growth Approaches

#### Linear Growth (Fire Emblem)
Each level-up grants +1 to a stat (probability-gated). Over 20 levels, stats roughly double. Advantage: early-game equipment stays relevant. A sword that gives +5 attack matters at level 1 (base attack ~5) and still matters at level 20 (base attack ~15).

#### Exponential Growth (Dragon Quest)
Stats increase by roughly two orders of magnitude over 30 levels. A level 1 character has ~15 HP; a level 30 character has ~200 HP. This creates an "equipment treadmill" where old gear becomes useless, but it also creates clear power gates.

#### Percentage-Based Bonuses (Fire Emblem Heroes)
```
Effective_Attack = Base_Attack * (1 + bonus%)
```
Example: Weapon triangle gives +20%/-20% rather than flat +1/-1. Scales identically at all power levels. This is the recommended approach for scalable systems.

### 7.3 Diminishing Returns Formula

For stats with soft caps (critical chance, dodge, cooldown reduction):
```
EffectiveValue = MaxValue * (RawValue / (RawValue + K))
```

| Raw Value | K=50, Max=100% | K=100, Max=100% |
|-----------|----------------|-----------------|
| 10        | 16.7%          | 9.1%            |
| 50        | 50.0%          | 33.3%           |
| 100       | 66.7%          | 50.0%           |
| 200       | 80.0%          | 66.7%           |
| 500       | 90.9%          | 83.3%           |

This prevents any single stat from dominating and maintains meaningful build choices at all investment levels.

### 7.4 Health Scaling Design Principles

- **Player HP should scale slower than enemy damage** to maintain tension
- **Healing should scale with max HP** (percentage-based) not flat amounts
- **One-shot threshold**: If any attack can deal >70% of player max HP, it feels unfair unless telegraphed
- **TTK (Time to Kill)**: The number of hits to defeat an enemy at-level should stay roughly constant throughout the game (e.g., always 3-5 hits). This means damage and HP must scale at the same rate for at-level content.

### 7.5 Combat Turn Economy

```
EffectiveTurnsToKill = EnemyHP / PlayerDamagePerTurn
EnemyTurnsToKill = PlayerHP / EnemyDamagePerTurn
```

A weapon upgrade that increases damage by 20% effectively gives the player 20% more HP (because the enemy gets fewer turns to attack). This is why offensive and defensive stats must be balanced together.

**Sources:**
- [Sinister Design — Designing RPG Mechanics for Scalability](https://sinisterdesign.net/designing-rpg-mechanics-for-scalability/)
- [Pav Creations — Level Systems and Character Growth](https://pavcreations.com/level-systems-and-character-growth-in-rpg-games/)
- [GameDev.net — Formulas for RPG Combat](https://www.gamedev.net/forums/topic/660352-formulas-math-and-theories-for-rpg-combatleveling-systems/)
- [Gamescrye — 5 Tips for Balancing RPGs](https://gamescrye.com/blog/5-tips-for-balancing-an-rpg-game/)

---

## 8. Difficulty Curves

The difficulty curve is the trajectory of challenge as the player progresses. It directly impacts engagement, retention, and flow state.

### 8.1 Flow Theory Foundation

Mihaly Csikszentmihalyi's Flow Theory describes a state of complete absorption where performance peaks. Flow exists in a narrow channel between:

- **Anxiety zone**: Challenge exceeds skill — player feels frustrated and helpless
- **Boredom zone**: Skill exceeds challenge — player feels unchallenged and disengaged
- **Flow channel**: Challenge slightly exceeds current skill but remains achievable

The designer's job is to keep the difficulty curve within the flow channel as player skill increases.

### 8.2 Curve Types (Seven Primary Patterns)

#### 1. Fixed Linear
```
Difficulty(t) = constant
```
No change over time. Works for puzzle games where complexity comes from the puzzle, not the system. Quickly causes boredom in action games.

#### 2. Fixed Increasing Linear
```
Difficulty(t) = a * t + b
```
Predictable, steady increase. Easy to design for but feels mechanical.

#### 3. Fixed Increasing Wave (Sawtooth / Sine)
```
Difficulty(t) = a * t + A * sin(w * t)
```
Overall upward trend with oscillation. Creates tension/release cycles. Each wave crest is a mini-boss or challenge spike; each trough is a recovery period. The wave amplitude (`A`) and frequency (`w`) control intensity.

#### 4. Logarithmic
```
Difficulty(t) = a * log(t) + b
```
Steep early difficulty increase that plateaus. Good for competitive games where skill-based play replaces difficulty after mastery.

#### 5. Interval-Based (Randomized Bands)
```
Difficulty(t) = random(lower_bound(t), upper_bound(t))
```
The game selects difficulty randomly within a defined range that shifts over time. Creates unpredictability across playthroughs. Good for roguelikes.

#### 6. Widening Interval Wave
Start with narrow difficulty bands (precise control of early experience) that widen over time (more variance in late game). The widening can be linear or exponential.

#### 7. Logarithmic Widening Wave
Combines logarithmic convergence toward a ceiling with widening intervals. Provides controlled early experience, varied late experience, and a natural maximum difficulty.

### 8.3 Adaptive / Dynamic Difficulty Adjustment (DDA)

DDA systems monitor player performance and adjust difficulty in real-time:

```
IF player_deaths_recent > threshold:
    reduce_enemy_damage(10%)
    increase_health_drops(20%)
ELSE IF player_completion_time < target:
    increase_enemy_count(15%)
    reduce_health_drops(10%)
```

**Risks of DDA:**
- Players can intentionally play poorly to reduce difficulty (exploitation)
- Can feel patronizing if visible to the player
- Undermines achievement if players learn the system adapts

**Best practices:**
- Keep DDA invisible (never tell the player)
- Adjust environmental factors (spawn count, pickup frequency) rather than core stats
- Apply a floor and ceiling — never make the game trivially easy or impossibly hard
- Ramp adjustments slowly (5-10% per death) to prevent oscillation

### 8.4 Difficulty and Progression Interaction

Difficulty curves must account for player power growth:

```
Effective_Difficulty(t) = Raw_Difficulty(t) - Player_Power(t)
```

If both increase linearly at the same rate, effective difficulty is flat — the player feels no progression. The ideal pattern:

1. **Early game**: Player power grows faster than difficulty (empowerment phase)
2. **Mid game**: Difficulty catches up (challenge phase)
3. **Late game**: Difficulty slightly exceeds power growth (mastery phase)

This creates the classic RPG "feel": initially empowering, eventually demanding.

**Sources:**
- [Gamedeveloper — Difficulty Curves](https://www.gamedeveloper.com/design/difficulty-curves)
- [Gamedeveloper — Difficulty Curves: How to Get the Right Balance](https://www.gamedeveloper.com/design/difficulty-curves-how-to-get-the-right-balance-)
- [Blood Moon Interactive — Flow Theory in Game Design](https://www.bloodmooninteractive.com/articles/flow-theory.html)
- [ACM — Transforming Difficulty Curves Using Function Composition](https://dl.acm.org/doi/fullHtml/10.1145/3290605.3300781)
- [IntechOpen — Dynamic Difficulty Adjustment](https://www.intechopen.com/chapters/1228576)

---

## 9. Economy Health Metrics

Measuring economy health requires tracking the right KPIs and knowing what constitutes healthy vs. pathological values.

### 9.1 Core Economy KPIs

| Metric | Formula | Healthy Range | Warning Sign |
|--------|---------|---------------|-------------|
| **Currency Velocity** | Transactions / Time Period | Stable or slowly increasing | Sudden spikes or drops |
| **Currency Depth** | Total currency held by all players | Grows linearly with player base | Exponential growth (inflation) |
| **Gini Coefficient** | Wealth inequality index (0 = equal, 1 = one player has everything) | 0.3-0.6 | >0.8 (economy serving only top players) |
| **Sink/Source Ratio** | Total sinks / Total sources per period | 0.8-1.0 | <0.5 (inflationary) or >1.2 (deflationary) |
| **Time to Meaningful Purchase** | Sessions until player can buy something impactful | 2-5 sessions | >10 (frustration) or <1 (too generous) |
| **Virtual Wallet Size** | Average currency held per player | Steady or slowly growing | Rapid accumulation (nothing to spend on) |

### 9.2 Revenue-Specific KPIs

| Metric | Description | Benchmark |
|--------|-------------|-----------|
| **ARPU** | Average Revenue Per User (all users) | $0.50-$2.00/month (mobile) |
| **ARPPU** | Average Revenue Per Paying User | $20-$50/month (mobile) |
| **Conversion Rate** | Free → Paying users | 2-5% (mobile F2P) |
| **LTV** | Lifetime Value of a player | Should be >3x Customer Acquisition Cost |
| **D1/D7/D30 Retention** | % of players returning | D1: 40%+, D7: 20%+, D30: 10%+ |
| **Purchase Frequency** | Transactions per paying user per month | 2-4 is healthy |

### 9.3 Economy Monitoring Dashboard

A minimum viable economy dashboard tracks:

1. **Currency In vs. Currency Out** (daily, weekly, monthly) — plotted as stacked area charts
2. **Average wallet size by player cohort** (new, 7-day, 30-day, 90-day)
3. **Top 10% vs. Bottom 50% wealth ratio** — measures economic stratification
4. **Item price index** (for player-driven markets) — tracks inflation over time
5. **Sink utilization** — which sinks are players actually using vs. ignoring
6. **Source concentration** — are 90% of earnings coming from one source (indicates loop imbalance)

### 9.4 Audit Cadence

| Frequency | Check |
|-----------|-------|
| Daily | Currency in/out ratio, abnormal spikes, exploit indicators |
| Weekly | Wallet distribution, sink utilization, source concentration |
| Monthly | Inflation rate, Gini coefficient, LTV trends, cohort progression |
| Quarterly | Full economy review, model recalibration, feature impact assessment |

**Sources:**
- [DataCalculus — Understanding Player Spending Behavior](https://datacalculus.com/en/blog/computer-games/game-economist/understanding-player-spending-behavior-the-role-of-a-game-economist)
- [MetricFire — Mobile Game KPIs](https://www.metricfire.com/blog/the-most-important-kpis-for-monitoring-mobile-games/)
- [Sonamine — Data-Driven Economy Balance](https://www.sonamine.com/blog/achieving-game-economy-balance-through-data-driven-insights)
- [RocketBrush — 50 Mobile Game KPIs](https://rocketbrush.com/blog/mobile-game-metrics-handbook-50-kpis-for-developers-and-marketing-specialists)

---

## 10. Faucet / Sink Analysis

The faucet/sink (or tap/drain) model is the foundational framework for understanding resource flow in any game economy.

### 10.1 Core Model

Think of the economy as a bathtub:
- **Faucets** pour resources in (enemy kills, quest rewards, crafting, daily login bonuses)
- **Sinks** drain resources out (purchases, crafting costs, repair, taxes, item destruction)
- **Water level** = total resources in circulation

**Equilibrium condition:**
```
Sum(all_faucet_rates) ≈ Sum(all_sink_rates)
```

If faucets > sinks: inflation. If sinks > faucets: deflation (players can't progress).

### 10.2 Value Chain Framework (Lost Garden)

Daniel Cook's value chain model structures the economy as a linear sequence:

```
Action → Inputs → Transformation → Outputs → Anchor
```

- **Action**: What the player does (chop tree, kill monster, mine ore)
- **Inputs**: Resources consumed (time, stamina, tools, materials)
- **Transformation**: The conversion process (crafting recipe, combat encounter)
- **Outputs**: Resources produced (wood, gold, XP, items)
- **Anchor**: The psychological need served (self-expression, mastery, social status)

Every chain must terminate at an anchor. Chains without anchors produce resources nobody wants. Anchors without chains produce desire without fulfillment.

### 10.3 Faucet Categories

| Category | Examples | Balancing Lever |
|----------|----------|-----------------|
| **Combat rewards** | Enemy gold drops, loot | Drop rate, enemy density |
| **Quest/Mission rewards** | Completion bonuses | Reward amount, quest frequency |
| **Time-based generation** | Idle income, mines, farms | Generation rate, storage caps |
| **Achievement/Milestone** | One-time bonuses for firsts | Total available, gating conditions |
| **Daily/Login bonuses** | Calendar rewards | Escalating value, reset frequency |
| **PvP rewards** | Victory bonuses | Net-zero if loser pays (transfer, not generation) |
| **Conversion** | Selling items to NPCs | NPC buy prices, vendor trash frequency |

### 10.4 Sink Categories

| Category | Examples | Balancing Lever |
|----------|----------|-----------------|
| **Consumables** | Potions, ammo, food, buffs | Consumption rate, effectiveness |
| **Crafting costs** | Material + gold to create items | Recipe costs, failure rates |
| **Equipment maintenance** | Repair costs, durability loss | Degradation rate, repair pricing |
| **Transaction taxes** | AH cuts, trade fees, NPC commissions | Tax percentage |
| **Upgrade costs** | Level-up fees, enchanting, gem slots | Exponential cost scaling |
| **Death penalties** | Gold loss, XP loss, gear drop | Severity, recovery options |
| **Prestige/Cosmetic** | Titles, skins, housing, mounts | Price points, exclusivity |
| **Time sinks** | Build timers, travel time | Can be skipped with hard currency |

### 10.5 Balancing Process

**Step 1: Map all flows.** Create a diagram showing every faucet and sink for each resource. Use arrows to show direction and label with rates.

**Step 2: Calculate net flow per session.**
```
NetFlow = Sum(faucet_rate * probability * frequency) - Sum(sink_cost * probability * frequency)
```

**Step 3: Define target progression pace.** "A new player should earn their first significant upgrade in session 3" → work backward to required net flow.

**Step 4: Stress test edge cases.**
- What if a player only uses the highest-efficiency faucet? (Farming optimal content)
- What if a player never uses optional sinks? (Hoarding)
- What if a player uses every sink simultaneously? (Aggressive spending)

**Step 5: Iterate.** Run simulations, playtest, adjust. The first pass is never right.

### 10.6 Common Failure Modes

| Failure | Symptom | Fix |
|---------|---------|-----|
| **Missing sink** | Players accumulate resources with nothing to spend on | Add aspirational purchases (cosmetics, prestige) |
| **Sink too harsh** | Players feel punished; stop engaging with the system | Reduce mandatory sinks; make more sinks optional |
| **Faucet too generous** | Inflation; progression becomes trivial | Reduce rates or add proportional sinks |
| **Single dominant faucet** | Players only do one activity (optimal farming) | Diminishing returns on repeated actions; diversify rewards |
| **Leaky sink** | Sink can be avoided entirely (optional tax, skippable repair) | Make some sinks mandatory or tie to progression |

**Sources:**
- [Lost Garden — Value Chains](https://lostgarden.com/2021/12/12/value-chains/)
- [Department of Play — Principles of Building a Game Economy](https://departmentofplay.net/the-principles-of-building-a-game-economy/)
- [Both Guns Blazing — Game Economies and Currency Flows](https://bothgunsblazingblog.wordpress.com/2013/10/28/game-economies-and-currency-flows/)
- [CrustLab — Understanding Game Economy Design](https://crustlab.com/blog/understanding-game-economy-design/)

---

## 11. Machinations Tool

Machinations is the industry-standard visual tool for modeling and simulating game economies without writing code.

### 11.1 What It Is

A browser-based platform (machinations.io) that uses a Turing-complete visual language to model game systems. Think of it as a flowchart where the nodes actually execute and you can watch resources flow through the system in real-time.

### 11.2 Core Building Blocks

The language consists of three categories totaling 16 elements:

**5 Resource Types:**
Resources are the "things" that flow through the system — gold, XP, health, items, etc.

**9 Node Types:**

| Node | Function | Icon |
|------|----------|------|
| **Source** | Generates resources from nothing (faucet) | Triangle pointing right |
| **Drain** | Destroys resources permanently (sink) | Triangle pointing left |
| **Pool** | Stores resources (inventory, wallet) | Circle |
| **Gate** | Routes resources based on probability or conditions | Diamond |
| **Converter** | Transforms input resources into output resources | Rectangle with arrow |
| **Trader** | Exchanges resources between pools | Double arrow |
| **Register** | Reads values without consuming (sensor) | Hexagon |
| **Delay** | Holds resources for a time before releasing | Clock |
| **End Condition** | Triggers when a condition is met (win/lose) | Octagon |

**2 Connection Types:**

| Connection | Purpose |
|------------|---------|
| **Resource Connection** | Moves resources between nodes (solid arrow) |
| **State Connection** | Reads state of one node to modify another (dashed arrow) |

### 11.3 Simulation Capabilities

- **Real-time execution**: Watch resources flow through the diagram step by step
- **High-speed batch runs**: Execute thousands of simulations to gather statistical distributions
- **Artificial players**: Create agents with different strategies to stress-test the economy
- **Parameter sweeps**: Test ranges of values (e.g., drop rate from 1% to 10% in 0.5% increments)
- **Data export**: Export simulation results as CSV for further analysis
- **Collaborative editing**: Multiple designers can work on the same diagram simultaneously

### 11.4 Scale and Complexity

Production Machinations models for major F2P games can reach **~3,500 nodes**, simulating years of gameplay across multiple player archetypes. These models track every currency, every resource, every conversion, and every sink across the entire game.

### 11.5 When to Use Machinations vs. Spreadsheets

| Aspect | Spreadsheet | Machinations |
|--------|-------------|--------------|
| **Static analysis** | Excellent | Overkill |
| **Dynamic simulation** | Possible but fragile | Purpose-built |
| **Feedback loops** | Hard to model | Native support |
| **Probability/randomness** | Requires VBA/scripts | Built-in gates |
| **Collaboration** | Limited (file sharing) | Real-time collaborative |
| **Learning curve** | Low | Medium |
| **Cost** | Free | Free tier available; paid for full features |

### 11.6 Practical Workflow

1. **Sketch the economy** on paper: identify all resources, faucets, sinks, conversions
2. **Build the diagram** in Machinations: one node per resource flow element
3. **Set initial values**: pool starting amounts, flow rates, probabilities
4. **Run simulation**: observe 100-1000 time steps
5. **Identify problems**: pools that overflow (inflation), pools that empty (starvation), unused paths
6. **Tune parameters**: adjust rates, add sinks, modify gates
7. **Validate**: compare against spreadsheet expectations and playtest feel
8. **Iterate**: repeat until simulation matches desired player experience

**Sources:**
- [Machinations.io — Official Site](https://machinations.io/)
- [Gamedeveloper — The Designer's Notebook: Machinations](https://www.gamedeveloper.com/design/the-designer-s-notebook-machinations-a-new-way-to-design-game-mechanics)
- [GameRefinery — Creating a Winning Economy with Machinations](https://www.gamerefinery.com/episode-28-how-to-create-a-winning-in-game-economy-with-machinations/)
- [Well Done Games — Using Machinations for IndusTree](https://well-done-games.com/blog/how-we-used-machinations-to-simulate-the-economy-of-industree)

---

## 12. Gacha and Pity System Math

Gacha systems are probability-driven monetization mechanics. The math behind them is surprisingly sophisticated — and legally required to disclose in many jurisdictions.

### 12.1 Base Rate Structure

Typical gacha rates (using Genshin Impact as reference):

| Rarity | Base Rate | Pity Threshold |
|--------|-----------|----------------|
| 3-star | 94.3% | None |
| 4-star | 5.1% | Guaranteed at 10 pulls |
| 5-star | 0.6% | Soft pity at 74, hard pity at 90 |

### 12.2 Soft Pity Mechanics

Soft pity increases the pull rate as the player approaches the hard pity threshold, creating a gradual ramp rather than an all-or-nothing guarantee.

**Genshin Impact soft pity formula (reverse-engineered):**
```
For pulls 1-73:  rate = 0.6%
For pulls 74-89: rate = 0.6% + (pull_number - 73) * 6.0%
Pull 90:         rate = 100% (hard pity)
```

This creates an effective average of ~62.5 pulls per 5-star, not 90 (the hard pity) or 167 (the 1/0.006 expected value without pity).

### 12.3 The 50/50 System

When a 5-star drops on a limited banner:
- **50% chance** it's the featured character
- **50% chance** it's a standard character (you "lose the 50/50")

If you lose the 50/50, your **next** 5-star is **100% guaranteed** to be the featured character. This creates a two-tier guarantee system:

```
Probability of getting featured character in N pulls:
  P(featured) = P(win_50/50) + P(lose_50/50) * P(get_another_5star)
```

Worst case: 180 pulls (lose 50/50 at pull 90, then hit hard pity again at pull 180).

### 12.4 Expected Cost Calculation

```
Expected pulls for one featured 5-star:
  Best case:  1 pull (0.6% * 50% = 0.3%)
  Average:    ~105 pulls (accounting for soft pity + 50/50)
  Worst case: 180 pulls (hard pity twice)

At ~$2 per pull:
  Average cost: ~$210
  Worst case:   ~$360
```

### 12.5 Dynamic Programming for Probability Calculation

**State definition:** `(copies_obtained, pity_counter)`

**Transition matrix per pull:**
```
From state (copies, pity):
  → (copies, pity+1)  with probability (1 - r)       [no 5-star]
  → (copies, 0)       with probability r * (1 - rs)   [wrong 5-star]
  → (copies+1, 0)     with probability r * rs          [target 5-star]
```

Where:
- `r` = current 5-star rate (base + soft pity bonus)
- `rs` = sub-rate (chance the 5-star is the target)

This produces an exact probability distribution without simulation noise.

### 12.6 Probability of Getting 5-star in N Pulls

Using the formula `P = 1 - (1 - rate)^n` with soft pity adjustment:

```
For a 6-star system with 2% base rate:
P(at least one in N pulls) = 1 - (1 - 0.02 * rs)^n   [for first 50 pulls]

After pull 50 (pity kicks in):
rate(pull) = 0.02 * (pity_count - 48)   [escalating rate]
```

### 12.7 Constellation / Dupe System Math

Many gacha games require multiple copies for full power:

| Copies | Genshin Term | Power Increase |
|--------|-------------|----------------|
| 1 (C0) | Base | 100% |
| 2 (C1) | First constellation | ~5-15% |
| 3 (C2) | Second constellation | ~10-25% |
| 7 (C6) | Max constellation | ~30-80% |

Expected cost for C6: ~630 pulls (~$1,260 average, ~$1,260 worst case).

### 12.8 Pity System Design Principles

1. **Hard pity must exist** — players need a guaranteed ceiling on spending
2. **Soft pity improves feel** — gradual rate increases feel more natural than a sudden guarantee
3. **Pity should carry over** between banners (or players feel punished for waiting)
4. **Disclose rates** — required by law in Japan, China, Belgium; best practice everywhere
5. **First-time guarantee** — many games guarantee a strong pull in the first 10-30 pulls to hook new players

**Sources:**
- [Kyle Chen — Algorithms for Calculating Gacha Probabilities](https://kylechen.net/writing/gacha-probability/)
- [Game8 — Genshin Impact Pity System Explained](https://game8.co/games/Genshin-Impact/archives/305937)
- [Keqing Mains — Gacha Mechanics Library](https://library.keqingmains.com/general-mechanics/gacha)
- [GachaCalc — Top Gacha Games by Pull Value](https://gachacalc.com/articles/top-gacha-games-by-pull-value/)

---

## 13. Item Rarity Distribution

How items are distributed across rarity tiers affects loot excitement, player progression, and economic stability.

### 13.1 Standard Rarity Tiers

Most games use 4-6 tiers. The specific probabilities vary widely but follow a consistent pattern:

| Tier | Typical Name | Drop Rate Range | Color Convention |
|------|-------------|-----------------|-----------------|
| 1 | Common | 50-70% | White / Gray |
| 2 | Uncommon | 20-30% | Green |
| 3 | Rare | 5-15% | Blue |
| 4 | Epic | 1-5% | Purple |
| 5 | Legendary | 0.1-1% | Orange / Gold |
| 6 | Mythic/Unique | 0.01-0.1% | Red / Rainbow |

### 13.2 Distribution Shapes

**Geometric distribution** (most common):
Each tier is roughly 3-10x rarer than the previous. If Common = 60%, then Uncommon = 25%, Rare = 10%, Epic = 4%, Legendary = 1%.

**Power law distribution:**
```
P(rarity_tier) = C / tier^alpha
```
Where `alpha` controls the steepness. Higher alpha = rarer top-tier items. `C` is a normalization constant.

**Fibonacci-inspired:**
Some games space rarity thresholds at Fibonacci-like intervals: 1%, 2%, 3%, 5%, 8%, 13%, 21%, etc. This creates a "natural" feeling distribution.

### 13.3 Rarity and Power Relationship

Two schools of thought:

**Rarity = Power** (Diablo, Borderlands):
Rarer items are strictly more powerful. Simple to understand but creates mandatory chase for top-tier items and invalidates lower tiers.

**Rarity = Uniqueness** (Path of Exile, some Souls-likes):
Rarer items have unique effects but aren't necessarily stronger. A common sword with the right stats can outperform a legendary with wrong stats. Creates more build diversity but requires more design work.

**Hybrid approach** (World of Warcraft):
Rarer items are generally stronger *within their level range* but obsoleted by common items from higher-level content. This keeps both the rarity chase and the level-up progression meaningful.

### 13.4 Loot Table Architecture

**Flat table**: All items in one list with weights. Simple but hard to manage at scale.

**Hierarchical table**: Roll rarity first, then roll within that rarity. Easier to tune globally.

**Contextual tables**: Different tables per enemy, zone, activity. Allows thematic loot without affecting global rarity.

**Nested tables**: Tables can reference other tables. A "treasure chest" table might include a 10% chance to roll on the "rare weapons" sub-table. This creates composable, reusable loot definitions.

### 13.5 Bad Luck Protection Beyond Pity

- **Escalating probability**: Each failure increases the chance of the next success (Hearthstone pack legendary timer)
- **Token accumulation**: Failed attempts grant tokens exchangeable for guaranteed items
- **Deck-based systems**: Items removed from pool when obtained, guaranteeing full collection eventually
- **Mercy timer**: Hard cap on consecutive failures (e.g., guaranteed rare within 20 opens)

### 13.6 Item Quantity per Drop

The number of items per drop event follows its own distribution:

```
For a boss kill:
  0 items:  10%
  1 item:   40%
  2 items:  30%
  3 items:  15%
  4+ items:  5%
```

Expected items per kill = 0(0.1) + 1(0.4) + 2(0.3) + 3(0.15) + 4(0.05) = 1.65

This affects economy flow rate: more items per kill = more faucet pressure, even if individual item rarity stays constant.

**Sources:**
- [Gamedeveloper — Loot Drop Best Practices](https://www.gamedeveloper.com/design/loot-drop-best-practices)
- [Lost Garden — Loot Drop Tables](https://lostgarden.com/2014/12/08/loot-drop-tables/)
- [Gamedeveloper — Defining Loot Tables in ARPG](https://www.gamedeveloper.com/design/defining-loot-tables-in-arpg-game-design)
- [O'Reilly — Weight-based Loot Tables](https://www.oreilly.com/library/view/practical-game-design/9781787121799/5e681823-ac5b-4b58-8ab2-216369a41986.xhtml)

---

## 14. Player Power Curves

The player power curve maps how a player's effective power grows over time. It is distinct from but related to the difficulty curve and XP curve.

### 14.1 Power Curve Definition

```
Power(t) = f(stats, equipment, skills, consumables, knowledge)
```

Power is multi-dimensional. A level 20 player with bad gear may be weaker than a level 15 player with optimized equipment. The power curve should track *effective* power, not just level.

### 14.2 Power Curve vs. Cost Curve

The power curve is most useful when plotted against cost:

```
Power-to-Cost Ratio = Power_Gained / Cost_Spent
```

This ratio should generally decrease as power increases (diminishing returns on investment). If it increases, players at high power levels get disproportionate value, creating runaway progression.

### 14.3 Curve Shapes and Their Effects

| Shape | Behavior | Player Feel | Best For |
|-------|----------|-------------|----------|
| **Linear** | Constant power per level | Predictable, steady | Competitive games, PvP |
| **Concave (logarithmic)** | Diminishing returns | Early progress exciting, endgame grind | MMOs, long-term games |
| **Convex (exponential)** | Accelerating returns | Slow start, explosive endgame | Power fantasy, single-player |
| **S-curve (sigmoid)** | Slow-fast-slow | Natural learning curve feel | Most RPGs |
| **Stepped** | Flat plateaus with jumps | Clear milestones, "aha" moments | Gear-based progression |

### 14.4 Power Budget

Every game has an implicit "power budget" — the total amount of power available from all sources:

```
Total_Power = Base_Stats + Equipment_Bonus + Skill_Bonus + Buff_Bonus + Synergy_Bonus
```

The designer controls what percentage of total power comes from each source:

| Source | % of Total | Design Implication |
|--------|-----------|-------------------|
| Base stats (leveling) | 30-40% | Guaranteed progression for all players |
| Equipment | 25-35% | Rewards exploration, grinding, or purchasing |
| Skills/Abilities | 15-25% | Rewards build knowledge and experimentation |
| Consumables/Buffs | 5-15% | Short-term boosts, resource management |
| Synergies | 5-10% | Rewards deep understanding of systems |

If equipment provides >50% of power, the game becomes a gear treadmill. If base stats provide >60%, gear feels meaningless.

### 14.5 Power Creep

Power creep occurs when new content introduces items/abilities that exceed the power ceiling of existing content, gradually making the game easier:

```
Power_Ceiling(patch_N) > Power_Ceiling(patch_N-1)
```

**Causes:**
- New items must be "better" to motivate acquisition
- Community pressure for stronger rewards
- Difficulty in balancing new abilities against all existing combinations

**Countermeasures:**
- **Sidegrades**: New items are different, not stronger (add utility rather than raw stats)
- **Normalization**: PvP stats are normalized to a standard power level regardless of gear
- **Stat squish**: Periodic reduction of all numbers (WoW has done this multiple times)
- **Seasonal resets**: Competitive seasons reset everyone to baseline
- **Horizontal progression**: New content adds options rather than vertical power (Guild Wars 2)

### 14.6 Time-to-Power Mapping

For F2P games, the critical mapping is real-time-to-power:

```
Hours to reach 50% power: 10-20 hours (hook phase)
Hours to reach 80% power: 50-100 hours (engagement phase)
Hours to reach 95% power: 200-500 hours (retention phase)
Hours to reach 100% power: 500-1000+ hours (or never, to maintain aspiration)
```

The last 5% should take as long as the first 95%. This is the "endgame carrot" that keeps veterans engaged.

**Sources:**
- [Gamedeveloper — Design 101: Balancing Games](https://www.gamedeveloper.com/design/design-101-balancing-games)
- [Game Design Skills — Video Game Balance](https://gamedesignskills.com/game-design/game-balance/)
- [Number Analytics — Mastering Game Balance](https://www.numberanalytics.com/blog/ultimate-guide-game-balancing)
- [Wikipedia — Game Balance](https://en.wikipedia.org/wiki/Game_balance)

---

## 15. Economy Testing Methodology

Testing an economy requires a combination of analytical modeling, automated simulation, and human playtesting. No single method is sufficient.

### 15.1 Three-Layer Testing Framework

| Layer | Method | What It Catches | When |
|-------|--------|-----------------|------|
| **1. Analytical** | Spreadsheets, formulas, paper math | Structural imbalances, impossible progressions | Pre-production |
| **2. Simulated** | Agent-based runs, Monte Carlo, Machinations | Edge cases, long-term trends, inflation curves | Production |
| **3. Human** | Playtesting, QA, beta testing | Feel issues, fun factor, confusion, exploits | Production + Post-launch |

### 15.2 Analytical Testing (Layer 1)

**Breakpoint analysis**: Calculate the exact point where each system breaks.
```
At what gold accumulation rate does the endgame shop become trivially affordable?
At what level does a specific weapon become useless?
How many sessions until a non-paying player hits a paywall?
```

**Ratio verification**: Check that key ratios hold across all levels.
```
DamageDealt / DamageTaken should stay between 0.5 and 2.0 for at-level content
Time to kill basic enemies should stay between 2 and 8 seconds
```

### 15.3 Simulated Testing (Layer 2)

**Doubling and Halving Method**: Change a parameter by 2x or 0.5x and observe the effect. If doubling gold drop rate doesn't noticeably change anything, it might not matter. If halving it breaks progression, it's a critical lever.

**Archetype simulation**: Define 4-6 player archetypes and simulate each:

| Archetype | Behavior | What to Watch |
|-----------|----------|---------------|
| **Optimizer** | Always picks the mathematically best option | Fastest progression speed (ceiling) |
| **Explorer** | Tries everything, no optimization | Progression with poor choices (floor) |
| **Whale** | Buys everything available | Pay-to-win detection |
| **Grinder** | Repeats the same content endlessly | Farming exploit detection |
| **Casual** | Plays 15 min/day, 3 days/week | Minimum viable progression |
| **Quitter** | Stops if stuck for >2 sessions | Frustration point identification |

**Long-horizon simulation**: Simulate 6-12 months of daily play. Games that feel fine at week 1 can be broken at month 6.

### 15.4 Human Testing (Layer 3)

**Economy-focused playtest protocol:**
1. Give tester a specific role (casual, optimizer, whale) and budget
2. Record all earning and spending decisions
3. After each session, ask:
   - "What did you want to buy but couldn't afford?"
   - "What felt too cheap or too expensive?"
   - "Did you feel stuck at any point?"
   - "What would you buy if you had 2x your current resources?"
4. Track actual vs. expected progression speed

**A/B testing** (post-launch):
- Test two different price points for the same item
- Test two different drop rates for the same loot table
- Measure: conversion rate, retention, ARPU, session length
- Run for 7-14 days minimum to capture weekly patterns

### 15.5 Automated Balance Testing with AI

Recent academic work demonstrates using reinforcement learning agents for balance testing:

- Train AI agents to play the game using different strategies
- Measure win rates, completion times, and resource accumulation
- Compare "optimal" agent performance against "random" agent performance
- If the gap is too large, the game rewards knowledge/optimization too heavily
- If the gap is too small, player choice doesn't matter enough

Unity Game Simulation and custom RL frameworks (using Unity ML-Agents or similar) can run thousands of parallel simulations to explore the parameter space.

### 15.6 Live Economy Monitoring

Post-launch, the economy must be monitored continuously:

**Anomaly detection**: Flag any metric that deviates >2 standard deviations from its 7-day rolling average.

**Exploit detection**: Watch for:
- Players accumulating resources >5x the archetype average
- Trade patterns that suggest duplication bugs
- Items being sold for >10x their crafted value (indicates a generation exploit)

**Intervention playbook**:

| Signal | Response | Urgency |
|--------|----------|---------|
| 5%+ daily inflation rate | Investigate source; add emergency sink | High |
| Currency duplication detected | Hotfix + rollback affected accounts | Critical |
| New content causing 2x resource generation | Adjust drop rates within 48h | Medium |
| Whale spending >$500/day on one item | Review monetization ethics; consider caps | Low-Medium |
| >20% of players stuck at same progression point | Reduce gate cost or add alternative path | Medium |

### 15.7 Economy Post-Mortem Template

After major economy changes, conduct a structured review:

1. **What was the hypothesis?** (e.g., "Reducing potion cost by 20% will increase D7 retention by 5%")
2. **What actually happened?** (Actual metrics vs. predicted)
3. **What side effects occurred?** (Unexpected behavior changes)
4. **What would we do differently?** (Process improvements)
5. **What should we test next?** (Follow-up hypotheses)

**Sources:**
- [arXiv — Assessing Video Game Balance Using Autonomous Agents](https://arxiv.org/pdf/2304.08699)
- [arXiv — Simulation-Driven Balancing with Reinforcement Learning](https://arxiv.org/html/2503.18748v1)
- [Pingle Studio — How to Test for Game Balance](https://pinglestudio.com/knowledge-base/how-to-test-for-game-balance)
- [Gamedeveloper — Design 101: Balancing Games](https://www.gamedeveloper.com/design/design-101-balancing-games)
- [Game Design Skills — Video Game Balance](https://gamedesignskills.com/game-design/game-balance/)

---

## 16. Sources

### Primary References (Deepest Content)

- [Lost Garden — Value Chains](https://lostgarden.com/2021/12/12/value-chains/) — Daniel Cook's value chain framework for faucet/drain economies
- [Gamedeveloper — Spreadsheet Economy Balancing](https://www.gamedeveloper.com/design/my-approach-to-economy-balancing-using-spreadsheets) — Three-tier spreadsheet methodology
- [Davide Aversa — RPG Level-based Progression Math](https://www.davideaversa.it/blog/gamedesign-math-rpg-level-based-progression/) — Exponential XP formulas with real game examples
- [Pav Creations — Level Systems and Character Growth](https://pavcreations.com/level-systems-and-character-growth-in-rpg-games/) — Six curve types with C# implementation
- [Sinister Design — RPG Mechanics for Scalability](https://sinisterdesign.net/designing-rpg-mechanics-for-scalability/) — Subtractive vs. percentage defense, growth curve comparison
- [Kyle Chen — Gacha Probability Algorithms](https://kylechen.net/writing/gacha-probability/) — Dynamic programming for exact gacha calculations
- [Machinations.io — Official Platform](https://machinations.io/) — Visual economy simulation tool

### Economy Design (Conceptual)

- [Department of Play — Principles of Game Economy](https://departmentofplay.net/the-principles-of-building-a-game-economy/)
- [Machinations — Game Economy Inflation](https://machinations.io/articles/what-is-game-economy-inflation-how-to-foresee-it-and-how-to-overcome-it-in-your-game-design)
- [Gamedeveloper — Managing Virtual Economies](https://www.gamedeveloper.com/business/managing-virtual-economies-inflation-domination)
- [CrustLab — Understanding Game Economy Design](https://crustlab.com/blog/understanding-game-economy-design/)
- [Game Dev Essentials — 7-Step Framework](https://gamedevessentials.com/a-7-step-framework-for-game-economy-design/)
- [Game Design Skills — Economy Design](https://gamedesignskills.com/game-design/economy-design/)
- [Sonamine — Data-Driven Economy Balance](https://www.sonamine.com/blog/achieving-game-economy-balance-through-data-driven-insights)
- [1kx Network — Sinks & Faucets](https://medium.com/1kxnetwork/sinks-faucets-lessons-on-designing-effective-virtual-game-economies-c8daf6b88d05)

### Currency and Monetization

- [Machinations — F2P Economy Design](https://machinations.io/articles/game-economy-design-free-to-play-games)
- [Medium/JBDev — 11 In-Game Currencies](https://medium.com/ironsource-levelup/11-in-game-currencies-you-need-to-know-about-8775c6724bcb)
- [Gamedeveloper — Types of Game Currencies](https://www.gamedeveloper.com/business/types-of-game-currencies-in-mobile-free-to-play)
- [Kolibri Games — Economy in F2P Part 2](https://www.kolibrigames.com/blog/economy-in-free-to-play-mobile-games-part-2/)
- [Gamedeveloper — Design of Free-to-Play Part 2](https://www.gamedeveloper.com/design/the-design-of-free-to-play-games-part-2)

### Loot and Probability

- [Gamedeveloper — Loot Drop Best Practices](https://www.gamedeveloper.com/design/loot-drop-best-practices)
- [Gamedeveloper — Loot Tables in ARPG](https://www.gamedeveloper.com/design/defining-loot-tables-in-arpg-game-design)
- [Lost Garden — Loot Drop Tables](https://lostgarden.com/2014/12/08/loot-drop-tables/)
- [softwareprocess.es — Statistics for Randomized Games](https://softwareprocess.es/homepage/posts/stats-for-games/)

### Gacha Systems

- [Kyle Chen — Gacha Probability Algorithms](https://kylechen.net/writing/gacha-probability/)
- [Game8 — Genshin Impact Pity System](https://game8.co/games/Genshin-Impact/archives/305937)
- [Keqing Mains — Gacha Mechanics Library](https://library.keqingmains.com/general-mechanics/gacha)
- [GachaCalc — Pull Value Rankings](https://gachacalc.com/articles/top-gacha-games-by-pull-value/)

### Difficulty and Balance

- [Gamedeveloper — Difficulty Curves](https://www.gamedeveloper.com/design/difficulty-curves)
- [Gamedeveloper — Difficulty Curves Balance](https://www.gamedeveloper.com/design/difficulty-curves-how-to-get-the-right-balance-)
- [Blood Moon Interactive — Flow Theory](https://www.bloodmooninteractive.com/articles/flow-theory.html)
- [IntechOpen — Dynamic Difficulty Adjustment](https://www.intechopen.com/chapters/1228576)
- [ACM — Transforming Difficulty Curves](https://dl.acm.org/doi/fullHtml/10.1145/3290605.3300781)

### Metrics and Analytics

- [DataCalculus — Game Economist Role](https://datacalculus.com/en/blog/computer-games/game-economist/understanding-player-spending-behavior-the-role-of-a-game-economist)
- [MetricFire — Mobile Game KPIs](https://www.metricfire.com/blog/the-most-important-kpis-for-monitoring-mobile-games/)
- [RocketBrush — 50 Mobile Game KPIs](https://rocketbrush.com/blog/mobile-game-metrics-handbook-50-kpis-for-developers-and-marketing-specialists)

### Balance Testing and Simulation

- [arXiv — Autonomous Agents for Balance Assessment](https://arxiv.org/pdf/2304.08699)
- [arXiv — Simulation-Driven Balancing with RL](https://arxiv.org/html/2503.18748v1)
- [Unity — Game Simulation for Balance](https://unity.com/blog/technology/optimize-your-game-balance-with-unity-game-simulation)
- [Pingle Studio — Game Balance Testing](https://pinglestudio.com/knowledge-base/how-to-test-for-game-balance)
- [Gamedeveloper — Design 101: Balancing](https://www.gamedeveloper.com/design/design-101-balancing-games)
- [Game Design Skills — Game Balance Guide](https://gamedesignskills.com/game-design/game-balance/)
- [Wikipedia — Game Balance](https://en.wikipedia.org/wiki/Game_balance)

### XP and Progression

- [Davide Aversa — RPG Progression Math](https://www.davideaversa.it/blog/gamedesign-math-rpg-level-based-progression/)
- [Pav Creations — Level Systems](https://pavcreations.com/level-systems-and-character-growth-in-rpg-games/)
- [How To Make An RPG — Levels](https://howtomakeanrpg.com/r/a/how-to-make-an-rpg-levels.html)
- [Mathematics of XP — Only a Game](https://onlyagame.typepad.com/only_a_game/2006/08/mathematics_of_.html)

### Combat and Stat Design

- [Sinister Design — RPG Scalability](https://sinisterdesign.net/designing-rpg-mechanics-for-scalability/)
- [GameDev.net — RPG Combat Formulas](https://www.gamedev.net/forums/topic/660352-formulas-math-and-theories-for-rpg-combatleveling-systems/)
- [Gamescrye — Balancing RPGs](https://gamescrye.com/blog/5-tips-for-balancing-an-rpg-game/)
