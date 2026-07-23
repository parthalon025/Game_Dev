# Deep Research: Deckbuilder & Card Game Design

**Date:** 2026-03-21
**Scope:** Deckbuilder mechanics, card game economy, card design, roguelike fusion, CCG/TCG design, auto-battler card systems, drafting, combos, procedural generation, art pipeline, UI/UX, balancing, digital vs physical, tutorial design
**Method:** 10 web searches, 20+ source fetches
**Confidence:** High (multiple corroborating sources per topic, mix of academic papers, industry postmortems, and design blogs)

---

## Table of Contents

1. [Deckbuilder Core Mechanics (Slay the Spire Template)](#1-deckbuilder-core-mechanics)
2. [Card Game Economy (Mana Curves, Card Draw, Hand Size)](#2-card-game-economy)
3. [Card Design (Cost, Effect, Rarity, Synergy)](#3-card-design)
4. [Roguelike-Deckbuilder Fusion](#4-roguelike-deckbuilder-fusion)
5. [CCG/TCG Design (Magic: The Gathering, Hearthstone)](#5-ccgtcg-design)
6. [Auto-Battler Card Systems (TFT)](#6-auto-battler-card-systems)
7. [Drafting Mechanics](#7-drafting-mechanics)
8. [Card Combo & Synergy Design](#8-card-combo--synergy-design)
9. [Procedural Card Generation](#9-procedural-card-generation)
10. [Card Art Pipeline](#10-card-art-pipeline)
11. [Card Game UI/UX (Hand Management, Board Layout)](#11-card-game-uiux)
12. [Balancing Cards (Win Rate, Pick Rate)](#12-balancing-cards)
13. [Digital vs Physical Card Game Differences](#13-digital-vs-physical-differences)
14. [Card Game Tutorial & Onboarding Design](#14-tutorial--onboarding-design)
15. [Notable Modern Innovations](#15-notable-modern-innovations)
16. [Sources](#16-sources)

---

## 1. Deckbuilder Core Mechanics

### The Slay the Spire Template

Slay the Spire (Mega Crit, 2017-2019) is the defining title of the roguelike deckbuilder genre, selling 1.5+ million copies by March 2019 and establishing paradigms that nearly every subsequent game in the genre follows.

**Core Gameplay Loop:**
- Climb the Spire (3 acts + final boss)
- Build a deck from card rewards after combat encounters
- Survive increasingly difficult encounters
- Permadeath resets progress; meta-progression unlocks new cards/relics

**The Intent System (Revolutionary):**
- Enemies telegraph their next action via visible "intent" icons (attack for X damage, defend, buff, debuff)
- Eliminates hidden information about enemy turns
- Converts combat from reaction-based to planning-based
- Allows strategic decisions based on complete information
- Maintains coherence in game pacing by removing the need for NPC "turns" as traditionally conceived

**Triple-Tier Resource System:**
| Resource Type | Behavior | Role |
|---|---|---|
| Deck cards | Unstable, random (draw-dependent) | Primary combat tools |
| Relics | Fixed, permanent boosts | Passive modifiers that define builds |
| Potions | Consumable, limited slots | Emergency tools / safety valves |

These three resource types complement each other while constraining one another, serving as safety valves that reduce fatal outcomes driven purely by luck.

**Energy System:**
- 3 energy per turn (base), refreshes each turn
- Cards cost 0-5 energy to play
- Forces prioritization: cannot play entire hand
- Energy manipulation (relics, cards that grant extra energy) creates build diversity

**Deck Quality Over Quantity:**
- Recyclability and reducibility of decks guide players toward streamlined, synergistic decks
- Card removal is a critical strategic tool (available at shops, certain events)
- Adding every card offered leads to "deck bloat" — diluting key synergies
- The design deliberately rewards restraint in card acquisition

**Class Differentiation (4 characters):**
- Each class has a unique card pool (~75 cards each) and starting relic
- Ironclad: strength scaling, exhaust mechanics, self-damage/healing
- Silent: poison, shiv generation, discard synergies
- Defect: orbs (lightning/frost/dark/plasma), focus scaling
- Watcher: stance dancing (Wrath = double damage taken/dealt, Calm = energy on exit)

**Map Structure:**
- Procedurally generated branching paths per act
- Node types: combat, elite combat, rest site, shop, event, treasure
- Player chooses path — risk/reward tradeoffs (elites give relics but are harder)
- Boss at end of each act gates progression

**Ascension System (Difficulty Scaling):**
- 20 ascending difficulty levels per character
- Each level adds a specific modifier (e.g., elites are harder, less gold, curses added)
- Creates long-term mastery curve without changing core mechanics

Sources: [Oreate AI — In-Depth Analysis of Game Design in Slay the Spire](https://www.oreateai.com/blog/indepth-analysis-of-game-design-in-slay-the-spire/31e5a1880268eaa391d06856f239fbf6), [Rogueliker — Slay the Spire Review](https://rogueliker.com/slay-the-spire-review/), [Gamedeveloper — Designing for Deck-Building in Video Games](https://www.gamedeveloper.com/design/designing-for-deck-building-in-video-games)

---

## 2. Card Game Economy

### Mana / Resource Systems

Resource systems gate what players can do each turn. They are one of the most important and trickiest parts of card game design. At their core: "this card is strong so it should be harder to play."

**Four Primary Resource Models (from CCG Taxonomy):**

| Model | Example Games | Mechanism |
|---|---|---|
| Incremental mana | Hearthstone, Slay the Spire | Mana grows by 1 each turn (Hearthstone caps at 10) |
| Resource card generation | Magic: The Gathering | Land cards produce mana; must be drawn and played |
| Discard-based | Some roguelikes | Discarding cards generates variable mana |
| Non-mana systems | Gwent, Yu-Gi-Oh! | No resource cost; cards limited by other mechanics |

**Alternative Resource Systems (from Duck Sauce Games):**

- **Land-Based (MTG):** Cards shuffled into deck, one playable per turn. Creates pacing progression but risks "mana screw" (not drawing enough lands) or "mana flood" (drawing too many).
- **Placement Resources (Duel Masters):** Any card can become a resource. Maintains color identity while improving consistency over MTG's system.
- **Pitch Values (Flesh and Blood):** Cards pitch to generate one-time resources, enabling deck cycling as a strategy.
- **Gauge Systems (Digimon):** Shared resource counter where spending resources gives the opponent resources — creates dynamic risk/reward.

**Critical Design Rule:** Be strict with either resource generation or card draw, never both. Generous resource + generous draw = infinite combos.

### Mana Curves

A mana curve describes the distribution of card costs in a deck.

- **Aggro decks:** Dense at 1-3 cost, few expensive cards. Goal: overwhelm before opponent scales.
- **Midrange decks:** Bell curve peaking at 3-4 cost. Balanced early/late game.
- **Control decks:** Higher density at 4-6+ cost. Survive early, dominate late.
- **Combo decks:** Curve shaped around combo pieces. May have unusual distributions.

The power curve (average value per resource spent) should be roughly linear — more resources = proportionally more value. Deviations from this create balance problems or intentional design levers.

### Card Draw Systems

Five primary draw system archetypes exist across card games (from Erik Twice's analysis):

**1. Draw One/Two Per Turn (MTG, Hearthstone, Pokemon, Yu-Gi-Oh):**
- Simplest, most common
- Problem: bad draws = unrecoverable board states ("mana screw")
- Forces cards to be highly versatile, reducing diversity
- Players see only ~12-15 cards per game

**2. Draw When Cards Are Played (Vampire: The Eternal Struggle):**
- Players always have options
- Cards become too cheap to play strategically
- Encourages "card dumping" over thoughtful play

**3. Draw Up to Hand Size at Turn's End (KeyForge, Doomtown):**
- Consistent card access with built-in ceiling
- Prevents card glut via hand limit
- Cards remain relatively cheap (drawing 4-5 per turn)
- Requires supplementary mechanics (KeyForge's suit/house system)

**4. Draw as a Resource (Legend of the Five Rings LCG, Star Wars CCG):**
- Separates drawing from card availability
- Risk of feedback loops (resource advantages compound)
- Higher complexity, less approachable

**5. Draw as an Action (Netrunner):**
- Self-balancing: drawing competes with other turn actions
- Elegant cost comparison across all mechanics
- Smooth gameplay flow
- Considered "the logical conclusion" of draw system evolution

### Hand Size

- Typical hand sizes: 5-7 cards (combat deckbuilders), 7 cards (MTG starting), 3-4 cards (Marvel Snap)
- Smaller hands = more variance per draw, faster decisions
- Larger hands = more options, longer turns, decision paralysis risk
- Hand limit mechanics (discard to max) prevent hoarding and force tempo decisions
- Card draw value: +1 card roughly equals 1.0-1.5 mana of value, but diminishing returns apply — drawing 2 cards is not simply 2x the value of drawing 1

Sources: [Erik Twice — Draw Systems in CCGs](https://eriktwice.com/en/2019/02/12/a-comparison-of-draw-systems-in-customizable-card-games/), [Duck Sauce Games — How to Design a Card Game](https://www.ducksauce.games/blog/how-to-design-a-card-game), [Cloudfall Studios — Power Curves](https://www.cloudfallstudios.com/blog/2018/5/14/design-tips-power-curves-i), [CCG Taxonomy (arXiv)](https://arxiv.org/html/2410.06299v1)

---

## 3. Card Design

### Cost-Effect Relationship

The foundation of card design is the power curve: average value per resource spent. Key principles:

- **Baseline ratio:** Establish a simple formula (e.g., 1 mana = 1 damage, 1 mana = 2 HP of defense) as the starting point
- **Linear scaling:** 2 mana should generally yield ~2x the value of 1 mana
- **Efficiency premium for cheap cards:** Low-cost cards are slightly more efficient per-mana because they're limited by hand size and energy
- **Combo tax:** Cards that enable combos should be individually below the power curve
- **Conditional power:** Cards with restrictions (requires X condition) can exceed the curve because they're not always playable

**Two Power Assessment Perspectives:**
1. **Independent power:** Card strength in isolation. A 2-mana card dealing 3 damage aligns with Hearthstone's base ratio.
2. **Contextual power:** Card strength relative to the meta, synergies, and counter-strategies. A card can be independently strong but contextually weak (or vice versa).

### Card Effect Categories

Standard card effect taxonomy (from CCG Taxonomy paper):
- **Triggered abilities:** Fire when a condition is met (e.g., "when played," "when an ally dies")
- **Activated abilities:** Player-initiated, often with a cost (e.g., "spend 2 energy: deal 3 damage")
- **Static abilities:** Always-on effects while the card is in play (e.g., "all allies have +1 attack")
- **Keyword abilities:** Named mechanics with standardized rules (e.g., Flying, Taunt, Vulnerable)

### Rarity Systems

**Traditional Model (MTG, Hearthstone):**

| Rarity | MTG | Hearthstone | Design Intent |
|---|---|---|---|
| Common | Common | Free/Common | Core mechanics, bread-and-butter effects |
| Uncommon | Uncommon | Rare | Slightly more complex or synergistic |
| Rare | Rare | Epic | Build-defining, complex interactions |
| Mythic | Mythic Rare | Legendary | Unique, named, game-warping potential |

**The Rarity-Power Problem:**
The conventional assumption — rare = more powerful — creates significant design issues:
- Players must carry niche counters ("fire extinguishers") against rare but devastating threats
- Reduces overall strategic flexibility
- Creates pay-to-win dynamics in CCGs

**Alternative: Rarity = Specialization (not power):**
Digital Addiction's *Sanctum* pioneered a different approach: the most obviously powerful effects became common, while rare cards offered situational advantages requiring expertise. Analogy: basic tools (screwdrivers, hammers) see constant use; specialized tools (hammer drills) excel only in specific contexts. This approach:
- Reduces pay-to-win concerns
- Rewards skill over collection size
- Creates deeper metagames

### Synergy Design

Synergy is the property where cards produce more value together than the sum of their individual values. Design approaches:

- **Tribal/Type synergy:** Cards that buff others of the same type (e.g., "all Goblins get +1/+1")
- **Mechanical synergy:** Cards that interact through shared mechanics (e.g., poison applicators + poison doublers)
- **Curve synergy:** Cards designed to be played in sequence across turns
- **Anti-synergy as balance:** Cards that conflict with each other prevent "goodstuff" decks that just play the best cards regardless of theme

Sources: [Cloudfall Studios — Power Curves](https://www.cloudfallstudios.com/blog/2018/5/14/design-tips-power-curves-i), [Game Studies — Rarity and Power](https://gamestudies.org/1001/articles/ham), [CCG Taxonomy (arXiv)](https://arxiv.org/html/2410.06299v1), [Duck Sauce Games](https://www.ducksauce.games/blog/how-to-design-a-card-game)

---

## 4. Roguelike-Deckbuilder Fusion

### Genre Definition

A roguelike deck-building game combines procedurally generated randomness from roguelike games with the strategic card acquisition of deck-building card games. Players navigate procedurally generated worlds, building and refining decks on the fly while facing irreversible consequences (permadeath).

### How the Two Genres Fuse

| Roguelike Element | Deckbuilder Element | Fusion Result |
|---|---|---|
| Permadeath | Deck resets each run | High-stakes decisions about card acquisition |
| Procedural generation | Random card rewards/shops | Cannot pre-plan perfect deck; adapt on the fly |
| Progressive difficulty | Deck power scaling | Arms race between player power and enemy difficulty |
| Run-based structure | Deck-as-progression | Deck IS the progression — no persistent upgrades within a run |
| Meta-progression | Unlockable card pools | Broader options across runs without guaranteed power |

### Key Design Principles

**Deck Construction Within a Run:**
- Players start with minimal starter decks (10-15 cards)
- Cards acquired through combat rewards, shops, and events
- Unlike traditional deckbuilders (Dominion), you cannot predict which cards will be available
- Forces "on the fly" deck construction — adapting strategy to what's offered
- Deck coherence must emerge within a single run, not across sessions

**Combat System:**
- Turn-based with limited energy (typically 3 units)
- Draw 5-7 cards per turn from shuffled deck
- Enemy intent telegraphed (damage, block, buff, debuff)
- Precise damage and block calculations allow skilled play

**Progression Structure:**
- Acts and boss gates divide runs into escalating difficulty phases
- Meta-progression (unlockable cards, relics) expands options across runs
- Key tension: meta-progression should expand variety, not guarantee power

### Market Growth

Steam releases surged from 17 titles in 2020 to 197 in 2025, totaling over 1,100+ games in the genre. The genre outperforms other indie categories in median sales despite market saturation concerns.

### Historical Development

| Year | Milestone |
|---|---|
| 1980 | *Rogue* pioneered procedural dungeons and permadeath |
| 1997 | *Magic: The Gathering — Shandalar* fused card games with roguelike exploration |
| 2008 | *Dominion* introduced modern deckbuilding mechanics |
| 2014 | *Dream Quest* integrated full deck-building into roguelike runs (foundational prototype) |
| 2017 | *Slay the Spire* Early Access — became the defining title |
| 2020 | *Monster Train* — multi-layer battlefield, vertical defense |
| 2021 | *Inscryption* — meta-narrative horror, escape-room integration |
| 2022 | *Marvel Snap* — lane-based, 12-card decks, cube betting |
| 2024 | *Balatro* — poker-themed variant, 5M+ copies, GOTY at GDC |
| 2025 | *Slay the Spire 2* Early Access launch |

Sources: [Grokipedia — Roguelike Deck-Building Game](https://grokipedia.com/page/Roguelike_deck-building_game), [Rogueliker — Best Roguelike Deckbuilders](https://rogueliker.com/roguelike-deckbuilders/), [Gamedeveloper — Designing for Deck-Building](https://www.gamedeveloper.com/design/designing-for-deck-building-in-video-games)

---

## 5. CCG/TCG Design

### Magic: The Gathering

Magic (Wizards of the Coast, 1993) is the original and most complex CCG. Key design elements:

**Five Color System:**
- White (order, healing), Blue (control, card draw), Black (destruction, self-sacrifice), Red (direct damage, aggression), Green (creatures, ramp)
- Color identity restricts deck building and creates natural archetypes
- Multi-color cards create cross-archetype synergies at higher deck-building cost

**The Stack:**
- Last-in-first-out (LIFO) response system
- Any player can respond to any action with instant-speed effects
- Creates deep tactical gameplay but high learning curve
- Responsible for much of MTG's complexity

**Land System:**
- Resource cards drawn from deck, one playable per turn
- Mana screw/flood is a known design weakness — adds variance but frustrates players
- Many subsequent games designed their resource systems specifically to avoid this problem

**Card Types:** Creature, Instant, Sorcery, Enchantment, Artifact, Planeswalker, Land
**Rarities:** Common, Uncommon, Rare, Mythic Rare

### Hearthstone

Hearthstone (Blizzard, 2014) is the most commercially successful digital CCG. Key innovations:

**Simplified Resource System:**
- Automatic mana crystal gain (+1 per turn, cap 10)
- Eliminates mana screw/flood entirely
- Reduces variance in early game
- Trade-off: less strategic depth in resource management

**No Instant-Speed Response:**
- Players cannot interrupt opponent's turn
- Dramatically simplifies digital implementation
- Speeds up games (average 8-10 minutes vs MTG's 20-50)
- Reduces decision fatigue but removes counterplay depth

**Digital-Only Mechanics:**
- Random card generation (Discover, random summons)
- Card transformation effects impossible in physical games
- Board limits (7 minions per side) enforce digital UI constraints

**Hero Powers:**
- 2-mana ability unique to each class
- Provides a baseline action every turn (prevents "do nothing" turns)
- Defines class identity alongside card pools

**Rarity Distribution in Sets:**
- Typical expansion: ~135 cards
- Common: ~50%, Rare: ~25%, Epic: ~15%, Legendary: ~10%
- Class cards vs Neutral cards create further deckbuilding constraints

### Key Design Comparison

| Aspect | MTG | Hearthstone |
|---|---|---|
| Resource system | Draw-dependent (lands) | Automatic (crystals) |
| Response timing | Instant speed (stack) | Turn-only (no interrupts) |
| Average game length | 20-50 min | 8-10 min |
| Randomness source | Draw order | Draw + generated effects |
| Format | Physical + digital | Digital only |
| Complexity ceiling | Very high | Moderate |
| New player accessibility | Low | High |

Sources: [Wikipedia — Magic: The Gathering](https://en.wikipedia.org/wiki/Magic:_The_Gathering), [Wikipedia — Hearthstone](https://en.wikipedia.org/wiki/Hearthstone), [Card Kingdom Blog — Magic vs Hearthstone](https://blog.cardkingdom.com/magic-vs-hearthstone/), [CCG Taxonomy (arXiv)](https://arxiv.org/html/2410.06299v1)

---

## 6. Auto-Battler Card Systems

### Teamfight Tactics (TFT)

TFT (Riot Games) is an 8-player free-for-all drafting tactics game where the player recruits champions, deploys them, and battles automatically.

**Core Economy:**
- **Gold:** Earned per round (base + interest + win/loss streaks)
- **Interest system:** Earn +1 gold per 10 saved (up to +5 at 50 gold)
- **Spending:** Buy champions (varies by tier), reroll shop (2 gold), buy XP (4 gold)
- **Economy decisions:** Save for interest vs spend for tempo — fundamental strategic tension

**Champion Tier System:**

| Tier | Cost | Availability | Power Level |
|---|---|---|---|
| 1 | 1 gold | Very common at low levels | Weak individually |
| 2 | 2 gold | Common early-mid | Moderate |
| 3 | 3 gold | Available mid game | Strong |
| 4 | 4 gold | Available at higher levels | Very strong |
| 5 | 5 gold | Rare, high level only | Game-defining |

**Star Upgrade System:**
- 3 copies of same champion = 2-star (stat boost)
- 3 two-star copies = 3-star (massive stat boost)
- Shared champion pool across all 8 players — buying a champion reduces others' access
- Creates implicit competition and meta-reading

**Trait/Synergy System:**
- Champions belong to Origins and Classes
- Fielding multiple champions of the same trait activates bonuses
- Trait thresholds (e.g., 2/4/6 units of a type) provide increasing bonuses
- Creates natural team composition archetypes

**Carousel Draft:**
- Periodic event where all players draft from shared champion+item pool
- Draft order: reverse standings (losing players pick first)
- Comeback mechanic that prevents snowballing

**Augment System:**
- Selected on specific rounds (choices of 3)
- Tiers: Silver, Gold, Prismatic (increasing power)
- Modify fundamental gameplay rules for the remainder of the run
- Add another layer of strategic decision-making and run uniqueness

**Positioning:**
- Hex-grid board where champion placement matters
- Front-line tanks, back-line carries, corner positioning for protection
- Adds spatial strategy layer beyond team composition

Sources: [Mechanics of Magic — TFT Analysis](https://mechanicsofmagic.com/2024/04/09/mechanics-and-dynamics-of-teamfight-tactics-tft/), [Wikipedia — Teamfight Tactics](https://en.wikipedia.org/wiki/Teamfight_Tactics), [Oreate AI — Understanding TFT](https://www.oreateai.com/blog/understanding-teamfight-tactics-the-auto-battler-phenomenon/23e9d3a5df37c03902a83fb6297241ac)

---

## 7. Drafting Mechanics

Drafting is the process of selecting cards from a shared pool to build a deck or team. Three primary models exist:

### Constructed (Pre-Built)
- Players select from a predetermined card pool before the game begins
- Deck size minimums and card copy limits apply
- Full strategic planning possible before play begins
- Most common in competitive CCG/TCG formats

### Independent Draft (Arena/Draft Mode)
- Players pick cards sequentially from random samples
- No simultaneous building — each pick is from a fresh set of options
- Hearthstone Arena: choose 1 of 3 cards, 30 times
- Slay the Spire: choose 1 of 3 cards after each combat (or skip)
- Tests adaptability more than pre-planning

### Round-Robin Draft (Booster Draft)
- Players open packs simultaneously
- Pick one card, pass remaining cards to neighbor
- MTG Booster Draft: open 3 packs of 15 cards each, pass left-right-left
- Introduces "hate drafting" (taking cards to deny opponents)
- Creates implicit information about what opponents are building

### Draft Design Considerations

- **Choice limitation matters:** Offering 3 options generates better decisions than offering 20. The paradox of choice — excessive options reduce decision quality.
- **Signal reading:** In pass drafts, what's left in the pack signals what the person before you is building, enabling counter-drafting.
- **Forced adaptation:** Draft formats prevent "netdecking" (copying optimal decklists) and reward flexible thinking.
- **Time pressure:** Digital drafts often use pick timers to maintain pacing.

Sources: [CCG Taxonomy (arXiv)](https://arxiv.org/html/2410.06299v1), [Duck Sauce Games](https://www.ducksauce.games/blog/how-to-design-a-card-game), [Vibrant Bliss — Engine Building](https://vibrantbliss.wordpress.com/2020/08/21/philosophy-of-tabletop-game-design-engine-building/)

---

## 8. Card Combo & Synergy Design

### Setup-Payoff Framework

The most robust framework for designing card synergies divides cards into two categories:

**Setup Cards:** Cards with individually useful effects that also enable chain reactions. Examples:
- Poison application (useful alone, but enables poison doublers)
- Strength buffs (immediate benefit + scales future attacks)
- Card draw engines (useful now, feed combos later)

**Payoff Cards:** Cards that reward executing a specific strategy. Examples:
- "Deal damage equal to poison on target" (requires poison setup)
- "If you played 3+ cards this turn, deal 20 damage" (requires draw/energy setup)
- "Double all block this turn" (requires block-heavy hand)

Together, setups and payoffs form **archetypes** — cohesive groups of cards designed to give players clues about viable strategies and convey a common theme.

### Archetype Design Principles

1. **Flavor Integration:** Art, narration, and mechanics must tell the same story. A "fire" archetype should deal damage-over-time, have flame art, and use keywords like "burn."
2. **Keyword Signaling:** Common keywords help players identify synergies, but keywords alone don't define an archetype — they must support interactive design space.
3. **Sub-Strategies:** Good archetypes contain multiple gameplay axes that work independently while reinforcing overall identity.
4. **Cross-Archetype Overlap:** Some cards should work in multiple archetypes to reward creative deckbuilding and prevent builds from feeling on-rails.

### Engine Building in Deckbuilders

Engine building creates a "game within the game" where players invest current actions to improve future effectiveness:

**Types of Engines:**
- **Card draw engines:** Cards that draw more cards, accelerating deck cycling
- **Resource engines:** Cards that generate extra energy/mana
- **Scaling engines:** Cards that grow in power over time (strength, focus, etc.)
- **Removal engines:** Cards that thin the deck, increasing consistency

**Key Design Tension:** Continue building the engine or start exploiting it before the game/run ends. In roguelike deckbuilders, the run's finite length creates natural pressure to transition from building to executing.

**Runaway Leader Problem:**
Engine building is susceptible to multiplicative advantage — early advantages compound through repeated use. Mitigations:
- Catch-up mechanics (TFT carousel, increased rewards for losing)
- Diminishing returns on scaling
- Increasing enemy difficulty to match player power
- Anti-synergy cards that prevent "too perfect" engines

### Combo Complexity Spectrum

| Level | Description | Example |
|---|---|---|
| 2-card combo | Two specific cards interact | "Play X, then Y doubles X's effect" |
| Build-around | One anchor card + many enablers | Relic that rewards exhausting cards |
| Engine | Multiple cards create self-sustaining loops | Draw → play → draw more → play more |
| Infinite loop | Self-sustaining cycle with no external input | 0-cost card + "draw when played" + "reduce cost" |

Infinite combos should be very difficult to assemble (requiring specific rare cards) or gated by game mechanics (limited plays per turn, energy caps).

### Avoiding Dominant Strategies

- Every card should belong in some decks but no card should belong in every deck
- Counter-strategies must exist for every powerful synergy
- Add opposing cards/archetypes rather than always nerfing problematic ones
- Built-in trade-offs: choosing one path should lock out or weaken another path

Sources: [TavroxGames — Archetypes in Deckbuilding Games](https://tavroxgames.com/archetypes-in-deckbuilding-games/), [Vibrant Bliss — Engine Building](https://vibrantbliss.wordpress.com/2020/08/21/philosophy-of-tabletop-game-design-engine-building/), [Gamedeveloper — Designing for Deck-Building](https://www.gamedeveloper.com/design/designing-for-deck-building-in-video-games), [Duck Sauce Games](https://www.ducksauce.games/blog/how-to-design-a-card-game)

---

## 9. Procedural Card Generation

### Approaches to Procedural Card Creation

**Template-Based Generation:**
- Define card templates with variable slots (cost, effect magnitude, target, condition)
- Randomly fill slots within defined constraints
- Simple to implement, maintains balance boundaries
- Used by KeyForge (each deck is procedurally unique from millions of combinations)

**Grammar-Based Generation:**
- Formal grammars define valid card text structures
- Production rules expand card effects from base templates
- Can generate novel card text while maintaining syntactic correctness
- Academic approach (see AAAI paper on grammatical card creation)

**AI/ML-Assisted Generation:**
- LLMs generate card names, flavor text, and effect descriptions
- Text-to-image models create card illustrations
- Simulation-based evaluation: generated cards tested via automated playtesting
- Google's I/O FLIP demonstrated custom decks from millions of pre-generated text + image combinations

**Evolutionary Approaches:**
- Multi-objective evolutionary algorithms optimize for balance metrics (win rate, game length, variety)
- Population of card designs evolved through mutation and crossover
- Fitness evaluated through automated game simulation

### Balancing Procedurally Generated Cards

**Constraint-Based Balance:**
- Define valid ranges for each card attribute
- Cost = f(effect_magnitude, number_of_targets, condition_difficulty)
- Apply power budget: each card gets N "points" distributed across stats/effects
- Limit rare/powerful card frequency in generation rules

**Simulation-Based Validation:**
- Cards evaluated with simulated matches for objective strength assessment
- Cards are best evaluated not in isolation but within the context of other cards
- Monte Carlo methods assess average performance across many games
- Reinforcement learning agents can identify exploitable cards faster than human testers

**Seed-Based Reproducibility:**
- Seed-based randomization for reproducible competitive content
- Same seed = same card pool, enabling fair competitive play
- Critical for tournament formats using procedural content

### Challenges

- Emergent interactions between procedurally generated cards are hard to predict
- Generated card text may be syntactically valid but semantically nonsensical
- Art quality for procedurally generated cards often requires human curation
- Balance testing at scale requires significant compute resources

Sources: [Vocal Media — Procedural Generation in Card Games](https://vocal.media/chapters/how-to-create-replay-value-in-card-games-with-procedural-generation), [AAAI — Creating Novel Digital Card Games through Grammatical Methods](https://cdn.aaai.org/ojs/7430/7430-52-10748-1-2-20200923.pdf), [EmergentMind — Self-Improving Card Game Engine](https://www.emergentmind.com/topics/self-improving-card-game-engine)

---

## 10. Card Art Pipeline

### Traditional Pipeline (Pre-AI)

**Stage 1: Style Guide Creation**
- Document with sketches, designs, and notes defining the visual world
- Establishes look and feel that all illustrators must follow
- Saves time and maintains consistency across dozens of artists
- Includes color palettes, anatomy guides, environmental references, and faction aesthetics

**Stage 2: Art Description / Brief**
- Written requirements for each card illustration
- Specifies: subject, setting, mood, action, composition constraints
- Example: "A Sloth mount with a rider in a desert/tropical rocky landscape, adventurous mood"
- Must match the card's mechanical identity (a damage spell should look aggressive)

**Stage 3: Sketch / Thumbnail**
- Rapid exploration of composition ideas
- Multiple thumbnails tested for readability at small card size
- **Shadow Shapes technique:** Reduce image to light/shadow values only to verify composition works
- Composition types: circle, radial, S-curve, diagonal, triangle

**Stage 4: Illustration**
- Full color rendering following the approved sketch
- Tools: Photoshop, Clip Studio, Krita for digital painting
- Color strategy: exterior = warm light/cool shadow; interior = cool light/warm shadow
- Limit focal points to 3 maximum
- Use contrast strategically: dark figures against bright backgrounds (or vice versa)

**Stage 5: Card Frame Integration**
- Illustration placed within card template/frame
- Must remain legible at final print/screen size
- Key stat areas (cost, power, health) must not overlap important art elements

### Modern Pipeline (AI-Augmented, 2024-2025)

The modern pipeline is more modular, dynamic, and AI-augmented:

- **AI accelerates:** Asset generation, upscaling, texture synthesis, rapid prototyping
- **Reduces time and cost** while enhancing creativity
- **Iterative feedback loops** powered by automation replace rigid handoffs
- **Generative AI for prototyping:** Quickly generate concept art variants before human artists refine
- **Batch processing:** Style-consistent card art generated at scale with consistent prompts

### Production Considerations

- **Economy of scale:** TCGs require hundreds of unique illustrations per set
- **Consistency at volume:** Multiple artists must produce work that feels unified
- **Readability at size:** Cards are small; art must read clearly at 63mm x 88mm (standard poker size)
- **Frame design:** Hearthstone pops stats outside the frame; Legends of Runeterra uses full-frame art for units and minimal frames for spells
- **Art as UI:** Card art communicates type, rarity, faction, and mood before the player reads text

Sources: [Clip Studio — Making Images for TCG Clients](https://www.clipstudio.net/how-to-draw/archives/161230), [Pixune — Game Art Pipeline](https://pixune.com/blog/game-art-pipeline/), [Number Analytics — Asset Creation Pipelines](https://www.numberanalytics.com/blog/asset-creation-pipelines-for-game-art), [IxieGaming — Art Pipelines Evolving with AI](https://www.ixiegaming.com/blog/from-sketch-to-screen-the-evolution-of-game-art-pipelines/)

---

## 11. Card Game UI/UX

### Hand Management

**Core Problem:** Displaying multiple cards in hand while keeping all information readable.

**Fan Display:**
- Cards overlap in a fan/arc shape at bottom of screen
- Problem: important information hidden by adjacent cards
- Solution: hover-to-enlarge on desktop; tap-to-select on mobile

**Design Principles:**
- **Full information in hand:** Cards in hand should show all relevant data (cost, effect, stats)
- **Condensed on board:** Once played, cards become condensed tiles to save space
- **Stack identical cards:** Visual stacking reduces clutter
- **60/40 split:** Player's side gets ~60% of screen real estate; opponent gets ~40%

### Board Layout

**Zone-Based Design:**
- Battlefield in center (condensed unit tiles, not full cards)
- Hero/player info anchored to screen edges
- Deck and discard piles at periphery
- Left-to-right progression: past (deck/discard) → present (board) → future (resources/actions)

**Space Management:**
- The fundamental challenge: substantial information on limited screen space
- No zooming/panning (terrible UX) — everything must fit on one view
- Battlefield limits should be visually suggested (e.g., slot outlines for max units)
- Maintain negative space using Gestalt principles for visual clarity

### Information Hierarchy

Critical information must be instantly scannable:

| Priority | Element | Treatment |
|---|---|---|
| Highest | Mana/energy cost | Large, prominent, outside card frame (Hearthstone approach) |
| High | Attack/health values | Bold, high-contrast numbers |
| Medium | Card name | Readable but not dominant |
| Lower | Card text/abilities | Available on hover/zoom |
| Lowest | Flavor text | Hidden unless expanded |

### Visual Design by Game

**Hearthstone:** Maximizes digital benefits — tooltips, popping stat values outside card frames, generous card art.
**Legends of Runeterra:** Minimalist approach — full-frame illustrations for units, spells barely look like cards, clear visual separation between card types.
**Magic Arena:** Traditional card design preserved for familiarity, despite suboptimal digital UX.

### Accessibility

- ~4.5% of the world has colorblindness — use shape/icon differentiation alongside color
- High-contrast mode options for stat visibility
- Card text must be legible at minimum display size
- Audio cues for key game events (card play, damage, turn change)

### Animation & Feedback

- Card play animations communicate what happened (attack swoosh, shield shimmer, heal glow)
- Board state transitions should be clear and quick — too slow loses pace, too fast loses clarity
- Particle effects for critical moments (lethal damage, combo triggers) add drama without obscuring information

Sources: [GDKeys — Card Games UI Design of Fairtravel Battle](https://gdkeys.com/the-card-games-ui-design-of-fairtravel-battle/), [Gamedeveloper — Designing for Deck-Building](https://www.gamedeveloper.com/design/designing-for-deck-building-in-video-games)

---

## 12. Balancing Cards

### Core Philosophy

Game balance means avoiding "broken gameplay" — when a game fails to deliver its intended experience. Two failure modes:

1. **Overpowered elements:** When single cards or strategies dominate, they eliminate meaningful choice. If one card always wins, deckbuilding becomes trivial.
2. **Perfect equality:** Making all options equally powerful creates meaningless decisions. "If all the choices are equal, the choice basically doesn't matter."

The goal: multiple viable strategies where some are stronger overall but all have exploitable weaknesses — creating a continuously shifting puzzle.

### Balancing Methodologies

**Power Curve (Mathematical Foundation):**
- Establish baseline formula: 1 mana = X damage = Y health = Z card draw
- All cards evaluated against this baseline
- Cards above the curve need restrictions; cards below need upside
- The curve itself should align with intended playtime and resource availability

**Quick Pointing:**
- Designers rapidly rate cards 1-5 on power scale
- Individual scores may be imperfect, but aggregate totals reveal distribution patterns
- Effective for identifying major disagreements between designers
- Produces bell curve of card power — outliers need attention

**The Fermi Solution:**
- Chain of semi-accurate assessments averages to greater accuracy than single expert guesses
- Multiple designers independently estimate card power
- Overestimates and underestimates cancel out
- Produces reliable results without perfect information

**Dark Magic (Iterative Estimation):**
- For complex abilities: establish obvious upper and lower cost boundaries
- Narrow the range iteratively through playtesting
- Example: delayed-damage spell must cost less than instant damage, more than trivial — test within that range

### Key Metrics

| Metric | What It Measures | Healthy Range |
|---|---|---|
| Win rate | Card/deck effectiveness | 45-55% for individual cards |
| Pick rate | Popularity / perceived power | Evenly distributed across rarities |
| Play rate | How often a card is actually played when drawn | Should not be 100% (always play) or <10% (dead card) |
| Inclusion rate | % of decks running a card | No single card in >40-50% of decks (outside staples) |
| Archetype diversity | Number of viable deck archetypes | 5+ viable archetypes in competitive play |
| Game length distribution | Average turns per game | Tight bell curve around target length |

### Data-Driven Approaches

- In-game combat logs supply insights into player performance distributions
- Deck composition clusters describe archetypes currently popular in the metagame
- If some archetypes are too common, they might be too powerful
- Win rate by deck archetype reveals which strategies need buffs/nerfs
- Multi-objective evolutionary algorithms can optimize for win rate + game length + variety simultaneously

### Automated Balancing

- Playtesting with human players is costly — surrogate models can predict gameplay outcomes
- AI agents (MCTS, RL-based) can simulate thousands of games for statistical balance assessment
- LUDUS framework: multi-objective optimization for auto-battler card balance
- Evolutionary computation evolves card stats toward target balance metrics

### Practical Design Rules

1. **Avoid the number 1:** Extremely difficult to tweak (doubling = 2, halving = 0.5). Use larger numbers for granularity.
2. **Counter-strategies over nerfs:** Add opposing cards/archetypes rather than always weakening problematic cards.
3. **Data over feelings:** Player complaints don't always indicate actual imbalance. Verify with data before making changes.
4. **Slay the Spire approach:** Register all card information in a database from day one. Two-and-a-half years of Early Access allowed iterative refinement.
5. **Prototype with basic cards first:** Add exotic mechanics only after the base game is balanced.

Sources: [Gamedeveloper — Design 101: Balancing Games](https://www.gamedeveloper.com/design/design-101-balancing-games), [Northeastern University — Balanced CCG Design](https://repository.library.northeastern.edu/files/neu:4f22t182b/fulltext.pdf), [AAAI — LUDUS Optimization Framework](https://cdn.aaai.org/ojs/21550/21550-13-25563-1-2-20220628.pdf), [Game Studies — Rarity and Power](https://gamestudies.org/1001/articles/ham)

---

## 13. Digital vs Physical Differences

### Rules Enforcement

| Aspect | Physical | Digital |
|---|---|---|
| Rule enforcement | Player/referee dependent | Hard-coded, automatic |
| Rule errors | Possible (missed triggers, wrong math) | Impossible (code is law) |
| Rule complexity ceiling | Limited by human memory | Unlimited (computer handles it) |
| Cheating prevention | Social pressure, judges | Algorithmic (except client hacking) |

### Design Possibilities

**Digital-Only Mechanics:**
- Random card generation mid-game (Hearthstone's Discover)
- Hidden information that both players can't see (face-down cards with hidden effects)
- Complex triggered ability chains resolved instantly
- Cards that transform or change stats dynamically
- Board effects that would require excessive bookkeeping physically

**Physical-Only Advantages:**
- Social interaction (reading opponents' body language, table talk)
- Tactile satisfaction of holding, shuffling, playing cards
- No server dependency — plays anywhere
- Collectible/trading secondary market
- House rules and casual modifications

### Automation Impact

Digital games handle all bookkeeping automatically:
- Damage calculation
- Trigger resolution ordering
- Timer management
- Shuffle randomization (true random vs insufficient physical shuffling)
- State tracking (buffs, debuffs, counters, zones)

This enables faster games (no manual bookkeeping), more complex interactions (computer resolves chains), and simpler player-facing complexity (tooltips explain mechanics on demand).

### Social Rule Enforcement Paradox

Physical games: co-location and social pressure naturally enforce behavioral norms.
Digital games: while game rules are rigid, social norms are harder to code. Requires moderation systems, report functions, and automated detection of toxic behavior.

### Economic Model Differences

| Aspect | Physical CCG | Digital CCG |
|---|---|---|
| Card ownership | Real property, tradeable | License, often non-tradeable |
| Secondary market | Player-driven (eBay, LGS) | Developer-controlled (if any) |
| Scarcity | Real (print runs) | Artificial (drop rates) |
| Cost to enter | High (booster packs) | Often free-to-play |
| Monetization | Booster sales, singles market | Packs, battle passes, cosmetics |

Sources: [Gamedeveloper — Digital vs Physical Games](https://www.gamedeveloper.com/design/digital-vs-physical-games), [Nerdlab Games — Richard Garfield on Physical and Digital Card Game Design](https://nerdlab-games.com/083-richard-garfield-on-physical-and-digital-card-game-design/), [CJ Leo — What Board Games Gain and Lose in Digital Format](https://cjleo.com/blog/what-root-and-other-board-games-gain-and-lose-in-digital-format/)

---

## 14. Tutorial & Onboarding Design

### Why Tutorials Fail

Three fundamental problems with text-based tutorials:

1. **Cognitive Overload:** Human working memory is limited (~4 chunks). Presenting multiple instructions before players can apply them creates mental strain. Instructional methods should avoid overloading working memory.
2. **Passive vs Active Learning:** Reading about mechanics produces weaker retention than doing them. Edgar Dale's Cone of Experience: people remember more from direct experience than passive consumption.
3. **Motivation Mismatch:** Players download games to play, not read. Text walls as the first experience create immediate friction and abandonment.

### Five Best Practices

**1. Contextual Teaching (Just-In-Time):**
- Introduce mechanics exactly when they become relevant
- Show jump controls only when players encounter their first gap
- Never front-load all rules

**2. Immediate Application (Learn by Doing):**
- After teaching a mechanic, provide safe practice before real challenges
- Let players test new abilities on harmless targets before combat
- Mistakes should be low-cost during learning

**3. Narrative Integration:**
- Embed learning within the game's story
- Mentor characters naturally explain mechanics
- Slay the Spire: first floor enemies are simple enough to teach attack/block without explicit tutorial

**4. Layered Complexity (Progressive Disclosure):**
- Start with core mechanics only (play cards, deal damage, block)
- Layer additional systems over subsequent encounters
- Zone of Proximal Development: challenges slightly exceed current ability but remain achievable
- Jigsaw approach: start with a 1-piece player board, add pieces as objectives are completed

**5. Clear Feedback Loops:**
- Instant visual, audio, or narrative responses to player actions
- Reinforce correct behavior through satisfying feedback
- Make failure states educational, not punishing

### Card-Game-Specific Onboarding

**The Root Model (Digital board game):**
- Custom tutorial levels for each faction/class
- Players experience each faction in a bare-bones simulation
- Hands-on instructions in levels designed specifically for teaching
- Foundation of knowledge before competitive play

**Progressive Complexity in Deckbuilders:**
- Run 1: simple starter deck, straightforward enemies, limited choices
- Run 2-3: introduce relics, card removal, elite enemies
- Run 4+: full card pool, complex synergies, ascension levels
- Meta-progression as tutorial: unlocking new cards teaches their mechanics one at a time

**Hearthstone's Approach:**
- Scripted tutorial matches against AI opponents
- Each match teaches a specific concept (minions, spells, hero powers, weapons)
- Opponents make deliberately suboptimal plays to let players experiment
- Post-tutorial: ranked ladder has protected ranks for new players

### Metrics for Tutorial Effectiveness

- Session length (did they stay past the tutorial?)
- Bounce rate at each tutorial step
- Tutorial completion percentage
- Time-to-first-win after tutorial
- Return rate within 24 hours of first session

Sources: [GDevelop — Why Game Tutorials Fail](https://gdevelop.io/blog/improve-game-tutorials), [The Dark Imp — Designing the Teach into the Game](https://www.thedarkimp.com/blog/2024/01/10/designing-the-teach-into-the-game/), [Main Leaf Games — How to Design a Deck-Building Game](https://mainleaf.com/how-to-design-a-deck-building-game/)

---

## 15. Notable Modern Innovations

### Balatro (2024) — Poker-Roguelike Fusion

- Uses standard poker hands as the card mechanic (pairs, straights, flushes, etc.)
- Joker system: purchasable jokers with unique modifiers (e.g., "+8 mult if hand contains a pair")
- 15 starting decks each with a game-changing condition (Painted Deck: +2 hand size, -1 joker slot)
- Scoring system: chips x multiplier creates exponential scaling
- Sold 5+ million copies; Game of the Year at GDC 2025
- Innovation: proving familiar card systems (poker) can anchor deep roguelike design

### Marvel Snap (2022) — Lane-Based Speed CCG

- 12-card decks (no duplicates) — transforms deckbuilding from "oppressive slog" to accessible
- 3 lanes with random location effects — forces adaptation
- 6-turn maximum — games last under 5 minutes
- "Snap" doubling cube mechanic (from Backgammon) — betting/bluffing layer
- Simultaneous card play — no waiting for opponent's turn
- Innovation: deep strategy from extreme structural constraints

### Monster Train (2020) — Vertical Auto-Battler Deckbuilder

- Multi-layer battlefield (3 floors of a train)
- Enemies climb through floors toward your champion
- Champion unit progression within each run
- Clan combinations create unique mechanical fusions
- Innovation: spatial strategy within deckbuilder framework

### Inscryption (2021) — Meta-Narrative Card Game

- Multiple card game formats within one game
- Horror/escape-room narrative wrapped around card battles
- Cards sacrifice other cards to play (blood cost system)
- Breaks fourth wall: metagame puzzles, corrupted files, ARG elements
- Innovation: using the card game as a vehicle for narrative experimentation

### Dominion (2008) — The Originator

- First modern deckbuilder (created the genre)
- All players buy from a shared market of 10 kingdom card piles
- Starter deck: 7 Coppers + 3 Estates (deliberately weak)
- Deck thinning as strategy: "trashing your starting Coppers and Estates quickly is very powerful"
- Innovation: the deck IS the game state — no board, no characters, just cards

Sources: [Wikipedia — Balatro](https://en.wikipedia.org/wiki/Balatro), [Keith Burgun — Marvel Snap and Ruleset Design](http://keithburgun.net/marvel-snap-is-a-testament-to-the-power-of-ruleset-design/), [Wikipedia — Dominion](https://en.wikipedia.org/wiki/Dominion_(card_game))

---

## 16. Sources

### Academic / Research Papers
- [A Taxonomy of Collectible Card Games from a Game-Playing AI Perspective (arXiv, 2024)](https://arxiv.org/html/2410.06299v1)
- [Balanced CCG Design Based on Mathematical Model (Northeastern University)](https://repository.library.northeastern.edu/files/neu:4f22t182b/fulltext.pdf)
- [Creating Novel Digital Card Games through Grammatical Methods (AAAI)](https://cdn.aaai.org/ojs/7430/7430-52-10748-1-2-20200923.pdf)
- [LUDUS: Optimization Framework to Balance Auto Battler Cards (AAAI)](https://cdn.aaai.org/ojs/21550/21550-13-25563-1-2-20220628.pdf)
- [Demonstrating Feasibility of Automatic Game Balancing (arXiv)](https://arxiv.org/pdf/1603.03795)
- [On Video Game Balancing: Joining Player- and Data-Driven Analytics (ACM)](https://dl.acm.org/doi/10.1145/3675807)
- [Rarity and Power: Balance in Collectible Object Games (Game Studies)](https://gamestudies.org/1001/articles/ham)

### Industry / Game Developer Resources
- [Gamedeveloper — Design 101: Balancing Games](https://www.gamedeveloper.com/design/design-101-balancing-games)
- [Gamedeveloper — Designing for Deck-Building in Video Games](https://www.gamedeveloper.com/design/designing-for-deck-building-in-video-games)
- [Gamedeveloper — Digital vs Physical Games](https://www.gamedeveloper.com/design/digital-vs-physical-games)
- [Cloudfall Studios — Design Tips: Power Curves](https://www.cloudfallstudios.com/blog/2018/5/14/design-tips-power-curves-i)

### Design Blogs / Analysis
- [Duck Sauce Games — How to Design a Card Game](https://www.ducksauce.games/blog/how-to-design-a-card-game)
- [Erik Twice — Draw Systems in Customizable Card Games](https://eriktwice.com/en/2019/02/12/a-comparison-of-draw-systems-in-customizable-card-games/)
- [TavroxGames — Archetypes in Deckbuilding Games](https://tavroxgames.com/archetypes-in-deckbuilding-games/)
- [GDKeys — Card Games UI Design of Fairtravel Battle](https://gdkeys.com/the-card-games-ui-design-of-fairtravel-battle/)
- [Vibrant Bliss — Philosophy of Game Design: Engine Building](https://vibrantbliss.wordpress.com/2020/08/21/philosophy-of-tabletop-game-design-engine-building/)
- [Keith Burgun — Marvel Snap and Ruleset Design](http://keithburgun.net/marvel-snap-is-a-testament-to-the-power-of-ruleset-design/)
- [Oreate AI — In-Depth Analysis of Slay the Spire](https://www.oreateai.com/blog/indepth-analysis-of-game-design-in-slay-the-spire/31e5a1880268eaa391d06856f239fbf6)
- [Oreate AI — Understanding TFT](https://www.oreateai.com/blog/understanding-teamfight-tactics-the-auto-battler-phenomenon/23e9d3a5df37c03902a83fb6297241ac)
- [Grokipedia — Roguelike Deck-Building Game](https://grokipedia.com/page/Roguelike_deck-building_game)
- [Main Leaf Games — How to Design a Deck-Building Game](https://mainleaf.com/how-to-design-a-deck-building-game/)
- [Vocal Media — Procedural Generation in Card Games](https://vocal.media/chapters/how-to-create-replay-value-in-card-games-with-procedural-generation)
- [Nerdlab Games — Richard Garfield on Card Game Design](https://nerdlab-games.com/083-richard-garfield-on-physical-and-digital-card-game-design/)

### Art & Production
- [Clip Studio — Making Images for TCG Clients](https://www.clipstudio.net/how-to-draw/archives/161230)
- [Pixune — Game Art Pipeline](https://pixune.com/blog/game-art-pipeline/)
- [IxieGaming — Art Pipelines Evolving with AI](https://www.ixiegaming.com/blog/from-sketch-to-screen-the-evolution-of-game-art-pipelines/)
- [Number Analytics — Asset Creation Pipelines](https://www.numberanalytics.com/blog/asset-creation-pipelines-for-game-art)

### Tutorial & Onboarding
- [GDevelop — Why Game Tutorials Fail](https://gdevelop.io/blog/improve-game-tutorials)
- [The Dark Imp — Designing the Teach into the Game](https://www.thedarkimp.com/blog/2024/01/10/designing-the-teach-into-the-game/)
- [Springer — Tutorial Design Based on Cognitive Load Theory](https://link.springer.com/chapter/10.1007/978-3-031-60692-2_5)

### Game-Specific
- [Wikipedia — Balatro](https://en.wikipedia.org/wiki/Balatro)
- [Wikipedia — Marvel Snap](https://en.wikipedia.org/wiki/Marvel_Snap)
- [Wikipedia — Magic: The Gathering](https://en.wikipedia.org/wiki/Magic:_The_Gathering)
- [Wikipedia — Hearthstone](https://en.wikipedia.org/wiki/Hearthstone)
- [Wikipedia — Teamfight Tactics](https://en.wikipedia.org/wiki/Teamfight_Tactics)
- [Wikipedia — Dominion](https://en.wikipedia.org/wiki/Dominion_(card_game))
- [Mechanics of Magic — TFT Analysis](https://mechanicsofmagic.com/2024/04/09/mechanics-and-dynamics-of-teamfight-tactics-tft/)
- [Mind Studios — Card Game Development](https://games.themindstudios.com/post/card-game-development/)
- [CJ Leo — Board Games in Digital Format](https://cjleo.com/blog/what-root-and-other-board-games-gain-and-lose-in-digital-format/)
- [EmergentMind — Self-Improving Card Game Engine](https://www.emergentmind.com/topics/self-improving-card-game-engine)
