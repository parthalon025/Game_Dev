# Game Genre Design Patterns: Comprehensive Research

**Date:** 2026-03-21
**Type:** Deep Research
**Scope:** Genre mechanics, design patterns, hybridization, solo-dev feasibility, accessibility, open source examples

---

## Table of Contents

1. [Roguelike / Roguelite](#1-roguelike--roguelite)
2. [Metroidvania](#2-metroidvania)
3. [Platformer](#3-platformer)
4. [RPG](#4-rpg)
5. [Strategy (RTS / TBS / 4X)](#5-strategy-rts--tbs--4x)
6. [Survival / Crafting](#6-survival--crafting)
7. [Tower Defense](#7-tower-defense)
8. [Visual Novel](#8-visual-novel)
9. [Idle / Incremental](#9-idle--incremental)
10. [Simulation](#10-simulation)
11. [Genre Hybridization](#11-genre-hybridization)
12. [Scope by Genre (Solo Dev Feasibility)](#12-scope-by-genre-solo-dev-feasibility)
13. [Accessibility](#13-accessibility)
14. [Open Source Games to Study](#14-open-source-games-to-study)

---

## 1. Roguelike / Roguelite

**Exemplars:** Hades, Slay the Spire, Dead Cells, The Binding of Isaac, Risk of Rain 2, Enter the Gungeon

### Core Loop

```
Enter Run → Explore Procedural Levels → Combat + Loot → Die (Permadeath) → Meta-Progression → Enter Run
```

### Key Mechanics

- **Procedural Generation:** Levels, enemies, and item placement are randomized each run. This creates infinite replayability but requires careful seed balancing so that no run feels unwinnable or trivially easy.
- **Permadeath:** Death resets the run. In true roguelikes (Nethack, DCSS), all progress is lost. In roguelites (Hades, Dead Cells), permanent meta-progression carries over between runs.
- **Meta-Progression:** The bridge between "punishing" and "addictive." Hades pioneered narrative meta-progression -- the story itself advances with each death, making failure feel like progress. Dead Cells uses permanent cell-currency upgrades. Slay the Spire unlocks new cards across runs.
- **Item Synergies:** The heart of run-to-run variety. The Binding of Isaac has hundreds of items that combine in emergent ways. Slay the Spire's card combos create unique "builds" each run. The best roguelikes make discovering synergies feel like invention.
- **Risk/Reward Tension:** Optional hard rooms, cursed items, elite enemies that drop better loot. The player constantly trades safety for power.

### Design Pitfalls

- **Bad Randomness:** If proc-gen produces unsolvable or trivially easy runs, the system breaks. Solution: seed validation, floor rules (guarantee minimum resources), and weighted randomness.
- **Stale Runs:** Without enough item/enemy variety, runs feel samey by hour 10. The item pool needs to be large enough and synergies deep enough to sustain discovery.
- **Unfair Deaths:** Permadeath demands that every death feel *earned*. If the player can't understand why they died (bad telegraphing, offscreen damage, RNG spikes), frustration replaces challenge.
- **Meta-Progression Inflation:** If permanent upgrades make the game trivially easy, the core challenge erodes. Hades solves this with a Heat system that lets players voluntarily increase difficulty.
- **Content Drought:** Proc-gen is not a substitute for handcrafted content. The best roguelikes have both -- hand-designed room templates shuffled procedurally (Dead Cells), or hand-authored cards in randomized decks (Slay the Spire).

### Eight Rules of Roguelike Design (Gamedeveloper.com)

1. Permanent consequences of failure
2. Procedurally generated environments
3. Randomized items and equipment
4. Turn-based or real-time action combat
5. Character progression within a run
6. Inventory management
7. Exploration and discovery
8. Resource management under scarcity

### Sources

- [GameDev Protips: How To Design A Truly Compelling Roguelike Game](https://medium.com/@doandaniel/gamedev-protips-how-to-design-a-truly-compelling-roguelike-game-d4e7e00dee4)
- [Analysis: The Eight Rules Of Roguelike Design](https://www.gamedeveloper.com/game-platforms/analysis-the-eight-rules-of-roguelike-design)
- [Designing for Mastery in Roguelikes](https://www.gridsagegames.com/blog/2025/08/designing-for-mastery-in-roguelikes-w-roguelike-radio/)
- [The Key Design Elements of Roguelikes](https://code.tutsplus.com/the-key-design-elements-of-roguelikes--cms-23510a)
- [The Roguelike Renaissance and What It Means for Game Design](https://gamedesigning.org/gaming/roguelike/)
- [Roguelites Deconstructed (LinkedIn)](https://www.linkedin.com/pulse/roguelites-deconstructed-svyatoslav-torick-oofgf)

---

## 2. Metroidvania

**Exemplars:** Hollow Knight, Ori and the Blind Forest/Will of the Wisps, Metroid Dread, Castlevania: Symphony of the Night

### Core Loop

```
Explore → Hit Gate → Acquire Ability → Backtrack with New Access → Explore Deeper → Boss Fight → New Ability
```

### Key Mechanics

- **Interconnected World Map:** The entire game world is one contiguous space. Unlike level-based games, the player can (and must) revisit earlier areas. The map itself is a puzzle.
- **Ability Gating:** Progression is locked behind player abilities, not arbitrary keys. A ledge too high to reach becomes accessible after gaining a double-jump. A wall becomes passable after learning a dash. Each ability recontextualizes the entire map.
- **Exploration Rewards:** The world is dense with secrets -- hidden rooms, optional upgrades, lore fragments. Exploration must be intrinsically rewarding, not just a path to the next objective.
- **Difficulty Ramp via Ability Mastery:** New abilities are introduced in safe environments, then tested in combat/platforming challenges that ramp up. The player is taught, then tested, then challenged.
- **Shortcuts and Fast Travel:** Backtracking is essential but can become tedious. Good Metroidvanias provide shortcuts (unlockable doors, warp points) that reward exploration and reduce dead time.

### Design Pitfalls

- **Getting Lost:** The biggest player complaint. Solutions: visible but inaccessible gates that hint at needed abilities, clear map systems, optional waypoints. Hollow Knight's controversial map system (must find the cartographer first) divided players.
- **Backtracking Tedium:** If the player must traverse 10 minutes of cleared rooms to reach a newly accessible area, engagement drops. Solution: place shortcuts and fast-travel strategically.
- **Ability Bloat:** Too many abilities confuse players and make gating opaque. Each new ability should be immediately useful and clearly communicated.
- **Soft-Lock Risk:** With non-linear exploration, it's possible for players to reach areas they can't escape. Thorough playtesting of all ability-state combinations is essential.
- **Map Readability:** The map must communicate what's explored, what's accessible, and what's gated. Color coding, icons, and room completion indicators all help.

### Map Design Framework

The recommended approach uses a graph-based design: biomes are nodes, abilities are keys, gates are edges. Design the graph first, then build the physical spaces. This ensures the critical path works before level art begins.

Progression gating sequence: decide which mechanics unlock new areas → keep gates visible or hinted from earlier sections → rewards loop (exploration -> reward -> new access -> expanded exploration).

### Sources

- [How to Create Your Own Metroidvania (Dreamnoid)](https://dreamnoid.com/articles/how-to-create-your-own-metroidvania)
- [Making Sense of Metroidvania Game Design (Gamedeveloper)](https://www.gamedeveloper.com/design/making-sense-of-metroidvania-game-design)
- [Metroidvania Game Design (Brave Zebra)](https://www.bravezebra.com/game-design/metroidvania/)
- [How to Design a Great Metroidvania Map (PC Gamer)](https://www.pcgamer.com/how-to-design-a-great-metroidvania-map/)
- [The Foundation of Metroidvania Design (Gamedeveloper)](https://www.gamedeveloper.com/design/the-foundation-of-metroidvania-design)
- [A Framework for Metroidvania Games (ResearchGate)](https://www.researchgate.net/publication/346540910_A_Framework_for_Metroidvania_Games)

---

## 3. Platformer

**Exemplars:** Celeste, Super Meat Boy, Super Mario Bros. Wonder, Hollow Knight (platformer-Metroidvania hybrid)

### Core Loop

```
Navigate Obstacles → Execute Precise Inputs → Reach Goal / Checkpoint → Repeat with Increased Difficulty
```

### Key Mechanics

- **Movement Feel ("Game Feel"):** The single most important element. Movement must feel responsive, predictable, and satisfying. Key variables:
  - **Acceleration curve:** Short acceleration = snappy (Super Meat Boy, Celeste). Long acceleration = weighty (Mario, Sonic). Neither is "better" -- it depends on the game's identity.
  - **Input latency:** Must be under 100ms. The delay between button press and visible response is the #1 determinant of "tight" vs. "floaty."
  - **Coyote time:** A few frames of grace period after leaving a platform edge where the player can still jump. Nearly universal in modern platformers.
  - **Jump buffering:** Registering a jump input slightly before landing. Prevents "I pressed jump but nothing happened" frustration.
  - **Variable jump height:** Holding the jump button = higher jump. Tapping = short hop. Gives the player fine control.

- **"Juice":** Screen shake, particles, hit-stop, sound effects, camera movements that make actions feel impactful. Critical for engagement but dangerous as a crutch -- juice must amplify good mechanics, not mask bad ones.

- **Level Design:** The art of teaching through play. Each level should introduce one idea, let the player practice it safely, then combine it with previous ideas in increasingly challenging ways. Mario's level design philosophy is the gold standard.

- **Difficulty Curves:** Precision platformers (Celeste, SMB) are inherently hard. The key is making failure feel fair and recovery fast. Short levels, instant respawns, frequent checkpoints.

### Design Pitfalls

- **Floaty Controls:** If movement feels imprecise or delayed, the entire game fails. Responsiveness must come first, before visual polish.
- **Over-Juicing:** "Juice crosses the line when it becomes the primary focus, overshadowing fundamental game design principles like clear communication and tight controls." Visual effects that obscure gameplay are worse than no effects.
- **Difficulty Walls:** Sudden spikes in difficulty without gradual escalation cause player abandonment. The curve should be smooth with optional hard content for mastery seekers.
- **Camera Problems:** In fast-paced platformers, the camera must anticipate player movement. Bad camera positioning causes unfair deaths.
- **Pixel-Perfect Requirements:** If a jump requires frame-perfect precision, most players will fail. Reserve pixel-perfect challenges for optional content.

### Movement Physics Checklist

| Parameter | Description | Typical Range |
|-----------|-------------|---------------|
| Gravity | Downward acceleration | 20-60 units/s^2 |
| Jump velocity | Initial upward speed | 8-15 units/s |
| Max fall speed | Terminal velocity cap | 15-25 units/s |
| Run speed | Horizontal max velocity | 6-12 units/s |
| Acceleration | Time to max speed | 0.05-0.3 seconds |
| Coyote time | Grace frames after edge | 3-8 frames |
| Jump buffer | Pre-land input window | 3-6 frames |

### Sources

- [Platformer Controls: How to Avoid Limpness and Rigidity (Gamedeveloper)](https://www.gamedeveloper.com/design/platformer-controls-how-to-avoid-limpness-and-rigidity-feelings)
- [Platformer Game Design: Definition, Fundamentals, Mechanics](https://gamedesignskills.com/game-design/platformer/)
- [Smooth Jumping for Platformers (Mega Cat Studios)](https://megacatstudios.com/blogs/retro-development/smooth-jumping-for-platformers)
- [Game Feel Is King (Wayline)](https://www.wayline.io/blog/game-feel-is-king)
- [The Perils of Over-Juicing (Wayline)](https://www.wayline.io/blog/the-perils-of-over-juicing)
- [Designing Game Feel (arXiv paper)](https://arxiv.org/pdf/2011.09201)

---

## 4. RPG

**Exemplars:** Baldur's Gate 3, Disco Elysium, Final Fantasy series, Divinity: Original Sin 2, Persona 5

### Core Loop

```
Explore World → Encounter Challenge (Combat/Social/Puzzle) → Gain XP/Loot → Level Up / Upgrade → Deeper Story → Explore
```

### Key Mechanics

- **Character Systems:** The backbone of any RPG. Core stats (Strength, Dexterity, Intelligence, etc.) drive all interactions. Stats can be:
  - **Direct:** Health, Damage, Defense -- fundamental trio
  - **Derived:** Dodge chance (from Dexterity), spell power (from Intelligence)
  - **Soft:** Charisma affecting dialogue options, Perception revealing hidden items

- **Combat Systems:**
  - **Turn-Based:** Strategic, allows complex decision-making. Persona, early Final Fantasy, Into the Breach. Player controls timing completely.
  - **Real-Time with Pause:** Baldur's Gate (original), Pillars of Eternity. Blends action with strategy.
  - **Action RPG:** Dark Souls, Elden Ring. Skill-based combat with RPG progression. Requires tight controls (see Platformer section).
  - **Tactical:** Divinity: Original Sin 2, XCOM. Grid-based positioning, environmental interactions, ability combos.

- **Quest Design:**
  - **Main Quests:** Drive the narrative forward. Should feel consequential.
  - **Side Quests:** Flesh out the world. Best when they connect to themes, characters, or systems -- not just "kill 10 rats."
  - **Branching Quests:** Player choices affect outcomes. Disco Elysium exemplifies this -- almost every interaction branches based on stats and choices.

- **Inventory and Loot:**
  - Weight/slot limits force prioritization
  - Loot tiers (common/rare/epic/legendary) provide dopamine hooks
  - Crafting integration (gathered materials → useful items)
  - The "full inventory" problem: if inventory management becomes the primary activity, something is wrong

- **Dialogue Systems:**
  - **Branching Trees:** Classic approach. Player selects from options, each leading to different branches.
  - **Skill Checks:** Disco Elysium and BG3 gate dialogue options behind stats. High Charisma opens persuasion paths. Creates meaningful build diversity.
  - **Reputation/Relationship:** Actions affect NPC attitudes. Persistent consequences make choices feel real.

### Design Pitfalls

- **Stat Inflation:** If numbers just get bigger without changing gameplay, progression feels hollow. Level 50 should *play* differently than Level 5, not just hit harder.
- **Combat Slog:** Random encounters every 10 steps was acceptable in 1995, not now. Combat must be meaningful -- fewer encounters, each more interesting.
- **Quest Marker Syndrome:** If the player just follows arrows without thinking, exploration is dead. Balance guidance with discovery.
- **Inventory Tetris:** If players spend more time managing inventory than playing, reduce item variety or automate sorting.
- **Scaling Problems:** If enemies scale with the player perfectly, leveling up feels pointless. Some games (Oblivion) were criticized for this. Let the player feel powerful in previously hard areas.

### Stat Design Framework

```
Health = base + (CON × level_modifier)
Damage = weapon_base + (STR or DEX × scaling_factor)
Defense = armor_value + (CON × reduction_modifier)
Hit Chance = base_accuracy + (DEX × accuracy_scaling) - target_evasion
Crit Chance = base_crit + (LCK × crit_scaling)
```

The key insight: **balancing these three components (health, damage, defense) is at the heart of most RPG combat decisions.** Everything else is flavor built on this foundation.

### Sources

- [RPG Game Design: Fundamentals, Patterns, Mechanics](https://gamedesignskills.com/game-design/rpg/)
- [Handrolling an RPG Stat System (Written Realms)](https://blog.writtenrealms.com/stats/)
- [The Craft of Game Systems: Tuning RPG Content (Gamedeveloper)](https://www.gamedeveloper.com/design/the-craft-of-game-systems-tuning-rpg-content)
- [Balancing Stats and Progression in RPG Game Design](https://multigamedev.blogspot.com/2025/02/balancing-stats-and-progression-in-rpg.html)
- [Designing RPG Mechanics for Scalability (Sinister Design)](https://sinisterdesign.net/designing-rpg-mechanics-for-scalability/)
- [Building an RPG Battle System (Gamedeveloper)](https://www.gamedeveloper.com/design/building-an-rpg-battle-system---part-1)
- [RPGs and their Dialogue Systems (Konrad Hughes)](https://konradhughes.com/dev-blog/rpgs-and-their-dialogue-systems)

---

## 5. Strategy (RTS / TBS / 4X)

**Exemplars:** Civilization VI, Into the Breach, StarCraft II, Age of Empires IV, XCOM 2, Stellaris

### Core Loops

**RTS Core Loop:**
```
Gather Resources → Build Structures → Train Units → Scout → Engage Enemy → Expand → Repeat
```

**Turn-Based Strategy Core Loop:**
```
Assess Situation → Plan Actions → Execute Turn → Observe Results → Adapt Strategy → Next Turn
```

**4X Core Loop:**
```
eXplore → eXpand → eXploit → eXterminate (with diplomacy, research, and economy woven throughout)
```

### Key Mechanics

- **Economy Systems:** The engine that drives everything. Resources must be scarce enough to force decisions but available enough to prevent stalling. RTS games prioritize extraction speed and timing; TBS games prioritize allocation across turns.
  - **Macro vs. Micro:** RTS games split skill between base management (macro) and unit control (micro). Great RTS design makes both matter.

- **Tech Trees:** Represent advancement paths. Key design decisions:
  - **Width vs. Depth:** Wide trees (many options per tier) vs. deep trees (long chains of prerequisites). Civilization has both -- wide within eras, deep across them.
  - **Mutual Exclusivity:** Forcing players to choose between branches creates replayability and strategic identity. Into the Breach's mech selection achieves this at a higher level.
  - **Pace:** Tech unlocks must feel impactful. If a research takes 20 turns and grants +5% production, it's not satisfying. Major milestones should visibly change gameplay.
  - **Scale:** Space Empires III has 200+ technologies. Civilization VI has ~80. More is not better -- each tech should represent a meaningful decision.

- **Unit Balance:** Rock-paper-scissors (RPS) is the foundation. Each unit type has strengths and weaknesses:
  - Infantry beats Archers (close range)
  - Archers beat Cavalry (ranged kiting)
  - Cavalry beats Infantry (mobility)
  This creates a "counter" metagame where army composition matters as much as army size.

- **AI Design:** Strategy games live or die by their AI. Key challenges:
  - AI must be competent without cheating (or cheating must be invisible)
  - AI must provide varied challenges, not just "more units"
  - Into the Breach's brilliant solution: show the player exactly what the AI will do next turn, making the game about perfect information decision-making

### Design Pitfalls

- **Decision Paralysis (4X):** Too many options per turn causes analysis paralysis. Solution: meaningful defaults, clear dominant strategies for new players, with depth for experts.
- **Snowballing:** If early advantages compound unstoppably, games feel decided by minute 5 in a 30-minute match. "Catch-up" mechanics (diminishing returns on expansion, alliance systems) help.
- **Turtling:** If defensive play is always optimal, games stagnate. Incentivize aggression through map control resources or timed victory conditions.
- **Micromanagement Hell:** If optimal play requires clicking 300 times per minute, casual players are excluded. Auto-cast abilities, rally points, and patrol orders reduce APM burden.
- **Late-Game Tedium (4X):** Many 4X games are exciting in the first 60% and tedious in the last 40% when victory is already assured. Faster endgame pacing or late-game crises (Stellaris) help.

### Sources

- [4X (Wikipedia)](https://en.wikipedia.org/wiki/4X)
- [RTS Balancing Research (Valdivia)](https://valdiviadev.github.io/RTS-balancing-research/)
- [RTS Design Thought: Control of Economic Processes (Wayward Strategy)](https://waywardstrategy.com/2015/11/23/rts-design-thought-control-of-economic-processes/)
- [RTS Game Design: Fundamentals, Mechanics, Template](https://gamedesignskills.com/game-design/real-time-strategy/)
- [In-Game Economics for Strategy Games (Gamedeveloper)](https://www.gamedeveloper.com/business/in-game-economics-for-strategy-games)
- [Technology Tree (Wikipedia)](https://en.wikipedia.org/wiki/Technology_tree)
- [Innovative Tech Trees in Space Strategy Games (SpaceSector)](https://www.spacesector.com/blog/2009/07/dynamic-and-specialized-technology-research-in-space-strategy-games/)

---

## 6. Survival / Crafting

**Exemplars:** Valheim, Subnautica, Terraria, Rust, Don't Starve, V Rising

### Core Loop

```
Gather Resources → Craft Tools/Items → Build Shelter → Manage Threats (hunger, enemies, environment) → Explore → Gather Better Resources
```

### Key Mechanics

- **Harvesting Loop:** The foundation. Players collect raw materials (wood, stone, ore) to fuel all other systems. The key design challenge: make gathering strategic, not tedious.
  - **Anti-pattern:** "Punching trees" for 20 minutes before doing anything interesting. Players universally complain about early-game resource grinding.
  - **Better approach:** Make gathering itself meaningful (Subnautica's underwater exploration), introduce automation early (Factorio, V Rising), or tie resources to interesting locations (Valheim biome progression).

- **Crafting Loop:** Raw materials become tools, weapons, structures. Progression through crafting tiers (stone → iron → steel) creates tangible power growth.
  - **Recipe Discovery:** Some games hide recipes until materials are found (Subnautica). Others show all recipes upfront (Minecraft). Both work for different design goals.
  - **Crafting Depth:** Simple (2 ingredients → 1 item) vs. complex (multi-step chains with intermediate products). Factorio represents the extreme end of crafting complexity.

- **Base Building:** The "home" players construct. Serves as:
  - Storage hub for resources
  - Defensive position against threats
  - Expression of player creativity
  - Progression marker (tiny hut → fortress)

- **Threat Systems:** What makes it "survival":
  - **Environmental:** Temperature, weather, day/night cycles
  - **Biological:** Hunger, thirst, health, stamina
  - **Hostile:** Enemy attacks, boss encounters, raid events
  - **Exploration Risk:** Venturing further = more danger + better rewards

- **Biome Progression (Valheim model):** Different world regions have different resource tiers and threats. The player must conquer one biome to gain the tools needed for the next. This provides structure without linearity.

### Design Pitfalls

- **Grind Walls:** If progress requires hours of repetitive resource collection, players bounce. Solution: make each gather trip feel like a mini-adventure, not a chore.
- **Inventory Management Overload:** Survival games generate massive amounts of items. Without good sorting, storage, and search systems, inventory management becomes the primary gameplay.
- **Meaningless Survival Mechanics:** If hunger/thirst just mean "eat every 5 minutes or die," they add tedium, not tension. The best survival mechanics create interesting decisions (Do I eat now for healing or save food for the expedition?).
- **Building Without Purpose:** If base building is just cosmetic, it loses appeal. Tie structures to gameplay (workbenches, defense, farming, NPC housing).
- **Multiplayer Balance:** Many survival games struggle to balance solo and group play. Resources balanced for solo feel trivial for groups; group-balanced resources feel impossible solo.

### Sources

- [Survival Game Design: Principles, Examples, Template](https://gamedesignskills.com/game-design/survival/)
- [How to Make a Survival Game: Systems That Work (Retro Style Games)](https://retrostylegames.com/blog/how-to-make-a-survival-game/)
- [Best Survival Crafting Games 2025 (Build Mondays)](https://buildmondays.com/best-survival-crafting-games-in-2025/)
- [Best Survival Crafting Games on PC & Steam 2026 (Rocketbrush)](https://rocketbrush.com/blog/top-crafting-games-for-pc-steam)

---

## 7. Tower Defense

**Exemplars:** Bloons TD 6, Kingdom Rush, Plants vs. Zombies, Mindustry, Defense Grid

### Core Loop

```
Place Towers → Enemies Spawn in Waves → Towers Attack → Earn Currency from Kills → Upgrade/Place More Towers → Harder Waves
```

### Key Mechanics

- **Tower Types & Roles:**
  - **Damage:** High DPS, single-target or AoE
  - **Control:** Slow, stun, knockback -- force enemies to spend more time in kill zones
  - **Support:** Buff nearby towers, debuff enemies
  - **Economy:** Generate extra currency (risky early investment for long-term gain)

- **Tower Synergies:** The strategic depth of TD comes from tower combinations. A slow tower paired with a high-damage tower is more effective than either alone. At higher tiers, branching upgrade paths (rapid-fire variant vs. heavy-hitting variant) create meaningful choices and build diversity.

- **Wave Design:** Waves must escalate in a way that tests different strategies:
  - Early waves: test basic placement and economy
  - Mid waves: introduce special enemy types (fast, armored, flying, healing)
  - Late waves: overwhelm suboptimal builds, reward synergistic setups
  - Wave count per difficulty level should scale (e.g., Easy: 10 enemies, Hard: 40)
  - Advanced: adaptive wave managers that analyze player defenses and deploy counters

- **Map/Pathing Design:**
  - **Fixed Path:** Enemies follow a set route. Tower placement is about positioning along the path. (Bloons TD)
  - **Open Field:** Players create the path with tower placement (maze-building). (Gemcraft, some Bloons maps)
  - **Hybrid:** Fixed entry/exit with open terrain between. Most strategic depth.
  - Choke points, elevation, and terrain variety create interesting placement puzzles.

- **Economy Management:** Players earn currency from kills and must decide: save for expensive towers or spend on cheap towers now? This investment timing is the core strategic tension.

### Design Pitfalls

- **Dominant Strategy:** If one tower type or placement pattern always wins, strategic depth collapses. Solution: enemy variety that counters specific tower types, maps that prevent "one spot" dominance.
- **Passive Gameplay:** If optimal play is "place towers and watch," engagement drops. Active abilities, tower repositioning, and mid-wave decisions keep players involved.
- **Late-Wave Monotony:** If later waves are just "more enemies with more HP," the game becomes a DPS check. Introduce new mechanics, enemy behaviors, and environmental changes.
- **Information Overload:** With many towers, upgrades, and enemy types, new players can be overwhelmed. Progressive unlock systems and clear visual feedback help.
- **Balance Between Difficulties:** The same map and tower set must be fun at Easy and challenging at Hard. Scaling enemy HP/speed isn't enough -- Hard mode should require different strategies, not just "the same but more."

### Sources

- [Balance in TD Games (Gamedeveloper)](https://www.gamedeveloper.com/design/balance-in-td-games)
- [Tower Defense Game Rules Part 1 (Gamedeveloper)](https://www.gamedeveloper.com/design/tower-defense-game-rules-part-1-)
- [Optimizing Tower Defense for Focus and Thinking (Fortress of Doors)](https://www.fortressofdoors.com/optimizing-tower-defense-for-focus-and-thinking-defenders-quest/)
- [A Novel Procedural Content Generation Algorithm for Tower Defense Games (ACM)](https://dl.acm.org/doi/fullHtml/10.1145/3564982.3564993)
- [A NEAT Approach to Wave Generation in Tower Defense Games (PDF)](https://www.open-access.bcu.ac.uk/13568/1/A_NEAT_Approach_to_Wave_Generation_in_Tower_Defense_Games___IMET.pdf)

---

## 8. Visual Novel

**Exemplars:** Doki Doki Literature Club, Phoenix Wright: Ace Attorney, Steins;Gate, Danganronpa, VA-11 Hall-A

### Core Loop

```
Read Narrative → Reach Choice Point → Select Option → Branch to New Path → Continue Reading → Reach Ending
```

### Key Mechanics

- **Branching Narrative:** The defining mechanic. Player choices create divergent storylines leading to multiple endings. Key design decisions:
  - **Meaningful Choices:** Choices must have visible consequences. If all paths converge immediately, choices feel hollow.
  - **Hidden Variables:** Track player decisions via invisible flags/scores that affect later events. Doki Doki uses this to devastating effect.
  - **Branch Complexity:** Full binary branching creates 2^n paths (exponential content). Practical solution: "hub and spoke" structure where branches diverge briefly then reconverge, with final major split near the end.

- **Art Requirements:**
  - **Character Sprites:** Multiple poses and expressions per character (typically 5-15 expressions per character)
  - **Backgrounds:** Scene locations (school, park, bedroom, etc.). Can be photographic with filters, painted, or stylized.
  - **CGs (Computer Graphics):** Full-scene illustrations for key dramatic moments. The most art-intensive asset type.
  - **UI Elements:** Text boxes, menus, save/load screens, choice buttons

- **Music and Sound:** Often underestimated. Music sets emotional tone for every scene. A typical VN needs 10-20 BGM tracks, plus sound effects and possibly voice acting.

- **Text Presentation:** Speed, font, text effects (screen shake, color changes, delays) all contribute to pacing and atmosphere.

### Ren'Py (Primary Tool)

- **Language:** Python-based scripting (easy to learn)
- **Latest Version:** 8.5.0 "In Good Health" (November 2025)
- **Platforms:** Windows, macOS, Linux, Android, iOS, HTML5 (WebAssembly, beta)
- **Market Share:** 65% of top itch.io visual novels in Q1 2025 use Ren'Py
- **Key Features:** Branching story system, save/load, rollback, scene transitions, DLC support, accessibility features
- **Alternatives:** Dialogic (Godot plugin), Ink (narrative scripting by Inkle), Twine (web-based)

### Design Pitfalls

- **Illusion of Choice:** If most choices don't matter, players feel cheated. Even small choices should have some visible effect, even if it's just a different dialogue line.
- **Wall of Text:** Long unbroken passages without visual variety, music changes, or interaction points lose readers. Break up text with visual beats.
- **Art Consistency:** Mixing art styles (different artists for different characters) breaks immersion. Establish a consistent art pipeline early.
- **Completionist Burnout:** If seeing all content requires 10+ playthroughs with minor variations, players give up. Provide skip-read-text features, route guides, or clear branching indicators.
- **Scope Creep on Writing:** A typical VN has 50,000-200,000 words. That's a novel or more. Scope the story before starting art or programming.

### Sources

- [Ren'Py Visual Novel Engine](https://www.renpy.org/)
- [Ren'Py (Wikipedia)](https://en.wikipedia.org/wiki/Ren'Py)
- [14 Free and Open-source Visual Novel Engines for 2025](https://medevel.com/14-free-and-open-source-visual-novel-engines-for-2025/)
- [RenPy Visual Novels Python: Branching Narrative Engines 2025](https://www.johal.in/renpy-visual-novels-python-branching-narrative-engines-2025/)
- [How to Make a Visual Novel Game in 10 Minutes (freeCodeCamp)](https://www.freecodecamp.org/news/use-python-to-create-a-visual-novel/)
- [Best Visual Novel Engines for 2025 (Toxigon)](https://toxigon.com/best-visual-novel-engines)

---

## 9. Idle / Incremental

**Exemplars:** Cookie Clicker, Universal Paperclips, A Dark Room, Kittens Game, Antimatter Dimensions, Melvor Idle

### Core Loop

```
Click/Produce → Earn Currency → Buy Upgrades → Increase Production Rate → (Eventually) Prestige Reset → Restart with Multiplier
```

### Key Mechanics

- **Exponential Mathematics:** The backbone of every idle game. Two opposing forces:
  - **Production:** Grows linearly or polynomially (buy more generators, each adds flat output)
  - **Costs:** Grow exponentially (each upgrade costs X times the previous)
  - Mathematically, exponential growth will always eventually exceed polynomial growth, creating natural "walls" that push players toward new mechanics or prestige.
  - **Cost formula:** `cost(n) = base_cost × multiplier^n` (typical multiplier: 1.07 to 1.15)

- **Prestige Systems:** The crucial mechanic that transforms a simple clicker into a deep game:
  - **Standard formula:** `prestige_currency = (total_lifetime_earnings)^exponent × multiplier` (exponent typically 0.5-0.8)
  - **Diminishing returns:** Each prestige cycle yields less relative gain, encouraging multiple prestiges
  - **Purpose:** Reins growth back into manageable numbers; gives developers a stable number for progression calibration; creates the "ladder climbing" effect where each reset reveals a new layer of systems
  - **Multi-layered prestige:** Advanced idle games have 2-4 prestige layers (e.g., Antimatter Dimensions: Infinity → Eternity → Reality)

- **Offline Progression:** The game produces while the player is away. The "idle" in idle games. Key balance: offline earnings should be meaningful but not equivalent to active play (typically 50-80% of active rate).

- **Discovery/Revelation:** The best idle games hide systems. Universal Paperclips starts as a paperclip clicker and slowly reveals itself as a game about AI existential risk. Cookie Clicker's grandmapocalypse transforms the game's tone. This revelation structure keeps players curious about "what's next."

- **Achievement Systems:** Small, frequent rewards that provide structure, direction, and a sense of accomplishment. Guide player behavior toward discovering new mechanics.

### Mathematical Design Patterns

| Pattern | Formula | Purpose |
|---------|---------|---------|
| Linear production | `output = base + upgrades × bonus` | Early game simplicity |
| Polynomial scaling | `output = base × level^2` | Mid-game growth |
| Exponential costs | `cost = base × 1.1^n` | Creates natural walls |
| Diminishing prestige | `bonus = earnings^0.5` | Prevents runaway growth |
| Soft caps | `effective = value / (1 + value/cap)` | Prevents any single source from dominating |

### Design Pitfalls

- **Empty Numbers:** If numbers go up but nothing changes, boredom sets in. Each order-of-magnitude increase should unlock new mechanics, not just bigger numbers.
- **Wall Too Early:** If players hit an impenetrable wall before discovering the prestige system, they quit. The first wall should be gentle and clearly solvable by the prestige mechanic.
- **Wall Too Late:** If players can progress indefinitely without prestiging, the core mechanic is skipped. Walls must make prestige feel like a relief, not a punishment.
- **No Endgame:** The best idle games have a defined endpoint (Universal Paperclips, A Dark Room). Infinite games without an arc eventually feel pointless.
- **Pay-to-Skip:** Monetizing idle games by selling time skips undermines the core loop. If paying removes the "idle," what's left?

### Sources

- [The Math of Idle Games, Part I (Kongregate)](https://blog.kongregate.com/the-math-of-idle-games-part-i/)
- [The Math of Idle Games, Part II (Kongregate)](https://blog.kongregate.com/the-math-of-idle-games-part-ii/)
- [The Math of Idle Games, Part III (Kongregate/Gamedeveloper)](https://www.gamedeveloper.com/design/the-math-of-idle-games-part-iii)
- [Math -- The Backbone of Idle Games (Medium)](https://medvescekmurovec.medium.com/math-the-backbone-of-idle-games-part-1-f46b54706cf1)
- [The Math Behind Idle Games (GameAnalytics)](https://gameanalytics.com/blog/idle-game-mathematics/)
- [Clicker Games: A Technical Exploration of Incremental System Architecture (Medium)](https://medium.com/@tommcfly2025/clicker-games-a-technical-exploration-of-incremental-system-architecture-b6d842e6963e)
- [How to Make an Idle Game (AppTrove)](https://apptrove.com/how-to-make-an-idle-game/)

---

## 10. Simulation

**Exemplars:** Dwarf Fortress, RimWorld, Factorio, Kerbal Space Program, Cities: Skylines, SimCity

### Core Loop

```
Set Up Systems → Observe Emergent Behavior → Identify Problems → Optimize/Adjust → Expand → Observe New Emergent Behavior
```

### Key Mechanics

- **Systems Modeling:** The game world is driven by interacting systems, not scripted events. Temperature affects crops, which affects food supply, which affects colonist mood, which affects productivity. Every system connects to others.

- **Emergent Behavior:** The magic of simulation games. Simple rules produce complex, unpredictable outcomes:
  - RimWorld: "A colonist's pet dies → colonist enters mental break → starts a fire → burns the food supply → starvation cascade." None of this was scripted; it emerged from system interactions.
  - Dwarf Fortress: So many interacting systems that the game generates its own legends, histories, and civilizations.
  - **Apophenia:** The tendency to perceive connections between unrelated things. Simulation games deliberately leverage this -- players create stories from emergent events that the game didn't intentionally tell.

- **AI Storyteller (RimWorld model):** An algorithm that generates events from a categorized database based on game state statistics. It introduces random elements (raids, weather events, trader visits) to create dramatic arcs without authoring specific narratives. The player's brain does the heavy lifting of story generation.

- **Optimization Puzzles (Factorio model):** The simulation is a giant optimization problem. Players must design efficient production chains, logistics networks, and resource flows. The satisfaction comes from watching a well-designed system run smoothly.

- **Sandbox Freedom:** Players set their own goals. There may be "win conditions" but the real game is the journey. Emergent stories, creative builds, and optimization challenges drive engagement long after any formal objective is complete.

### Simulation Archetypes

| Archetype | Core Fantasy | Example |
|-----------|-------------|---------|
| Colony Sim | Build and manage a community | RimWorld, Dwarf Fortress |
| Factory/Automation | Design efficient production chains | Factorio, Satisfactory |
| City Builder | Plan and grow a city | Cities: Skylines, SimCity |
| Life Sim | Simulate daily life/relationships | The Sims, Stardew Valley |
| Vehicle/Physics | Realistic physics simulation | Kerbal Space Program, BeamNG |
| Tycoon | Build a business empire | Planet Coaster, Two Point Hospital |

### Design Pitfalls

- **Complexity Cliff:** Simulation games can be unapproachable. Dwarf Fortress spent decades without a graphical interface. RimWorld's learning curve is gentler but still steep. Tutorials, tooltips, and progressive system introduction are essential.
- **Performance Death Spiral:** Complex simulations get slower as they grow. Late-game Dwarf Fortress can run at single-digit FPS. Simulation scope must be balanced against computational cost.
- **Shallow Emergence:** If systems don't interact meaningfully, "emergent behavior" is just random noise. Each system should have clear cause-and-effect chains that players can understand and manipulate.
- **Goal Vacuum:** Without some structure (quests, threats, milestones), sandbox freedom can feel aimless. RimWorld's AI storyteller and Factorio's research tree both provide soft direction.
- **Balance Impossibility:** With many interacting systems, perfect balance is unachievable. Accept asymmetry and provide players tools to self-balance (difficulty settings, scenario editors).

### Sources

- [Deep Emergent Play: A RimWorld Case Study (Steemit)](https://steemit.com/gaming/@loreshapergames/deep-emergent-play-a-case-study)
- [How RimWorld Fleshes Out the Dwarf Fortress Formula (Gamedeveloper)](https://www.gamedeveloper.com/design/how-i-rimworld-i-fleshes-out-the-i-dwarf-fortress-i-formula)
- [Systems-Based Game Design in Dwarf Fortress (Thesis, PDF)](https://www.theseus.fi/bitstream/handle/10024/814557/Lehner_Niilo.pdf)
- [Unlocking Emergent Gameplay (Number Analytics)](https://www.numberanalytics.com/blog/ultimate-guide-emergent-gameplay-game-design)
- [Emergent Gameplay (Wikipedia)](https://en.wikipedia.org/wiki/Emergent_gameplay)

---

## 11. Genre Hybridization

### Proven Genre Combinations

| Hybrid | Combination | Example | Why It Works |
|--------|-------------|---------|-------------|
| **Roguelike Deckbuilder** | Roguelike + Card Game | Slay the Spire, Balatro | Card combos = item synergies; deck = build identity; runs are short and varied |
| **Bullet Heaven / Survivors-like** | Roguelike + Auto-shooter | Vampire Survivors, Brotato | Simplifies input (movement only) while maintaining build complexity |
| **Metroidvania-Soulslike** | Metroidvania + Action RPG | Hollow Knight, Salt & Sanctuary | Exploration gating + challenging combat + RPG progression |
| **Roguelike + Factory** | Roguelike + Automation | Shapez 2, Dome Keeper | Each run = a new optimization puzzle |
| **RPG + Visual Novel** | RPG + Narrative | Persona 5, Fire Emblem | Story drives combat motivation; characters have both narrative and mechanical identity |
| **Tower Defense + RTS** | TD + Real-Time Strategy | They Are Billions, Mindustry | Build defense + manage economy + control units |
| **Survival + City Builder** | Survival + Colony Sim | Frostpunk, RimWorld | Individual survival decisions at colony scale |
| **Idle + Roguelike** | Incremental + Permadeath | Melvor Idle, Legends of Idleon | Prestige = meta-progression; idle gains = run progress |
| **Bullet Heaven + Base Building** | Auto-shooter + Building | Zoomageddon | Fuses Vampire Survivors combat with Forager/Cult of the Lamb base building |
| **Bullet Heaven + Deckbuilding** | Auto-shooter + Card Game | Hordes of Fate | Card draws replace upgrade menus; deck synergies add depth |
| **Roguelike + Civilization** | Roguelike + 4X | Spinera | Build a civilization using randomized slot-machine mechanics |

### How to Identify Compatible Genre Mechanics

1. **Shared Core Tension:** Both genres should create the same emotional arc. Roguelikes and deckbuilders both produce "will this build work?" tension. That's why they combine naturally.
2. **Complementary Loops:** One genre provides the moment-to-moment engagement (combat, clicking, movement); the other provides the session-to-session progression (builds, unlocks, narrative). They should operate at different time scales.
3. **Reduced Complexity per Genre:** A hybrid takes the *best* mechanic from each genre, not all of them. Slay the Spire has roguelike structure but not proc-gen levels. It has card game mechanics but not PvP. Trimming is essential.
4. **Novelty Through Combination:** The hybrid should produce gameplay that neither genre alone can achieve. If you can remove one genre and the game still works the same, it's not a true hybrid -- it's garnish.

### Innovation Through Fusion

The "Survivors-like" genre didn't exist before Vampire Survivors (2022). It emerged by combining:
- Roguelike meta-progression
- Bullet-hell visual language (inverted -- you're the source of bullets)
- Extreme simplification of controls (movement only)
- Auto-aim removing aiming skill, making build strategy the sole differentiator

This created a genre so accessible and compelling that it spawned hundreds of imitators and several innovations (3D exploration, deckbuilding, base building hybrids).

The lesson: **innovation often comes from removing a genre's assumed requirement** (aiming in a shooter, manual attacks in an RPG) while keeping its strategic depth.

### Sources

- [The Best Roguelike Deckbuilders (Rogueliker)](https://rogueliker.com/roguelike-deckbuilders/)
- [How Vampire Survivors Built Its Own Genre (Epic Games Store)](https://store.epicgames.com/en-US/news/vampire-survivors-built-genre-autoshooter-bullet-heaven)
- [Vampire Survivors-like (Wikipedia)](https://en.wikipedia.org/wiki/Vampire_Survivors%E2%80%93like)
- [Bullet Heaven Games Like Vampire Survivors (Rogueliker)](https://rogueliker.com/bullet-heaven-games-like-vampire-survivors/)
- [Zoomageddon: Combining Bullet Heaven with Base Building](https://irsyadr.com/work/zoomageddon/)
- [Slay the Spire 2 Early Access Features (PC Gamer)](https://www.pcgamer.com/games/roguelike/slay-the-spire-2-early-access-features/)

---

## 12. Scope by Genre (Solo Dev Feasibility)

### Feasibility Rankings

| Rank | Genre | Solo Feasibility | Typical Dev Time (MVP) | Complexity | Notes |
|------|-------|-----------------|----------------------|------------|-------|
| 1 | **Idle/Incremental** | Excellent | 1-3 months | Low | Minimal art. Math + UI. Can launch on web. |
| 2 | **Visual Novel** | Excellent | 2-6 months | Low-Medium | Writing-heavy, art needed but can use AI/stock. Ren'Py handles engine. |
| 3 | **Tower Defense** | Good | 3-6 months | Medium | Finite scope, clear mechanics, reusable tower/enemy assets. |
| 4 | **Platformer** | Good | 3-9 months | Medium | Art-light if pixel art. Movement physics takes iteration. Level design is the bottleneck. |
| 5 | **Roguelike/Roguelite** | Good | 6-12 months | Medium-High | Proc-gen reduces content needs but requires robust systems. |
| 6 | **Puzzle/Strategy (small)** | Good | 3-9 months | Medium | Into the Breach was a small team. Chess-like scope is achievable solo. |
| 7 | **Survival/Crafting** | Moderate | 9-18 months | High | Lots of interconnected systems. Art for items, buildings, environments. |
| 8 | **Metroidvania** | Moderate | 9-18 months | High | Large interconnected map = lots of art + careful level design. |
| 9 | **Simulation** | Moderate-Hard | 12-24 months | High | Systems complexity. Performance optimization. Dwarf Fortress took decades. |
| 10 | **RPG** | Hard | 12-24+ months | Very High | Content-heavy: quests, dialogue, characters, combat, items, world. |
| 11 | **Strategy (4X/RTS)** | Very Hard | 18-36+ months | Very High | AI programming, balance, complex UI, massive feature scope. |
| 12 | **Open World** | Nearly Impossible Solo | 24+ months | Extreme | Art, systems, content, performance. Not feasible as a solo MVP. |

### Minimum Viable Version by Genre

- **Idle Game:** One resource, 5-10 upgrades, 1 prestige layer, basic UI. Can launch in browser.
- **Visual Novel:** One route (5-8 hours), 3-5 characters with sprites, 10-15 backgrounds, branching at 3-4 key points.
- **Tower Defense:** 10-15 levels, 5-6 tower types, 8-10 enemy types, 3 difficulty levels.
- **Platformer:** 20-30 levels or 3-4 worlds with 5-8 levels each. One movement mechanic that's polished to perfection.
- **Roguelike:** 5-8 floor types, 15-20 enemy types, 30-50 items/cards, 1-2 playable characters, 1 boss.
- **Survival/Crafting:** 3-4 biomes, 50-100 craftable items, basic building system, 2-3 threat types.
- **Metroidvania:** 5-7 zones, 4-6 core abilities, 3-5 bosses, ~8-12 hours of content.
- **RPG:** 10-15 hours of content, 3-5 party members, 1 main quest line, 5-10 side quests, basic inventory + combat.
- **Strategy:** 3-5 factions, 20-30 unit types, 5-10 maps, functional AI opponent.

### Key Advice for Solo Devs

1. **Scope is the #1 killer.** "Even a small game can take 12-24 months or more to finish if working full-time."
2. **Pick your bottleneck.** Every genre has one: art (Metroidvania), writing (VN/RPG), systems design (simulation), level design (platformer), math (idle). Pick the genre whose bottleneck matches your strength.
3. **Ship early, iterate.** The solo devs who succeed release early access or demo versions and iterate based on feedback. Megabonk, BALL x PIT, and other 2025 solo dev hits all used this approach.
4. **Genre familiarity matters.** Build what you play. Deep genre knowledge is an unfair advantage over someone building in a genre they don't understand.
5. **Art can be outsourced or stylized.** Pixel art, minimalist design, or procedural visuals reduce art burden significantly.

### Sources

- [Top 10 Indie Games of 2025: The Best From Solo Developers (Screen Rant)](https://screenrant.com/best-solo-indie-games-2025/)
- [Entering Indie Games in 2025: A Senior Engineer's Go-to-Market Playbook (Medium)](https://medium.com/design-bootcamp/entering-indie-games-in-2025-a-senior-engineers-go-to-market-playbook-cdc507f3bf0f)
- [Is Indie Game Dev Viable as a Business in 2025? (Positech)](https://www.positech.co.uk/cliffsblog/2025/11/08/is-indie-game-dev-even-viable-as-a-business-in-2025/)
- [Solo Game Dev: From Dreamy Expectations to Harsh Realities (Medium)](https://medium.com/@romain.mouillard.fr/solo-game-dev-lessons-learned-the-hard-way-0720138000bd)
- [Solo Indie Game Development: Is This Working Out? (Indie Games World)](https://indiegamesworld.com/navigating-challenges-solo-indie-game-development/)
- [How Long Does It Take to Develop a Simple Indie Game? (Quora)](https://www.quora.com/How-long-on-average-does-it-take-a-single-person-to-develop-a-relatively-simple-indie-game)

---

## 13. Accessibility

### Xbox Accessibility Guidelines (XAGs)

Microsoft's Xbox Accessibility Guidelines are the industry standard, covering 23 categories. Key guidelines relevant to indie devs:

| Guideline | Requirement | Implementation |
|-----------|-------------|----------------|
| **XAG 102** | Contrast and visual clarity | Minimum contrast ratios for UI text and interactive elements |
| **XAG 103** | Color alone not used to convey info | Redundant coding (shape, pattern, text labels) alongside color |
| **XAG 121** | Customizable controls | Full button remapping in options menu |

### Common Accommodations by Genre

| Genre | Critical Accommodations |
|-------|------------------------|
| **Platformer** | Adjustable speed, assist modes, coyote time increase, infinite lives option |
| **RPG** | Text size scaling, colorblind palette, quest log with objective summaries, adjustable combat speed |
| **Strategy** | Pause capability, undo function, colorblind-safe faction colors, scalable UI |
| **Survival** | Difficulty presets, disable hunger/thirst timers, inventory auto-sort |
| **Visual Novel** | Text speed control, font selection, high-contrast mode, text-to-speech |
| **Action/Roguelike** | One-handed control schemes, aim assist, difficulty modifiers, invincibility toggles |
| **Tower Defense** | Pause between waves, slow-motion mode, colorblind tower/enemy indicators |
| **Idle** | Large click targets, keyboard alternatives to mouse, screen reader support |

### Colorblind Design

- **8% of men and 0.5% of women** have some form of color vision deficiency
- Three main types: **Deuteranopia** (red-green, most common), **Protanopia** (red-green), **Tritanopia** (blue-yellow)
- **Never use color alone** to convey information. Always pair color with shape, pattern, text, or position.
- Provide **pre-set colorblind modes** (Deuteranopia, Protanopia, Tritanopia) AND **custom color pickers** for each category
- Test with colorblind simulation tools before shipping

### Remappable Controls

- Players should be able to rebind **any command to any available input**
- Support **one-handed play** configurations
- Respect platform accessibility features (Xbox Adaptive Controller, Switch accessibility settings)
- Allow **analog sensitivity adjustment** for joysticks
- Consider **switch access** and **gesture-free input** modes

### Difficulty Options Best Practices

- Difficulty should be **adjustable during gameplay**, not just at start
- Avoid punitive language ("Easy Mode" vs. "Relaxed" or "Story Mode")
- Granular options beat broad presets -- let players tune specific aspects
- **Never gate content behind difficulty** -- all players should be able to experience the full game

### Case Study: Celeste's Assist Mode

Celeste is the gold standard for accessible difficulty in a challenging game:

- **Game Speed:** Adjustable from 50% to 100% -- gives more reaction time without changing level design
- **Infinite Stamina:** Removes the wall-cling timer, allowing unlimited wall navigation
- **Air Dashes:** Increase from 1 to 2 (or infinite), reducing precision requirements
- **Invincibility:** Removes damage entirely for players who want the platforming without the punishment
- **Chapter Skip:** Allow skipping any chapter entirely

**Key Design Decisions:**
1. **No stigma:** The game presents Assist Mode with a message acknowledging that "Celeste is meant to be challenging... but we understand that every player is different." No achievements are disabled, no content is locked.
2. **Granular, not binary:** Players can enable specific assists without taking all of them. Someone might use slow speed but keep normal stamina.
3. **Always available:** Can be toggled at any time during gameplay, not just at the start.
4. **Learning tool, not crutch:** The gradual assistance helps players build skills rather than bypass them entirely.

**Industry Impact:** Celeste proved that accessibility options don't undermine a game's identity as "hard." It's frequently cited as the model for how difficulty and accessibility can coexist.

### Five Features Every Game Should Have (Nintendo Life)

1. **Subtitle options** (size, background, speaker labels)
2. **Remappable controls**
3. **Colorblind/high-contrast modes**
4. **Difficulty options** that can be changed mid-game
5. **Adjustable UI scale**

### Sources

- [Xbox Accessibility Guidelines (Microsoft)](https://learn.microsoft.com/en-us/gaming/accessibility/guidelines)
- [Xbox Accessibility Guideline 103 (Microsoft)](https://learn.microsoft.com/en-us/gaming/accessibility/xbox-accessibility-guidelines/103)
- [Game Accessibility Guidelines](https://gameaccessibilityguidelines.com/full-list/)
- [Celeste Assist Mode (Game Accessibility Guidelines)](https://gameaccessibilityguidelines.com/celeste-assist-mode/)
- [Celeste and Accessibility Settings in Video Games (UCSD)](https://knit.ucsd.edu/audiovisual/2019/03/11/celeste-and-accessibility-settings-in-video-games-by-jodie-lim/)
- [Celeste and the Case for Accessibility Options (Goomba Stomp)](https://goombastomp.com/celeste-accessibility-options/)
- [The Small But Important Change Celeste Made to Its Celebrated Assist Mode (Vice)](https://www.vice.com/en/article/celeste-assist-mode-change-and-accessibility/)
- [Colorblind Accessibility in Video Games (Gamers Experience)](https://www.gamersexperience.com/colorblind-accessibility-in-video-games-is-the-industry-heading-in-the-right-direction/)
- [5 Accessibility Features That Every Game Should Have (Nintendo Life)](https://www.nintendolife.com/features/5-accessibility-features-that-every-game-should-have)
- [Video Game Accessibility: Examples & Best Practices (Accessibly)](https://accessiblyapp.com/blog/video-game-accessibility/)
- [Accessible Games for All: Inclusive Designs in 2026 (TalkyTechNews)](https://www.talkytechnews.com/accessible-games-for-all-inclusive-designs-in-2026/)
- [Accessibility Feature Tags (Microsoft)](https://learn.microsoft.com/en-us/gaming/accessibility/accessibility-feature-tags)

---

## 14. Open Source Games to Study

### Tier 1: Production-Quality Games (Study Architecture + Systems)

| Game | Genre | Language | GitHub | What to Learn |
|------|-------|----------|--------|---------------|
| **Cataclysm: Dark Days Ahead** | Roguelike/Survival | C++ | [CleverRaven/Cataclysm-DDA](https://github.com/CleverRaven/Cataclysm-DDA) | Procedural world gen, crafting systems, item interactions. 1000+ contributors. |
| **NetHack** | Roguelike | C | [NetHack/NetHack](https://github.com/NetHack/NetHack) | Classic dungeon generation, item identification, complex game rules. Active since 1987. |
| **Dungeon Crawl Stone Soup** | Roguelike | C++ | [crawl/crawl](https://github.com/crawl/crawl) | Turn-based combat balance, religion/god systems, monster AI. |
| **0 A.D.** | RTS | C++ | [0ad/0ad](https://github.com/0ad/0ad) | RTS engine architecture, pathfinding, AI, economy systems. |
| **Battle for Wesnoth** | TBS | C++ (v1) / Godot (v2) | [wesnoth/wesnoth](https://github.com/wesnoth) | Turn-based combat, campaign scripting, mod support, AI. v2.0 being rebuilt in Godot. |
| **Mindustry** | Tower Defense/Factory | Java | [Anuken/Mindustry](https://github.com/Anuken/Mindustry) | Tower defense + automation hybrid, conveyor systems, wave design. |
| **Veloren** | Voxel RPG | Rust | [veloren/veloren](https://github.com/veloren/veloren) | Open-world RPG architecture, ECS, multiplayer, procedural terrain. |
| **OpenRA** | RTS | C# | [OpenRA/OpenRA](https://github.com/OpenRA/OpenRA) | Classic RTS remake, unit AI, fog of war, network code. |

### Tier 2: Smaller / Educational Games (Study Specific Mechanics)

| Game | Genre | Language | What to Learn |
|------|-------|----------|---------------|
| **Brogue** | Roguelike | C | Minimalist roguelike design, elegant dungeon generation, lighting systems |
| **Celeste Classic 2** | Platformer | PICO-8/Lua | Tight platformer controls in minimal code |
| **SuperTuxKart** | Racing | C++ | 3D game engine, physics, track design |
| **Endless Sky** | Space Trading | C++ | Economy simulation, procedural story generation |
| **Cataclysm: BN** | Roguelike/Survival | C++ | Fork of CDDA with different design philosophy -- compare approaches |
| **Liblast** | FPS | GDScript (Godot 4) | Multiplayer FPS in Godot, full open-source toolchain |

### Tier 3: Game Off / Jam Games (Study Creative Mechanics)

GitHub's annual Game Off produces hundreds of open-source games. The 2025 edition (theme: WAVES) produced 700+ submissions, all with source code available. These are excellent for studying:
- Creative mechanic design
- Small-scope game completion
- Rapid prototyping patterns

### Curated Lists for Further Exploration

- [Open Source Games List (bobeff)](https://github.com/bobeff/open-source-games) -- comprehensive, categorized by genre
- [Awesome Open Source Games (michelpereira)](https://github.com/michelpereira/awesome-open-source-games)
- [Games on GitHub (leereilly)](https://github.com/leereilly/games)
- [Roguelike Dev Resources (marukrap)](https://github.com/marukrap/RoguelikeDevResources) -- roguelike-specific tools, tutorials, and source code
- [Magic Tools (ellisonleao)](https://github.com/ellisonleao/magictools) -- game development resources across all genres
- [Awesome Godot (godotengine)](https://github.com/godotengine/awesome-godot) -- plugins, scripts, and add-ons

### Sources

- [Open Source Games (bobeff/GitHub)](https://github.com/bobeff/open-source-games)
- [Awesome Open Source Games (GitHub)](https://github.com/michelpereira/awesome-open-source-games)
- [Roguelike Dev Resources (GitHub)](https://github.com/marukrap/RoguelikeDevResources)
- [Games on GitHub (leereilly)](https://github.com/leereilly/games)
- [The Latest on Open Source Games (GitHub Blog)](https://github.blog/open-source/gaming/)
- [Lessons from Open-Source Game Projects (DEV Community)](https://dev.to/mrsth/lessons-from-open-source-game-projects-2a38)
- [Awesome Godot (GitHub)](https://github.com/godotengine/awesome-godot)
- [Libregamewiki: Roguelike Games](https://libregamewiki.org/Roguelike_games)

---

## Cross-Cutting Design Principles

### The Core Loop Framework

Every genre follows the same meta-structure:
```
Challenge → Action → Reward → Progression → (Harder) Challenge
```

The genre determines what each element looks like:
- **Roguelike:** Challenge = enemies, Action = combat, Reward = items, Progression = run power
- **Platformer:** Challenge = obstacle, Action = movement, Reward = checkpoint, Progression = new mechanics
- **Idle:** Challenge = wall, Action = upgrade, Reward = faster numbers, Progression = prestige layer
- **Strategy:** Challenge = opponent, Action = planning, Reward = territory, Progression = tech tree

If the core loop isn't fun in isolation, no amount of meta-systems will save the game.

### The Meta Loop

While the core loop keeps a player engaged for 5 minutes, the meta loop keeps them playing for 5 months:
- **Session-level:** What draws the player back tomorrow? (Daily rewards, unfinished runs, narrative cliffhangers)
- **Campaign-level:** What keeps them playing for weeks? (Unlockable content, mastery goals, community)
- **Identity-level:** Why do they tell friends about it? (Unique stories, creative expression, achievement)

### Universal Design Principles

1. **Teach through play, not tutorials.** The best games introduce mechanics through level design, not text boxes.
2. **Failure should be informative.** Every death or loss should teach the player something.
3. **Respect the player's time.** Minimize dead time, loading screens, and mandatory repetition.
4. **Depth over breadth.** 5 deeply interactive systems beat 50 shallow ones.
5. **The first 5 minutes matter most.** If the game isn't compelling in the first session, players won't return.
