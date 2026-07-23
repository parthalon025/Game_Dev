# Dungeon & Interior Level Design for Games

**Date:** 2026-03-21
**Type:** Deep Research
**Domain:** Game Design / Level Design
**Confidence:** High (synthesis of published GDC talks, academic PCG research, designer blogs, and shipped game analysis)
**Cynefin:** Complex — dungeon design sits at the intersection of spatial reasoning, psychology, narrative, and algorithmic generation; no single "right answer" exists, but strong patterns have emerged over 40+ years of practice.

---

## Table of Contents

1. [Dungeon Layout Patterns](#1-dungeon-layout-patterns)
2. [Room Composition](#2-room-composition)
3. [Encounter Pacing](#3-encounter-pacing)
4. [Trap Design and Placement](#4-trap-design-and-placement)
5. [Environmental Hazards](#5-environmental-hazards)
6. [Lighting as Mechanic](#6-lighting-as-mechanic)
7. [Loot and Treasure Placement Psychology](#7-loot-and-treasure-placement-psychology)
8. [Boss Room Buildup](#8-boss-room-buildup)
9. [Key-Lock Puzzles](#9-key-lock-puzzles)
10. [Zelda Dungeon Design Philosophy](#10-zelda-dungeon-design-philosophy)
11. [Dark Souls Level Design](#11-dark-souls-level-design)
12. [Roguelike Procedural Dungeon Generation](#12-roguelike-procedural-dungeon-generation)
13. [Dungeon Scaling and Difficulty Progression](#13-dungeon-scaling-and-difficulty-progression)
14. [Cross-Cutting Principles](#14-cross-cutting-principles)
15. [Sources](#15-sources)

---

## 1. Dungeon Layout Patterns

Dungeon layouts can be classified into a taxonomy of spatial topologies. Each pattern creates different player experiences around navigation, exploration, backtracking, and agency.

### 1.1 Linear (Corridor / Gauntlet)

A straight-line progression through a predictable sequence of spaces. The player moves from entrance to exit with no branching.

**Characteristics:**
- Maximum authorial control over pacing and encounter order
- Zero navigation complexity — the player cannot get lost
- No meaningful exploration choices
- Risk of feeling like a "railroad"

**Design levers:**
- Add slopes and bright lighting to accelerate movement
- Add alcoves, side-rooms, and dim lighting to slow it down
- Switchback/hairpin variants create brief disorientation while maintaining linearity

**Examples:** P.T. (2014) uses a repeating L-shaped hallway; many Call of Duty campaign missions; early tutorial dungeons in most RPGs.

**When to use:** Tutorials, horror sequences where claustrophobia matters, narrative-critical sequences where event order is non-negotiable.

### 1.2 Branching (Fork / Tree)

A path that splits into two or more sub-paths, each potentially splitting further. Branches may dead-end or reconverge.

**Characteristics:**
- Moderate authorial control — designer knows the set of possible orders but not the exact one
- Creates the illusion of choice even when branches reconverge
- Dead-end branches must reward exploration (loot, lore, shortcuts) or players feel punished
- Navigation complexity scales with branch depth

**Design levers:**
- Use visual cues (lighting, sound, enemy type) to signal branch difficulty
- Gate branches with ability checks or keys to sequence content
- Keep branch depth to 2-3 levels before reconvergence to avoid disorientation

**When to use:** Mid-game dungeons where players have enough tools to handle multiple difficulty levels; adventure games with optional content.

### 1.3 Hub-and-Spoke

A central area (the hub) connects to multiple self-contained sub-areas (spokes). Players return to the hub after completing each spoke.

**Characteristics:**
- Strong spatial identity — the hub becomes a landmark
- Natural pacing through forced returns (the hub serves as a rest/reorientation point)
- Order of spoke completion can be player-driven or gated
- Risk of hub fatigue on repeated traversals; must update hub content across visits

**Design levers:**
- Place a save point, shop, or NPC in the hub to make returns feel rewarding
- Unlock new hub content (dialogue, environmental changes) after each spoke
- Gate spokes progressively — first visit: 2 open, 1 locked; later: all open

**Examples:** Medical Pavilion in BioShock 1; Firelink Shrine in Dark Souls (macro-level hub); central rooms in many Zelda dungeons ("spider body" model).

**When to use:** When you want player-directed ordering with controlled scope; when the dungeon has 3-6 distinct themed zones.

### 1.4 Loop (Loopback / Ring)

A path that curves back to connect to an earlier point in the layout, creating a circuit.

**Characteristics:**
- Reduces backtracking monotony — players can return to earlier areas without retracing steps
- Creates satisfying "aha" moments when the loop closes (spatial revelation)
- Enables shortcut discovery
- Risk of feeling artificial if loops are too convenient ("overly convenient loopbacks can feel artificial or implausible" — Level Design Book)

**Design levers:**
- One-way gates (drop-downs, locked doors from one side) create directional loops
- Place the loop closure after a difficult section so the shortcut feels earned
- Use elevation changes to disguise the loop — players travel up/down and emerge at a familiar point

**Examples:** Skyrim dungeon exits that loop back to the entrance; Dark Souls shortcut elevators and ladders; Metroid's interconnected passageways.

**When to use:** Any dungeon longer than 15 minutes of play; essential for dungeons without fast-travel.

### 1.5 Network (Web / Mesh)

A dense graph of interconnected rooms with multiple paths between any two points. No single "correct" route exists.

**Characteristics:**
- Maximum player agency and replayability
- High navigation complexity — requires landmarks, maps, or breadcrumb systems
- Difficult to pace narratively (designer cannot predict room order)
- Risk of "meaningless choice" if all paths feel equivalent

**Design levers:**
- Use environmental storytelling (damage, sound, creature traces) to differentiate paths
- Create asymmetric difficulty across routes to reward exploration
- Place landmarks at intersections to aid navigation
- Limit connectivity — not every room needs to connect to every other

**When to use:** Large dungeons, megadungeons, open-world underground areas, Metroidvania worlds.

### 1.6 Melan Diagrams and Graph Analysis

Melan diagrams (created by Melan in 2006) reduce a dungeon map to its bare topology — a graph showing only paths and intersections, stripping room size, shape, and content. This reveals the skeleton of player choice.

**How to create one:**
1. Draw a single line through every path in the dungeon
2. Straighten all turns
3. Represent intersections with 90-degree crossings
4. Eliminate single-room dead-end spurs
5. What remains shows the major decision points

**What they reveal:**
- Chokepoints where all traffic must pass
- Loops that enable meaningful choice
- Linear segments that railroad players
- Bypass routes that reward exploration

**Network analysis metrics (graph theory applied to dungeons):**
- **Betweenness centrality:** How often a room appears on shortest paths between all other rooms. High-betweenness rooms are critical chokepoints. In Tomb of the Serpent Kings, room 11 had betweenness of 0.52 — a major hub.
- **Degree centrality:** Number of connections (doors) a room has. High-degree rooms are crossroads.
- **Herfindahl Index:** Measures how concentrated chokepoint control is over navigation. Lower scores = more distributed connectivity = better "Jaquaysed" quality.
- **Average path length:** Adding secret doors to Tomb of the Serpent Kings reduced average travel distance from 7.5 to 6.0 doors — measurably improving flow.

### 1.7 Jaquaying (Non-Linear Design Philosophy)

Named after dungeon designer Jennell Jaquays, "Jaquaying" refers to creating rich, interconnected, non-linear dungeons that incorporate:

- Multiple entrances and exits
- Loops at multiple scales (room-level, zone-level, dungeon-level)
- Vertical connections between levels (stairs, shafts, chasms)
- Secret passages that reward thorough exploration
- One-way shortcuts that add directional asymmetry

**The Alexandrian's principles for Jaquaying:**
- **Interconnection mirrors reality.** Real structures — homes, caves, buildings — have multiple entry points and looping corridors. Linear paths are the exception, not the rule.
- **Balance over excess.** Not every connection should exist. Effective design balances difficult vs. easy access, far vs. near sections. "There is a point at which endless loops and countless connections result in meaningless choice instead of meaningful choice."
- **Landmarks enable navigation.** Complex interconnections require memorable visual references — statues, bloodstains, runes, defeated monsters.
- **Scale flexibility.** Jaquaying works for 12-room dungeons and megadungeons alike.

---

## 2. Room Composition

Individual rooms are the atomic unit of dungeon design. Each room should have a clear purpose, a distinct identity, and a role in the larger pacing structure.

### 2.1 The 5-Room Dungeon Framework

The most widely-used structural template for dungeon pacing, combining Joseph Campbell's mythic arc with practical encounter design:

**Room 1 — Entrance and Guardian:**
- Establishes why the location remains unconquered
- Energizes the session through early action
- Sets mood, theme, and difficulty baseline
- The guardian justifies the dungeon's untouched state

**Room 2 — Puzzle or Roleplaying Challenge:**
- Shifts the spotlight from combat-oriented characters to problem-solvers
- Must allow multiple solution paths to prevent stalling
- Clues planted in Room 1 can pay off here

**Room 3 — Trick or Setback:**
- Builds dramatic tension through complications
- False victories, betrayals, resource depletion, environmental shifts
- May weaken the party strategically for the climax
- The "darkest hour" beat of the mythic arc

**Room 4 — Climax (Big Battle or Conflict):**
- The definitive encounter combining memorable terrain, unexpected abilities, and varied challenge types
- Should require diverse character skills — not just raw damage
- Terrain should impact the battle meaningfully

**Room 5 — Reward, Revelation, Plot Twist:**
- Delivers quest objectives, treasure, and campaign revelations
- Best used for embedding new information (scrolls, paintings, environmental storytelling)
- "Room Five is where your creativity can shine and is often what will make the dungeon different"
- Can set up the next adventure hook

### 2.2 Room Archetypes

**Combat Arenas:**
- Open areas with multiple circulation lanes and mid-field cover
- "Ring around the rosie" variant: central pillar enabling circular movement
- One-way drops add verticality and commitment to positioning
- Single-player arenas require gating to prevent sequence breaking
- Should include environmental features that affect combat (pillars for cover, pits for knockback, elevated positions for ranged advantage)

**Puzzle Rooms:**
- Must allow multiple solutions to prevent hard blocks
- Best when they use mechanics the player already knows in new combinations
- Environmental puzzles (pressure plates, levers, water flow) feel more organic than abstract logic puzzles
- Should reward observation — clues visible before the puzzle room is entered

**Treasure Rooms:**
- Placement drives exploration motivation (see Section 7)
- Can be hidden behind secret doors or optional challenges
- The room itself should feel special — distinct architecture, lighting, or ambiance
- Risk/reward rooms (treasure guarded by traps or tough enemies) create memorable decisions

**Rest Areas (Safe Rooms):**
- Critical for pacing — provide psychological relief after high-intensity sections
- Should feel genuinely safe (no ambushes after the player commits to resting)
- Can include shops, NPCs, lore dumps, or save points
- Place before difficulty spikes to give players a chance to prepare

**Transition Rooms:**
- Corridors, stairways, bridges — spaces between major rooms
- Should not be empty; use them for environmental storytelling, minor loot, or atmosphere-building
- Length and complexity signal pacing — long transitions telegraph upcoming importance

### 2.3 Room Design Details

Every room should address:
- **Primary content:** Monster, trap, puzzle, treasure, or NPC
- **Secondary details:** Furnishings, everyday items, signs of habitation
- **Sensory layer:** Smells, sounds, temperature, lighting
- **Environmental features:** Walls, obstacles, cover, elevation changes
- **Connections:** Number and placement of exits, sight lines between entrances

---

## 3. Encounter Pacing

Pacing is the rhythm and tempo of a dungeon experience — how intensity rises and falls across the player's journey.

### 3.1 Core Pacing Concepts

**Beats:** Self-contained chunks of experience — individual rooms, events, or encounters. Like musical notes, they gain meaning from arrangement:
- **Pulse:** Recurring patterns that set expectations (distinctive exit doors, repeated enemy types)
- **Accent/Stress:** Intensified moments (difficult-to-reach exits, mini-bosses)
- **Rest:** Weaker sections that resensitize players to future accents
- **Motif:** Short recurring sequences (boss fights always preceded by empty hallways)
- **Syncopation:** Breaking expected patterns (unexpected boss, false exit, destroyed objective)

**Intensity is not difficulty.** Intensity encompasses emotional engagement, suspense, player stakes, and cognitive load — not just mechanical challenge.

### 3.2 Tension and Release

The fundamental pacing principle: alternate between high-stakes and low-stakes areas.

**Tension builders:**
- Ambient descriptions building suspense
- Resource scarcity (torches running low, healing depleted)
- Environmental cues of danger (bloodstains, broken equipment, distant roars)
- Timer pressure or pursuit mechanics

**Release mechanisms:**
- Safe rooms or rest areas
- Loot discovery
- Narrative revelations (answering a lingering question)
- Humor or beauty (a sudden underground garden)

**Critical rule:** The troughs (lulls) are as important as the peaks (spikes). Repetition equals boredom. Without valleys, peaks lose their impact.

### 3.3 The Four-Phase Structure

Applicable to individual dungeons or entire game acts:

1. **Introduction (10-20%):** Slower pace with world-building, orientation, and control-testing. Start low.
2. **Build (40-50%):** Steady complexity increase with new mechanics, enemies, and environmental challenges.
3. **Climax (20-30%):** Fastest pace with highest stakes. Boss encounters, critical revelations.
4. **Resolution (10-20%):** Slowing tempo providing closure. Reward distribution, narrative wrap-up.

This pattern repeats fractally — within individual rooms, room sequences, dungeon zones, and the full dungeon.

### 3.4 Teach-Test-Twist

A three-beat progression for introducing mechanics:
1. **Teach:** Introduce the mechanic simply (safe environment, clear cues)
2. **Test:** Test recognition with some prompting (same mechanic, harder context)
3. **Twist:** Change the frame, requiring player recall without guidance (mechanic combined with other elements or inverted)

Space twist moments out rather than clustering them immediately after testing.

### 3.5 Encounter Sequencing Principles

- Throw in easier fights to let players feel powerful, then follow with medium-difficulty challenges to burn resources, saving epic encounters for climactic moments so they feel earned
- Never place the hardest encounter last — classical narrative theory suggests falling action after climax (Dark Souls' final boss has high health but simple mechanics; Portal's finale uses foreshadowed, relatively simple solutions)
- Alternate encounter types: combat → puzzle → exploration → combat → narrative → combat
- Each encounter is part of a larger whole — speed, challenge, and intensity must match pacing intentions

---

## 4. Trap Design and Placement

### 4.1 Trap vs. Hazard Distinction

- **Traps:** Purposefully designed to thwart creatures. Placed by intelligent inhabitants for specific defensive purposes.
- **Hazards:** Naturally forming dangers. Not intentionally placed but still lethal (unstable floors, toxic gas vents, cave-ins).

### 4.2 Trap Design Principles

**Traps need purpose.** Every trap should have a logical reason for its placement — guarding treasure, protecting a lair entrance, channeling invaders into kill zones. Arbitrary traps feel like lazy design.

**Fewer, better traps.** Creating fewer but more interesting traps prevents the "rogue checking every hallway" problem. Sparse traps mean players don't slow the game to a crawl with constant perception checks.

**Consistent detection patterns.** If traps have a recognizable pattern (cracks in walls, discolored tiles, scorch marks), players are rewarded for paying attention. Each previous trap teaches them to avoid the next one.

**Multi-participant design.** Traditional trap design creates "single-player gameplay" where only the rogue is engaged while everyone else watches. Better traps require multiple party members to resolve.

### 4.3 Trap Categories (by solver type)

- **Warrior traps:** Mechanical hazards — iron, steel, pressure plates. Scale via materials and trigger sophistication.
- **Environmental traps ("Treehugger"):** Lava, hazardous terrain, planar phenomena. Scale through increasingly exotic natural threats.
- **Poison/healing traps:** Toxicity where clerics actively suppress poison rather than just treating aftermath. Gives healers active problem-solving roles.
- **Arcane traps:** Low-level hedge magic, magical circles. Engages arcane casters beyond just "roll Arcana."

### 4.4 Placement Strategies

- Guard quarters near entrances (defensive logic)
- Trap rooms near treasure (protective logic)
- Along primary corridors to tax health/resources before boss encounters (attrition logic)
- In optional side-paths with high-value rewards (risk/reward logic)
- Integrated into combat rooms as environmental elements (tactical logic)

### 4.5 Trap as Narrative

Traps can move the plot forward — they're not just penalties for inattention. A trap can reveal information about the dungeon's builders (culture, technology level, paranoia), create urgency (collapsing ceiling = timer), or split the party (pit trap separating front and back ranks).

---

## 5. Environmental Hazards

Environmental hazards are non-trap dangers that exist as natural features of the dungeon environment. They add tactical depth, create navigational challenges, and reinforce the dungeon's thematic identity.

### 5.1 Hazard Types

**Geological:** Unstable floors, cave-ins, lava flows, narrow ledges, underwater passages, extreme cold/heat zones, toxic gas pockets, quicksand.

**Biological:** Spore clouds, venomous plants, predatory fungi, corrosive slime trails, disease-ridden areas, parasitic infestations.

**Magical/Planar:** Anti-magic zones, wild magic surges, gravity shifts, dimensional rifts, time distortions, cursed areas.

**Structural:** Collapsing architecture, flooded rooms, rotating walls, moving platforms, locked-room flooding sequences, pressure-sealed chambers.

### 5.2 Design Principles

**Connectivity breeds realism.** Link hazards together rather than treating them as isolated features. A trap explosion should alter terrain (collapsing structures, revealing caves beneath, creating difficult terrain from debris) or trigger ongoing hazards like lingering fires.

**Environmental fluff matters.** Hazards gain authenticity through descriptive details — veins of energy pulsating across rock, connecting multiple formations, creating atmospheric connections.

**Allow player agency.** Encourage players to interact with and modify environmental elements — knock over columns to create cover, redirect water flow to extinguish fires, use wind to disperse gas.

**Justify placement.** Hazards should make logical sense for the dungeon's ecology. A volcanic cave has lava; a sunken temple has flooding; an abandoned mine has cave-ins.

### 5.3 Hazards as Combat Modifiers

Environmental hazards become most interesting when they affect combat:
- Swinging blades in a corridor force timing-based movement
- Lava pools restrict positioning and create lethal knockback zones
- Darkness patches create ambush opportunities
- Collapsing ceilings add timer pressure to combat encounters
- Flooded rooms change movement rules (swimming, reduced visibility)
- Ice creates sliding movement and unpredictable positioning

---

## 6. Lighting as Mechanic

Lighting is one of the most underutilized mechanics in dungeon design. Beyond aesthetic atmosphere, light and darkness can serve as a first-class gameplay system.

### 6.1 Darkness as Resource Management (Darkest Dungeon)

Darkest Dungeon's light meter is the gold standard for lighting-as-mechanic design. The system creates a continuous risk/reward spectrum:

**Light Level Ranges and Effects:**

| Level | Range | Stress Modifier | Scouting | Surprise | Monster Buffs | Loot Bonus | Player Crits |
|-------|-------|-----------------|----------|----------|---------------|------------|--------------|
| **Radiant** | 76-100 | None | Best | Party surprises monsters | None | None | None |
| **Dim** | 51-75 | +10% | +7.5% | +15% party surprise | None | 25% extra draw | None |
| **Shadowy** | 26-50 | +20% | Reduced | +15% monster surprise | +5 ACC, +10% DMG | 50% extra draw | +1% |
| **Dark** | 1-25 | +30% | Minimal | High monster surprise | +10 ACC, +15% DMG | High extra draw | +2% |
| **Pitch Black** | 0 | +40% | None | Very high monster surprise | +15 ACC, +25% DMG | Highest extra draw | +3% |

**Resource tension:** Light diminishes by 6 points per unexplored tile and 1 point per explored tile. Torches restore 25 points each. Players must decide: conserve torches (accept stress and danger for better loot) or spend freely (safer but less rewarding).

**Stress integration:** Darkness compounds with other stress sources — enemy attacks, curios, backtracking. The stress gauge (0-200) creates cascading failure states when light runs low.

**Key design insight:** The system makes darkness a calculated risk, not just a binary state. Players who master the system deliberately play at low light for superior rewards — "torchless runs" became an advanced strategy.

### 6.2 Visibility Systems

**Fog of War:** Conceals unexplored areas until players physically traverse them. Creates anticipation and prevents strategic omniscience.

**Line of Sight:** Limits vision to what the player character can physically see from their position. Walls, corners, and obstacles block sight lines.

**Dynamic Lighting:** Light sources (torches, lanterns, spells) illuminate specific radii, creating pools of safety in darkness. Standard torch: 20 feet bright light + 20 feet dim light.

**Light as tactical currency:** When light operates like hit points or spell slots:
- **Flame Quality:** Cheaper torches sputter; high-grade lantern oil burns steady
- **Shadow Stealth:** Creatures gain stealth bonuses in adjacent dark squares
- **Photophobia/Photosensitivity:** Some enemies take penalties or bonuses in bright light

### 6.3 Lighting Design for Atmosphere

**Directional lighting** guides player attention — a single lit doorway in a dark corridor pulls the eye forward.

**Color temperature** signals safety (warm amber = safe haven) vs. danger (cold blue = hostile territory).

**Flickering and intermittent light** creates unease. Strobe effects during combat increase stress and disorientation.

**Pools of light** create natural "rest points" in a dark dungeon — psychological safe zones even without mechanical benefits.

**Absence of light** is as important as its presence. A section with no light sources after several lit rooms immediately signals danger.

---

## 7. Loot and Treasure Placement Psychology

### 7.1 Behavioral Psychology Foundations

Loot systems exploit the same psychological mechanisms studied in behavioral science:

**Variable ratio schedules** — rewards delivered after an unpredictable number of actions. These are the most powerful reinforcement schedules because unpredictability keeps attention locked and blurs the line between enjoyment and compulsion. Slot machines use the same principle.

**Fixed interval schedules** — rewards delivered after a set time or distance. Predictable but reliable for maintaining baseline engagement.

**Intermittent reinforcement** — the "just one more" effect. Variable rewards create stronger behavioral persistence than guaranteed rewards. Players keep exploring because the next room *might* have something amazing.

### 7.2 Placement Strategies

**Spread loot throughout the dungeon.** Motivates players to engage with the entire experience rather than rushing to the end. Scattering loot taps into mystery and reward, making exploration worthwhile.

**Breadcrumb trails.** Small rewards (gold, consumables) along the main path maintain forward momentum. Larger rewards off the beaten path reward thorough exploration.

**Risk/reward proportionality.** Harder-to-reach treasure (behind traps, past tough enemies, through secret doors) should be proportionally more valuable. Players learn to associate risk with reward.

**Milestone placement.** Significant rewards after major encounters create natural act breaks — "the party rests and examines their spoils."

**Visible-but-inaccessible treasure.** Showing loot the player can't yet reach (behind locked doors, across chasms) creates self-directed goals and motivates backtracking with new abilities.

### 7.3 Multi-Layer Progression

Players need at least three layers of progress to maintain engagement:

1. **Micro progression:** Immediate rewards (gold from every enemy, crafting materials, consumables) — the next reward is always close
2. **Macro progression:** Equipment upgrades, ability unlocks, story milestones — medium-term goals that drive continued play
3. **Meta progression:** Permanent unlocks, completion percentages, achievements — reasons to return after a play session

### 7.4 Treasure as Exploration Marker

In open-world and dungeon contexts, treasure chests serve as:
- **Navigation markers** that influence how players traverse space
- **Narrative vehicles** contributing to world-building
- **Pacing anchors** — players tend to clear areas around visible treasure before moving on
- **Curiosity triggers** — "what's in that chest?" drives exploration even when the player should be progressing

### 7.5 Ethical Design Considerations

**Pity systems:** After a certain number of failed attempts, increase odds or guarantee a high-tier reward. Prevents players from feeling endlessly punished by bad luck while preserving the emotional high of rarity.

**The power of nothing:** Empty containers or worthless rewards serve a purpose — they make valuable finds feel more special and teach players that searching everything is not always rewarded equally.

**Transparency vs. mystery:** Too much loot transparency removes anticipation; too little creates frustration. The sweet spot is teaching players the rules of the loot system without revealing exact odds.

---

## 8. Boss Room Buildup

The boss encounter is the climactic payoff of the dungeon experience. Its effectiveness depends heavily on what precedes it.

### 8.1 Foreshadowing Techniques

**Environmental escalation:** As players approach the boss location, the environment increasingly reflects the boss's nature:
- Facing an ancient dragon? Scorched trees, large stones with claw marks, increasing heat
- Approaching an ice creature? Frost on walls thickens, breath becomes visible, water freezes
- Nearing a corrupted entity? Plants wilt, stone darkens, ambient sounds distort

**Graduated intensity:** Add more and more environmental hints as proximity increases. The first hint is subtle (a single claw mark); the last is obvious (the corridor opens into a massive cavern with a sleeping form).

**Minion design:** Earlier enemies should relate thematically to the boss. Fighting undead servants throughout the dungeon foreshadows a necromancer boss. The minions teach combat mechanics that the boss will test at a higher level.

**Narrative hooks:** NPCs, journals, wall inscriptions, and environmental storytelling can build the boss's identity before the encounter. Players should know *who* they're fighting and *why* before they enter the arena.

### 8.2 The Three Promises of Boss Design

**The Hook:** Establishes uniqueness through strong identity. Dark Link in Ocarina of Time uses a mirror chamber environment to signal the boss's mimicry mechanic before combat begins.

**The Ramp:** Prevents adaptation by escalating difficulty during the fight. Even simple stat increases (attack speed ramping from 50% to 100% as health depletes) build tension throughout.

**The Turn:** Creates unforgettable moments that reshape expectations. Darkest Dungeon's Hag with "Into the Pot!" removes player agency entirely, shocking players and building anticipation for future boss encounters.

### 8.3 Arena Design

**Arena as teacher:** The boss room's architecture should foreshadow the fight's mechanics. Pillars suggest a boss that charges; elevated platforms suggest a flying or climbing boss; water suggests a submersion mechanic.

**Arena evolution:** Altering the arena mid-fight creates new challenges with the same boss. Phase transitions that destroy terrain, add hazards, or change lighting keep the encounter dynamic.

**Arena as narrative:** The boss arena should feel like the boss's domain — their throne room, their lair, their workshop. The environment tells the player what this creature values and how it lives.

### 8.4 Boss Battle Structure (Mike Stout Framework)

**Preparation methodology:**
1. **Skill identification:** List abilities players should demonstrate (movement, blocking, ranged attacks, etc.)
2. **Attack design:** Create challenges testing each skill independently before thematic integration
3. **Thematic integration:** Apply visual/narrative framing to attacks ("ground-based ring attack" becomes a boss stomp)
4. **Defensive mechanics:** Design boss defenses preventing trivial continuous-damage strategies

**Intensity valve:** Boss battles function as intensity release valves — "intensity increases until the player defeats a boss, at which point the intensity dies down." The boss is the peak; the post-boss period is the valley.

### 8.5 Pre-Boss Pacing

- **Empty room before the boss.** A quiet, empty chamber immediately before the boss door creates anticipation through contrast. The silence after combat rooms signals "something big is next."
- **Resource checkpoint.** Place a save point, shop, or healing opportunity before the boss. Players should face the boss at full strength — frustration from being forced to fight a boss with depleted resources is not "difficulty," it's attrition.
- **Point of no return.** Make it clear when the boss fight is about to begin. An unopenable door, a dramatic environmental change, or a cutscene signals commitment.
- **Escalating difficulty in the final zone.** The rooms leading to the boss should be the dungeon's hardest (minus the boss itself), creating a sense of approaching the heart of danger.

---

## 9. Key-Lock Puzzles

### 9.1 The Lock-and-Key Model

The lock-and-key model specifies paths of progression alongside constraints to that progression. A "lock" is any obstacle blocking progress; a "key" is whatever removes that obstacle.

**Lock types:**
- Physical barriers (locked doors, collapsed passages, energy barriers)
- Skill gates (combat challenges, platforming sections, timing puzzles)
- Knowledge gates (riddles, environmental clues, pattern recognition)
- Item gates (specific tools required to interact with obstacles)

**Key types:**
- Literal keys (collected items that open specific locks)
- Abilities (new movement options, attack types, or interaction modes)
- Puzzle solutions (on-the-spot problem-solving)
- Combat victories (defeat all enemies to open the door)

### 9.2 Fundamental Design Rule: Show the Lock Before the Key

This is the single most important principle in lock-and-key design. Showing obstacles before providing solutions creates:

1. **Foreshadowing** — "you're going to discover more about this"
2. **Self-directed goals** — players independently decide to solve the puzzle
3. **Satisfaction** — completing player-generated objectives feels more rewarding than completing designer-mandated ones

**Example (Zelda 1):** Cracked walls appear in the first dungeon before bombs are available. Players notice the walls, speculate about them, and feel satisfaction when they later acquire bombs and can return.

### 9.3 Hidden-in-Plain-Sight Locks

Objects that appear as unremarkable scenery become functional locks when the matching key is acquired. Boulders are background decoration until the Power Glove makes them movable. This creates "magical moments" when familiar objects suddenly gain new significance.

### 9.4 Multi-Functional Keys

The best keys serve multiple purposes beyond their primary lock function:
- Bombs: crack walls (key), damage enemies (weapon), affect the player (hazard), have delayed timing (timing mechanic), can be thrown (ranged option)
- Hookshot: cross gaps (key), stun enemies (weapon), pull items (utility), anchor to specific surfaces (navigation)

This versatility enables varied puzzle design rather than one-function-per-key.

### 9.5 Tiered Progression

Superior versions of keys emerge later (enhanced bombs, Titan's Mitt replacing Power Glove). Players anticipate upgrades after encountering immovable obstacles. However, restraint matters — Zelda limits this to two tiers to prevent fatigue.

---

## 10. Zelda Dungeon Design Philosophy

### 10.1 The Spider Model

Zelda dungeons follow a consistent structural pattern that can be modeled as a spider:

**Spider Body (Central Hub):** A central area connecting the dungeon's main paths, potentially connected to the locked boss room. Players return to this hub repeatedly as they clear each path.

**Spider Legs (Branching Paths):** Multiple locked and unlocked paths branching from the center. Some are accessible immediately; others require keys found in other legs.

**Room Sequences:** Individual legs contain sequential chambers. Final rooms typically hold keys that unlock new pathways from the hub.

**Spider Head (Boss Chamber):** The boss room, typically locked behind the dungeon's final barrier. Requires the dungeon's special item to access or defeat.

### 10.2 Item-Centric Design

Each Zelda dungeon revolves around a signature item that serves as both weapon and key:

- **Bombs** break rocks and cracked walls
- **Arrows** press remote buttons and attack distant targets
- **Hookshot** traverses wide chasms and pulls the player to anchor points
- **Boomerang** stuns enemies and retrieves distant items

Levels are arranged so these items' corresponding obstacles block progress to the boss, forcing exploration to find the item first. The boss is then designed to be defeated using that item, providing mechanical closure to the exploration cycle.

### 10.3 Controlled Pacing

Rather than overwhelming players with multiple puzzle types simultaneously, Zelda introduces locks gradually:
- First dungeon features only cracked walls (one lock type)
- Later dungeons add new lock types incrementally
- Players master each system before encountering the next
- This steady drip-feed prevents cognitive overload

### 10.4 Gated Progression Philosophy

Gated access is the fundamental design philosophy shared by Zelda, Metroid, Banjo-Kazooie, and Mario 64:
- To progress, players must find the key (item, ability, or achievement)
- The key transforms the player's relationship with the entire game world
- Previously inaccessible areas throughout the game become reachable
- This creates expanding possibility space — each new key multiplies available content

### 10.5 Breath of the Wild's Departure

BotW/TotK broke from traditional Zelda dungeon design:
- Shrines replaced large interconnected dungeons
- Physics engine replaced item-gating with emergent solutions
- "Every puzzle has multiple solutions" replaced "find the intended solution"
- Trade-off: gained player creativity and freedom, lost the structured escalation and spatial complexity of traditional dungeons

---

## 11. Dark Souls Level Design

### 11.1 Interconnection as Core Philosophy

Dark Souls 1's defining achievement is its interconnected world design. The game creates a continuous 3D space where all areas connect physically — no loading screens, no teleportation (in the first half), no abstraction.

**Key connections from Firelink Shrine:**
- Firelink → Undead Burg (upward) → Parish → Sen's Fortress → Anor Londo
- Firelink → Catacombs (downward) → Tomb of the Giants
- Firelink → New Londo Ruins (below) → Abyss
- Firelink → Blighttown (far below, visible from above)
- Multiple cross-connections between these routes

**Why it works:** "You don't find shortcuts in Dark Souls; you find how one area is connected to the other, and it feels tangible in a way that very few other games do."

### 11.2 Verticality

Dark Souls is fundamentally vertical. Being pushed further up (toward sunlight and bells) or further down (into darkness and poison) creates emotional resonance that horizontal layouts cannot match.

**Vertical structure benefits:**
- Creates three-dimensional exploration — "no longer a slightly crumpled piece of paper, but a truly three-dimensional structure"
- Vista moments from high points reveal the path already traveled, creating accomplishment
- Descending into darkness creates mounting dread proportional to distance from safety
- Elevation changes disguise spatial loops — players travel up/down and emerge at familiar points

**Undead Burg as masterclass:**
- The game stacks challenges at different elevations
- Players navigate both upward toward the bell tower and downward into the Depths
- Threats emerge from above (firebomb hollows on rooftops) and below (rat-infested tunnels)
- Architecture channels players through narrow hallways and catwalks reminiscent of 2D platformers
- The Taurus Demon fight uses verticality as combat strategy — a tower-climbing option enables a devastating falling attack

### 11.3 Shortcut Design

Shortcuts are the reward for successful exploration. They create satisfying "spatial revelations" — moments where the player's mental map clicks into place.

**Design principles:**
- Shortcuts should feel like logical world connections, not mechanical conveniences
- One-way gates (kicked-down ladders, opened doors, activated elevators) create directional asymmetry
- The shortcut should be visible or hinted at before it's available
- Discovering a shortcut should recontextualize the player's understanding of the space

**Example:** After the Taurus Demon fight, kicking down a ladder connects Undead Burg to the bridge guarded by the drake — "this makes the mental map click pleasingly into place."

### 11.4 Bonfire Placement

Bonfires (checkpoints) mark logical junctures rather than arbitrary intervals:
- At hub locations where multiple paths diverge
- After defeating area bosses
- Before entering new themed zones
- Sparse enough to maintain tension but generous enough to prevent frustration

The limited number of bonfires forces players to learn the space intimately — death means retreading ground, which builds spatial memory.

### 11.5 Environmental Storytelling

Dark Souls tells its story through level design rather than exposition:
- Corpses positioned to show how previous explorers died
- Architecture reveals the culture and purpose of each area
- Enemy placement tells you about the area's current inhabitants
- Item descriptions embedded in the world flesh out history
- Visible connections between areas (seeing Blighttown from Firelink) create narrative through geography

### 11.6 The Decline After Anor Londo

After unlocking fast-travel in Anor Londo (roughly the game's midpoint), interconnectivity diminishes. Later areas are more isolated, accessible only through the warp system. This suggests the interconnected design was the deliberate artistic vision for the first half — and its absence in the second half is widely considered a weakness.

Dark Souls 2 and 3 both moved toward more linear progression. Elden Ring expanded spatially but with a different design vocabulary (open-world with legacy dungeons). The tight interconnection of Dark Souls 1's Lordran remains unique.

---

## 12. Roguelike Procedural Dungeon Generation

### 12.1 Binary Space Partitioning (BSP)

**Algorithm:**
1. Start with the entire dungeon area as the root node
2. Randomly split along a horizontal or vertical line
3. Recursively subdivide leaf nodes until they reach minimum size
4. Place rooms within each partition cell (random size within cell bounds)
5. Connect rooms sharing parent nodes via corridors
6. Traverse the tree to ensure full connectivity

**Tradeoffs:**
| Strength | Weakness |
|----------|----------|
| Guarantees non-overlapping rooms | Produces predictable rectangular layouts |
| Fast execution | Limited gameplay control |
| Natural hierarchy supports thematic room grouping | Symmetric, "square" dungeons |
| Easy to implement | Minimal exploration unpredictability |

**Best for:** Structured dungeon crawlers where room regularity is acceptable (e.g., traditional roguelikes like NetHack).

### 12.2 Cellular Automata (CA)

**Algorithm (Johnson et al., 2010):**
1. Initialize an N×M grid (e.g., 50×50)
2. Randomly fill cells with "rock" at probability r (typically ~0.5)
3. Apply transition rule: "A cell becomes rock if at least T of its neighbors are rock" (T typically 5)
4. Run for n generations (2-4 iterations)
5. Designate rock-empty borders as "wall" cells
6. Connect adjacent open regions by drilling tunnels between largest empty spaces
7. Smooth connections with 2 additional CA iterations

**Parameter tuning example:**
- Fill rate: 40% initial
- R1 (immediate neighbor cutoff): 5 for 4 iterations
- R2 (extended neighbor cutoff): 2 for first 4, then -1 for 3 iterations

**Tradeoffs:**
| Strength | Weakness |
|----------|----------|
| Creates organic, cave-like environments | May produce disconnected regions |
| Very fast (entire 3×3 room grid in <1ms) | Difficult to predict parameter impacts |
| Intuitive parameters | No control over room count/connectivity |
| Lifelike aesthetic | Gameplay features disjointed from generation params |

**Best for:** Natural cave systems, organic environments, Spelunky-style caverns.

### 12.3 Agent-Based Digger Methods

**Stochastic "Blind" Digger:**
1. Initialize direction change probability (Pc = 5%) and room placement probability (Pr = 5%)
2. Agent digs in a random direction, replacing tiles with corridor
3. Each move: if random < Pc, change direction (reset Pc = 0); else Pc += 5%
4. Each move: if random < Pr, place a room (reset Pr = 0); else Pr += 5%
5. Continue until dungeon reaches target size

**"Look-Ahead" Informed Digger:**
1. Position agent at random tile
2. For all possible room sizes: if room fits without intersecting existing rooms, place it
3. For all possible corridors (length 3-7): if corridor fits without intersecting, place it
4. Repeat until no valid placement remains

**Tradeoffs:**
| Strength | Weakness |
|----------|----------|
| Organic, unpredictable environments | Limited control over output |
| Simulates natural construction | Risk of overlapping rooms (blind variant) |
| Easy to understand conceptually | Parameter tweaking requires extensive trial-and-error |
| Good for organic tunnel systems | May terminate prematurely (informed variant) |

### 12.4 Grammar-Based Generation

**Three approaches of increasing sophistication:**

**Graph Grammar (Adams, 2002):**
- Generates level topology as a graph (nodes = rooms, edges = adjacency)
- Controlled through parameters (difficulty, fun, global size)
- Search algorithm selects best rule expansions matching targets
- Limitation: ad-hoc, hard-coded rules

**Mission-Driven Grammar (Dormans, 2010):**
- Two-layer approach: mission graph → game space graph
- Mission grammar generates sequential task graphs
- Shape grammar translates missions into spatial layouts
- First approach to introduce gameplay-based control

**Gameplay Grammar (van der Linden et al., 2013):**
- Designers specify constraints using player-action vocabulary
- Gameplay grammar generates action graphs
- Action graphs map to dungeon space
- Most expressive: natural design-oriented vocabulary with fine-grained difficulty control

### 12.5 Prefab Assembly (Occupancy-Regulated Extension)

**Algorithm (Mawhorter et al., 2010):**
1. Choose random potential player occupancy location
2. Select compatible chunk from pre-authored library (context-based matching)
3. Integrate new chunk with existing geometry
4. Repeat until no valid occupancy locations remain
5. Post-process: place power-ups, collectibles, enemies

**Tradeoffs:**
| Strength | Weakness |
|----------|----------|
| Extensive designer control | Manual chunk creation is labor-intensive |
| Levels can appear handcrafted | Requires substantial chunk library |
| Supports mixed-initiative design | 3D dungeons need far more chunks than 2D |
| Highly predictable quality | May feel repetitive with small libraries |

**Example — Spelunky's generation:**
1. 4×4 grid of rooms (16 total per level), each 8×10 tiles
2. Layout phase: select room templates, define entry/exit
3. Obstacle phase: replace marked chunks with random traps (spikes, webs, arrows)
4. Monster phase: scan for valid placements, generate types using weighted random distributions

### 12.6 Wave Function Collapse (WFC)

**Algorithm:**
1. Define a tile set with adjacency constraints (which tiles can be neighbors)
2. Initialize grid with all tiles in superposition (all possibilities valid)
3. Select the cell with lowest entropy (fewest remaining possibilities)
4. Collapse that cell to a single tile (random selection weighted by frequency)
5. Propagate constraints to neighbors — remove possibilities that violate adjacency rules
6. Repeat until all cells are collapsed or a contradiction is found
7. On contradiction: backtrack or restart

**Combining WFC with BSP:** BSP separates the grid into sections where individual WFC instances run independently, linked through backtracking. This contains BSP's rectangular structure while making each room unique through WFC's tile variation.

**First commercial use:** Caves of Qud (2015+).

**Tradeoffs:**
| Strength | Weakness |
|----------|----------|
| Produces locally coherent results | Can produce contradictions requiring backtracking |
| Designer controls output through adjacency rules | Adjacency rule authoring is complex |
| Highly flexible tile vocabulary | Computationally heavier than simpler methods |
| Naturally creates varied, interesting layouts | Global structure can be hard to control |

### 12.7 Hybrid Approaches

Modern dungeon generators increasingly combine methods:
- **BSP + CA:** BSP for room placement, CA for room interior shaping (organic caves within structured layouts)
- **BSP + WFC:** BSP for macro structure, WFC for tile-level detail within rooms
- **Grammar + Geometry:** Grammar for mission/progression structure, geometric algorithms for spatial realization
- **Prefab + Procedural:** Hand-authored rooms connected by procedurally generated corridors

### 12.8 Comparative Matrix

| Method | Speed | Designer Control | Playability Guarantee | Organic Feel | Complexity |
|--------|-------|------------------|----------------------|--------------|------------|
| BSP | Very Fast | Moderate | High | Low | Low |
| Cellular Automata | Very Fast | Low | Medium | High | Low |
| Agent Digger | Fast | Low | Variable | High | Low |
| Grammar | Moderate | High | High | Medium | High |
| Prefab/ORE | Moderate-Slow | Very High | High | Medium | Medium |
| WFC | Moderate | High | Medium | High | High |

---

## 13. Dungeon Scaling and Difficulty Progression

### 13.1 Difficulty Curve Patterns

**Linear curve:** Difficulty increases at a steady rate. Predictable but can become monotonous. Appropriate for short dungeons.

**Exponential curve:** Difficulty increases slowly at first, then rapidly. Creates a sharp difficulty spike that can frustrate players. Appropriate only when players accumulate power exponentially too.

**Sawtooth/Wave pattern:** Difficulty resets with each new mechanic introduction, then gradually increases as players master that mechanic before resetting again. This is the most widely recommended pattern because it creates micro-narratives of learning within the larger progression.

**Inverse curve:** Difficulty decreases as the player gains power. Common in RPGs with level-scaling problems. Can feel satisfying (power fantasy) or boring (no challenge).

### 13.2 The Flow Channel

Drawing from Csikszentmihalyi's flow theory, effective difficulty stays within the "flow channel" — challenging enough to engage but not so hard as to frustrate:

- **Below the channel:** Boredom — the player's skill exceeds the challenge
- **In the channel:** Flow — optimal engagement
- **Above the channel:** Anxiety/frustration — the challenge exceeds the player's skill

The channel widens as players gain experience — expert players have a wider tolerance for difficulty variation.

### 13.3 Scaling Methods

**Artificial difficulty scaling:**
- Increasing enemy health, defense, attack damage
- Adding more enemies per encounter
- Reducing time limits
- Decreasing resource availability
- Simple to implement but feels "cheap" — enemies become damage sponges

**Designed difficulty scaling:**
- Boss gaining new abilities in later phases
- Different enemy types with distinct behaviors joining fights
- Environmental hazards increasing in complexity
- Requiring coordination of multiple mechanics simultaneously
- Harder to implement but feels "fair" — players learn and adapt

### 13.4 Demonstrating Player Growth

"Don't just make the game harder; show the player they are getting better."

Techniques:
- Reintroduce early enemy types in later dungeons — players destroy them effortlessly, demonstrating growth
- Optional challenge areas test advanced skills beyond the main path
- Speed metrics (clear time comparisons) let players see improvement
- New abilities that trivialize previously difficult encounters provide power fantasy payoff

### 13.5 Dungeon-Specific Scaling Principles

**Within a single dungeon:**
- Start with the weakest enemies near the entrance (both logically and mechanically)
- Increase enemy complexity (not just stats) as players progress deeper
- Place the hardest non-boss encounter in the room before the boss
- Use environmental difficulty (terrain, hazards, lighting) to supplement enemy difficulty
- Rest points should appear after difficulty spikes, not before easy sections

**Across a dungeon sequence (multi-dungeon games):**
- Each dungeon should introduce one new mechanic or enemy type
- Later dungeons remix earlier mechanics in new combinations
- Difficulty floor should rise — Dungeon 5's easiest enemies should be harder than Dungeon 1's mid-tier enemies
- Boss difficulty should escalate in phase complexity, not just stats

---

## 14. Cross-Cutting Principles

### 14.1 The Dungeon as Narrative

Every dungeon tells a story through its design:
- **Who built it?** Architecture, materials, and decoration reveal culture and purpose
- **What happened to it?** Damage, decay, and modification show history
- **Who lives here now?** Current inhabitants and their modifications reveal the present
- **What does the player change?** The player's passage through the dungeon should leave visible marks

### 14.2 The Dungeon as Teacher

Dungeons teach through play:
- Each room introduces or tests a concept
- Early rooms teach; later rooms test; final rooms twist
- The boss examines the full curriculum
- Players should feel smarter at the end, not just stronger

### 14.3 The Dungeon as Economy

Dungeons are resource management systems:
- Health, mana, ammunition, consumables deplete with each encounter
- Rest points and loot partially restore resources
- The dungeon's "budget" is calibrated to the player's total resource pool
- Running out of resources forces retreat or creative problem-solving

### 14.4 The Dungeon as Geography

Dungeons are physical spaces that should feel real:
- Rooms need logical purposes (barracks, storage, temple, laboratory)
- Connections should make architectural sense (doors, corridors, stairs)
- Scale should be consistent (room sizes proportional to their purpose)
- Environmental conditions should flow naturally (water runs downhill, heat rises)

### 14.5 Ten Commandments of Dungeon Design

1. **Every room must have a purpose** — if you can't state what the room does, cut it
2. **Show the lock before the key** — create anticipation, then deliver satisfaction
3. **Alternate intensity** — combat, puzzle, exploration, rest in rhythm
4. **Reward exploration** — optional paths must contain something worth finding
5. **Use the environment** — terrain, lighting, and hazards are not decoration; they're mechanics
6. **Foreshadow the boss** — the dungeon should build toward its climax
7. **Respect the player's time** — minimize pointless backtracking; provide shortcuts
8. **Create spatial memory** — landmarks, distinct rooms, and visual variety help players navigate
9. **Maintain internal logic** — traps protect things, guards patrol routes, architecture serves functions
10. **End strong** — the dungeon's final moments (boss fight, reward, revelation) should be its most memorable

---

## 15. Sources

### Books and Academic Papers
- Liapis, A. "Constructive Generation Methods for Dungeons and Levels" — PCG Book Chapter ([antoniosliapis.com](https://antoniosliapis.com/articles/pcgbook_dungeons.php))
- Johnson, L. et al. (2010) "Cellular automata for real-time generation of infinite cave levels"
- Adams, D. (2002) "Automatic generation of dungeons for computer games"
- Dormans, J. (2010) "Adventures in level design" — Mission/space grammar integration
- van der Linden, R. et al. (2013) "Designing procedurally generated levels" — Gameplay grammar framework
- Smith, G. et al. (2009) "Rhythm-based level generation for 2D platformers"
- Mawhorter, P. et al. (2010) "Procedural level generation using occupancy-regulated extension"
- Csikszentmihalyi, M. "Flow: The Psychology of Optimal Experience"
- "Combining Constructive Procedural Dungeon Generation Methods with WFC" ([sbgames.org](https://www.sbgames.org/proceedings2020/ComputacaoShort/207911.pdf))
- "Dungeon's Room Generation Using Cellular Automata and Poisson Disk Sampling" ([IEEE Xplore](https://ieeexplore.ieee.org/document/9608037/))
- "A Hybrid Approach to Procedural Generation of Roguelike Video Game Levels" ([ACM](https://dl.acm.org/doi/10.1145/3402942.3402945))

### Level Design References
- [The Level Design Book — Typology](https://book.leveldesignbook.com/process/layout/typology)
- [The Level Design Book — Pacing](https://book.leveldesignbook.com/process/preproduction/pacing)
- [Blood Moon Interactive — Pacing and Progression](https://www.bloodmooninteractive.com/articles/pacing-and-progression.html)
- [Game Balance Concepts — Advancement, Progression and Pacing](https://gamebalanceconcepts.wordpress.com/2010/08/18/level-7-advancement-progression-and-pacing/)
- [World of Level Design — Pacing and Gameplay Beats](https://worldofleveldesign.com/categories/wold-members-tutorials/peteellis/level-design-pacing-gameplay-beats-part2.php)
- [Difficulty Curves — davetech.co.uk](http://www.davetech.co.uk/difficultycurves)

### Dungeon Design Articles
- [The Alexandrian — Jaquaying the Dungeon](https://thealexandrian.net/wordpress/13113/roleplaying-games/xandering-the-dungeon-part-3-the-philosophy-of-xandering)
- [The Alexandrian — How to Use a Melan Diagram](https://thealexandrian.net/wordpress/45711/roleplaying-games/xandering-the-dungeon-addendum-how-to-use-a-melan-diagram)
- [Dungeons as Networks — Graph Theory Analysis](https://homicidallyinclinedpersonsofnofixedaddress.com/2023/12/23/dungeons-as-networks/)
- [Beyond Fomalhaut — The Anatomy of a Dungeon Map](http://beyondfomalhaut.blogspot.com/2020/05/blog-anatomy-of-dungeon-map.html)
- [Roleplaying Tips — 5 Room Dungeons](https://www.roleplayingtips.com/5-room-dungeons/)
- [The Angry GM — Megadungeon Room Design](https://theangrygm.com/megadungeon-monday-room-design-1/)
- [All Dead Generations — Dungeon Design Process](https://alldeadgenerations.blogspot.com/2022/12/dungeon-design-process-and-keys.html)
- [Brandes Stoddard — Trap Design](https://www.brandesstoddard.com/2014/04/trap-design/)
- [Critical Hits — Traps, Hazards, & Terrain](https://critical-hits.com/blog/2011/04/27/the-architect-dm-traps-hazards-terrain/)
- [Roleplaying Tips — What's A Hazard? What's A Trap?](https://www.roleplayingtips.com/campaigns/whats-a-hazard-whats-a-trap/)

### Game-Specific Analysis
- [Gamasutra — Depicting the Level Design of a Legend of Zelda Dungeon](https://www.gamedeveloper.com/design/depicting-the-level-design-of-a-legend-of-zelda-dungeon)
- [How to Make an RPG — Zelda Lock and Key](https://howtomakeanrpg.com/r/a/zelda-lock-and-key.html)
- [The Gamer — Dark Souls 1 Interconnected Level Design](https://www.thegamer.com/dark-souls-1-fromsoftwares-magnum-opus-of-interconnected-level-design/)
- [PCGamesN — Undead Burg Level Design Verticality](https://www.pcgamesn.com/dark-souls-remastered/undead-burg-level-design-verticality)
- [Gamasutra — Boss Battle Design and Structure](https://www.gamedeveloper.com/design/boss-battle-design-and-structure)
- [Escape Industries — Boss Fight Anticipation](https://www.escapeindustries.net/elements-good-boss-fight-1-anticipation/)
- [Darkest Dungeon Wiki — Light Meter](https://darkestdungeon.wiki.gg/wiki/Light_Meter)

### Procedural Generation
- [Procedural Dungeon Generator — Algorithm Comparison](https://slsdo.github.io/procedural-dungeon/)
- [Gamasutra — Procedural Dungeon Generation Algorithm](https://www.gamedeveloper.com/programming/procedural-dungeon-generation-algorithm)
- [PulseGeek — Dungeon Generation Algorithms: Patterns and Tradeoffs](https://pulsegeek.com/articles/dungeon-generation-algorithms-patterns-and-tradeoffs/)
- [Shaggy Dev — Lock and Key Dungeon Generation](https://shaggydev.com/2021/12/17/lock-key-dungeon-generation/)
- [Boris the Brave — Lock and Key Dungeons](https://www.boristhebrave.com/2021/02/27/lock-and-key-dungeons/)
- [Grid Sage Games — Procedural Map Generation (Cogmind)](https://www.gridsagegames.com/blog/2014/06/procedural-map-generation/)
- [Roguelike Dev Resources — GitHub](https://github.com/marukrap/RoguelikeDevResources)
- [Shaan Khan — WFC + BSP for Procedural Dungeon Generation](https://medium.com/@ShaanCoding/implementing-wave-function-collapse-binary-space-partitioning-for-procedural-dungeon-generation-2f1a6cc376db)

### Reward Psychology
- [GameDev Gems — Dynamic Reward Systems](https://gamedevgems.com/dynamic-reward-systems-game-design-like-a-pro-2023/)
- [Game Day Roundup — How Game Loot Algorithms Work](https://gamedayroundup.com/game-loot-algorithms/)
- [ScienceDirect — Designing for Curiosity: Treasure Chest Mechanics](https://www.sciencedirect.com/science/article/abs/pii/S1071581925001326)
- [Gamification Part 3: Loot — Playtank](https://playtank.io/2024/05/12/gamification-part-3-loot/)
