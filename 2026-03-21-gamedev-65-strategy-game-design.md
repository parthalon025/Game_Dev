# Strategy Game Design: Comprehensive Research

**Date:** 2026-03-21
**Category:** Game Development Research (GameDev-65)
**Scope:** Full-spectrum strategy game design across all major subgenres
**Method:** 12+ web searches across RTS, TBS, 4X, grand strategy, auto-battlers, tower defense, real-time tactics, deckbuilder strategy, AI design, tech trees, diplomacy, economics, and balance

---

## Table of Contents

1. [Real-Time Strategy (RTS) Design](#1-real-time-strategy-rts-design)
2. [Turn-Based Strategy (TBS) Design](#2-turn-based-strategy-tbs-design)
3. [4X Design](#3-4x-design)
4. [Grand Strategy](#4-grand-strategy)
5. [Auto-Battlers](#5-auto-battlers)
6. [Tower Defense](#6-tower-defense)
7. [Real-Time Tactics](#7-real-time-tactics)
8. [Deckbuilder Strategy](#8-deckbuilder-strategy)
9. [AI for Strategy Games](#9-ai-for-strategy-games)
10. [Tech Tree Design](#10-tech-tree-design)
11. [Diplomatic Systems](#11-diplomatic-systems)
12. [Economic Simulation in Strategy](#12-economic-simulation-in-strategy)
13. [Balance Challenges Unique to Strategy](#13-balance-challenges-unique-to-strategy)
14. [Cross-Cutting Design Patterns](#14-cross-cutting-design-patterns)
15. [Sources](#15-sources)

---

## 1. Real-Time Strategy (RTS) Design

RTS is the subgenre where players build bases, gather resources, produce units, and engage in combat simultaneously in real time. The genre demands quick decision-making, multitasking, and tactical adaptation. The core design challenge is creating "controlled chaos" -- giving the player enough agency to feel strategic while keeping the pace urgent enough to feel real-time.

### 1.1 Economy Systems

The economy is the engine that powers every other system in an RTS. Without meaningful economic decisions, combat becomes a pure clickfest.

**Resource Models:**

| Model | Examples | Characteristics |
|---|---|---|
| **Dual resource** | StarCraft (minerals + vespene gas), Warcraft (gold + lumber) | Forces trade-offs between resource types; units cost different ratios |
| **Single resource** | Company of Heroes (manpower/fuel/munitions as variants) | Simpler to learn but requires other complexity vectors |
| **Worker-based** | Age of Empires, StarCraft | Villagers/SCVs/probes gather; more workers = faster income but fewer army units |
| **Territory-based** | Dawn of War, Company of Heroes | Control points generate income; map control = economy |
| **Flow-based** | Supreme Commander (mass + energy as rates) | Income is per-second, not stockpile; spending must balance against flow |

**Key Design Principles for RTS Economy:**

- **Opportunity cost is king.** Every worker assigned to gathering is a unit not built for combat. Every minute spent expanding is a minute not spent attacking. The economy must create these trade-offs naturally.
- **Diminishing returns vs. linear scaling.** If 10 workers produce 100 resources and 20 workers produce 200, the incentive to expand is linear. Diminishing returns on a single base incentivize expansion; linear returns reward turtling.
- **Harassment viability.** A well-designed economy allows small raiding parties to deal disproportionate economic damage (killing workers, destroying supply lines), creating a "risk vs. reward" vector for aggressive play.
- **Income vs. bank.** Flow-based economies (Supreme Commander) reward continuous spending; stockpile economies (Age of Empires) reward saving for expensive units. Each creates different tempo.

**Economic Process Control** (via Wayward Strategy):
The interplay between combat units and resource economy is the heart of RTS design. Players need "nuanced and meaningful agency with army design, unit control, and economic processes." The best RTS games make economic decisions feel as strategic as combat decisions -- choosing when to expand, when to tech up, when to mass cheap units vs. saving for expensive ones.

### 1.2 Unit Production

Unit production is the bridge between economy and combat. Design decisions here shape the game's tempo and strategic depth.

**Production Paradigms:**

- **Queue-based production** (StarCraft, Age of Empires): Units are queued at production buildings. Multiple production buildings = faster production. This rewards macro management -- keeping all buildings producing.
- **Global production** (Supreme Commander): Units are produced from a global resource pool. Any factory can build any unit (of its type). Reduces macro busywork, shifts focus to army composition.
- **Card/call-in systems** (Company of Heroes 2): Units are called in from off-map. Reduces base management, increases tactical focus.
- **Population caps**: StarCraft (200 supply), Age of Empires (200 pop). Caps prevent infinite army scaling and force composition decisions.

**Production Tempo:**
- Fast production = more micro-intensive (constant army reinforcement)
- Slow production = more macro-intensive (losing an army is devastating)
- Build time variance between unit types creates timing windows: if heavy units take 60 seconds and light units take 15, the defender has a window to attack before the expensive unit arrives.

### 1.3 Micro vs. Macro Management

This is the central skill axis of RTS design. Every RTS game sits somewhere on a spectrum:

```
Pure Macro ←————————————————→ Pure Micro
Supreme Commander    StarCraft    Warcraft III
(economy/logistics)  (balanced)   (hero abilities, small armies)
```

**Macro (Macromanagement):**
- Resource gathering efficiency
- Base expansion timing
- Production queue management
- Tech path selection
- Supply/population management
- "Keeping all buildings producing" -- the fundamental macro skill

**Micro (Micromanagement):**
- Individual unit control in combat
- Ability usage and spell casting
- Kiting (hit-and-run tactics)
- Focus fire (concentrating damage on one target)
- Terrain exploitation (high ground, choke points)
- Retreat and reinforcement timing

**APM (Actions Per Minute):**
Professional StarCraft players average 300-400 APM with peaks of 500-600. APM measures raw mechanical throughput -- how quickly a player can switch between macro tasks (building workers, expanding) and micro tasks (controlling army battles). In competitive StarCraft, the skill split is approximately 70% macro / 30% micro -- perfect micro with poor macro loses to mediocre micro with excellent macro.

**Design Tension:**
High APM requirements create a skill ceiling that rewards mechanical mastery but can alienate casual players. Games like Northgard and Offworld Trading Company deliberately reduce micro requirements to make the genre more accessible. StarCraft 2's "select all army" button was controversial because it reduced the macro skill of managing multiple control groups.

### 1.4 Base Building

Base building serves multiple functions: economic infrastructure, unit production, tech progression, and defensive fortification.

**Layout Paradigms:**
- **Grid-based** (Command & Conquer): Buildings snap to grid. Clear, predictable placement.
- **Free placement** (StarCraft): Buildings can be placed anywhere (with terrain constraints). Enables wall-offs, creative defenses.
- **Fixed slots** (Dawn of War): Predetermined building locations. Reduces decision space but ensures balanced layouts.
- **Modular** (Factorio): Buildings connect to form production chains. The base IS the game.

**Base Building Design Considerations:**
- **Walling**: Can buildings block enemy pathing? This creates emergent defensive strategies (Terran wall-offs in StarCraft).
- **Adjacency bonuses**: Do buildings benefit from being near other specific buildings? (SimCity-style synergies)
- **Vulnerability**: Should bases be easy to destroy? Fragile bases reward aggression; durable bases reward turtling.
- **Expansion patterns**: How many bases does a player need? Single-base games (tower defense) vs. multi-base games (StarCraft) create fundamentally different strategic landscapes.

### 1.5 Fog of War

Fog of war is the information asymmetry system that makes scouting, intelligence, and deception possible.

**Implementation Tiers:**

| Tier | Visibility | Example |
|---|---|---|
| **Unexplored** | Black -- no terrain or units visible | All games (initial state) |
| **Previously explored** | Terrain visible, but no unit info (greyed out) | StarCraft, Age of Empires |
| **Currently visible** | Full visibility within unit sight range | Real-time in friendly unit radius |

**Design Functions of Fog of War:**
- **Creates information asymmetry**: The most critical resource in strategy is information. Fog of war makes scouting a strategic action.
- **Enables surprise attacks**: Flanks, drops, and ambushes are only possible when the defender doesn't know they're coming.
- **Rewards map awareness**: Players who maintain scouting units and watchtowers gain strategic advantage.
- **Prevents omniscient play**: Without fog, the game reduces to pure calculation. With fog, there's always uncertainty.

**Implementation Approaches:**
- **Tile-based**: Each tile has a visibility state (unexplored/explored/visible). Simple, clean, works well for grid-based maps.
- **Raycasting**: Visibility is calculated per-pixel using line-of-sight from each unit. More realistic but computationally expensive.
- **Hybrid**: Tile-based fog with smooth transitions for visual polish.

**Advanced Fog Mechanics:**
- **Sensor towers/radar** (StarCraft): Reveal unit positions but not types on minimap
- **Stealth units**: Invisible units that require detectors to reveal (cloaked Banshees, Dark Templar)
- **Vision sharing**: Allies share fog of war, creating team information advantages
- **Replay fog**: Shows what each player could see at each point -- critical for competitive analysis

---

## 2. Turn-Based Strategy (TBS) Design

Turn-based strategy removes the time pressure of RTS, replacing it with deeper tactical decision-making per action. The core challenge shifts from "how fast can you execute?" to "how well can you plan?"

### 2.1 Action Points Systems

Action points (AP) are the currency of turns in TBS games. They determine how much a unit can do per turn.

**AP System Variants:**

| System | Description | Examples |
|---|---|---|
| **Fixed AP** | Every unit gets the same number of AP per turn | Fallout 1/2, Jagged Alliance |
| **Variable AP** | AP varies by unit type or stats | XCOM (2 actions), Divinity: Original Sin |
| **Unified AP** | All actions draw from one pool | Original XCOM (Time Units) |
| **Split AP** | Movement and actions use separate pools | XCOM 2012+ (move + action) |
| **Free movement** | Movement doesn't consume actions until a threshold | Fire Emblem (move then act) |

**XCOM's Two-Action System:**
XCOM (2012) simplified the original's Time Units into a two-action system: each soldier gets two actions per turn. Moving once still allows shooting. Moving twice ("dashing") consumes both actions. This was brilliant because:
- It's immediately intuitive (move + shoot, or dash)
- It creates clear risk/reward (dash for position but can't shoot)
- Special abilities modify the rules (e.g., snipers can't move and shoot; rangers can)

**AP Design Considerations:**
- **Granularity**: More AP = more decisions per turn = slower turns. Classic XCOM's time units (50-80 per soldier) allowed very granular planning but made turns long. Modern XCOM's 2 actions are faster but less granular.
- **Action cost variance**: If moving costs 1 AP and shooting costs 2 AP, players must decide between two moves or one shot. This creates meaningful trade-offs.
- **Overwatch/reaction**: Unspent AP converts to reaction fire in many systems, rewarding defensive positioning. This prevents the "always spend everything" degenerate strategy.
- **AP recovery**: Some systems allow AP to carry over between turns or regenerate based on stats, adding a temporal dimension to resource management.

### 2.2 Initiative and Turn Order

Initiative determines who acts first, which can be decisive in tactical combat.

**Initiative Models:**

- **I-Go-U-Go** (Civilization, Fire Emblem): One player moves all units, then the other. Simple, but creates first-mover advantage.
- **Alternating activation** (some wargames): Players alternate moving one unit each. Reduces waiting time, increases interactivity.
- **Speed-based** (Final Fantasy Tactics, Disgaea): Each unit has a speed stat that determines turn frequency. Faster units act more often.
- **Initiative roll** (D&D-derived): Turn order determined by stat + randomness at combat start. Creates uncertainty.
- **Phase-based** (Battletech): All units move, then all attack. Separates positioning from combat.
- **Simultaneous** (Frozen Synapse, Diplomacy): All players plan simultaneously, then resolve. Eliminates first-mover advantage entirely.
- **Timeline/CTB** (Final Fantasy X): Actions are placed on a visible timeline. Some actions push your next turn further back, creating speed/power trade-offs.

**Design Trade-offs:**
- I-Go-U-Go is simple but can feel unfair (alpha strikes wiping units before they act)
- Alternating activation is more interactive but harder to plan multi-unit strategies
- Speed-based creates interesting build decisions (invest in speed vs. power) but can create "speed meta" where the fastest unit always wins

### 2.3 Grid vs. Hex

The shape of the tactical space fundamentally shapes movement, range, and positioning.

**Square Grids:**

Advantages:
- Simple to implement and understand
- Natural alignment with screen pixels and UI
- Works well for architecture (buildings, rooms, corridors)
- Faster iteration and level design tooling
- Intuitive for players (chess, checkers)

Disadvantages:
- Diagonal movement creates distortion (diagonal = 1.41x cardinal distance)
- Requires house rules for diagonal movement (cost 1? cost 1.5? disallow?)
- Four cardinal neighbors feel restrictive; eight neighbors (with diagonals) feel inconsistent

**Hexagonal Grids:**

Advantages:
- Six equidistant neighbors -- no diagonal distortion
- Every hex-to-hex move is the same distance
- Consistent range calculations (range 3 = all hexes within 3 steps)
- More nuanced movement and positioning with 6 directions
- Natural for organic terrain (fields, forests, hills)
- Visually distinctive -- immediately signals "strategy game"

Disadvantages:
- Harder to implement (offset coordinates, cube coordinates, axial coordinates)
- Doesn't align with rectangular architecture
- UI layout is less intuitive (hex grids don't tile neatly with rectangular screens)
- Steeper learning curve for players unfamiliar with hex games

**No Grid (Continuous Space):**
Some tactics games (Valkyria Chronicles, Phantom Brigade) use continuous movement with range circles instead of grids. This allows more natural positioning but makes range calculations less transparent.

### 2.4 XCOM-Style Design Patterns

XCOM (2012) and XCOM 2 established a template that dozens of games have followed. Key design elements:

- **Permadeath**: Soldiers who die are gone forever, creating attachment and consequence
- **Cover system**: Half cover (+20 defense) and full cover (+40 defense) make positioning paramount
- **Percentage hit chances**: Visible hit percentages (65%, 90%) make risk calculation explicit
- **Overwatch**: Reserve action to shoot enemies who move in their turn
- **Squad size limits**: 4-6 soldiers per mission forces composition decisions
- **Strategic layer**: Missions exist within a larger campaign with base building, research, and resource management (the "ant farm")
- **Escalating threats**: Enemy types scale in power, requiring tech progression to counter
- **Procedural missions**: Map generation provides replayability
- **Ironman mode**: No save-scumming -- forces players to live with consequences

**The "XCOM Problem":**
High-stakes permadeath + percentage-based hit chances = emotional volatility. A 95% shot that misses and kills your veteran soldier feels unfair. Design solutions include:
- Guaranteed damage abilities (grenades always hit)
- "Graze" mechanics (near-miss does partial damage)
- Save-scum as an option (non-ironman mode)
- Behind-the-scenes fudging (hidden aim bonuses after misses -- controversial)

---

## 3. 4X Design

The term "4X" (eXplore, eXpand, eXploit, eXterminate) was coined by Alan Emrich in a 1993 Computer Gaming World preview of Master of Orion. Sid Meier's Civilization (1991) is generally considered the first major game in the genre, and the Civilization series remains the template against which all 4X games are measured.

### 3.1 The Four X's as Design Pillars

**Explore:**
- Reveal unknown map territory
- Discover resources, city-states, natural wonders
- Scout enemy positions and expansion paths
- Design tension: exploration requires investment (scouts, ships) that delays other priorities
- Fog of war is essential -- without it, "explore" collapses
- Best designs reward exploration with unique bonuses (Civilization's natural wonders, Endless Legend's quest system)

**Expand:**
- Found new cities/colonies/settlements
- Claim territory and resources
- Build infrastructure to support population growth
- Design tension: expansion increases power but also increases management overhead and vulnerability
- "Wide vs. tall" -- a fundamental 4X strategic axis:
  - Wide: many small cities, more territory, more resources, harder to defend
  - Tall: few highly developed cities, concentrated power, easier to defend
- Happiness/amenities systems (Civilization) punish over-expansion, preventing "infinite city sprawl" (ICS)

**Exploit:**
- Extract value from claimed territory
- Build tile improvements (farms, mines, lumber mills)
- Research technologies to unlock better exploitation
- Trade routes between cities
- Design tension: exploitation requires time and investment; rushing to exploit before expanding enough leaves you resource-starved

**Exterminate:**
- Military conquest of rival civilizations
- Doesn't have to mean total destruction -- many 4X games offer non-military victory conditions
- War should be a strategic choice, not the only option
- Design tension: military investment competes with economic/scientific investment

### 3.2 Civilization as Template

Civilization's design patterns have become genre conventions:

**The Turn Structure:**
Each turn represents a variable time period (years in early game, months in late game). Every turn:
1. Production resolves (cities build things)
2. Research advances
3. Units can move/attack
4. Diplomacy events trigger
5. Random events may occur

**Victory Conditions:**
- **Domination**: Control all capitals or a threshold of territory
- **Science**: Complete a multi-stage space program
- **Culture**: Attract enough foreign tourists
- **Diplomatic**: Win World Congress votes
- **Religious**: Convert a majority of civilizations
- **Score**: Highest score when turns expire

Multiple victory conditions are essential because they create strategic diversity. A game with only military victory becomes a war game; multiple paths create meaningful strategic choices.

**The Civilization Design Formula:**
1. **Leaders with unique abilities** -- asymmetric start conditions
2. **Unique units/buildings per civilization** -- distinct strategic identities
3. **Era progression** -- technology drives the game forward through historical periods
4. **City-state system** (Civ 5+) -- minor factions that provide bonuses to their suzerain
5. **Great People** -- unique characters earned through gameplay that provide powerful one-time bonuses
6. **Wonders** -- one-per-world buildings that provide powerful bonuses and create races between civilizations
7. **Religion** -- founded and spread by the player, providing empire-wide bonuses

### 3.3 The 4X Pacing Problem

The most persistent design challenge in 4X games is pacing. The early game (explore + expand) is almost universally praised. The late game (exploit + exterminate) is almost universally criticized.

**Why late-game 4X sags:**
- **Decision fatigue**: Managing 20+ cities with individual production queues is tedious
- **Snowballing**: The leading player's advantage compounds. Once ahead, staying ahead is trivial.
- **Information overload**: Hundreds of units, dozens of diplomatic relationships, complex trade networks
- **Lack of challenge**: AI opponents can't keep up with optimized human play
- **Victory feels inevitable**: The actual victory screen arrives long after the player knows they've won

**Design Solutions:**
- **Automation**: Allow players to automate city production, worker improvements, and unit movement
- **Crisis events**: Late-game threats that challenge even dominant players (Stellaris endgame crises)
- **Catch-up mechanics**: Behind players get bonuses (cheaper tech, better diplomatic leverage)
- **Turn limits**: Forcing a score victory prevents infinite snowball
- **Diminishing returns**: More territory = more management overhead, corruption, unhappiness

### 3.4 The "One More Turn" Phenomenon

Civilization is famous for the "one more turn" compulsion loop. This emerges from:
- **Multiple concurrent timers**: Your wonder finishes in 3 turns, your tech in 5, your unit in 2. There's always something about to happen.
- **Sunk cost investment**: You've spent 20 turns building a wonder; quitting now wastes that investment.
- **Discovery dopamine**: The next tech, the next tile revealed, the next wonder built -- constant small rewards.
- **Escalating stakes**: Each turn matters more as the game progresses. Quitting feels like leaving money on the table.

---

## 4. Grand Strategy

Grand strategy games simulate the management of entire nations or empires across historical (or speculative) timescales. Paradox Interactive dominates this space with a portfolio of interlocking franchises.

### 4.1 The Paradox Model

Paradox's core design philosophy: make the world into a playground and give gamers everything history could provide.

**The Paradox Grand Strategy Portfolio:**

| Game | Time Period | Focus |
|---|---|---|
| **Crusader Kings** | 867-1453 | Dynasty, character RPG, feudal politics |
| **Europa Universalis** | 1444-1821 | Statecraft, colonization, trade |
| **Victoria** | 1836-1936 | Economy, industrialization, politics |
| **Hearts of Iron** | 1936-1948 | WWII military operations |
| **Stellaris** | Future | Space 4X with grand strategy depth |
| **Imperator: Rome** | 304 BC-27 BC | Roman Republic/Empire management |

**Shared Design Principles:**
- **Pausable real-time**: Not turn-based, but players can pause and adjust speed (1x-5x). This gives the feel of continuous time without requiring constant attention.
- **Map-painting**: The visual feedback loop of watching your color spread across the map is deeply satisfying.
- **Historical sandbox**: Real historical starting conditions with player-driven divergence. The question is always "what if?"
- **Modding support**: Paradox games are highly moddable, with active modding communities that extend game life by years.
- **DLC model**: Continuous expansion through paid DLC that adds mechanics, regions, and depth. Controversial but effective at funding long-term development.

### 4.2 Emergent Narrative from Systems

The defining feature of Paradox games -- and the key differentiator from scripted narrative games -- is emergent narrative: stories that arise from system interactions rather than authored content.

**How Crusader Kings Generates Stories:**

Crusader Kings pioneered dynasty simulation by prioritizing individual rulers, their traits, and interpersonal relationships over traditional nation-building. The game's narrative engine works through:

1. **Character traits**: Each ruler has personality traits (brave, craven, lustful, chaste, etc.) that affect stats, AI behavior, and available actions. A "cruel" ruler can execute prisoners without reputation loss; a "just" ruler cannot.

2. **Relationship web**: Every character has opinions of every other character, modified by traits, actions, and events. This creates a social simulation where alliances, rivalries, and betrayals emerge organically.

3. **Event chains**: Scripted events trigger based on conditions (traits, relationships, territory, etc.) but play out differently based on the specific characters involved. A "feast" event with a "drunkard" host produces different outcomes than one with a "temperate" host.

4. **Inheritance systems**: When a ruler dies, succession laws determine who inherits. Gavelkind splits the realm among heirs; primogeniture gives everything to the eldest. This creates dynastic drama as players manipulate succession.

5. **Stress system (CK3)**: Rulers accumulate stress when acting against their personality traits. A "compassionate" ruler who executes prisoners gains stress. High stress causes mental breaks. This mechanically enforces role-playing.

**Academic Research on CK2 Emergent Narrative:**
Research from GDC and academic publications identifies that simulation games with primarily emergent narratives engage players through "hybrid narrative techniques that rely on the systems of the simulation as much as they do upon the actions of ambitious autonomous agents and scripted vignettes." The game creates "highly individualized narratives of play" where no two campaigns tell the same story.

### 4.3 Systems Depth

Grand strategy games layer multiple interconnected systems:

**Political Systems:**
- Government types (monarchy, republic, theocracy, tribal)
- Laws and reforms (succession laws, taxation, centralization)
- Estates/factions (nobles, clergy, burghers) with competing interests
- Revolution mechanics (if discontent rises too high, the government can fall)

**Military Systems:**
- Army composition (infantry, cavalry, artillery ratios)
- Terrain modifiers (mountains favor defenders, plains favor cavalry)
- Supply and attrition (armies consume food; overextension kills soldiers)
- Naval warfare (blockades, troop transport, sea control)
- Fort systems (sieges take time; bypassing forts is dangerous)

**Economic Systems:**
- Trade networks (nodes, routes, merchants)
- Production chains (raw goods → manufactured goods)
- Population dynamics (growth, migration, urbanization)
- Taxation and spending priorities
- Infrastructure investment (roads, ports, railways)

**Diplomatic Systems:**
See Section 11 for full coverage.

### 4.4 Europa Universalis V

Europa Universalis V (released 2025) represents the culmination of 20+ years of Paradox design iteration. It integrates lessons from across the portfolio:
- Dynastic drama from Crusader Kings
- Economic depth from Victoria
- Civic experimentation from Imperator
- Sandbox freedom from Stellaris

The major goal was retaining the "depth and complexity of Paradox's earlier grand strategy games while making them easier for a player to interact with" -- the perennial grand strategy challenge.

---

## 5. Auto-Battlers

Auto-battlers (also called auto chess) emerged in 2019 from the Dota Auto Chess mod and rapidly became a distinct subgenre. The core loop: draft units, position them on a board, watch them fight automatically.

### 5.1 Teamfight Tactics (TFT) as Model

TFT, developed by Riot Games, is the most commercially successful auto-battler and the genre's design benchmark.

**Core Loop:**
1. **Shop phase**: Browse 5 randomly offered champions. Buy, hold, or reroll.
2. **Positioning phase**: Place champions on a hexagonal grid (your half of the board).
3. **Combat phase**: Champions fight autonomously against another player's board. No player input during combat.
4. **Economy phase**: Receive gold from interest, streaks, and PvE rounds.
5. Repeat until one player remains.

**Champion System:**
- Champions have star levels (1-star → 2-star → 3-star) achieved by buying 3 copies of the same champion
- 3x 1-star = 1x 2-star; 3x 2-star = 1x 3-star
- Higher star = massively increased stats
- Champions are shared across a common pool -- if others buy the same champion, fewer copies remain for you

**Trait/Synergy System:**
- Each champion belongs to one or more trait groups (e.g., "Yordle," "Assassin," "Mage")
- Activating a trait requires placing multiple champions with that trait on the board
- Traits provide powerful bonuses: "6 Assassins" might give 60% crit damage; "4 Mystics" might give 120 magic resist
- The strategic puzzle: build a team with overlapping traits to activate multiple synergies simultaneously
- Trait breakpoints (2/4/6/8) create step-function power spikes

### 5.2 Economy Design

TFT's economy is a masterclass in multi-variable optimization:

**Income Sources:**
- Base gold per round (5 gold)
- Interest: 1 gold per 10 saved, up to 5 bonus (50 gold cap)
- Win streaks: 1-3 bonus gold for consecutive wins
- Loss streaks: 1-3 bonus gold for consecutive losses
- PvE rounds: Item drops and gold

**Spending Options:**
- Buy champions (3-5 gold each, varying by cost tier)
- Buy XP (4 gold per 4 XP) -- higher level = more board slots + access to rarer champions
- Reroll shop (2 gold) -- refresh the 5-champion offering

**Strategic Economy Decisions:**
- **Econ** (save to 50 for max interest, buy XP slowly): Strongest late game, weakest early
- **Level rush** (spend on XP aggressively): Hit higher-tier champions faster, but thin bench
- **Reroll** (spend gold rerolling at a key level): Find 3-star copies of specific champions
- **Open fort** (intentionally lose early for loss streak gold + first carousel pick): High risk, high reward

The economy creates a meta-game within the game: managing gold is as important as managing champions.

### 5.3 Positioning as Core Mechanic

Since players have zero control during combat, positioning IS the gameplay during the combat dimension:

- **Front line / back line**: Tanks in front absorb damage; carries in back deal damage
- **Corner stacking**: Clustering units in a corner forces enemies to walk through your front line
- **Spread positioning**: Against area-of-effect (AoE) abilities, spreading units reduces splash damage
- **Assassin bait**: Placing a unit in the opposite corner to lure assassins away from your carry
- **Itemization**: Items on specific champions amplify their role (tank items on front line, damage items on carry)

### 5.4 Design Lessons from Auto-Battlers

- **Accessible complexity**: No micro required during combat, but deep strategic decisions between rounds
- **Shared resource pools**: Champions drawn from a common pool create player interaction without direct combat control
- **Visible information**: Other players' boards are visible, enabling counter-play and adaptation
- **Session length**: 30-40 minutes per game -- shorter than most strategy games
- **Elimination format**: 8 players, last one standing. Gradual elimination maintains tension.

---

## 6. Tower Defense

Tower defense strips strategy to its essence: place defensive structures to stop waves of enemies from reaching a goal. The genre has evolved significantly from its Flash-game origins.

### 6.1 Path Design Paradigms

The most fundamental tower defense design decision is whether enemies follow fixed paths or player-created paths.

**Fixed Path:**
- Enemies follow predetermined routes
- Player places towers in designated spots along the path
- Design focus: which towers to place and where to upgrade
- Examples: Plants vs. Zombies, Kingdom Rush
- Lower cognitive load; more accessible

**Maze Building (Mazing):**
- Players create the path by placing towers/walls
- Enemies pathfind around obstacles (typically A* algorithm)
- Creates emergent puzzle-solving as players optimize path length
- Examples: Desktop Tower Defense, Bloons TD (hybrid)
- Higher skill ceiling; rewards spatial reasoning

**The Juggling Problem:**
In mazing games, "juggling" occurs when players selectively open and close path segments, forcing enemies to reverse direction repeatedly. This maximizes tower exposure time but can feel exploitative. Design solutions:
- Enemies don't re-pathfind once committed to a direction
- Minimum path length requirements
- Cooldowns on wall placement
- Flying enemies that ignore walls entirely

### 6.2 Wave Design

Wave design is the tempo control of tower defense. Each wave is a challenge that must be precisely calibrated.

**Wave Design Variables:**
- **Enemy types**: Different health, speed, armor, and special abilities per wave
- **Enemy count**: More enemies per wave as difficulty scales
- **Spawn rate**: Time between individual enemy spawns within a wave
- **Inter-wave timing**: Time between waves for building/upgrading
- **Special modifiers**: Boss waves, rush waves (many weak enemies), armored waves

**Player Information:**
Good wave design gives players enough information to plan. Players should have visibility into:
- What type of enemy will spawn next
- How many enemies in the wave
- Strength/tier of the enemies
- Spawn locations (especially if there are multiple entry points)

This information creates the "preparation phase" -- the strategic heart of tower defense, where players decide where to invest resources before the next wave arrives.

**Wave Difficulty Curves:**
- **Linear**: Each wave is slightly harder than the last. Predictable, can feel flat.
- **Staircase**: Difficulty jumps at certain waves (e.g., every 5th wave is a boss). Creates tension peaks.
- **Sawtooth**: Alternating hard and easy waves. Hard waves test limits; easy waves provide recovery.
- **Exponential**: Late waves scale dramatically. Creates a "how far can you go?" endurance challenge.

### 6.3 Tower Types and Upgrade Systems

**Tower Archetypes:**

| Type | Role | Design Purpose |
|---|---|---|
| **Basic/Arrow** | Single-target, moderate damage | Backbone tower; always useful |
| **Splash/AoE** | Area damage, lower single-target | Counters swarm waves |
| **Slow/Freeze** | Reduces enemy speed | Force multiplier for other towers |
| **Sniper/Anti-armor** | High single-target, slow fire rate | Counters tanky enemies |
| **DoT/Poison** | Damage over time | Efficient against high-HP enemies |
| **Support/Buff** | Increases range/damage of nearby towers | Creates positioning puzzles |
| **Economy/Farm** | Generates extra income | Investment vs. defense trade-off |

**Upgrade Philosophy:**
- **Linear upgrades** (damage +10%, +20%, +30%): Simple, predictable power growth
- **Branching upgrades** (Bloons TD): Choose between two specializations at a tier. Creates build diversity.
- **Transformative upgrades**: Tower changes type at a certain level (e.g., arrow tower becomes a fire tower). Rewards long-term investment.
- **Economy towers**: Towers that generate gold instead of dealing damage. Create a "greedy vs. safe" spectrum.

**The Farm Dilemma:**
Economy towers (farms, gold mines) are the most interesting tower defense design element. They generate income but don't kill enemies. In high-difficulty modes, "gold dropped by enemies is mathematically insufficient to fund necessary defense upgrades," forcing players to invest in economy towers at the risk of letting enemies through. This creates a meaningful investment curve: farm early (risky but rewarding) or defend early (safe but slower).

### 6.4 Advanced Tower Defense Mechanics

- **Element/type systems**: Fire towers do extra damage to ice enemies; ice towers slow fire enemies. Creates a rock-paper-scissors layer.
- **Hero units**: Player-controlled characters with active abilities that add micro to a macro-focused genre (Kingdom Rush).
- **Roguelike TD**: Randomized tower offerings between waves. Each run requires adapting to what's available (e.g., Dungeon Defenders hybrid).
- **Reverse tower defense**: Player controls the enemies trying to breach AI-placed defenses. Flips the genre.
- **Cooperative TD**: Multiple players defending the same map, requiring communication and role division.

---

## 7. Real-Time Tactics (RTT)

Real-time tactics games strip away base building and resource gathering to focus purely on combat tactics. The player commands a fixed force through scenarios, emphasizing positioning, ability usage, and terrain exploitation.

### 7.1 The "No Base Building" Philosophy

RTT games deliberately remove base building and economy management to focus attention on the tactical problem:
- No workers, no resource gathering, no production queues
- Fixed army composition (or chosen before the mission)
- Focus on movement, positioning, and ability usage
- Terrain becomes the primary strategic resource

**Examples:**
- Total War (battles only mode)
- Men of War
- Commandos
- Desperados III
- Close Combat
- Warhammer 40,000: Dawn of War II (campaign)

### 7.2 Into the Breach as Design Masterclass

Into the Breach (Subset Games, 2018) is perhaps the purest distillation of tactical strategy ever made. Its design innovations include:

**Perfect Information:**
- Enemy intentions are shown before they act. Each enemy displays exactly where it will attack and how much damage it will deal.
- This transforms the game from "react to surprises" to "solve a tactical puzzle." Every turn is a puzzle with deterministic outcomes.
- The game has been compared to chess: "less about overpowering the opposing forces and instead about maintaining position control and sacrificing units to gain a larger advantage."

**Collateral Damage as Core Mechanic:**
- The developers "set about to make the game focus on the impact of collateral damage so that defending buildings and other structures would become a priority rather than just winning."
- Civilian buildings power your mechs. Losing buildings reduces your power grid. If the grid drops to zero, you lose.
- This inverts the typical tactical game priority: protecting the environment matters more than killing enemies.

**Displacement Over Damage:**
- Many mech abilities push, pull, or move enemies rather than dealing damage directly.
- Pushing an enemy into water kills it regardless of HP. Pushing an enemy into another enemy damages both.
- The grid itself becomes a weapon: lava tiles, ice tiles, A.C.I.D. pools all have tactical implications.
- This creates emergent combos where the solution to each puzzle involves chain reactions of displacement.

**Roguelike Structure:**
- Like FTL (Subset's previous game), Into the Breach uses procedural generation for map layouts and objectives.
- Islands are completed in sequence, with scenarios generated from preset maps.
- Pilots carry over between runs (on victory), providing incremental progression.
- Different mech squads provide drastically different play styles (ranged artillery, teleporting mechs, fire-based).

**Design Lessons from Into the Breach:**
1. **Show, don't hide**: Displaying enemy intentions creates puzzles, not guessing games
2. **Fewer units, deeper decisions**: 3 mechs vs. many enemies creates asymmetric tactical puzzles
3. **Environment as weapon**: When the grid is a tool, every tile matters
4. **Consequence over randomness**: Deterministic outcomes mean every loss is the player's fault
5. **Session length**: Individual scenarios take 5-10 minutes, making the game highly portable and pick-up-and-play

### 7.3 RTT Design Considerations

**Force Preservation:**
In most RTT games, units are irreplaceable or difficult to replace. This makes every casualty meaningful and encourages careful play. The player must decide:
- When to commit forces vs. hold in reserve
- When to accept casualties to achieve an objective
- How to extract wounded units under fire
- Whether to sacrifice one unit to save many

**Terrain Importance:**
Without base building, terrain IS the strategic landscape:
- High ground provides vision and defensive bonuses
- Cover blocks line of sight and reduces incoming damage
- Chokepoints allow inferior forces to hold against superior numbers
- Flanking positions enable devastating crossfires
- Destructible terrain adds dynamism (buildings can be collapsed, bridges destroyed)

**Morale and Suppression:**
Many RTT games model morale:
- Units under fire become suppressed (reduced accuracy, movement)
- Flanked or surrounded units may rout (flee uncontrollably)
- This creates emergent tactics: suppress with one squad, flank with another

---

## 8. Deckbuilder Strategy

The fusion of deckbuilding (from tabletop games like Dominion) with roguelike progression (procedural generation, permadeath, run-based structure) created a new genre that Slay the Spire popularized in 2017-2019.

### 8.1 Core Mechanics

**The Deck as Probability Engine:**
A deck is a probability distribution. Each card has a chance of being drawn proportional to its share of the total deck. This means:
- Adding a card dilutes the deck (reduces the chance of drawing any specific card)
- Removing a card concentrates the deck (increases draw consistency)
- Deck thinning (removing weak cards) is as strategically important as adding strong ones

**Energy System:**
Most deckbuilder roguelikes use an energy-per-turn system:
- Draw a hand of cards each turn (typically 5)
- Spend energy to play cards (typically 3 energy per turn)
- Unplayed cards are discarded (usually)
- Energy management determines how efficiently players can deploy their cards

**Card Synergies:**
The strategic depth comes from card interactions:
- **Direct synergy**: Card A says "deal 2 damage for each card played this turn"; Card B says "play this card twice"
- **Indirect synergy**: Cards that draw more cards enable combo decks; cards that add block enable defensive decks
- **Anti-synergy**: Cards that conflict with each other dilute the deck's coherence

**At least one half of a synergy pair needs to work fine on its own.** This is a critical design principle -- if both cards are useless alone, the synergy is too binary (either you have both or you have nothing).

### 8.2 Slay the Spire Design Analysis

Slay the Spire is the definitive roguelike deckbuilder. Its design innovations:

**Metrics-Driven Balance:**
The developers gave a GDC talk titled "Slay the Spire: Metrics Driven Design and Balance" detailing their approach:
- Gameplay metrics were reported from the client to determine card balance
- Cards that were never picked when offered were too weak
- Cards that appeared too frequently in winning decks were too strong
- This data-driven approach allowed continuous balancing during a year of early access

**The Spire Structure:**
```
Act 1 → Act 2 → Act 3 → (Act 4 - bonus boss)
   |         |         |
   Floors: 16-17 each
   Each floor: combat / elite / shop / event / rest
```

**Character Design:**
Each character has a completely distinct card pool and playstyle:
- **Ironclad**: Strength scaling, self-damage/heal, exhaustion
- **Silent**: Poison, shivs (zero-cost attacks), discard synergies
- **Defect**: Orbs (lightning/frost/dark/plasma) that provide passive effects
- **Watcher**: Stance dancing (calm/wrath) -- wrath doubles damage dealt AND received

**Risk/Reward Architecture:**
- **Elite fights**: Harder enemies that drop relics (permanent passive bonuses). Risk dying for power.
- **Rest sites**: Heal OR upgrade a card (not both). Short-term survival vs. long-term power.
- **Events**: Random encounters with choices that can help or hurt. Many involve gambling HP for rewards.
- **Shops**: Buy cards, remove cards, buy relics, buy potions. Gold is scarce; every purchase is a trade-off.

**Why Slay the Spire Works:**
- "Every choice feels meaningful, and almost every run presents a moment where a single decision can completely change the outcome."
- The game "threads the needle almost perfectly" between skill and randomness
- Shops allow "targeted deck shaping," events offer "calculated gambles," and card removal ensures "decks don't spiral out of control"
- By April 2024, over 850 games on Steam were tagged as roguelike deck-builders, demonstrating the genre's explosive growth

### 8.3 Deckbuilder + Strategy Hybrid Patterns

The deckbuilder mechanic has been fused with many strategy subgenres:

| Fusion | Example | How It Works |
|---|---|---|
| Deckbuilder + Tactics | Fights in Tight Spaces | Cards control movement and attacks on a tactical grid |
| Deckbuilder + Tower Defense | Arcanium | Cards summon towers and spells |
| Deckbuilder + Roguelike RPG | Monster Train | Multi-floor tower defense with deck mechanics |
| Deckbuilder + City Builder | Stacklands | Cards represent resources, buildings, and villagers |
| Deckbuilder + Auto-battler | Storybook Brawl | Draft cards that fight automatically |
| Deckbuilder + Grand Strategy | For the King | Cards augment overworld exploration and combat |

**Design Considerations for Hybrids:**
- The deck mechanic adds randomness and adaptability to any system it touches
- Key question: does the card draw create interesting decisions, or just frustrating randomness?
- Deck size management is critical: too many cards = inconsistent draws; too few = repetitive turns
- Card removal must be accessible but not free -- it should cost something (gold, HP, time)

---

## 9. AI for Strategy Games

Designing AI opponents for strategy games is one of the hardest problems in game development. The AI must appear intelligent, provide appropriate challenge, and play by the same rules as the player -- or convincingly appear to.

### 9.1 The Cheating AI Problem

Most strategy game AI "cheats" at higher difficulty levels by receiving resource bonuses, vision advantages, or stat boosts rather than playing smarter.

**Why AI Cheats:**
- True strategic planning requires understanding long-term consequences of thousands of possible actions
- The game tree in strategy games is orders of magnitude larger than chess
- Building AI that can optimally manage economy, military, diplomacy, and expansion simultaneously is computationally prohibitive
- Writing heuristics for every possible game state is impractical for complex systems

**Civilization's Approach:**
Civilization is "notorious for giving the AI advantages to let them keep up with better players instead of just playing the game better." At Deity difficulty in Civilization VI, the AI starts with:
- 2 extra warriors, 1 extra settler
- +80% production, +80% gold, +80% science, +80% culture, +80% faith
- 32 bonus combat strength
The AI doesn't play differently -- it just has more stuff.

**Player Perception:**
Players generally tolerate invisible bonuses (extra resources, faster production) but resent visible cheating (seeing through fog of war, units appearing from nowhere). The design guideline: if the player can detect the cheat, it feels unfair.

### 9.2 Difficulty Without Cheating

**Behavioral Difficulty Scaling:**
Instead of giving AI more resources, change how it uses them:
- Easy: AI makes random decisions with occasional good choices
- Medium: AI follows basic strategic principles (build economy before military, counter player composition)
- Hard: AI exploits terrain, timing windows, and player weaknesses
- Expert: AI coordinates multi-front attacks, manages economy optimally, adapts to player strategies

**Adaptive Difficulty (Dynamic Game Difficulty Balancing):**
"Hybrid systems are now the industry standard, combining rule-based logic for safety, balance, and pacing with adaptive layers that personalize the experience." This means:
- Core gameplay rules stay fixed (AI never breaks the rules)
- An adaptive layer adjusts AI aggression, economy efficiency, and decision quality based on player performance
- The system monitors win rates, resource differentials, and army sizes to tune difficulty in real-time

**Rubber Banding:**
Rubber banding "shifts AI play style according to how well the player is doing." This can work well in racing games but feels manipulative in strategy games where player agency is the core value. Better alternative: natural diminishing returns (larger empires face corruption, overextension, and revolt).

### 9.3 AI Architecture for Strategy Games

**Rule-Based Systems:**
- If-then rules for common situations: "If enemy attacks, build defenders. If economy is weak, build workers."
- Easy to implement and debug. Predictable but can feel robotic.
- Best for early/medium difficulty levels.

**Utility AI:**
- Score every possible action based on multiple weighted factors
- "Build barracks" might score: military_need * 0.4 + resource_availability * 0.3 + threat_level * 0.3
- More flexible than rules, harder to debug
- Best for mid/high difficulty where nuanced decisions matter

**Finite State Machines (FSM):**
- AI operates in states (Expanding, Defending, Attacking, Teching) and transitions between them based on conditions
- Simple to reason about; each state has clear behaviors
- Can feel predictable if players learn the transition triggers

**Goal-Oriented Action Planning (GOAP):**
- AI sets goals ("conquer enemy capital") and plans action sequences to achieve them
- More dynamic than FSM; can adapt to unexpected situations
- Computationally expensive; may produce unusual action sequences

**Monte Carlo Tree Search (MCTS):**
- Samples random game outcomes from current state to evaluate moves
- Proven effective in board games (AlphaGo); computationally challenging for complex strategy games
- Best applied to specific sub-problems (combat resolution) rather than full game planning

**Machine Learning/Neural Networks:**
- AlphaStar (StarCraft II AI by DeepMind) achieved Grandmaster-level play using deep reinforcement learning
- Requires enormous training data and compute
- Not practical for most game studios but demonstrates what's theoretically possible
- OpenAI Five (Dota 2) similarly demonstrated superhuman performance in a real-time strategy context

### 9.4 Diplomatic AI

The weakest area of strategy game AI is diplomacy. Effective diplomatic AI must:
- Recognize when it's losing and form coalitions against the leader
- Honor agreements (or break them strategically, not randomly)
- Respond to player behavior patterns (aggressive player = defensive posture)
- Avoid suicidal decisions (declaring war on a much stronger neighbor)
- Coordinate military actions with allies

"The reason many 4X AIs struggle in the late game is because they don't recognize a snowballing player correctly and use diplomacy in a sensible manner to combat that." Teaching AI to form anti-leader coalitions naturally makes the late game dramatically more interesting.

---

## 10. Tech Tree Design

Technology trees are a core progression system in strategy games, providing structured advancement paths that create strategic choices and long-term planning.

### 10.1 Historical Origins

The board game Civilization by Francis Tresham (1980) is typically credited with introducing the technology tree concept. Sid Meier's Civilization (1991) popularized it in computer strategy games. Since then, tech trees have become a near-universal feature of strategy games.

### 10.2 Structure and Topology

**Tree Structures:**

| Structure | Description | Example |
|---|---|---|
| **Linear chain** | A → B → C → D | Simple progression; no choices |
| **Branching tree** | A splits to B or C; each has sub-trees | Classic Civilization model |
| **Web/graph** | Technologies have multiple prerequisites and enable multiple paths | Stellaris, Endless Space |
| **Deck/random** | Available techs are randomized from a pool | Stellaris (partially) |
| **Era-gated** | Technologies grouped by era; complete prerequisites to advance | Civilization VI |

**Key Design Variables:**
- **Depth**: How many technologies total? Too few = shallow; too many = overwhelming
- **Width**: How many choices at each tier? More width = more strategic diversity
- **Prerequisites**: How many techs must you research before unlocking the next? More prerequisites = more commitment
- **Exclusivity**: Can you eventually research everything, or must you choose? Exclusive choices create replayability.
- **Research speed**: Fixed time? Proportional to investment? Affected by population/infrastructure?

### 10.3 Design Principles

**Meaningful Choices:**
"Strategic dilemmas arise from structures where players must decide between pursuing different paths -- such as naval dominance versus land-based forces -- where each path may lock out the other due to shared prerequisites or resource constraints."

The best tech trees force choices that reflect strategic identity: are you a militarist, an economist, a scientist, a diplomat? Your tech path should reflect and reinforce your strategy.

**Information Architecture:**
Tech trees must be readable. Players need to:
- See what's available now
- See what's coming next
- Understand prerequisites
- Estimate time to completion
- Compare paths to make informed choices

**Pacing:**
Technologies should provide meaningful power spikes. The worst tech tree design is one where each tech provides a marginal +2% bonus. The best designs have transformative technologies that change how you play: unlocking gunpowder units, discovering flight, researching nuclear weapons.

### 10.4 Variants and Innovations

**Stellaris's Semi-Random Tech:**
Instead of a fixed tree, Stellaris presents 3 random technologies from a weighted pool. This prevents optimal "always research X first" strategies and forces adaptation. Players can still weight the pool (having a scientist with a specific trait increases chances of related techs appearing).

**Dawn of Man's Adaptive Tech:**
Dawn of Man uses an "adaptive tech tree" where technologies unlock based on player behavior rather than explicit research. If you fish frequently, fishing-related techs appear. This creates a naturalistic progression that mirrors real technological development.

**Asymmetric Tech Trees:**
Different factions having completely different tech trees (as in StarCraft's separate Terran/Protoss/Zerg tech paths) creates maximum replayability but is enormously expensive to balance.

**RTS Tech Trees via Buildings:**
"In most RTS games the technology tree consists of buildings which must be built in a specific sequence, which unlocks new technologies." The building IS the tech -- constructing a Barracks unlocks infantry, constructing a Factory unlocks vehicles. This ties tech progression to economic investment (buildings cost resources and take time).

---

## 11. Diplomatic Systems

Diplomacy in strategy games ranges from simple war/peace toggles to complex multi-dimensional relationship management systems.

### 11.1 Diplomatic Actions Taxonomy

**Basic Tier:**
- Declare war / Make peace
- Non-aggression pact
- Open borders (allow military access)
- Trade agreement (resources, gold, per-turn deals)
- Alliance (mutual defense pact)

**Intermediate Tier:**
- Embargo (block trade with a specific nation)
- Vassalization (subordinate relationship)
- Federation/union (shared foreign policy)
- Guarantee independence (promise to defend a third party)
- Casus belli system (justifications for war that affect diplomatic penalties)

**Advanced Tier:**
- Espionage (steal tech, foment rebellion, assassinate leaders)
- World Congress / UN (global voting on resolutions)
- Diplomatic currency (Civilization VI's diplomatic favor)
- Opinion system (accumulated positive/negative modifiers)
- Threat assessment (AI evaluates player's military relative to their own)

### 11.2 Diplomacy Design Patterns by Game

**Civilization VI:**
The Gathering Storm DLC added the World Congress and Diplomatic Favor currency. Players accumulate diplomatic favor through city-state suzerainty, government type, and diplomatic actions. Favor is spent to vote on resolutions that affect all players. A diplomatic victory requires accumulating diplomatic victory points through Congress votes.

**Crusader Kings III:**
Diplomacy is personal, not national. "Rather than negotiating trade agreements, players will be negotiating marriages and vassal contracts, trading favors for privileges, or, if skilled in intrigue, blackmailing their vassals and peers into submission." Every diplomatic action passes through the lens of individual characters and their relationships.

**Hearts of Iron IV:**
Military-focused diplomacy includes lend-lease agreements, expeditionary forces, intelligence agencies, and ideology-based factions. "Players can send expeditionary forces and establish lend-lease agreements, and those nations with civilian factories to spare can find intelligence agencies that recruit agents who are able to steal secrets and foment coups."

**Victoria 3:**
Economic diplomacy: trade agreements directly affect pop welfare and industrial output. Diplomatic plays allow nations to make demands backed by military threat, creating a structured crisis resolution system.

### 11.3 Design Challenges

**AI Diplomacy Believability:**
The hardest challenge is making AI diplomatic decisions feel rational:
- AI shouldn't declare war on an ally without good reason
- AI should form coalitions against dominant players
- AI should honor agreements unless strategically advantageous to break them
- AI should respond to player behavior patterns over time

**Player Exploitation:**
Players will exploit diplomatic systems:
- Trading resources to AI for gold, then declaring war to take the resources back
- Making and breaking alliances purely for short-term advantage
- Using AI allies as shields while building up military

Design solutions include diplomatic reputation (breaking agreements has lasting penalties), cooldown periods on diplomatic actions, and AI memory of past betrayals.

**Diplomatic Victory Criticism:**
Diplomatic victory conditions are often criticized as either:
- Too easy (accumulate currency → win without conflict)
- Too disconnected from gameplay (voting in a congress feels abstract)
- Too dependent on AI cooperation (AI votes unpredictably)

The best diplomatic victories require genuine diplomatic skill -- building and maintaining a coalition, managing complex relationships, and navigating competing interests.

---

## 12. Economic Simulation in Strategy

Economic systems in strategy games range from simple resource gathering to full market simulations with supply, demand, and price discovery.

### 12.1 Economic Complexity Spectrum

```
Simple ←——————————————————————————————→ Complex
Age of Empires   StarCraft   Civilization   Anno 1800   Victoria 3
(gather + spend)  (2 resources) (yields/trade) (supply chains) (pop-driven markets)
```

### 12.2 Victoria 3: The Benchmark

Victoria 3 represents the most sophisticated economic simulation in a strategy game.

**Pops (Population Units):**
- Every person in the game belongs to a pop with specific attributes: culture, religion, profession, wealth, political interests
- Pops work in buildings (factories, farms, mines) and consume goods based on their Standard of Living
- "All mines and factories built won't produce anything without people to work in them and also people to buy those products"
- Pop needs escalate with wealth: basic food → better food → luxury goods → services
- This creates a dynamic consumer economy where industrialization generates both supply and demand

**Market System:**
- "Each market has its own prices for goods based on the total number of buy and sell orders"
- Prices are determined by supply (sell orders from producers) and demand (buy orders from pops and buildings)
- If supply exceeds demand, prices fall. If demand exceeds supply, prices rise.
- Markets are national by default but can be connected through trade agreements
- Infrastructure limits how efficiently goods move within a market

**Production Chains:**
```
Iron Mines → Iron → Steel Mills → Steel → Arms Factories → Weapons
                                        → Construction → Buildings
Wheat Farms → Grain → Food Industry → Groceries → Pop consumption
```

Each step in the chain is a separate building with its own labor requirements, input costs, and output prices. The profitability of each link depends on the prices of inputs and outputs in the local market.

**Trade System:**
- Import/export decisions affect the entire economy
- "Importing another country's products could kickstart your economy but will enrich the exporting nation and create dependency"
- "Exporting consumer goods benefits factory owners but comes at the detriment of consuming pops"
- Tariffs generate government revenue but increase domestic prices
- Trade routes require convoys (a limited resource)

### 12.3 Offworld Trading Company: Pure Economic RTS

Offworld Trading Company by Mohawk Games (Soren Johnson, designer of Civilization IV) removes military units entirely. The only weapon is economic:
- "Hoarding resources until demand increases, dealing with the black market, underpricing to put competitors out of business"
- All resources have real-time prices determined by supply and demand
- Players can buy out competitors through stock market mechanics
- Sabotage replaces military combat (plant bombs, bribe workers, hack prices)

### 12.4 Economic Design Principles for Strategy Games

**Resource Scarcity Creates Decisions:**
If all resources are abundant, no economic decisions matter. Scarcity forces prioritization: Do I build military units or economic infrastructure? Do I invest in tech or expand territory?

**Multiple Resource Types Create Trade-offs:**
A single resource reduces to "have enough or don't." Multiple resources (food, production, gold, science, culture in Civilization) create multi-dimensional optimization problems.

**Inflation and Deflation:**
Games with infinite resource generation (mining that never depletes) face inflation: resources become meaningless over time. Solutions:
- Resource sinks (maintenance costs, unit upkeep)
- Depletion (mines run out)
- Escalating costs (each additional city costs more to maintain)
- Market dynamics (prices fall as supply increases)

**Visible vs. Invisible Economics:**
- Visible: Players see resource counts, production rates, trade values
- Invisible: Behind-the-scenes calculations (happiness penalties, corruption rates)
- Best practice: make the important numbers visible, hide the implementation details

### 12.5 Economic Simulation in Other Genres

**Anno Series (1800, 1404, 2070):**
Production chain management where raw materials flow through multi-step processing to create finished goods. "The efficacy of production chains, the volume of a source on any particular market, and relations with AI empires will all determine the cost of goods at a rate that constantly fluctuates."

**Factorio:**
The economy IS the game. "Players need to set up interlinked manufacturing processes and ensure that raw materials are provided to keep these processes running." Every resource flows through conveyor belts, inserters, and machines in player-designed production lines. The challenge is throughput optimization, not market competition.

**Prosperous Universe (MMO):**
"Every price is determined by supply and demand in a real-time market exchange that operates 24 hours a day, 365 days a year." Fully player-driven economy with no AI-generated supply or demand.

---

## 13. Balance Challenges Unique to Strategy

Strategy games face balancing challenges that don't exist (or are less severe) in other genres.

### 13.1 Asymmetric Faction Balance

**The Core Tension:**
"Great strategy games often embrace asymmetry, where different factions, units, or playstyles don't need to be identical; they just need to create situations where each has a real chance to win if played well."

StarCraft's three races (Terran, Protoss, Zerg) have completely different units, buildings, and mechanics:
- Terran: Flexible, defensive, mobile bases
- Protoss: Expensive, powerful individual units, shields
- Zerg: Cheap, fast, swarm tactics, organic buildings

"StarCraft 2 is praised for its meticulous balance while maintaining vast asymmetry between the factions, but this is only possible because of how formulaic its maps are." Asymmetric balance requires controlled variables -- if maps vary too wildly, some factions will be inherently advantaged on certain maps.

**Balance Methods:**
- **Statistical analysis**: Track win rates across thousands of games, segmented by skill level and matchup
- **Professional play observation**: Watch how top players exploit imbalances
- **Community feedback**: Forums and social media surface perceived imbalances (which may or may not be real)
- **Regular patches**: Frequent small adjustments rather than infrequent large ones
- **Map pool control**: Rotate maps to prevent faction-favoring map dominance

### 13.2 Counter Systems

**Intransitive Mechanics (Rock-Paper-Scissors):**
"A really good way to design a balanced set of units in a strategy game is to use intransitive mechanics, which consist of having a confrontation between three types of entities that counteract each other."

| Counter Type | Description | Pros | Cons |
|---|---|---|---|
| **Hard counter** | Unit A always beats Unit B | Clear, easy to learn | Can feel deterministic |
| **Soft counter** | Unit A has advantage over Unit B but can lose | More nuanced | Harder to communicate |
| **Situational counter** | Unit A beats Unit B in terrain X but loses in terrain Y | Context-dependent | Complex, may be opaque |

"A hard counter system tends to be the easiest way to balance a game, but if done poorly, it can make the game feel uninspired." The best counter systems have soft edges: infantry beats cavalry in forests, but cavalry dominates infantry in open fields. The counter isn't absolute; it depends on player decisions.

### 13.3 Snowballing and Comeback Mechanics

**The Snowball Problem:**
"Uncontrollable snowballing in RTS games is not fun, as nobody enjoys being set back by a small margin and being destined to gradually lose." Positive feedback loops ("winner-takes-more") are the primary cause:
- More territory → more resources → bigger army → more territory
- More kills → more XP → stronger units → more kills
- More cities → more science → better tech → easier to conquer cities

**Anti-Snowball Design Patterns:**

| Pattern | Mechanism | Example |
|---|---|---|
| **Diminishing returns** | Each additional unit of something is worth less | Army upkeep costs in Total War |
| **Overextension penalties** | Expanding too fast creates vulnerabilities | War exhaustion in EU4 |
| **Rubber banding** | Behind players get hidden bonuses | AI resource bonuses in Civilization |
| **Catch-up mechanisms** | Behind players can research faster or build cheaper | Tech diffusion in EU4 |
| **Crisis events** | Late-game threats that hit the leader hardest | Endgame crises in Stellaris |
| **Diplomatic coalitions** | AI allies against the leader | Coalition wars in EU4 |
| **Non-linear power curves** | Double the army ≠ double the combat power | Supply limits, terrain advantages |

"The inherent anti-snowball mechanics mostly stem from diminishing returns on the effectiveness of advantages such as army sizes and economy."

### 13.4 Early Game vs. Late Game Balance

"From Civilization to Stellaris, strategy games struggle against player power" in the late game:

**The Pacing Paradox:**
- Early game: Every decision matters. Resources are scarce. Opponents are threatening. Exploration is exciting.
- Late game: Decisions feel routine. Resources are abundant. Opponents are weak. The map is revealed.

**Why Late Games Fail:**
- **Decision fatigue**: More units, cities, and systems to manage
- **Victory inevitability**: The outcome is clear before the game formally ends
- **AI collapse**: AI can't manage complex late-game situations effectively
- **Reduced stakes**: With a dominant position, individual decisions matter less

**Design Solutions:**
- **Endgame crises** (Stellaris): Massive threats that challenge even dominant players
- **Turn limits** (Civilization): Force resolution before snowball becomes total
- **Accelerating tempo** (Into the Breach): Later stages are harder, not easier
- **Automation** (Civilization VI): Automate routine decisions to reduce tedium
- **New systems** (Victoria 3): Late-game mechanics that weren't present early (great wars, diplomatic plays)

### 13.5 Map Balance

**Symmetric vs. Asymmetric Maps:**
- **Symmetric** (StarCraft competitive maps): Both players have identical starting positions. Eliminates map advantage. Required for competitive play.
- **Asymmetric** (Civilization): Random map generation creates unequal starts. More interesting but potentially unfair.
- **Semi-symmetric** (Age of Empires): Key resources are mirrored but terrain varies. Compromise approach.

**Map Generation for Balance:**
- Ensure all players have access to minimum resource quantities
- Prevent "island starts" that isolate players from interaction
- Balance chokepoints and open terrain
- Place expansion opportunities at roughly equal distances from all starting positions

### 13.6 Speed and Tempo

**Game Length Balance:**
- Too short: Not enough time for strategy to develop. Feels like a skirmish.
- Too long: Decision fatigue, pacing problems, player burnout.
- Sweet spots vary by subgenre:
  - RTS match: 15-30 minutes
  - Auto-battler: 30-40 minutes
  - 4X game: 4-8 hours (one of the genre's challenges)
  - Grand strategy campaign: 20-100+ hours (this IS the game)

**Tempo Control Mechanisms:**
- Game speed settings (1x, 2x, 3x in RTS/grand strategy)
- Turn timers (in multiplayer TBS)
- Victory point thresholds (end game when someone reaches X points)
- Escalation mechanics (tech progress makes everything faster/more powerful over time)

---

## 14. Cross-Cutting Design Patterns

### 14.1 Information Management

Strategy games are fundamentally about information management. The designer controls what the player knows, when they know it, and how it's presented.

**Information Architecture Hierarchy:**

| Layer | What Player Sees | Design Purpose |
|---|---|---|
| **Perfect information** | Everything visible (chess) | Pure strategic skill |
| **Partial information** | Fog of war, hidden cards | Scouting/intelligence value |
| **Asymmetric information** | Each player sees different things | Deception and bluffing |
| **Unknown information** | Random events, hidden enemy stats | Uncertainty and adaptation |

**UI Design for Strategy:**
- Show the most important information always (resources, unit health)
- Provide intermediate info on hover/click (building details, unit stats)
- Make deep data accessible through menus (economic reports, diplomatic status)
- Follow Shneiderman's mantra: overview first, zoom and filter, then details on demand
- Progressive disclosure prevents overwhelming new players while satisfying veterans

### 14.2 Strategic Depth vs. Complexity

**Depth**: Number of meaningful decisions the player faces
**Complexity**: Number of rules and systems the player must learn

The ideal strategy game maximizes depth while minimizing complexity. Go achieves enormous depth with simple rules. Many grand strategy games achieve moderate depth with enormous complexity.

**Depth-to-Complexity Ratio:**

| Game | Depth | Complexity | Ratio |
|---|---|---|---|
| **Chess** | Very high | Low | Excellent |
| **Into the Breach** | High | Low | Excellent |
| **Slay the Spire** | High | Medium | Very good |
| **StarCraft** | Very high | High | Good |
| **Civilization** | High | High | Good |
| **Victoria 3** | Very high | Very high | Moderate |
| **Dwarf Fortress** | Extreme | Extreme | Low (intentionally) |

### 14.3 Feedback Loops

**Positive Feedback (Snowball):**
Winner gets more resources → wins more. Creates decisive outcomes but can feel unfair.

**Negative Feedback (Rubber Band):**
Behind player gets advantages. Keeps games close but can feel artificial.

**Mixed Feedback (Best Practice):**
Most successful strategy games use both:
- Positive feedback in the short term (winning a battle gives you territory)
- Negative feedback in the long term (larger empires face overextension)
- This creates a rhythm of expansion and consolidation

### 14.4 Player Agency Spectrum

```
Full Agency ←———————————————————→ Full Automation
Manual unit AI    Turn-based    Auto-battler    Idle game
(StarCraft)      (Civilization) (TFT)          (Cookie Clicker)
```

The sweet spot depends on the target audience:
- Competitive players want maximum agency (StarCraft)
- Strategic thinkers want high-level decisions without micro (Civilization)
- Casual players want occasional meaningful choices (auto-battlers)

### 14.5 Replayability Architecture

Strategy games must support hundreds of hours of play. Replayability comes from:

- **Procedural generation**: Random maps, events, and encounters
- **Asymmetric factions**: Different civilizations/races play differently
- **Multiple victory conditions**: Encourage different strategic approaches per game
- **Difficulty scaling**: Easy through impossible provides progression
- **Modding support**: Community content extends lifespan
- **Competitive multiplayer**: Human opponents provide infinite challenge variety
- **Roguelike elements**: Permadeath + procedural generation in Slay the Spire, FTL, Into the Breach
- **Meta-progression**: Unlock new content through play (new characters, modes, challenges)

### 14.6 The "Fun" Factor in Strategy

Strategy games face a unique challenge: the most strategically optimal play is often the least fun. Turtling, min-maxing, and playing defensively tends to win but feels boring. Good design makes aggressive, creative, and risky play viable:

- **Timing attacks**: Rewarding players for attacking at the right moment, not just after building the biggest army
- **Map objectives**: Neutral objectives (king of the hill, resource nodes) force engagement
- **Army upkeep**: Large standing armies drain the economy, incentivizing smaller, more active forces
- **Veterancy systems**: Units that fight gain experience, rewarding aggression
- **Vision bonuses**: Aggressive positioning provides scouting information

---

## 15. Sources

### RTS Design
- [RTS Game Design (Fundamentals, Mechanics, Template) - Game Design Skills](https://gamedesignskills.com/game-design/real-time-strategy/)
- [RTS Game Design Part 1 - Medium](https://medium.com/@jeremie.stamand/rts-game-design-part-1-903f4057e281)
- [RTS Fog of War - jdxdev](https://www.jdxdev.com/blog/2022/06/08/rts-fog-of-war/)
- [RTS Design Thought: Control of Economic Processes - Wayward Strategy](https://waywardstrategy.com/2015/11/23/rts-design-thought-control-of-economic-processes/)
- [Fog-of-War Implementation Guide](https://didacromero.github.io/Fog-of-War/)
- [Real-time strategy game - Wikipedia](https://en.wikipedia.org/wiki/Real-time_strategy)
- [Micromanagement (gameplay) - Wikipedia](https://en.wikipedia.org/wiki/Micromanagement_(gameplay))
- [Macro, Micro, and APM: StarCraft Terminology 101](https://www.e-sportsbetting.org/blog/macro-micro-and-apm-starcraft-terminology-101/)

### Turn-Based Strategy
- [Action Points in Turn-Based Strategy Games - GameDev.net](https://www.gamedev.net/forums/topic/659419-action-points-in-turn-based-strategy-games/)
- [Turn-Based Action Economy - GameDev.net](https://gamedev.net/forums/topic/640883-turn-based-action-economy/5047146/)
- [Turns and Initiative - GameDev.net](https://gamedev.net/forums/topic/500781-turns-and-initiative/)
- [Initiative - RPG Museum](https://rpgmuseum.fandom.com/wiki/Initiative)
- [Grid-Based Strategy Games Ranked - GameRant](https://gamerant.com/best-grid-based-strategy-games-ranked/)

### 4X Design
- [4X - Wikipedia](https://en.wikipedia.org/wiki/4X)
- [Civilization (series) - Wikipedia](https://en.wikipedia.org/wiki/Civilization_(series))
- [4X | Civilization Wiki](https://civilization.fandom.com/wiki/4X)
- [eXplore, eXpand, eXploit, eXterminate: Affective Writing in Civilization V - Game Studies](https://gamestudies.org/1602/articles/ford)
- [Civilization IV - Wikipedia](https://en.wikipedia.org/wiki/Civilization_IV)

### Grand Strategy
- [Collections: Teaching Paradox, Europa Universalis IV - A Collection of Unmitigated Pedantry](https://acoup.blog/2021/04/30/collections-teaching-paradox-europa-univeralis-iv-part-i-state-of-play/)
- [The History and Future of Paradox Grand Strategy - SpaceSector](https://www.spacesector.com/blog/2014/02/the-history-and-future-of-paradox-grand-strategy/)
- [Europa Universalis 5 Review - Absolute Geeks](https://www.absolutegeeks.com/article/gaming-top/europa-universalis-5-review-the-pinnacle-of-paradoxs-grand-strategy-legacy/)
- [Europa Universalis IV - Wikipedia](https://en.wikipedia.org/wiki/Europa_Universalis_IV)
- [Emergent Stories in Crusader Kings II - GDC Vault](https://gdcvault.com/play/1020774/Emergent-Stories-in-Crusader-Kings)
- [What Makes a Successful Emergent Narrative: The Case of Crusader Kings II - ResearchGate](https://www.researchgate.net/publication/300137968_What_Makes_a_Successful_Emergent_Narrative_The_Case_of_Crusader_Kings_II)
- [Crusader Kings III - Wikipedia](https://en.wikipedia.org/wiki/Crusader_Kings_III)

### Auto-Battlers
- [Game Design Analysis: Teamfight Tactics - Medium](https://medium.com/@ZiberBugs/game-design-analysis-teamfight-tactics-bc6eb5aafeff)
- [Mechanics and Dynamics of TFT - The Mechanics of Magic](https://mechanicsofmagic.com/2024/04/09/mechanics-and-dynamics-of-teamfight-tactics-tft/)
- [Teamfight Tactics Review - The Mechanics of Magic](https://mechanicsofmagic.com/2024/06/13/teamfight-tactics-review/)
- [TFT Beginner Guide (2026) - Boosteria](https://boosteria.org/guides/little-league-review-of-the-teamfight-tactics)
- [Auto battler - Grokipedia](https://grokipedia.com/page/Auto_battler)
- [GDC 2020: Three Design Lessons from TFT - Pocket Tactics](https://www.pockettactics.com/teamfight-tactics-design)
- [Teamfight Tactics - Wikipedia](https://en.wikipedia.org/wiki/Teamfight_Tactics)

### Tower Defense
- [Optimizing Tower Defense for Focus and Thinking - Defender's Quest (Gamedeveloper)](https://www.gamedeveloper.com/design/optimizing-tower-defense-for-focus-and-thinking---defender-s-quest)
- [Tower Defense Game Rules Part 1 - Gamedeveloper](https://www.gamedeveloper.com/design/tower-defense-game-rules-part-1-)
- [Engineering the Next Generation of Tower Defense Games - Game-Ace](https://game-ace.com/blog/engineering-of-tower-defense-games/)
- [Tower defense - Wikipedia](https://en.wikipedia.org/wiki/Tower_defense)
- [A NEAT Approach to Wave Generation in Tower Defense Games (PDF)](https://www.open-access.bcu.ac.uk/13568/1/A_NEAT_Approach_to_Wave_Generation_in_Tower_Defense_Games___IMET.pdf)
- [Demystifying Tower Defence Game Architecture - Medium](https://softwarefaster.medium.com/demystifying-tower-defence-game-architecture-a-practical-guide-65d10e48de4a)

### Real-Time Tactics
- [Into the Breach - Wikipedia](https://en.wikipedia.org/wiki/Into_the_Breach)
- [Analyzing the Design of Into the Breach - Adventurer Rules](http://ww38.adventurerules.blog/2019/02/15/analyzing-the-design-of-into-the-breach-or-why-cant-i-stop-playing-this-game/)
- [Into the Breach Game Review - PunoGames](https://www.punogames.com/blog/into-the-breach-game-review/)
- [Narrative Design: Tactical Breach Wizards vs. Into the Breach - Gamedeveloper](https://www.gamedeveloper.com/design/let-s-compare-and-contrast-the-narrative-design-of-tactical-breach-wizards-and-into-the-breach)

### Deckbuilder Strategy
- [Roguelike deck-building game - Wikipedia](https://en.wikipedia.org/wiki/Roguelike_deck-building_game)
- [Slay the Spire - Wikipedia](https://en.wikipedia.org/wiki/Slay_the_Spire)
- [Game Design Tips: Reverse Engineering Slay the Spire's Decisions - Cloudfall Studios](https://www.cloudfallstudios.com/blog/2020/11/2/game-design-tips-reverse-engineering-slay-the-spires-decisions)
- [Slay the Spire: Metrics Driven Design and Balance - GDC Vault](https://www.gdcvault.com/play/1025731/-Slay-the-Spire-Metrics)
- [Slay the Spire: Deck-Building Mechanics, Strategy & Replayability - Lifeless Game](https://lifelessgame.com/slay-the-spire-deckbuilding-mechanics-strategy-elements-and-replayability/)
- [How Slay the Spire's Devs Use Data to Balance - Gamedeveloper](https://www.gamedeveloper.com/design/how-i-slay-the-spire-i-s-devs-use-data-to-balance-their-roguelike-deck-builder)
- [Why Slay the Spire Still Rules - VideoGamer](https://www.videogamer.com/features/why-slay-the-spire-still-rules-the-roguelike-deckbuilder-genre/)

### AI for Strategy Games
- [Ask a Game Dev: Why AI Cheats](https://askagamedev.tumblr.com/post/659876848692527104/why-in-some-many-games-does-the-ai-cheat-be-it)
- [Explaining Rubber-Banding AI in Game Design - Game Wisdom](https://game-wisdom.com/critical/rubber-banding-ai-game-design)
- [Adaptive AI in Games - HP Tech Takes](https://www.hp.com/us-en/shop/tech-takes/adaptive-ai-in-games-explained)
- [Dynamic Game Difficulty Balancing - Wikipedia](https://en.wikipedia.org/wiki/Dynamic_game_difficulty_balancing)
- [AI as a Game Opponent - Techplayon](https://www.techplayon.com/ai-as-a-game-opponent-challenging-players-in-new-ways/)
- [Dev Journal: The Challenge of Balancing an RTS - Stardock](https://www.stardock.com/games/article/487949/dev-journal-the-challenge-of-balancing-an-rts)

### Tech Tree Design
- [Technology tree - Wikipedia](https://en.wikipedia.org/wiki/Technology_tree)
- [Technology Trees: Freedom and Determinism in Historical Strategy Games - Game Studies](https://www.gamestudies.org/1201/articles/tuur_ghys)
- [Building a Better Tech Tree - Mechanics Are Easy](https://texarkana23.wordpress.com/2016/06/28/building-a-better-tech-tree/)
- [Game Design Deep Dive: Creating an Adaptive Tech Tree in Dawn of Man - Gamedeveloper](https://www.gamedeveloper.com/design/game-design-deep-dive-creating-an-adaptive-tech-tree-in-i-dawn-of-man-i-)
- [Innovative Tech Trees in Space Strategy Games - SpaceSector](https://www.spacesector.com/blog/2009/07/dynamic-and-specialized-technology-research-in-space-strategy-games/)
- [How to Create a Solid Technology Tree - GameDev Academy](https://gamedevacademy.org/technology-tree-unity-tutorial/)

### Diplomatic Systems
- [Grand Strategy Games: Best Negotiation Mechanics - GameRant](https://gamerant.com/grand-strategy-games-best-negotiation-mechanics/)
- [Mastering Diplomacy Systems - Chill Place Gaming](https://chillplacegaming.com/diplomacy-systems/)
- [Diplomacy (game) - Wikipedia](https://en.wikipedia.org/wiki/Diplomacy_(game))
- [Designing Player-Driven Political Systems in Online Worlds - Drahthaar](https://www.drahthaar.co.uk/designing-player-driven-political-systems-in-online-worlds/)
- [Digitising Diplomacy: Grand Strategy Video Games - ResearchGate (PDF)](https://www.researchgate.net/publication/353374538_Digitising_Diplomacy_Grand_Strategy_Video_Games_as_an_Introductory_Tool_for_Learning_Diplomacy_and_International_Relations)

### Economic Simulation
- [Deep Dive: Modeling the Global Economy in Victoria 3 - Gamedeveloper](https://www.gamedeveloper.com/design/deep-dive-modeling-the-global-economy-in-victoria-3)
- [Victoria 3: A Game of Pops - Medium](https://medium.com/@pabloGordilloSanchez/victoria-3-a-game-of-pops-eada5ea3a750)
- [Markets & Trade: Mastering Victoria 3's Economic System - Vicky3.guide](https://www.vicky3.guide/economy/markets-trade)
- [Games With Most Realistic Economies - GameRant](https://gamerant.com/games-most-realistic-economies/)
- [Grand Strategy Games: Best Economy Systems - GameRant](https://gamerant.com/grand-strategy-games-best-economy-systems/)
- [RTS Games With Economic Mechanics - GameRant](https://gamerant.com/real-time-strategy-games-with-economic-mechanics/)

### Balance and Game Design
- [Mastering the Art of Strategy Game Design - RetroStyle Games](https://retrostylegames.com/blog/mastering-the-art-of-strategy-game-design/)
- [Is RTS Balance Overrated? - Wayward Strategy](https://waywardstrategy.com/2021/07/21/is-rts-balance-overrated/)
- [Anti-Snowball Design - Wayward Strategy](https://waywardstrategy.com/2020/07/06/anti-snowball-design/)
- [RTS Balancing Research - Valdivia Dev](https://valdiviadev.github.io/RTS-balancing-research/)
- [Game Balance - Wikipedia](https://en.wikipedia.org/wiki/Game_balance)
- [Strategy Games Struggle Against Player Power - PCGamesN](https://www.pcgamesn.com/civilization-vi/strategy-game-endgame-design)
- [Thoughts on Asymmetry Part 2: Design Challenges - The Thoughtful Gamer](https://thethoughtfulgamer.com/2022/07/09/thoughts-on-asymmetry-part-2-design-challenges/)
