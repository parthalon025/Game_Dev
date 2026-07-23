# Multiplayer Map Design — Deep Research

**Date:** 2026-03-21
**Scope:** FPS (three-lane, arena), spawn points, sightlines, power positions, symmetry vs asymmetry, objective placement, map flow/rotation, choke points/flanking, verticality, battle royale, MOBA, fighting game stages, map testing methodology
**Confidence:** High — synthesized from 30+ sources across academic papers, developer blogs, design books, and industry postmortems

---

## Table of Contents

1. [FPS Map Design Fundamentals](#1-fps-map-design-fundamentals)
2. [Three-Lane Map Design](#2-three-lane-map-design)
3. [Arena FPS Map Design](#3-arena-fps-map-design)
4. [Spawn Point Design](#4-spawn-point-design)
5. [Sightline Management](#5-sightline-management)
6. [Cover Design](#6-cover-design)
7. [Power Positions and Map Control](#7-power-positions-and-map-control)
8. [Map Symmetry vs Asymmetry](#8-map-symmetry-vs-asymmetry)
9. [Objective Placement](#9-objective-placement)
10. [Map Flow and Rotation](#10-map-flow-and-rotation)
11. [Choke Points and Flanking](#11-choke-points-and-flanking)
12. [Verticality](#12-verticality)
13. [Battle Royale Map Design](#13-battle-royale-map-design)
14. [MOBA Map Design](#14-moba-map-design)
15. [Fighting Game Stage Design](#15-fighting-game-stage-design)
16. [Map Testing Methodology](#16-map-testing-methodology)
17. [Case Studies](#17-case-studies)
18. [Cross-Genre Design Principles](#18-cross-genre-design-principles)
19. [Sources](#19-sources)

---

## 1. FPS Map Design Fundamentals

### Core Philosophy

A multiplayer map is a system for generating "a series of interesting choices" (Sid Meier's foundational game design principle, applied spatially). The designer does not script encounters — they provide the tools and spatial grammar that enable players to create their own experiences through positioning, timing, and tactical decisions.

### What Makes a Good Multiplayer Space

A well-designed area satisfies four criteria (source: OnGameDesign):

1. **Has a focal point** — a visual or gameplay element that draws player attention (tall structure, unique terrain feature, pickup, objective)
2. **Supports 4-8 player combat** — enough space for meaningful engagements without overcrowding
3. **Contains terrain variety** — height differences, cover options, and movement choices
4. **Has at least 2-3 entrances/exits** — prevents trap scenarios and enables route variety for experienced players

### What to Avoid

According to the OnGameDesign series and Gamedeveloper.com guidelines:

- **Incredibly long unbroken sightlines** that reduce close combat and reward passive play
- **Extreme linearity** that limits player route choices
- **Unassailable positions** — any position that cannot be countered from at least one other angle
- **Secret areas that reward memorization over skill** — powerful hidden pickups accessible only to veterans create frustrating knowledge gaps
- **Useless space** — areas with no strategic purpose should either receive incentives (pickups, cover, shortcuts) or be blocked off
- **Dominant positions** — no single location should simultaneously offer the best cover, the best sightlines, resupply, AND limited exposure

### The Flow Diagram Process

Before building geometry, sketch a **bubble diagram** mapping major areas and their connections:

1. Draw circles for each major area/room
2. Draw arrows showing connections and directionality
3. Consider **global flow** (resource placement driving macro movement) and **local flow** (landmarks and advantages driving micro positioning)
4. Identify loops — good maps use overlapping circular loops rather than linear corridors
5. The **figure-8 flow** pattern is particularly effective: offers the benefits of circular flow plus a cross-cutting path that creates complex tactical possibilities

### Map Sizing Rule

Timothy Ryan's guideline: "The size of the map should be inversely proportional to the amount of occlusion." Open maps with long sightlines can be larger because players can locate opponents visually. Cluttered, obstacle-dense maps need smaller play areas because players rely on radar and audio to find opponents.

Source: [Gamedeveloper.com — Multiplayer Map Design Guidelines](https://www.gamedeveloper.com/design/multiplayer-map-game-design-guidelines)

---

## 2. Three-Lane Map Design

### Definition

Three-lane design refers to three primary routes connecting opposing team spawn areas, with connecting paths between them. It is the dominant layout paradigm in competitive team-based FPS games (Call of Duty, Counter-Strike, Valorant).

### Purpose

David Vonderhaar (Treyarch Studio Design Director) explains the rationale: "When you start a match, and you look out, you need to understand right away that the way to navigate the map is this way, this way, and this way. So there's never more than three decisions in your brain about how you move or where you check down, to where people can be."

### Lane Characteristics

Each lane should have a distinct identity and combat range bias:

- **Lane 1 (typically "Long")** — visible end-to-end, favoring rifles and snipers; longer engagement distances
- **Lane 2 (typically "Mid")** — more obstructions, corners, and smaller rooms; favoring close-range weapons and flanking attempts toward enemy spawn
- **Lane 3 (opposite flank)** — often similar range profile to Lane 1 but with different geometry and approach angles
- **Connecting paths** — secondary routes linking lanes, giving players options for strategic rotation without retreating to spawn

### Lane Asymmetry

Each lane must feel distinct. In Counter-Strike's de_dust2, the Terrorist side must choose between committing to A site (via Long or Short/Catwalk) or B site (via Tunnels). In League of Legends, top and bottom lanes differ in length and proximity to different objectives. This asymmetry creates meaningful decision points rather than three identical corridors.

### Counter-Strike's Signature Pattern

Popular Counter-Strike maps consistently use "3 big circular loops overlaid on each other, with a few smaller loops in between" (CritPoints analysis). This loop structure ensures:

- Multiple viable routes to every destination
- No single chokepoint can shut down all offensive options
- Defenders must commit resources to multiple positions
- Rotations between sites cost time, creating windows of vulnerability

### Connecting Paths

After establishing 2-3 main paths, add connecting paths that:

- Link main paths to each other without requiring retreat to spawn
- Enable mid-round strategy changes
- Do NOT pass through major chokepoints (that would defeat their purpose)
- Start simple — one connection between two main paths is often enough

Example: Dust2's Lower Tunnels connect Upper Tunnels to Mid, allowing terrorists to switch attack strategy mid-round.

### Critiques of Three-Lane Design

Critics argue that rigid three-lane maps can become formulaic and predictable. Modern designs (particularly Valorant and later Call of Duty entries) modify the formula with:

- Unique map mechanics (teleporters, destructible doors, zip lines)
- Three bomb sites instead of two (Haven)
- Non-standard attacker spawn positions (Fracture)
- Varying lane widths and intersection geometries

Sources: [OnGameDesign Part 1](https://www.ongamedesign.net/designing-fps-multiplayer-maps-part-1/), [CritPoints](https://critpoints.net/2018/02/18/good-fps-map-design/), [WorldOfLevelDesign](https://www.worldofleveldesign.com/categories/csgo-tutorials/csgo-how-to-design-gameplay-map-layouts.php)

---

## 3. Arena FPS Map Design

### Distinct Design Philosophy

Arena FPS maps (Quake, Unreal Tournament) differ fundamentally from tactical shooters. The design language centers on **item control** — weapons, armor, health, and powerups spawn on timers at fixed locations, and map control is defined by controlling access to these resources.

### Item Placement as Map Identity

The placement of each weapon and powerup defines the map's strategic character. Design principles include:

- **Risk-reward positioning** — powerful items placed in exposed or dangerous locations (e.g., Unreal Tournament's DM-Conveyer places the damage amplifier on a narrow walkway over molten metal with no cover)
- **Platform items** — elevated positions creating splash-damage vulnerability from below
- **Dead-end alcoves** — items placed in trap-prone positions where players are cornered
- **Visibility exposure** — items placed on long sightlines where rail/sniper weapons dominate

### Item Dependencies and Timing

The "pattern language" of arena FPS maps (adapted from Christopher Alexander's architectural theory) identifies critical relationships:

- **Shortest item connection** — the direct route between major items
- **Safest item connection** — paths minimizing vulnerability
- **Player/item delays** — timing mechanisms that create engagement windows (item respawn timers create cyclical map control patterns)
- **Control shifts** — map geometry that enables momentum transfer between in-control and out-of-control players

### Structural Requirements

A well-designed deathmatch map features:

- **Multiple overlapping floors/stories** — verticality is mandatory, not optional
- **No obvious dead ends** — every area must have at least 2 exits
- **Spawn points that are not visually marked** — prevents spawn camping
- **Flow above all else** — "a map will always fail if flow is bad"
- **Weapon distribution** that forces movement across the entire map rather than camping one area

### Dopamine Design

Effective arena maps enable rare but achievable high-skill moments — aerial rocket kills, mid-air rail shots, trick jump shortcuts — that maintain engagement through variable reward schedules. Maps should support "1) is new, 2) challenges us (but only just enough), 3) is unexpected" alongside reliable skill expression.

Sources: [Plus Forward — Language of Arena FPS](https://www.plusforward.net/post/21433/The-Language-of-Arena-FPS-Level-Design/), [80.lv — 8 Secrets of Great Maps](https://80.lv/articles/8-secrets-of-a-great-multiplayer-map)

---

## 4. Spawn Point Design

### Core Principles

Spawn point placement must satisfy two primary constraints:

1. **Safety** — spawn points should not be placed in positions where the spawning player is immediately vulnerable
2. **Uniformity** — spawn points should be distributed across the map, not clustered

### Academic Research

A 2019 IEEE Conference on Games paper ("Heuristics for Placing the Spawn Points in Multiplayer First Person Shooters") proposes combining design rules with **graph-based analysis of level topology** to create heuristics for spawn placement. The approach uses the map's connectivity graph to identify positions that satisfy safety and distribution constraints simultaneously.

### Team Spawn Design

For team-based games with fixed spawn areas:

- **Equal distance to objectives** — timing from spawn to chokepoints and objectives must be measured and balanced
- **Forward spawns** — in payload/assault modes, spawns move forward as objectives are captured to maintain pace (e.g., Overwatch's King's Row)
- **Spawn protection** — brief invulnerability or safe zones prevent instant death on respawn

### Free-For-All Spawn Design

For deathmatch modes:

- **Spawn volumes over fixed points** — randomizing position within a defined area prevents camping specific coordinates
- **Many spawn locations** — sufficient density prevents spawn stacking
- **No visual markers** — spawn points should not be identifiable to other players
- **Remove respawn audio/visual cues** — denying information about where enemies spawned
- **Distance-from-enemies weighting** — algorithms should prefer spawning players far from current opponents

### Anti-Spawn-Kill Measures

- **Multiple spawn points per area** — ensures even players controlling an area can't cover every spawn
- **Spawn randomization** — any deterministic algorithm can be reverse-engineered and exploited
- **Line-of-sight checking** — ensure no spawn point is visible from common camping positions
- **Mid-match spawn point activation** — additional spawners activate as the match progresses to spread players outward

### Spawn Timing in Competitive Shooters

Counter-Strike's semi-randomized spawn positions create round-to-round variation in timing to chokepoints. This subtle randomness prevents perfectly predictable pre-aim timing. Valorant's buy-phase barriers eliminate this variation, allowing defenders to pre-aim with exact timing — a deliberate design choice with competitive tradeoffs.

Sources: [IEEE — Spawn Heuristics (2019)](https://ieeexplore.ieee.org/document/8848121/), [Arena FPS — Spawn Protection](https://arenafps.com/spawn-protection-ut4/), [Hexiled Gaming — Spawn Control](https://hexiledgaming.com/spawn-control-dictate-the-pace-with-advanced-map-flow-tactics/)

---

## 5. Sightline Management

### Definition

A sightline is "an imaginary uninterrupted line that connects the player's camera position to an important part of the level within the player's field of view" (Level Design Book).

### The Information Balance

Sightline design requires balancing two failure modes:

- **Too many deep sightlines** → players are overwhelmed with information, can't prioritize threats
- **Too few shallow sightlines** → players are ignorant of their surroundings, can't plan movement

Most competitive multiplayer games aim for a mix of short and long sightlines within each map, with different areas specializing in different engagement ranges.

### Range-Based Combat Zones

Sightlines create implicit weapon zones:

- **Long sightlines** → sniper/rifle advantage (Dust2's Long A)
- **Medium sightlines** → balanced rifle combat
- **Short/broken sightlines** → SMG/shotgun advantage (tight corridors, rooms with corners)

A well-designed map offers all three types, giving players choice in how they engage.

### Valorant vs Counter-Strike Comparison

Valorant deliberately compressed sightlines compared to Counter-Strike:

| Metric | Valorant | Counter-Strike (Dust2) |
|--------|----------|----------------------|
| Max sight distance | ~2/3 of Dust2 | Full (longest) |
| Comparable to | CS Inferno | N/A |
| Choke widths | Standardized (one smoke covers) | Variable (2-3 smokes needed) |
| Angle density | Higher — more corners/boxes | Lower — cleaner angles |
| Bombsite size | ~5x larger | Standard |

This compression ensures agent abilities remain useful and reduces the dominance of pure mechanical aim at long range.

### Sightline Design Guidelines

- **"Slicing the pie"** — rotating around corners gradually reveals more sightlines. Corner geometry (sharp 90-degree vs rounded) controls how much information is revealed and how quickly
- **T-junctions** enable escape — players can break line of sight quickly by turning either direction
- **Rounded corners/curved hallways** reduce hiding spots and extend engagement duration
- **Cover is the primary tool for tuning sightlines** — adding or removing cover directly controls engagement distances
- **Multiple approach angles to landmarks** — the same objective or area should be viewable from different positions at different ranges

### Valorant's Clarity Principle

Riot keeps "the majority of map details above player height so that the angles and peeks are simple and clear." Gameplay clarity is always subordinate to aesthetics — players should fight enemies, not the layout.

Sources: [Level Design Book — Cover](https://book.leveldesignbook.com/process/combat/cover), [Level Design Book — Balance](https://book.leveldesignbook.com/process/combat/balance), [Amist — Valorant vs CS Design](https://amist.co/design-dive-how-valorant-map-design-differs-from-counter-strike/)

---

## 6. Cover Design

### Cover Types

The Level Design Book identifies three movement paradigms for cover:

| Type | Description | Example Games |
|------|-------------|---------------|
| **Cover as maneuver** | Brief repositioning; movement occurs *around* cover | Quake, arena shooters |
| **Cover as tactic** | Regular duck-and-cover; movement with cover slows combat | Call of Duty, Battlefield |
| **Cover as system** | Distinct mechanical state; movement *through* cover as default | Gears of War, Division |

### Cover Attributes

**Height:**
- **Half cover (waist-height, 1.0-1.25m)** — allows shooting over or jumping over; requires crouching to stay protected
- **Full cover (1.75m+)** — protects standing figures but limits defender visibility
- **Non-cover (0.5m or less)** — knee height, no meaningful protection

**Width:**
- Narrow cover leaves exposure; deep wide cover provides reliable protection
- Intentional exposure weakens NPC positions, increases danger, or encourages movement

**Solidity:**
- **Hard cover** — blocks both vision and projectiles (walls, terrain)
- **Soft cover** — obscures vision but not projectiles (foliage, shadows, grates)
- **Mechanic-dependent** — Counter-Strike's wallbang penetration transforms thin wooden walls from hard to soft cover, creating risk-reward dynamics around ammunition expenditure and position revelation

**Facing:**
- **Directional cover** — creates blind spots, enabling flanking and teammate support
- **Freestanding cover** — allows 360-degree play but forces defending multiple angles simultaneously

### Cover Density Guidelines

**General rule: low cover is better than tall cover for multiplayer.** Low cover:
- Increases firing position options
- Maintains player awareness of surrounding action
- Enables more tactical choices (peek, vault, maneuver)
- Keeps players engaged rather than detached behind walls

**PvE vs PvP density:**
- **PvE:** Err toward more cover — encourages creative problem-solving
- **PvP:** Err toward less cover — preserves situational readability and prevents maze-like confusion

### Player-Created Cover

Some games shift cover authorship to players:
- **Fortnite building** — players construct their own cover dynamically
- **Counter-Strike smokes** — utility-based temporary soft cover that blocks sightlines
- **Riot shields** — mobile cover that moves with the player

### Breakable and Moving Cover

- **Breakable cover** provides temporary protection with a ticking clock
- **Moving cover** (payload carts, trains) should move slowly or be very large for usability
- Both types create dynamic gameplay where positions degrade over time

Sources: [Level Design Book — Cover](https://book.leveldesignbook.com/process/combat/cover), [Level Design Book — Balance](https://book.leveldesignbook.com/process/combat/balance)

---

## 7. Power Positions and Map Control

### High Ground Advantage

Elevated positions provide compounding advantages:

1. **Expanded field of view** — see more of the map, spot enemies earlier, track movement across multiple lanes
2. **Improved firing angles** — shooting downward makes enemy torsos and heads present larger vertical profiles
3. **Partial cover** — elevation itself provides implicit cover (only head/shoulders exposed to enemies below)
4. **Funnel control** — high positions overlook predictable paths, enabling pre-aiming
5. **Psychological pressure** — players looking up feel exposed and defensive

### Balancing Power Positions

A position that offers everything is a dominant strategy — it breaks the map. Power positions must have tradeoffs:

- **High ground near walls** → splash damage vulnerability
- **Elevated sniping positions** → limited escape routes
- **Strong defensive positions** → limited resupply (don't place ammo/health next to the best cover)
- **Clear sightlines** → exposure from other angles

Timothy Ryan's rule: "Elevated positions shouldn't also feature ammunition supplies and broad firing arcs. Limit vantage point sightlines to specific map sections — avoid 'sniper's paradise' scenarios."

### Map Control as Territory

Map control measures proportional territory possession. Key concepts:

- **Territory** — areas a player/team can defend and benefit from (control doesn't require physical presence)
- **Chokepoints** — narrowed passages that defend territory boundaries
- **Resource denial** — controlling access to items, health, or positional advantage
- **Information advantage** — knowing where opponents are (or aren't) is itself a form of map control

### The Utility-Cost-Information Framework

Every map position can be evaluated on three axes:

| Variable | Question |
|----------|----------|
| **Utility** | How strategically valuable is this location? |
| **Cost** | What resources/time does accessing it require? |
| **Information** | How aware are players of its existence and implications? |

The ideal design avoids obvious dominant locations. Every area should have "situational usefulness" with contextual weaknesses and limited information that enables "entertaining mistakes."

### Smart Counterplay

To avoid high-ground dominance breaking competitive play, maps must provide:

- **Flanking routes** to bypass elevated positions
- **Utility options** (smokes, flashes, grenades) to deny vision advantage
- **Alternate angles** that expose the power position from unexpected directions
- **Time cost** — rotating to counter a power position should be viable but not free

Sources: [Level Design Book — Balance](https://book.leveldesignbook.com/process/combat/balance), [Gamedeveloper.com — Map Design Guidelines](https://www.gamedeveloper.com/design/multiplayer-map-game-design-guidelines), [OnGameDesign Part 1](https://www.ongamedesign.net/designing-fps-multiplayer-maps-part-1/)

---

## 8. Map Symmetry vs Asymmetry

### Types of Symmetry

| Type | Description | Example |
|------|-------------|---------|
| **Bilateral (Reflective)** | Duplicate one half, flip or rotate 180° | TF2's 2Fort, Halo's Midship |
| **Radial** | Sections rotated around a central point | Multi-team arenas |
| **Centralized** | Central objective area is symmetric, but approach routes differ | Varied, common in objective modes |
| **Translational** | Repeating patterns along an axis | Rare in practice |

### Symmetric Design

**Strengths:**
- Mathematically guaranteed fairness — identical starting conditions
- Easier to balance — any advantage/disadvantage applies equally
- Clearer for players to understand map layout

**Weaknesses:**
- Feels artificial and repetitive without sophisticated art direction
- Requires extensive visual differentiation to prevent "which side am I on?" confusion
- Less thematic/narrative interest
- Can create mirror-match staleness

**Best for:** Capture the Flag, symmetric objective modes, arena deathmatch

### Asymmetric Design

Asymmetric balance means the map isn't symmetrical visually but offers equivalent opportunities — e.g., one side has more cover while the other has elevation advantage.

**Strengths:**
- More visually interesting and thematically cohesive
- Forces diverse strategies per side
- Creates unique experiences per round when sides switch
- Supports attack/defend mode design naturally

**Weaknesses:**
- "This is really hard to get right and it's very time consuming" (Level Design Book)
- Requires extensive playtesting and iteration
- Harder to communicate fairness to players
- Win rate imbalances are common and require constant tuning

**Best for:** Attack/defend modes, round-based games with side-switching (Counter-Strike)

### Side-Switching as a Balance Mechanism

Maps don't need to be perfectly balanced per round if teams switch sides. Both teams experience identical advantages and disadvantages across a full match. This is analogous to baseball's Fenway Park — the Green Monster wall creates a defensive advantage, but both teams experience it equally.

Counter-Strike's competitive format (MR12/MR13) switches sides at halftime. Maps like Nuke have historically favored CT side (sometimes 11-4 half splits), but this is accepted because both teams play both sides.

### The Fairness vs Balance Distinction

Critical insight from the Level Design Book: **fairness reflects psychological perception; balance reflects mathematical equality.** A map can be mathematically balanced but feel unfair (confusing asymmetry), or mathematically imbalanced but feel fair (clear side-switching with understood advantages).

**Prioritize fairness over balance.** Target an average near-equal ~50% win rate across teams, but accept per-round imbalance when it serves the game's identity.

### When Imbalance is Intentional

D-Day assault maps intentionally feature massive imbalance favoring defenders — "it wouldn't fulfill the Omaha Beach fantasy unless you died 10 times in the spawn area." Frustration depends on expectation: if players accept asymmetry as thematic, amplified imbalance enhances immersion.

Sources: [Level Design Book — Balance](https://book.leveldesignbook.com/process/combat/balance), [Gamedeveloper.com — Visual Guide](https://www.gamedeveloper.com/design/the-visual-guide-to-multiplayer-level-design), [Sirlin.net — Balancing Multiplayer Games](https://www.sirlin.net/articles/balancing-multiplayer-games-part-1-definitions)

---

## 9. Objective Placement

### Visibility and Identification

Players should be able to identify and guess objective locations simply by analyzing map layout. Key principles:

- **Objectives (or related setting elements) should be visible from far away** — tall flag poles, rising smoke, aerial masts, distinctive structures
- **Clear visual distinction from surroundings** — objectives must stand out from general environment art
- **Iconic locations** — Overwatch's developers "highlight capture points by making them iconic locations, like the fire house and Grand Central Station in Midtown"

### Indoor vs Outdoor Objectives

- **Outdoor objectives** — can use tall visual landmarks to orient players from anywhere on the map
- **Indoor objectives** — more complex because players can't see through walls; solution is creating an "obvious link between the map layout and the objectives" (e.g., a map designed around three distinct areas contains one objective per area)

### Layout Strategies

**Defuse/Bomb maps (CS-style):**
- 2-3 bombsites positioned requiring commitment from attackers
- Each site has 1-2 entry chokepoints that defenders must control
- Attackers choose which site to target; defenders split resources
- Timing from both spawns to each site must be measured (knife-run timing tests)

**Capture the Flag:**
- Best served by symmetrical maps
- Flag carriers need escape routes but limited hiding spots
- Non-symmetrical CTF maps are extremely difficult to balance

**Control Points:**
- Central contested area (King of the Hill) or sequential capture (Assault)
- Sequential capture maps use "switchbacks" — choke-like features that encourage team fights and require coordinated pushes

**Payload/Escort:**
- Linear path with one-way progression
- Defenders must establish defensive positions ahead of the cart
- Extra half-lanes and back alleys help attackers break through static defenses

### Spawn Distance Balance

In team-based games, both teams must be spawned at equal travel time (not necessarily equal distance) from objectives and chokepoints. Measure by running knife-speed from spawn to each critical point and compare.

Sources: [Gamedeveloper.com — Multiplayer Level Design In-Depth Part 2](https://www.gamedeveloper.com/design/multiplayer-level-design-in-depth-part-2-the-rules-of-map-design), [OnGameDesign Part 2](https://www.ongamedesign.net/designing-fps-multiplayer-maps-part-2/), [Overwatch Dev Blog](https://overwatch.blizzard.com/en-us/news/23785339/uniting-gameplay-and-style-behind-overwatch-2-s-complex-map-design/)

---

## 10. Map Flow and Rotation

### Circulation Theory

The Level Design Book defines three design techniques for flow:

1. **Desire lines** — ideal paths through a single room or encounter space
2. **Critical path** — single-player pacing and progression
3. **Circulation** — multiplayer lanes across the entire map

Circulation refers to the "in-between" spaces connecting different areas — hallways, aisles, stairs. It encompasses both **diegetic circulation** (how fictional characters would navigate) and **formal circulation** (abstract movement function stripped of theme).

### Lane Systems

| System | Description | Example |
|--------|-------------|---------|
| **One-lane** | Single snake-like path concentrating all conflict | TF2 Badwater Basin (payload) |
| **Two-lane** | Fork-and-merge creating basic strategic choice | Less common in competitive play |
| **Three-lane** | Three bidirectional paths with intersections | CS Dust2, LoL Summoner's Rift |

Most competitive games use 1-3 lanes. More than three creates disorientation and dilutes engagement density.

### Circulation Hierarchy

Effective maps communicate lane priority through visual cues:

- **Wider passages feel like primary public circulation** — main routes
- **Narrower areas suggest secondary circulation** — flanking routes, shortcuts
- Context matters: a wide garage door might signal a dead end, making a narrower passage feel primary

### Rotating

Rotating (switching lanes mid-round) is a core mechanic in team-based competitive play. It requires:

- **Coordination** — teams must communicate rotation decisions
- **Time cost** — rotating takes time, creating vulnerability windows
- **Information** — knowing when to rotate requires reading opponent positions
- **Connector paths** — the physical routes that enable lane-switching

### Flow Patterns

- **Circle flow** — simplest interconnection; provides basic looping movement
- **Figure-8 flow** — circle benefits plus a cross-cutting path creating complex possibilities
- **Overlapping loops** — Counter-Strike's signature: 3 large loops with smaller loops between them
- **Dead ends are flow killers** — every area should have at least 2 exits in multiplayer

### Preventing Dead Zones

Areas with no traffic become "useless space." Solutions:
- Add a pickup, weapon spawn, or resource
- Create a shortcut that saves time for knowledgeable players
- Place cover that enables defensive positioning
- Block off the area entirely rather than leaving a purposeless void

Sources: [Level Design Book — Circulation](https://book.leveldesignbook.com/process/layout/flow/circulation), [Level Design Book — Flow](https://book.leveldesignbook.com/process/layout/flow), [OnGameDesign Part 1](https://www.ongamedesign.net/designing-fps-multiplayer-maps-part-1/)

---

## 11. Choke Points and Flanking

### Definition

A chokepoint is "a location within a level that is heavily contested by both teams and results in a large portion of player-versus-player interaction" (Gamedeveloper.com). Designers narrow map flow through architecture to single or double viewable entrances — hallways, doorways, tunnels, alleyways.

### The 6 Principles of Choke Point Design (WorldOfLevelDesign)

**Principle 1: Enhance and Facilitate Gameplay**
Chokepoints are battle zones where teams engage. Invest significant design time on these areas since players spend considerable time in them. Examples: Dust's Underpass, Aztec's Double Doors, Inferno's Banana.

**Principle 2: Strategic Placement**
Position chokepoints between the attacking team and the objective. Defenders must hold these zones to prevent attackers from reaching their target. The chokepoint IS the defensive position.

**Principle 3: Timing**
"You want both teams to arrive at the chokepoint almost at the same time." Methodology:
- Run knife-speed from each spawn to the chokepoint
- Record travel time in seconds
- The defending team should arrive slightly earlier (enough to set up, not enough to push)
- Adjust spawn locations or chokepoint position if timing is significantly off

**Principle 4: Number of Entrances**
Limit to 1-2 entry paths. Single entrance (Dust2 Upper Tunnels) simplifies defense. Two entrances provide attack options while remaining defensible — but both must be visible simultaneously from the defensive position. Multiple hidden entrances create undefendable positions.

**Principle 5: Supporting Multiple Playstyles**
Design for sniping (long sightlines), close-quarter combat (narrow corridors), and balanced mid-range fights (medium distances with partial cover). Nuke's Outside supports sniping; Hut and Squeaky support CQB.

**Principle 6: Dynamic Chokepoints**
In some game modes, chokepoints shift based on team strategy. If one team pushes aggressively, the chokepoint moves forward. If they play passively, it stays back. Design for both scenarios.

### Optimal Chokepoint Distribution

Recommended: **3-4 chokepoints across the map, one per lane.** Too many paths make defense impossible; too many chokepoints make choices meaningless.

Counter-Strike de_cache example distribution:
- A site: 2 chokepoints
- Mid: 1 large chokepoint
- B site: 1 large chokepoint

This forces CTs to make allocation decisions — they cannot defend all approaches simultaneously.

### Flanking Routes

Flanking is attacking from an unexpected angle, bypassing the primary chokepoint. Design principles:

- **If several chokepoints exist between the same areas, they become flanking routes** — players choose which to use or avoid
- **Connecting paths** link main routes, enabling mid-round strategy changes
- **Trick jumps and unorthodox routes** offer difficult, time-consuming flanking options. Balance: "the risk of failing the route with the reward"
- **Flanking routes should not bypass ALL chokepoints** — at least one defensive position should cover each approach

### The "Less is More" Principle

"Less is more in level design" regarding path count. Excessive pathways make objective defense impossible and reduce meaningful player choices. Every additional path dilutes the strategic weight of each decision.

Sources: [WorldOfLevelDesign — 6 Principles](https://www.worldofleveldesign.com/categories/csgo-tutorials/csgo-principles-choke-point-level-design.php), [Gamedeveloper.com — Analyzing Level Layouts](https://www.gamedeveloper.com/design/analyzing-level-layouts-to-improve-level-design-in-competitive-fps), [WorldOfLevelDesign — Layout Guide](https://www.worldofleveldesign.com/categories/csgo-tutorials/csgo-how-to-design-gameplay-map-layouts.php)

---

## 12. Verticality

### Why Verticality Matters

Verticality increases "gameplay per square meter" — the density of meaningful choices within a given footprint. Height variation:

- Increases player route options without expanding horizontal map size
- Creates natural power positions and vulnerabilities
- Enables visual landmarks for orientation
- Separates combat engagements vertically (fights above don't interfere with fights below)

### Floor Plane Model

Rather than managing numerous overlapping vertical layers, consolidate height into **three floor planes** — bottom, middle, and top — mirroring three-lane horizontal topology. Additional planes duplicate middle-layer dynamics without adding meaningful complexity.

### Height Variation Techniques

**Downward flow (gravity-assisted):**
- Most natural direction; one-way drops prevent backtracking
- Useful for funneling players into encounters
- Creates progression markers (going down = forward)

**Upward flow (gravity-opposed):**
| Method | Characteristics |
|--------|----------------|
| Stairs/ramps | Space-intensive, natural movement |
| Ladders | Compact but vulnerable during climb |
| Jump pads | Dynamic, predictable arcs (Quake 3's The Longest Yard) |
| Teleporters | Instant relocation, disorienting for novices |
| Elevators | Scripting-intensive, predictable timing |
| Trick jumps | High skill threshold, optional reward |

### Platform-Specific Design

**Console FPS (Halo, Call of Duty):**
- Analog stick turning makes rapid vertical aiming disadvantageous
- Levels rarely incorporate extreme height changes
- Shallow slopes preferred over steep height changes
- Players typically park vertical aim at head/chest height

**PC FPS (Counter-Strike, Quake):**
- Mouse input tolerates higher-frequency height variation
- However, CS players tune sensitivity very low for precision, so constant height changes frustrate aim
- Most competitive CS levels remain relatively flat
- Exceptions: boosting/stacking rewards team coordination

### Height and Effective Metrics

OnGameDesign found that **3-meter and 6-meter height increments** work well for FPS maps, allowing denser spaces that accommodate more players in smaller footprints. These increments create clear half-floor and full-floor elevation differences.

### Verticality as Power

Height advantage influences:
- Defensive effectiveness (elevated positions control more territory)
- Grenade/explosive radius effectiveness (throwing down is more effective)
- Field-of-view dominance (more information from height)
- Fall damage as a deterrent to abandoning high ground

### The Quake 3 Example: The Longest Yard

Designer Brandon James used numerous jump pads and teleporters creating predictable flight arcs. Players must dodge gunfire while airborne, creating a "vertical gauntlet" where the entire map functions as a multi-layered combat space. Elevated platforms serve as sniper positions, with jump pads creating predictable but dangerous transit routes between them.

Sources: [Level Design Book — Verticality](https://book.leveldesignbook.com/process/layout/flow/verticality), [OnGameDesign Part 1](https://www.ongamedesign.net/designing-fps-multiplayer-maps-part-1/), [OnGameDesign Part 2](https://www.ongamedesign.net/designing-fps-multiplayer-maps-part-2/)

---

## 13. Battle Royale Map Design

### Scale and Scope

Battle royale maps operate at fundamentally different scales than arena/tactical maps. PUBG's Erangel is 8x8 km — orders of magnitude larger than any traditional FPS map. This scale demands a different design philosophy: **designing context rather than traditional levels** (Brendan Greene, PUBG creator).

### The Island Paradigm

Most BR maps use island configurations:
- **Defined boundaries** — clear dimensional limits prevent endless expansion
- **Water barriers** — natural containment without artificial walls
- **Thematic cohesion** — isolated location justifies the last-person-standing premise

### POI (Point of Interest) Design

POIs are named locations with concentrated loot and distinctive architecture:

- **Distribution should be even** — all players need fair starting opportunities regardless of drop location
- **Each POI should have unique characteristics** — encourage exploration and create distinct micro-environments
- **Hot zones vs cold drops** — urban dense-loot areas attract early aggression; remote locations trade safety for fewer resources
- **POI variety** — mix of open fields, dense forests, urban settlements, industrial areas, and elevated terrain

### Loot Distribution

- **Tiered loot zones** — some areas contain better weapons/gear, creating risk-reward choices
- **Concentration vs dispersion** — avoid both completely uniform distribution (no incentive to move) and extreme concentration (everyone lands on one spot)
- **Vehicle distribution** — placed to enable rotation from remote drops, not clustered in high-traffic areas

### The Shrinking Circle

The defining BR mechanic: a decreasing play area forces convergence.

**Design considerations:**
- **Early circles are large** — reward wide rotations and exploration
- **Later circles are small** — force close-quarters combat and final confrontations
- **Circle behavior has patterns** — in Apex Legends, "zones often favor the same quadrant as they progress." Players learn to predict general direction
- **Circles tend to include POIs** — prioritizing named locations over open fields to keep gameplay dynamic
- **Red zones/bombing runs** — additional mechanics to dislodge stationary players in BR games

### Terrain Variety

"The world's overall density is designed to have different buildings or environmental characteristics to keep players engaged in the game before they get frustrated or bored, no matter which direction they choose to go" (PUBG developer insight).

Effective BR maps include:
- Rolling hills and open farmland (long-range engagements)
- Dense forests (stealth, ambush)
- Urban settlements (CQB, vertical combat)
- Industrial areas (indoor/outdoor transition)
- Elevated terrain (scouting, sniping)
- Water features (boats, alternative traversal)

### Pacing Mechanics

- **Early game** — landing hot vs landing safe; loot acquisition phase
- **Mid game** — rotation phase; circle movement; tactical positioning
- **Late game** — forced confrontation; diminishing space; final circles

Acoustic design is critical: engine sounds, weapon reverb, and audio attenuation reveal enemy locations and create information-gathering gameplay.

### Apex Legends Innovations

- **Unique traversal per map** — ziplines, jump pads, lifts create map-specific rotation feels
- **Lane-like rotation corridors** between POIs with cover and timing considerations
- **"Dead side" strategy** — rotating to the low-activity side of the zone provides safer positioning
- **Map reworks per season** — reworking key POIs and traversal refreshes the meta without requiring entirely new maps

Sources: [Gamedeveloper.com — PUBG Map Design](https://www.gamedeveloper.com/design/designing-the-giant-battle-royale-maps-of-i-playerunknown-s-battlegrounds-i-), [Apex Maps Guide](https://alegends.gg/maps/), [Apex Rotations Guide](https://alegends.gg/best-tips-for-map-rotations-in-apex-legends/)

---

## 14. MOBA Map Design

### The Canonical Layout: Summoner's Rift

League of Legends' Summoner's Rift defines the MOBA map archetype. Its design is a masterclass in emergent complexity from simple geometry.

### Three-Lane Structure

Three lanes (top, mid, bottom) connect opposing bases along the map's diagonal:

| Lane | Characteristics | Typical Roles |
|------|----------------|---------------|
| **Top** | Longer lane, isolated from early objectives | Bruisers, tanks (1v1) |
| **Mid** | Shortest lane, central positioning, roam access | Mages, assassins |
| **Bottom** | Proximity to Dragon, duo lane | ADC + Support |

Lane assignments arise organically from objective proximity and lane characteristics — top is far from Dragon (early objective), so it gets the solo laner; bottom is close to Dragon, so it gets the duo for faster objective control.

### The River

The river is the map's most strategic terrain feature:

- **Divides the map into two halves** — each half is "home territory" for one team
- **Quickest route to traverse the map** — frequent transit creates skirmish zones
- **Hosts major objectives** — Dragon and Baron/Rift Herald spawn in the river
- **Vision control battleground** — river bushes and vision wards control information flow

### Jungle Design

The jungle fills the space between lanes:

- **Neutral monster camps** at marked locations, varying in difficulty and reward
- **Buff camps** — Red (damage) and Blue (mana/CDR) buffs create early-game pressure to control
- **Epic monsters** — Dragon (stacking team buffs), Baron (massive team buff), Rift Herald (structure damage)
- **Pathing creates routes** — jungle corridors connect lanes, enabling ganks (surprise attacks from the jungle into a lane)

### Fog of War and Vision

Unlike FPS maps where sightlines are geometric, MOBA maps use fog of war as a map-wide mechanic:

- **Unseen areas are dark** — no information about enemy positions
- **Wards provide vision** — temporary or permanent vision nodes placed by players
- **Bushes block vision** — entering a bush makes you invisible to players outside it (unless they also have a unit in the bush)
- **Vision control IS map control** — the team with more vision has more information, enabling better decisions

### Map Width and Combat Design

"The width of the map, especially along the line of scrimmage or 'river', does a lot more than you might think, and is key to providing the combat spaces necessary while keeping the gameplay responsive yet tactical" (Fault developer blog).

### Tower/Turret Design

Towers serve multiple functions:
- **Safe zones** — attacking under enemy tower is dangerous (tower aggro)
- **Progression markers** — destroying towers opens map access
- **Information** — tower vision reveals nearby enemies
- **Gold objectives** — destroying towers grants team-wide gold

### Red vs Blue Side Asymmetry

Despite visual symmetry, Summoner's Rift has meaningful side differences:

- **Camera angle** — blue side (bottom-left) has a slight camera advantage
- **Jungle pathing** — mirror-image camps create different optimal clear paths
- **Dragon/Baron proximity** — top lane blue side is closer to Baron; bottom lane red side is closer to Dragon
- **Lane brush positioning** — brush placement relative to lane creates different gank angles per side

Riot actively works to minimize these asymmetries through seasonal map updates: "The goal is to make lanes more fair across sides."

Sources: [LoL Wiki — Summoner's Rift](https://leagueoflegends.fandom.com/wiki/Summoner's_Rift_(League_of_Legends)), [Esports.net — LoL Map Explained](https://www.esports.net/news/lol/league-of-legends-map-explained/), [Riot Dev Blog — Season 2024 Map Changes](https://www.leagueoflegends.com/en-us/news/dev/dev-season-2024-map-changes/), [PlayFault Dev Blog](https://www.playfault.com/news/dev-blog-entry-4)

---

## 15. Fighting Game Stage Design

### Fundamental Geometry

Fighting games operate in a fundamentally different spatial paradigm than FPS or MOBA maps:

- **Fixed-size arena** — typically a 2D plane with horizontal movement (walk, dash) and vertical movement (jump)
- **Bounded by walls** — stage boundaries create "corners" that are critical tactical elements
- **No navigation** — players don't choose paths through the environment; instead, spacing and positioning within a single arena defines the gameplay

### The Corner as Tactical Instrument

The corner (stage boundary) is the most important spatial feature in fighting game design:

- **Removes defensive options** — a cornered player cannot backdash or jump backward to create distance
- **Enables pressure** — rushdown characters and grapplers specifically seek to push opponents into the corner
- **Forces high-risk decisions** — cornered players must make reads (block high/low, tech throw, reversal) with fewer escape options
- **Amplifies mixups** — without the option to create distance, each offensive decision carries more weight

Corner pressure is so central that some fighting games have designed mechanics specifically around it.

### Wall Mechanics in Modern Fighting Games

**Guilty Gear -STRIVE- Wall Break:**
- Multiple corner hits cause the opponent to "stick" to the wall
- One more hit causes a Wall Break — transitioning both players to the center of a new stage section
- The attacking player receives a "Positive Bonus" (extra Tension meter gain)
- This mechanic prevents infinite corner pressure while rewarding aggressive play

**Tekken Wall System (Tekken 4 onward):**
- Some stages have walls; others have infinite stages or ring-outs
- Wall carry — combos that push the opponent toward and into walls extend damage
- Wall splat — hitting a wall causes a unique stun state enabling follow-up attacks
- Wall break — breaking through walls into new stage areas
- Stage selection is tactically meaningful — wall stages vs open stages favor different characters

**Dead or Alive Danger Zones:**
- Environmental hazards at stage edges deal extra damage when opponents are knocked into them
- Creates risk-reward positioning — fighting near the edge is dangerous but potentially rewarding

### Ring Out Mechanics

Some fighting games (Virtua Fighter, SoulCalibur, some Tekken stages) feature ring-outs:
- Knocking a character off the stage boundary is an instant round loss
- Creates unique positional gameplay — proximity to the edge becomes a resource
- Heavily favors characters with strong push/knockback moves

### Stage Size and Competitive Impact

Stage dimensions directly affect competitive viability:

- **Large stages** (Tekken 8's Coliseum of Fate) — players rarely reach walls; combos must work without wall carry; favors keepaway characters
- **Small stages** (Tekken 8's Sanctum before wall break) — wall carry is easy; corner pressure is constant; favors rushdown/grappler characters
- **Variable stages** — stages that change size (wall breaks opening new areas) create dynamic positional shifts mid-match

### Stage Bans in Competitive Play

The competitive community actively manages stage selection:

- **Super Smash Bros.** — extensive stage legality system; stages banned for hazards, blast zone inconsistencies, visual clutter, or giving unfair advantages to specific characters
- **Blast zone standardization** — SSBU made all Omega/Battlefield forms functionally identical (same blast zones, same platform shape) to prevent stage-specific advantages
- **Street Fighter** — Training Stage banned in tournaments because the grid background gave spacing information advantage
- **General principle:** "If tournaments are banning a stage because it's an eye sore, a bad layout, or causing slowdown, update the stage to resolve the problems"

### Platform Fighters (Smash Bros)

Platform fighters add unique stage design considerations:

- **Platforms** — elevated surfaces that create vertical positioning options and can be passed through from below
- **Blast zones** — the boundaries where characters are KO'd; differ in distance from stage center (larger = harder to KO)
- **Stage shape** — platform layout, wall presence (enables wall jumps for some characters), and underside geometry affect recovery
- **Neutral stages** — chosen freely in any game of a set (balanced, minimal hazards)
- **Counterpick stages** — available only after game 1; may give slight advantage to certain character types

Sources: [Street Fighter Wiki — Corner](https://streetfighter.fandom.com/wiki/Corner), [GameFAQs — Wall Break Discussion](https://gamefaqs.gamespot.com/boards/208-fighting-games/80128765), [SmashWiki — Stage Legality](https://www.ssbwiki.com/Stage_legality), [The Gamer — Tekken 8 Stages Ranked](https://www.thegamer.com/tekken-8-all-arenas-stages-best-ranked/)

---

## 16. Map Testing Methodology

### The Testing Pipeline

Map testing follows a structured progression from internal to external:

1. **Self-playtest** — daily testing by the designer; catches loading issues, dimension failures, basic functionality
2. **Critique sessions** — fellow developers with design experience; after each major phase (layout, blockout, scripting, art)
3. **Internal playtests** — development team plays the map; identifies obvious balance issues
4. **Closed playtests** — external player groups (clans, community members); provides fresh perspective
5. **Public playtests** — wider audience through alpha/beta; reveals "unknown unknowns"

### Preparation Protocol

Treat each playtest as an experiment:

- **Scope** — define duration and content boundaries
- **Focus** — identify critical questions (is B site retakable? Is mid too dangerous?)
- **Briefing** — prepare player instructions and content warnings
- **Data collection** — determine metrics and collection methods in advance
- **Documentation** — arrange recording or note-taking

### Observation Techniques

- Position yourself behind the playtester at a respectful distance
- Minimize interruptions unless the player is genuinely stuck
- **Blind playtests** — provide minimal guidance; watch unguided play to reveal natural navigation patterns
- Ask brief clarifying questions about behavior and reasoning
- "Players are often correct about the 'effect' of a design problem, but may not accurately identify the cause"

### Telemetry and Heatmaps

Quantitative data collection methods:

| Data Type | What It Reveals |
|-----------|----------------|
| **Movement heatmaps** | Top-down visualization of where players spend time; reveals dead zones and traffic patterns |
| **Kill heatmaps** | Where kills occur; identifies power positions and engagement zones |
| **Death heatmaps** | Where deaths occur; reveals dangerous areas and spawn issues |
| **Balance heatmaps** | Kills minus deaths per cell; positive = advantageous position, negative = death trap |
| **Weapon usage maps** | Which weapons are effective where; validates range-based zone design |
| **Win percentages** | Per-side, per-objective; overall map balance |
| **Play time per area** | Engagement duration; identifies pacing issues |

**Technical implementation:** Divide the map into a matrix of cells. At regular intervals, increment the relevant cell counter for each player's position. This creates movement density data without logging every position every frame.

### Heatmap Analysis for Map Balance

Splash Damage's Echo system represents advanced telemetry: "cloud-based technology can collect data from every single game played worldwide." This enables analysis across diverse player populations and skill levels.

Key analytical technique: **Subtracting Death Heatmap totals from Kill Heatmap totals creates a Balance Heatmap.** Areas with more kills than deaths are advantageous positions. Areas with more deaths than kills need design attention.

### Iteration Guidelines

- **Double or halve values on first pass** — small differences are imperceptible; make aggressive changes to generate usable data
- **Err toward increasing underutilized elements** — generates more data than nerfing popular elements
- **Playtest after each iteration** — not just at milestones
- **Pattern recognition over individual feedback** — look for repeated observations across multiple playtesters

### Valve's Weekly Cycle

Valve structures their entire development week around playtesting:

- **Monday** — establish playtest goals, assign tasks
- **Tuesday-Thursday** — implement changes
- **Friday** — playtest
- This creates accountability and continuous improvement through structured iteration

### The Wolfenstein Perception Example

Wolfenstein: Enemy Territory had two weapons with identical damage stats that felt unbalanced — the Thompson submachine gun sounded "bass-y," creating a false perception of superiority despite mechanical equivalence. The fix was reducing bass frequencies in the audio, not changing damage values. This demonstrates that **balance is perceptual, not just mathematical.**

### QA vs Playtesting

| Aspect | QA | Playtesting |
|--------|-----|-------------|
| **Focus** | Bugs, performance, stability | Fun, clarity, balance |
| **Data type** | Quantitative (metrics) | Qualitative (experience) + quantitative |
| **Question** | "Does it work?" | "Is it fun?" |
| **Personnel** | Specialized testers | Representative players |

Both are necessary; neither replaces the other.

Sources: [Level Design Book — Playtesting](https://book.leveldesignbook.com/process/blockout/playtesting), [Shape of Play — Heat Maps](https://shapeofplay.wordpress.com/2013/03/17/game-heat-maps/), [GameAnalytics — Balance and Flow Maps](https://www.gameanalytics.com/blog/balance-and-flow-maps), [Antidote — QA vs Playtesting](https://antidote.gg/qa-vs-playtesting/)

---

## 17. Case Studies

### Counter-Strike: Dust2

The most-played competitive FPS map in history. Key design elements:

- **Simple three-lane structure** — Long A, Mid/Catwalk, B Tunnels
- **Timing balance** — CTs reach defensive positions slightly before Ts reach chokepoints
- **Loop structure** — 3 major overlapping loops enable rotation flexibility
- **AWP dominance at Long A** — deliberate long sightline creates weapon-role zones
- **B site retake difficulty** — narrow retake entries with multiple crossfire angles make B site one of the hardest retakes in CS
- **Enduring appeal** — simplicity and balance keep the map viable across 25+ years of competitive play
- **CS2 improvements** — better lighting reduces pixel-peeking in dark spots; preserves layout fundamentals

### Overwatch: King's Row

Hybrid mode (Assault + Payload) with progressive spawn advancement:

- **Iconic capture point** — visually distinctive location that players learn through environmental storytelling
- **Forward spawns** — attackers gain closer spawn rooms as objectives are captured, maintaining pace
- **Switchbacks** — payload path features turns that create natural team-fight zones
- **Diverse engagement ranges** — transitions from open courtyard (first point) to narrow streets (payload sections)

### Halo: Lockout

Chris Carney's (Bungie) design philosophy in practice:

- **4-8 player space** — intimate scale for arena combat
- **Isolated combat spaces connected by bridges** — players can observe opposition movement between areas
- **Suspended over an abyss** — exposed ledges and jumps reward skilled movement with shortcuts; falling is punished
- **Multiple stories** — vertical combat is central to the map's identity

### League of Legends: Summoner's Rift

- **Three lanes + jungle** — 20+ years of iteration on the same fundamental layout
- **Rotational symmetry** — both sides play the same map rotated 180 degrees
- **Seasonal evolution** — periodic map updates adjust jungle camps, brush placement, and terrain to shift the meta
- **Objective-driven pacing** — Dragon (bottom) and Baron (top) create natural timing windows for team fights

### PUBG: Erangel

- **8x8 km island** — pioneered the large-scale BR format
- **POI variety** — military base, school, Pochinki, each with distinct engagement characteristics
- **Shrinking circle** — the "blue wall" forces convergence on a ~30-minute timeline
- **Terrain-as-gameplay** — rolling hills, forests, and open fields create organic cover and sightline variation without explicit "map design" in the traditional sense

---

## 18. Cross-Genre Design Principles

### Universal Principles

Despite vast differences in scale, perspective, and mechanics, several design principles apply across all multiplayer map types:

1. **Meaningful choices** — every map, at every moment, should present players with decisions that matter. Positioning in FPS, lane assignment in MOBA, drop location in BR, spacing in fighting games.

2. **Risk-reward tradeoffs** — powerful positions, valuable resources, and aggressive plays should carry proportional risk. No dominant strategies.

3. **Multiple viable strategies** — maps should support different playstyles (aggressive/defensive, close/long range, solo/team) without any single approach being clearly superior.

4. **Readable layouts** — players should understand the map's structure quickly. Clear landmarks, consistent visual language, and intuitive flow prevent confusion.

5. **Iterative balance** — no map ships perfectly balanced. Testing, data collection, and iteration are mandatory, ongoing processes.

6. **Fairness perception matters** — mathematical balance is necessary but not sufficient. Players must FEEL that the map is fair, which requires attention to psychological factors beyond raw statistics.

7. **Cover/barriers serve multiple functions** — blocking sightlines, creating chokepoints, providing safety, and directing flow. Every piece of cover simultaneously affects all of these.

8. **Time and distance are balance levers** — spawn-to-objective timing, rotation time between positions, and travel cost to power positions are primary tools for map balancers.

### Genre-Specific Adaptations

| Principle | FPS | MOBA | BR | Fighting |
|-----------|-----|------|-----|----------|
| **Scale** | Room/building | Full map lanes | Kilometers | Single arena |
| **Information** | Sightlines, audio | Fog of war, wards | Circle prediction, audio | Full visibility |
| **Power position** | High ground, cover | Objective control, vision | Circle center, cover | Corner control |
| **Rotation** | Lane switching | Lane rotation, jungle transit | Zone movement | Spacing/advancing |
| **Pacing mechanism** | Objective timers, economy | Minion waves, objective spawns | Shrinking circle | Round timer, meter |

### The Common Thread: Position Determines Options

Across all genres, **where you are determines what you can do.** In an FPS, position determines your sightlines and cover. In a MOBA, position determines your threat range and escape options. In a BR, position determines your circle safety and engagement choices. In a fighting game, position determines your offensive options and defensive resources. This is the fundamental principle underlying all multiplayer spatial design.

---

## 19. Sources

### Design Books and Comprehensive Guides
- [The Level Design Book — Flow](https://book.leveldesignbook.com/process/layout/flow)
- [The Level Design Book — Circulation](https://book.leveldesignbook.com/process/layout/flow/circulation)
- [The Level Design Book — Verticality](https://book.leveldesignbook.com/process/layout/flow/verticality)
- [The Level Design Book — Cover](https://book.leveldesignbook.com/process/combat/cover)
- [The Level Design Book — Map Balance](https://book.leveldesignbook.com/process/combat/balance)
- [The Level Design Book — Playtesting](https://book.leveldesignbook.com/process/blockout/playtesting)

### Developer Blogs and Industry Articles
- [OnGameDesign — Designing FPS Multiplayer Maps Part 1](https://www.ongamedesign.net/designing-fps-multiplayer-maps-part-1/)
- [OnGameDesign — Designing FPS Multiplayer Maps Part 2](https://www.ongamedesign.net/designing-fps-multiplayer-maps-part-2/)
- [Gamedeveloper.com — The Visual Guide to Multiplayer Level Design](https://www.gamedeveloper.com/design/the-visual-guide-to-multiplayer-level-design)
- [Gamedeveloper.com — Multiplayer Level Design In-Depth Part 2](https://www.gamedeveloper.com/design/multiplayer-level-design-in-depth-part-2-the-rules-of-map-design)
- [Gamedeveloper.com — Multiplayer Map Design Guidelines](https://www.gamedeveloper.com/design/multiplayer-map-game-design-guidelines)
- [Gamedeveloper.com — Analyzing Level Layouts for Competitive FPS](https://www.gamedeveloper.com/design/analyzing-level-layouts-to-improve-level-design-in-competitive-fps)
- [Gamedeveloper.com — Designing PUBG's Battle Royale Maps](https://www.gamedeveloper.com/design/designing-the-giant-battle-royale-maps-of-i-playerunknown-s-battlegrounds-i-)
- [Overwatch Dev Blog — Behind Complex Map Design](https://overwatch.blizzard.com/en-us/news/23785339/uniting-gameplay-and-style-behind-overwatch-2-s-complex-map-design/)
- [Riot Dev Blog — Season 2024 Map Changes](https://www.leagueoflegends.com/en-us/news/dev/dev-season-2024-map-changes/)
- [PlayFault Dev Blog — Map Width and Design](https://www.playfault.com/news/dev-blog-entry-4)
- [Amist — Valorant vs Counter-Strike Map Design](https://amist.co/design-dive-how-valorant-map-design-differs-from-counter-strike/)

### Tutorials and Practical Guides
- [WorldOfLevelDesign — 6 Principles of Choke Point Design](https://www.worldofleveldesign.com/categories/csgo-tutorials/csgo-principles-choke-point-level-design.php)
- [WorldOfLevelDesign — How to Design Gameplay Map Layouts](https://www.worldofleveldesign.com/categories/csgo-tutorials/csgo-how-to-design-gameplay-map-layouts.php)
- [Mind Studios — Multiplayer Level Design Techniques](https://games.themindstudios.com/post/multiplayer-level-design-techniques/)
- [Hexiled Gaming — Spawn Control and Map Flow Tactics](https://hexiledgaming.com/spawn-control-dictate-the-pace-with-advanced-map-flow-tactics/)

### Analysis and Criticism
- [CritPoints — Good FPS Map Design](https://critpoints.net/2018/02/18/good-fps-map-design/)
- [Plus Forward — The Language of Arena FPS Level Design](https://www.plusforward.net/post/21433/The-Language-of-Arena-FPS-Level-Design/)
- [80.lv — 8 Secrets of Great Multiplayer Maps](https://80.lv/articles/8-secrets-of-a-great-multiplayer-map)
- [Sirlin.net — Balancing Multiplayer Games Part 1](https://www.sirlin.net/articles/balancing-multiplayer-games-part-1-definitions)
- [Esports Insider — Is Dust2 Still Competitive?](https://esportsinsider.com/counter-strike-dust-2-map-analysis)

### Academic Papers
- [IEEE — Heuristics for Placing Spawn Points in Multiplayer FPS (2019)](https://ieeexplore.ieee.org/document/8848121/)
- [Competitive Level Design (Diva Portal Thesis)](https://www.diva-portal.org/smash/get/diva2:1453749/FULLTEXT01.pdf)
- [Spatial Principles of Level Design in Multi-Player FPS (McGill)](https://svn.sable.mcgill.ca/sable/courses/COMP763/oldpapers/guttler-03-spatial.pdf)
- [UCSC — The Science of Level Design](https://users.soe.ucsc.edu/~ejw/dissertations/Ken-Hullett-dissertation.pdf)
- [Interactive Evolution of Levels for Competitive Multiplayer FPS](https://sebastianrisi.com/wp-content/uploads/olsted_cec15.pdf)

### Game-Specific References
- [LoL Wiki — Summoner's Rift](https://leagueoflegends.fandom.com/wiki/Summoner's_Rift_(League_of_Legends))
- [Counter-Strike Wiki — Dust II](https://counterstrike.fandom.com/wiki/Dust_II)
- [Street Fighter Wiki — Corner](https://streetfighter.fandom.com/wiki/Corner)
- [SmashWiki — Stage Legality](https://www.ssbwiki.com/Stage_legality)
- [TF2 Wiki — High Ground Advantage](https://wiki.teamfortress.com/wiki/High_ground_advantage)
- [Arena FPS — Spawn Protection](https://arenafps.com/spawn-protection-ut4/)

### Data and Analytics
- [Shape of Play — Game Heat Maps](https://shapeofplay.wordpress.com/2013/03/17/game-heat-maps/)
- [GameAnalytics — Balance and Flow Maps](https://www.gameanalytics.com/blog/balance-and-flow-maps)
- [Gamedeveloper.com — Using Heat Maps to Improve Track Design](https://www.gamedeveloper.com/design/using-heat-maps-to-improve-track-design)
