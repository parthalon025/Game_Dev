# Game Dev Research: Genres & Design Patterns

**Agent:** game-genres-research
**Date:** 2026-03-21
**Scope:** Genre deep dives, hybridization, accessibility, open source examples
**Confidence:** High (established domain, extensive reference material)
**Cynefin Domain:** Complicated — clear cause-effect but requires expertise to navigate tradeoffs

---

## Table of Contents

1. [Genre Deep Dives](#genre-deep-dives)
   - [1. Roguelike / Roguelite](#1-roguelike--roguelite)
   - [2. Metroidvania](#2-metroidvania)
   - [3. Platformer](#3-platformer)
   - [4. RPG](#4-rpg)
   - [5. Strategy (RTS/TBS/4X)](#5-strategy-rtstbs4x)
   - [6. Survival / Crafting](#6-survival--crafting)
   - [7. Tower Defense](#7-tower-defense)
   - [8. Visual Novel](#8-visual-novel)
   - [9. Idle / Incremental](#9-idle--incremental)
   - [10. Simulation](#10-simulation)
2. [Genre Hybridization](#genre-hybridization)
3. [Scope by Genre — Solo Dev Feasibility](#scope-by-genre--solo-dev-feasibility)
4. [Accessibility](#accessibility)
5. [Open Source Games to Study](#open-source-games-to-study)
6. [Design Pattern Catalog](#design-pattern-catalog)
7. [Key Takeaways](#key-takeaways)

---

## Genre Deep Dives

### 1. Roguelike / Roguelite

**Core Loop:** Enter run -> explore procedurally generated levels -> fight enemies -> collect items/upgrades -> die -> repeat with (roguelite) or without (roguelike) meta-progression.

**Key Mechanics:**
- **Permadeath** — the defining feature. Death resets the run. Creates high-stakes decision-making where every choice matters. Roguelites soften this with persistent unlocks between runs.
- **Procedural Generation** — levels, enemy placement, loot tables, and encounter sequences are randomized. Keeps each run fresh. The quality of the proc-gen algorithm directly determines replayability.
- **Meta-Progression** — the roguelite innovation. Permanent upgrades, unlockable items added to the loot pool, currency carried across runs. Hades uses Mirror of Night talents; Dead Cells uses cells to unlock weapons permanently. This is the hook that keeps players coming back.
- **Item Synergies** — the emergent gameplay engine. Items that interact with each other create "builds." Risk of Rain 2's item stacking creates exponential power curves. Slay the Spire's card+relic combos create puzzle-like optimization.
- **Run Pacing** — difficulty curves within a single run. Early runs teach mechanics; mid-run tests build viability; late-run demands mastery. Spelunky's world progression (Mines -> Jungle -> Ice Caves -> Temple) provides clear difficulty escalation.

**Design Pitfalls:**
- **Bad RNG feels unfair.** If a player can get a run where no viable build emerges, the proc-gen has failed. Seed quality control is essential — guarantee minimum viable item distribution per run.
- **Meta-progression that trivializes the game.** If permanent upgrades make runs too easy, the core loop loses tension. Hades handles this well: Mirror upgrades are meaningful but never eliminate the need for skill.
- **Content treadmill.** Players consume procedural content faster than you think. If every run feels the same despite randomization, the game dies. Variety in enemy AI, level layout algorithms, and item pools is critical.
- **Opaque synergies.** If players can't understand how items interact, they can't make meaningful decisions. The Binding of Isaac struggles here — hundreds of items with non-obvious interactions. Slay the Spire excels — card effects are explicit and composable.
- **Run length mismatch.** Too short = not enough investment. Too long = death feels punishing and players abandon. 20-40 minutes is the sweet spot for most roguelites. Hades nails this at ~25 minutes per run.

**Reference Games:**
| Game | Key Lesson |
|------|------------|
| **Hades** (Supergiant, 2020) | Narrative integrated into the roguelite loop — death advances story. God boon system creates build diversity. Difficulty options (Heat system) extend endgame. |
| **Slay the Spire** (MegaCrit, 2019) | Deckbuilder + roguelike hybrid. Card draft as loot. Transparent mechanics — every interaction is predictable. Three distinct characters = 3x replayability. |
| **Dead Cells** (Motion Twin, 2018) | Action roguelite with Metroidvania-style exploration. Tight combat feel. Dual-progression: cells for permanent unlocks, scrolls for run power. |
| **Spelunky** (Derek Yu, 2008/2012) | Pure roguelike design. Systemic interactions — physics-based traps, enemies interact with environment. Secrets reward mastery (shortcuts, hidden levels). |
| **Risk of Rain 2** (Hopoo, 2020) | 3D roguelite with time-as-difficulty. Item stacking creates absurd power curves. Multiplayer roguelite — rare and well-executed. |
| **Enter the Gungeon** (Dodge Roll, 2016) | Bullet-hell + roguelite. Massive weapon variety (over 300 guns). Table-flipping as defensive mechanic. |

**Architecture Notes:**
- Run state is typically a flat struct or dictionary — easy to serialize for save/resume.
- Proc-gen levels usually use BSP trees, wave function collapse, or hand-authored room templates with random connection graphs.
- Item systems benefit from a component/modifier pattern — each item applies effects to a shared stat block.
- Seed-based RNG (deterministic from a single seed) enables replays, leaderboards, and daily challenges.

---

### 2. Metroidvania

**Core Loop:** Explore interconnected world -> encounter ability gates -> acquire new abilities -> backtrack to unlock previously inaccessible areas -> fight bosses -> reveal more of the map.

**Key Mechanics:**
- **Interconnected Map** — a single continuous world (or tightly connected zones) where every area connects to multiple others. The map IS the game. Navigation should feel like solving a spatial puzzle.
- **Ability Gating** — the core progression system. Areas are blocked by obstacles that require specific abilities (double jump, wall climb, dash, etc.). This creates non-linear progression paths while maintaining designer-controlled pacing.
- **Exploration Rewards** — hidden rooms, optional upgrades, lore items, shortcuts. The map rewards curiosity. Hollow Knight's charm notches hidden behind false walls. Super Metroid's missile expansions tucked into secret passages.
- **Backtracking** — a feature, not a bug. New abilities recontextualize previously explored areas. Players see a ledge they can't reach, get double jump 3 hours later, and return. This "aha" moment is the genre's signature.
- **Boss Design** — gates between major zones. Bosses test mastery of recently acquired abilities. Hollow Knight's bosses are combat puzzles; each has distinct patterns that reward observation and patience.

**Design Pitfalls:**
- **Getting lost.** Without good map design and visual landmarks, backtracking becomes frustrating wandering. Hollow Knight's map system (buy maps per zone, find cartographer) is elegant but divisive — some players want always-available maps.
- **Excessive backtracking without fast travel.** Once the world is large enough, walking across the entire map to reach a newly-accessible area is tedious. Add fast travel points progressively. Don't add them too early (kills exploration) or too late (kills patience).
- **Ability gating that feels arbitrary.** "You need the red key for the red door" is bad design. "You need the grapple hook to cross this chasm" is good — the ability has intrinsic value beyond gate-opening.
- **Map readability.** The player needs to understand where they've been, where they haven't, and where they might be able to go with new abilities. Color coding, icons for gate types, and percentage-complete indicators help.
- **Combat vs. exploration balance.** Too much combat and it's an action game with a map. Too little and there's no tension during exploration. Hollow Knight strikes the balance: combat encounters are spaced to create tension but don't dominate.

**Reference Games:**
| Game | Key Lesson |
|------|------------|
| **Hollow Knight** (Team Cherry, 2017) | Massive interconnected world. Charm system for build customization. Map-as-discovery (buy/find maps per zone). Exceptional art direction on a small budget. |
| **Ori and the Blind Forest / Will of the Wisps** (Moon Studios, 2015/2020) | Movement-as-joy. Bash mechanic redefines platforming. Emotional narrative woven into level design. |
| **Axiom Verge** (Tom Happ, 2015) | Solo dev. Retro aesthetic with modern design. Glitch mechanics as abilities — creative twist on the formula. |
| **Super Metroid** (Nintendo, 1994) | The genre template. Sequence breaking possible — speedrunners find unintended paths. Atmosphere through environment. |
| **Castlevania: Symphony of the Night** (Konami, 1997) | RPG stats in a Metroidvania. Equipment and leveling add progression beyond abilities. Inverted castle doubles content. |

**Architecture Notes:**
- Map data is typically a tile-based grid with metadata per cell (visited, revealed, has-secret, gate-type).
- Ability gating is best implemented as a tag system — obstacles have required tags, player accumulates tags via abilities.
- Scene/room transitions need careful loading management to maintain the "continuous world" illusion.
- Save systems need to track: player position, abilities acquired, map state, enemies defeated, items collected. Consider save rooms vs. save anywhere.

---

### 3. Platformer

**Core Loop:** Move through levels -> overcome obstacles via jumping/movement -> reach the goal -> progress to next level.

**Key Mechanics:**
- **Movement Feel (Game Feel / Juice)** — the most critical element. How the character responds to input defines the entire experience. Coyote time (jump grace period after leaving a ledge), jump buffering (input registered slightly before landing), variable jump height (hold = higher), acceleration curves — these invisible systems make the difference between "tight" and "floaty."
- **Level Design** — teaches mechanics through play. The "Nintendo school" of design: introduce a mechanic in a safe environment, test it in a simple challenge, combine it with other mechanics, then present the full challenge. Celeste's chapters each introduce one mechanic and explore it fully.
- **Difficulty Curves** — progression from easy to hard within and across levels. Micro-curves (within a level) and macro-curves (across the game). Difficulty should escalate along skill dimensions the player has been trained on.
- **Checkpointing** — how far back the player goes on death. Frequent checkpoints (Celeste: per-screen) = puzzle-like challenge. Sparse checkpoints (Super Meat Boy: per-level, but levels are short) = performance pressure.
- **Collectibles** — optional goals that add depth for skilled players. Stars in Mario, strawberries in Celeste, bandages in Super Meat Boy. Layer difficulty: some collectibles are easy, some require mastery.

**Design Pitfalls:**
- **Floaty controls.** If the player feels disconnected from the character, nothing else matters. Invest heavily in input response. Target: action on the frame of input, not the frame after.
- **Pixel-perfect jumps without visual clarity.** If the player can't judge distances, precise platforming becomes trial-and-error. Clear edges, consistent tile sizes, and readable backgrounds are essential.
- **Difficulty spikes.** A sudden jump in difficulty breaks flow. Test with fresh players — what feels "medium" to you as the developer is often "hard" to a new player.
- **Visual noise.** Backgrounds that interfere with foreground readability. Parallax is great; parallax that obscures platforms is not. Layer separation through contrast, saturation, and detail level.
- **One-mechanic monotony.** If the entire game is "jump over gaps," it gets stale. Combine mechanics, introduce new ones, vary the challenge type (timing, precision, puzzle, combat).

**Reference Games:**
| Game | Key Lesson |
|------|------------|
| **Celeste** (Matt Thorson, 2018) | Perfect difficulty curve. Assist mode as accessibility gold standard. Narrative integrated into mechanics (anxiety = difficulty). Death counter normalizes failure. |
| **Super Meat Boy** (Team Meat, 2010) | Instant respawn eliminates frustration. Short levels = rapid iteration. Replay showing all attempts = celebration of the journey. |
| **Super Mario Bros. series** (Nintendo) | Level design as teaching tool. World themes create variety. Power-ups as difficulty modulation (mushroom = extra hit). |
| **Hollow Knight** | Platformer + Metroidvania. Proves precise platforming works in exploration contexts. Pogo mechanic (downward slash bounce) adds verticality. |
| **N++** (Metanet, 2015) | Physics-based movement. Momentum and inertia as mechanics. Thousands of levels. Level editor extends longevity. |

**Architecture Notes:**
- Physics should be framerate-independent (fixed timestep with interpolation). Variable timestep creates inconsistent jump heights across hardware.
- Input buffering: store inputs for 3-6 frames, consume on next valid frame. Prevents missed jumps on imprecise timing.
- Coyote time: allow jumps for 3-8 frames after leaving a platform. Players don't notice the grace period but feel the responsiveness.
- Tile-based collision is simpler and more predictable than physics-engine collision for platformers. Many top platformers use custom collision, not Unity/Godot physics.
- Camera systems matter enormously. Look-ahead (camera leads in movement direction), vertical deadzone (camera doesn't track small vertical movement), and smooth following (lerp, not snap) all contribute to feel.

---

### 4. RPG

**Core Loop:** Explore world -> encounter story/quests -> engage in combat -> gain experience/loot -> level up/upgrade character -> unlock new areas/abilities -> deeper story engagement.

**Key Mechanics:**
- **Character Systems** — stats, classes, skill trees, equipment. The depth here defines the RPG. Simple (Undertale: LV, AT, DF) to complex (Baldur's Gate 3: full D&D 5e ruleset). The system should create meaningful choices — if one build is always optimal, the system has failed.
- **Combat** — turn-based (classic JRPGs, Divinity: Original Sin 2), real-time (Dark Souls, Diablo), real-time with pause (Baldur's Gate), tactical grid (Fire Emblem, XCOM). Each has tradeoffs: turn-based allows deep strategy but can feel slow; real-time demands skill but limits tactical depth.
- **Quests** — the narrative delivery mechanism. Main quests drive the story; side quests build the world. Good side quests are self-contained stories, not fetch quests. Disco Elysium makes every conversation a quest. The Witcher 3's side quests rival most games' main stories.
- **Inventory/Loot** — items as progression and expression. Equipment with stats, consumables, quest items, crafting materials. Diablo invented the color-coded rarity system (white/green/blue/purple/gold). Inventory management is itself a game — Resident Evil 4's attache case, Diablo's tetris grid.
- **Dialogue Systems** — branching conversations with choices that matter. Disco Elysium: skills as dialogue participants. BG3: dice rolls determine outcomes. Mass Effect: paragon/renegade spectrum. The key: choices should have consequences the player can observe.

**Design Pitfalls:**
- **Stat bloat.** 47 stats that the player can't meaningfully reason about. If a stat doesn't create an interesting decision, remove it. Disco Elysium has 24 skills and every one matters.
- **Level scaling that removes progression feel.** If enemies scale to match the player, leveling up feels meaningless. Skyrim's level scaling is widely criticized. Fixed-level zones (Dark Souls, early Final Fantasy) make progression tangible.
- **Combat that overstays its welcome.** Random encounters every 5 steps in JRPGs. Trash mobs that pose no challenge but take 30 seconds each. Every combat encounter should either teach something, test something, or tell something.
- **Quest marker dependency.** If players can only find objectives by following markers, the world design has failed. Morrowind's text directions forced players to read and observe. Modern RPGs can do both — markers for efficiency, environmental storytelling for immersion.
- **Story/gameplay disconnect.** The narrative says "hurry, the world is ending" while the gameplay lets you fish for 40 hours. Either align urgency or don't create false urgency. BG3 handles this: the tadpole is urgent but the game acknowledges your delays.

**Reference Games:**
| Game | Key Lesson |
|------|------------|
| **Baldur's Gate 3** (Larian, 2023) | D&D ruleset as game system. Systemic interactions (fire + grease = explosion). Companion approval system drives replayability. |
| **Disco Elysium** (ZA/UM, 2019) | No combat. Skills as personality traits that interject in dialogue. Political ideology as character build. Proves RPG doesn't require combat. |
| **Undertale** (Toby Fox, 2015) | Solo dev RPG. Subverts genre expectations. Pacifist/genocide routes. Bullet-hell combat in a turn-based frame. Fourth-wall-breaking narrative. |
| **Divinity: Original Sin 2** (Larian, 2017) | Systemic combat — elements interact physically. Co-op RPG. Origin characters with unique stories. |
| **Chrono Trigger** (Square, 1995) | Multiple endings. No random encounters — enemies visible on map. Combo techs between party members. Time travel as narrative and mechanical device. |

**Architecture Notes:**
- Character data is typically a hierarchical stat system: base stats + modifiers from equipment + modifiers from buffs + modifiers from skills. Compute final values on demand or cache and invalidate on change.
- Quest systems need a state machine per quest (not-started, in-progress stages, completed, failed). Store quest state in a journal/log the player can review.
- Dialogue trees are commonly stored as directed graphs (nodes = text, edges = choices). Tools like Yarn Spinner, Ink, or Twine help author these.
- Save systems for RPGs are complex — world state, quest state, inventory, character stats, NPC states, time-of-day, flags. Consider save file size and load time.
- Combat systems benefit from an entity-component approach — effects as components (Burning, Poisoned, Blessed) that modify behavior each tick.

---

### 5. Strategy (RTS/TBS/4X)

**Core Loop:** Survey situation -> allocate resources -> make strategic decisions -> execute plans -> observe outcomes -> adapt strategy.

**Sub-genres:**

**RTS (Real-Time Strategy):** Continuous time pressure. Build base, gather resources, produce units, attack enemy. StarCraft, Age of Empires, Command & Conquer.

**TBS (Turn-Based Strategy):** Sequential decision-making. Each turn allows analysis and planning. Into the Breach, Advance Wars, XCOM.

**4X (eXplore, eXpand, eXploit, eXterminate):** Grand strategy at civilization scale. Long games (hours to days). Civilization, Stellaris, Endless Legend.

**Key Mechanics:**
- **Economy/Resource Management** — the foundation of strategy. Gathering, spending, and investing resources. Multiple resource types create interesting tradeoffs (Civilization: food, production, gold, science, culture, faith). Resource scarcity drives conflict.
- **Tech Trees** — progression systems that create strategic identity. Linear trees are predictable; branching trees create meaningful choices. Civilization's tech tree is iconic — each path unlocks different capabilities. Into the Breach skips tech trees entirely for a different kind of depth.
- **Unit Design & Balance** — rock-paper-scissors relationships, stat differentiation, synergies between unit types. Hard counters (unit A always beats unit B) vs. soft counters (unit A has advantage against unit B but can lose). Advance Wars' unit balance is a masterclass.
- **Map Control** — territory, vision, choke points, high ground. The map is the strategic canvas. Procedural maps add variety; hand-crafted maps enable competitive balance. Fog of war creates information asymmetry — a core strategic element.
- **Decision Density** — how many meaningful decisions per unit of time. Into the Breach has extraordinary decision density — every move matters, every turn is a puzzle. 4X games have lower density but higher scope.

**Design Pitfalls:**
- **Analysis paralysis in TBS.** Too many options per turn slows gameplay to a crawl. Limit options or make obvious choices obvious. Into the Breach limits to 3 mechs = manageable decision space.
- **Snowballing in RTS/4X.** Early advantage becomes insurmountable. Once a player is ahead in economy, they're ahead in military, which gets them more territory, which grows their economy. Comeback mechanics (Civilization's loyalty system, RTS resource denial strategies) are essential.
- **Micro vs. Macro tension in RTS.** Games that reward clicking speed (APM) over strategic thinking alienate non-competitive players. Some mitigation: rally points, patrol orders, auto-cast abilities.
- **Late-game slog in 4X.** The first 60% of a Civilization game is engaging; the last 40% is often a formality. Once victory is assured, the game should either end quickly or present new challenges. Stellaris' endgame crises address this.
- **UI complexity.** Strategy games need to display enormous amounts of information without overwhelming the player. Layered UI, progressive disclosure (Shneiderman), and smart defaults are critical. Factorio's UI is a masterclass in information density without clutter.

**Reference Games:**
| Game | Key Lesson |
|------|------------|
| **Into the Breach** (Subset Games, 2018) | Perfect information + small decision space = pure strategy. Time travel (undo) as core mechanic. Mech squads as character classes. Every action telegraphed. |
| **Civilization VI** (Firaxis, 2016) | 4X template. District system adds spatial strategy to city building. Cultural victory as non-military win condition. Mod support extends life indefinitely. |
| **Factorio** (Wube, 2020) | Automation as strategy. The factory IS the game. Logistics puzzles emerge from simple rules. Extraordinarily polished — 0.x versions were more stable than most 1.0 releases. |
| **XCOM 2** (Firaxis, 2016) | Tactical TBS with strategic layer. Permadeath for soldiers creates attachment. Procedural missions + timed objectives create urgency. |
| **StarCraft II** (Blizzard, 2010) | Competitive RTS gold standard. Three asymmetric factions. Spectator-friendly design enables esports. |
| **Advance Wars** (Intelligent Systems, 2001) | Accessible TBS. Simple rules, deep strategy. CO powers as strategic wildcards. |

**Architecture Notes:**
- RTS games need efficient spatial data structures — quadtrees or spatial hashing for unit queries, A* or flow fields for pathfinding (flow fields scale better with many units).
- Turn-based games can use simpler architectures — game state as a serializable snapshot, apply-action-and-produce-new-state pattern enables undo/redo trivially.
- AI for strategy games is notoriously difficult. Behavior trees for tactical AI, utility systems for strategic AI. Monte Carlo Tree Search (MCTS) for perfect-information games.
- Replay systems: store input stream (RTS) or action log (TBS) rather than full game state per frame.
- Multiplayer: RTS uses lockstep simulation (all clients run same simulation, only inputs transmitted). TBS can use simpler client-server with state sync per turn.

---

### 6. Survival / Crafting

**Core Loop:** Gather resources -> craft tools/equipment -> build shelter/base -> manage needs (hunger, health, temperature) -> face escalating threats -> explore for better resources -> expand capabilities.

**Key Mechanics:**
- **Resource Gathering** — the foundational activity. Punching trees (Minecraft), mining ore (Terraria), foraging (Don't Starve). Resources should be abundant enough to not frustrate but scarce enough to drive exploration. Tiered resources (wood -> stone -> iron -> diamond) create clear progression.
- **Crafting Systems** — transforming raw materials into useful items. Grid-based (Minecraft's 3x3 grid), recipe-list (most modern survival games), or discovery-based (experiment to find recipes). The crafting tree should have clear progression and meaningful choices.
- **Base Building** — player-created structures for safety, storage, and expression. Structural integrity (Valheim: buildings need support), snap-based placement (Subnautica), or freeform (Minecraft). Bases serve functional and emotional purposes — they're the player's home.
- **Survival Needs** — hunger, thirst, temperature, sanity, oxygen. These create pressure to act rather than idle. Too many needs = micromanagement tedium. Too few = no survival pressure. Subnautica has oxygen + water + food — just enough to matter without dominating gameplay.
- **Threat Escalation** — the world becomes more dangerous over time or in deeper/farther areas. Terraria's boss progression, Valheim's biome difficulty, Don't Starve's seasonal cycles. This prevents the player from "solving" survival and stagnating.

**Design Pitfalls:**
- **Early game grind.** The first 30 minutes must hook the player. If gathering basic materials takes too long, players bounce. Subnautica immediately drops you in an alien ocean with a wrecked ship — the world IS the hook.
- **Inventory tetris.** When half the gameplay is managing inventory space, something has gone wrong. Auto-sorting, stackable items, and progressive storage solutions help. Don't Starve Together's bundling wraps are elegant.
- **Survival mechanics as annoyance.** If hunger/thirst just means "eat every 5 minutes or die," it's a chore, not a mechanic. Needs should create interesting decisions — eat now or save food for the expedition? Build a fire or keep exploring before dark?
- **Aimless mid-game.** After basic survival is solved, what drives the player forward? Bosses (Terraria, Valheim), story (Subnautica), building ambition (Minecraft), or exploration goals. Without a pull, players drift and quit.
- **Multiplayer desync in building.** Survival games are popular in co-op, but shared building/resource systems are technically challenging. Ownership, permission systems, and conflict resolution for simultaneous building need design attention.

**Reference Games:**
| Game | Key Lesson |
|------|------------|
| **Valheim** (Iron Gate, 2021) | Norse mythology setting. Stamina-based combat adds skill to survival. Building system with structural integrity. Boss progression gates biome access. 5-person dev team, millions sold. |
| **Subnautica** (Unknown Worlds, 2018) | Underwater survival. Story-driven survival — rare and effective. No weapons (mostly) — avoidance over combat. Vertical exploration (depth = difficulty). |
| **Terraria** (Re-Logic, 2011) | 2D survival-crafting. Enormous content volume. Boss progression system. "Hardmode" doubles the game after Wall of Flesh. Active development for 10+ years. |
| **Minecraft** (Mojang, 2011) | The genre-definer. Creative mode alongside survival. Redstone as programming language. Mod ecosystem extends the game infinitely. |
| **Don't Starve** (Klei, 2013) | Art style as differentiator. Sanity mechanic adds psychological survival. Seasonal cycles force adaptation. Permadeath adds weight. |

**Architecture Notes:**
- World storage: chunk-based loading (Minecraft's 16x16 chunks, Terraria's sections). Only load/simulate nearby chunks.
- Crafting: recipe database (input items + quantities -> output item). Graph-based tech trees can auto-generate UI.
- Base building: grid-snap or freeform placement with collision checks. Structural integrity requires a force propagation system (BFS from foundations).
- Survival needs: simple tick-based systems (decrement hunger by X per game-minute, apply damage below threshold). Tune values extensively — small changes in drain rates dramatically affect feel.
- Save systems: world state is large. Delta compression (only save changes from default), chunk-based saves, and async autosave are important.

---

### 7. Tower Defense

**Core Loop:** Analyze incoming wave path/composition -> place/upgrade towers -> watch wave execute -> earn currency from kills -> prepare for next wave -> repeat with escalating difficulty.

**Key Mechanics:**
- **Wave Design** — the pacing engine. Waves introduce new enemy types gradually, alternate between "breather" waves and "challenge" waves, and occasionally present puzzle-like compositions (all-fast wave, all-armored wave, boss wave). Wave sequencing IS the difficulty curve.
- **Tower Variety & Synergies** — different damage types (physical, fire, ice, poison), different targeting modes (first, last, strongest, closest), different roles (damage, slow, support). Synergies between towers (slow tower + high-damage tower) create strategic depth.
- **Economy** — currency from kills funds tower placement and upgrades. The core economic decision: build more towers (coverage) vs. upgrade existing towers (power). Some games add income towers (interest, passive generation) creating an invest-vs-spend tension.
- **Maze/Pathing** — two sub-genres. Fixed-path (Kingdom Rush): enemies follow predetermined routes, player places towers alongside. Maze-building (Bloons TD, many desktop TDs): player places towers to CREATE the path, adding a spatial puzzle layer.
- **Upgrade Paths** — towers evolve through upgrades, often with branching paths. Bloons TD 6 has three upgrade paths per tower with a "two-path" limit, creating build decisions. Kingdom Rush has upgrade + ability choices.

**Design Pitfalls:**
- **Solved states.** If one tower layout works for every level, the game has no strategy. Vary enemy compositions, introduce path changes, or add random elements to prevent optimal solutions from being static.
- **Passive gameplay.** If the player just watches after placing towers, engagement drops. Active abilities (Kingdom Rush's hero abilities, Bloons TD's activated powers), mid-wave tower placement, and real-time upgrade decisions keep the player involved.
- **Power creep in upgrades.** If top-tier towers trivialize all content, early towers become irrelevant. Maintain niche roles — cheap towers for early waves, specialized towers for specific enemies, expensive towers for general power.
- **Information overload.** Many enemies on screen with many tower effects creates visual chaos. Clear enemy health bars, distinct tower projectile visuals, and readable damage numbers help.
- **Difficulty cliffs.** Sudden impossible waves that require specific tower compositions the player didn't anticipate. Telegraphing upcoming wave composition (Bloons TD shows next wave) gives the player agency.

**Reference Games:**
| Game | Key Lesson |
|------|------------|
| **Bloons TD 6** (Ninja Kiwi, 2018) | Enormous tower variety. Three upgrade paths per tower with branching. Hero units add active gameplay. Regular content updates maintain engagement. |
| **Kingdom Rush** (Ironhide, 2011) | Polished mobile TD. Fixed paths with tower placement zones. Hero unit provides active control. Clear art style with readable gameplay. |
| **Plants vs. Zombies** (PopCap, 2009) | Lane-based TD. Sun economy (resource generation on the field). Plant variety = tower variety. Humor and personality differentiate. |
| **Dungeon Defenders** (Trendy, 2011) | TD + action RPG hybrid. Build phase then combat phase where players fight alongside towers. Co-op multiplayer. |
| **Arknights** (Hypergryph, 2019) | Gacha + TD. Operators (towers) have unique abilities and classes. Deployment limit forces choices. Story-driven campaign. |

**Architecture Notes:**
- Pathfinding: A* for fixed-path games, flow fields or pre-computed paths for maze-builders. Recalculate paths when player modifies the maze.
- Tower targeting: simple priority system (enum: First, Last, Strongest, Closest) applied to enemies within range (spatial query).
- Wave system: data-driven wave definitions (enemy type, count, spawn interval, path). Store as JSON/YAML for easy tuning.
- Projectile systems: object pooling is essential — hundreds of projectiles per second. Use pools for enemies too.
- Performance: TD games can have hundreds of entities. Spatial partitioning (grid-based for 2D, quadtree for variable sizes) keeps targeting queries fast.

---

### 8. Visual Novel

**Core Loop:** Read narrative text -> view character art and backgrounds -> make choices at branching points -> experience consequences -> reach one of multiple endings.

**Key Mechanics:**
- **Branching Narrative** — the core mechanic. Player choices diverge the story into different routes. Route structures: tree (exponential branching — rarely used pure), parallel routes (choose a character/path early, follow it), flag-based (choices set flags, outcomes determined by flag combinations), flowchart (visible branching with locks/unlocks).
- **Character Art & Sprites** — visual novels are primarily a visual medium despite the name. Character sprites with multiple expressions, poses, and outfits. CGs (full-screen event illustrations) mark important moments. Art quality directly correlates with player engagement.
- **Music & Sound Design** — atmosphere through audio. Each scene/location has a theme. Character themes, tension themes, romantic themes. Sound effects punctuate text (door opening, rain, footsteps). Voice acting in higher-budget titles.
- **Text Presentation** — typewriter effect (characters appear one at a time), text speed options, auto-advance mode, skip mode (for replays to reach different routes), text log (review past dialogue). These quality-of-life features are genre expectations, not luxuries.
- **Affection/Flag Systems** — hidden variables that track player choices. Affection points with characters unlock routes. Flags track story decisions. These systems determine which ending the player reaches.

**Design Pitfalls:**
- **Illusion of choice.** If most choices lead to the same outcome, players feel deceived. Every choice should either affect the narrative or reveal character — ideally both. Even cosmetic choices (how you phrase something) should feel different in the moment.
- **Route lockout frustration.** If reaching certain routes requires non-obvious choices from hours earlier, players get frustrated. Provide hints, route guides, or make route requirements thematically intuitive.
- **Wall-of-text syndrome.** VNs live or die by writing quality. Editing is as important as writing. Cut ruthlessly. Every scene should advance plot, develop character, or establish atmosphere — preferably two of three.
- **Static presentation.** Just text and a static sprite gets boring. Screen effects (shake, flash), sprite movement, dynamic backgrounds, and CGs at key moments maintain visual engagement. Doki Doki Literature Club's visual glitches are unforgettable BECAUSE the rest of the game follows convention.
- **Bad endings that waste time.** If a wrong choice leads to a dead end, the player has to replay hours of content. Quick-save/load, choice rewind, and chapter select mitigate this.

**Reference Games:**
| Game | Key Lesson |
|------|------------|
| **Doki Doki Literature Club** (Team Salvato, 2017) | Free, solo dev. Subverts VN conventions. Meta-narrative (game files as story elements). Marketing as misdirection. Horror within a dating sim framework. |
| **Phoenix Wright: Ace Attorney** (Capcom, 2001) | Investigation + courtroom gameplay. Evidence presentation as mechanics. Humor + drama balance. Proves VNs can have "gameplay" beyond choices. |
| **Danganronpa** (Spike Chunsoft, 2010) | Murder mystery + VN + minigames. Class trial system as interactive debate. Character elimination creates stakes. |
| **VA-11 Hall-A** (Sukeban Games, 2016) | Bartending as choice mechanic — drinks you serve affect conversations. Cyberpunk setting. Small scope, excellent execution. |
| **Steins;Gate** (5pb, 2009) | Phone trigger system — player answers/ignores phone calls to branch story. Science fiction with emotional core. |

**Architecture Notes:**
- **Ren'Py** is the dominant engine for VNs. Python-based, free, cross-platform (including web export). Script-based authoring with built-in features for everything VNs need.
- Story scripting: linear text with branch markers. Ren'Py uses its own scripting language; alternatives include Ink (inkle), Yarn Spinner, or custom parsers.
- Save system: snapshot of script position + all flag/variable values. VNs need many save slots (50+) because players save-scum at choice points.
- Asset pipeline: character sprites as layered images (base + expression + pose + outfit). Compose at runtime to reduce asset count.
- Localization: VNs are text-heavy. Plan for translation from the start — externalize all text strings.

---

### 9. Idle / Incremental

**Core Loop:** Click/interact to generate currency -> buy upgrades that generate currency automatically -> watch numbers grow -> hit a wall -> prestige (reset for permanent multiplier) -> repeat at higher scale.

**Key Mechanics:**
- **Exponential Growth** — the mathematical foundation. Numbers grow from ones to millions to vigintillions. Costs and rewards scale exponentially. The player should always feel on the cusp of the next order of magnitude.
- **Prestige / Ascension Systems** — the core innovation that extended the genre beyond Cookie Clicker's initial novelty. Reset progress in exchange for permanent multipliers. Creates a meta-loop: each "run" is faster than the last. Multiple prestige layers (prestige -> transcendence -> reality in some games) add depth.
- **Idle Earnings** — the game plays itself when the player is away. Offline progress calculation (time elapsed * production rate, with caps or diminishing returns). The player returns to find accumulated resources — a dopamine hit for doing nothing.
- **Automation Progression** — the player starts by clicking manually, then buys auto-clickers, then buys upgrades that boost auto-clickers, then buys prestige multipliers that boost everything. Each layer removes a previous active requirement.
- **Unlock Cascades** — new mechanics, resources, or systems unlock at specific thresholds. Universal Paperclips introduces entirely new game phases. This prevents stagnation and rewards patience.

**Design Pitfalls:**
- **Wall pacing.** Walls (points where progress slows dramatically) are necessary to drive prestige, but if they're too harsh, players quit. If they're too soft, prestige feels unnecessary. Tune walls to occur when the player has "seen everything" at the current tier.
- **Meaningless complexity.** Adding 15 resources and 30 upgrade types doesn't add depth if they don't interact. Each system should create a decision: where to invest next? Which upgrade path to prioritize?
- **No endgame.** Infinite scaling with no goal becomes hollow. Universal Paperclips has a definitive ending — the entire universe is paperclips. Cookie Clicker is more zen. Know which you're building.
- **Pay-to-skip monetization.** Mobile idle games often sell "skip time" or "double production" — this directly monetizes the core mechanic (waiting), which feels exploitative. Ethical monetization: cosmetics, QoL features, or the Paperclips model (free, donation-supported).
- **Number display.** When numbers exceed human comprehension, representation matters. Scientific notation (1.5e15), named numbers (1.5 quadrillion), or custom units (1.5M cookies). Consistency is key.

**Reference Games:**
| Game | Key Lesson |
|------|------------|
| **Cookie Clicker** (Orteil, 2013) | Genre originator (web). Simple premise, deep upgrades. Grandmapocalypse as meta-narrative. Golden cookies as active gameplay. Still updated. |
| **Universal Paperclips** (Frank Lantz, 2017) | Narrative idle game. Three distinct phases. Definitive ending. Explores AI alignment through gameplay. Free, web-based. |
| **Antimatter Dimensions** (Hevipelle, 2017) | Meta-layers of prestige. Dimensions that produce dimensions. Complex endgame. Open source. |
| **A Dark Room** (Doublespeak Games, 2013) | Genre-shifting idle game. Starts as a fire-tending clicker, becomes an RPG, becomes a strategy game. Narrative through systems. |
| **Clicker Heroes** (Playsaurus, 2014) | RPG framing for idle mechanics. Hero leveling, zone progression. Ancient system as prestige layer. |
| **Kittens Game** (bloodrizer, 2014) | Civilization-building idle. Seasonal mechanics, multiple resources, tech tree. Deep and complex. |

**Architecture Notes:**
- Core math: use BigNumber/BigInteger libraries for numbers beyond Number.MAX_SAFE_INTEGER. JavaScript: break_infinity.js or decimal.js. Python: native arbitrary precision integers.
- Offline calculation: `elapsed_time * production_rate` with caps. For complex interactions, simulate in accelerated ticks (e.g., process 1 tick per second of offline time, capped at N ticks).
- Save format: JSON with all game state. Auto-save frequently (every 30-60 seconds). Export save as base64 string for manual backup.
- UI: numbers update every frame or on a timer (100ms is fine). Don't recalculate production rates every frame — cache and recalculate on upgrade purchase.
- Web deployment: HTML5/JavaScript is the standard platform. No install, immediate access. Canvas or DOM-based rendering both work.

---

### 10. Simulation

**Core Loop:** Observe system state -> set parameters/make decisions -> watch system evolve -> respond to emergent events -> optimize toward goals (player-defined or game-defined).

**Key Mechanics:**
- **Systems Modeling** — the simulation IS the game. Interconnected systems (Dwarf Fortress: geology -> hydrology -> ecology -> society -> individual psychology) create emergent behavior that surprises even the developer. Each system should be simple individually but complex in combination.
- **Emergent Behavior** — the signature output. A dwarf goes mad because his favorite cat died because a goblin siege breached the wall because the mason was on break because he was attending a party because morale was high from the last victory. This causal chain was never scripted — it emerged from systems.
- **Agent AI** — individual entities with needs, goals, and behaviors. RimWorld's pawn system: each colonist has traits, skills, relationships, and a need hierarchy. Their autonomous behavior creates stories.
- **Player as Overseer** — the player doesn't directly control entities. They set policies, designate zones, assign priorities, build infrastructure. Entities act autonomously within the player's framework.
- **Narrative Generation** — the combination of systems and agents produces unique stories every playthrough. "Losing is fun" (Dwarf Fortress motto) because the stories of failure are as compelling as success.

**Design Pitfalls:**
- **Opaque systems.** If the player can't understand why something happened, emergent behavior feels random rather than meaningful. Surface the causal chain — RimWorld's "social" tab shows exactly why colonists like or dislike each other.
- **Performance at scale.** Simulations grow in complexity over time. Dwarf Fortress's legendary late-game FPS death. Optimization is a constant battle: spatial partitioning, caching, LOD for AI (distant agents simulate less frequently).
- **UI as barrier to entry.** Dwarf Fortress's ASCII interface was a major barrier for decades. RimWorld's clean UI made the same genre accessible to millions. Invest in UI proportionally to system complexity.
- **Runaway feedback loops.** Positive feedback (success breeds success) can make the game trivially easy. Negative feedback (failure breeds failure) can make recovery impossible. Built-in stabilizers (trade, random events, difficulty scaling) help.
- **Scope creep.** Simulation games are infinite scope by nature — there's always another system to model. Define boundaries. RimWorld doesn't simulate individual organs; it simulates health conditions. The abstraction level is a design choice.

**Reference Games:**
| Game | Key Lesson |
|------|------------|
| **Dwarf Fortress** (Bay 12 Games, 2006+) | The deepest simulation ever built. Every system interacts with every other system. Two decades of development. Free (premium version on Steam with graphics). |
| **RimWorld** (Ludeon Studios, 2018) | Dwarf Fortress accessible. AI Storyteller system (Randy Random, Cassandra Classic, Phoebe Chillax) controls event pacing. Mod support is extraordinary. |
| **Factorio** (Wube, 2020) | Factory as simulation. Logistics network, circuit network, train scheduling — each a simulation layer. The player builds the simulation engine itself. |
| **Oxygen Not Included** (Klei, 2019) | Physics simulation (gas, liquid, heat) as gameplay. Every tile has temperature, pressure, element. Colony survival through engineering. |
| **Cities: Skylines** (Colossal Order, 2015) | City simulation. Traffic, zoning, services. Agent-based simulation (each citizen has a home, job, and commute). Mod support extended its life enormously. |
| **Kerbal Space Program** (Squad, 2015) | Orbital mechanics simulation. Physics-based rocket building. Teaches real aerospace concepts through play. |

**Architecture Notes:**
- ECS (Entity Component System) is the dominant architecture. Entities are IDs, components are data, systems process components. Perfect for simulations with many heterogeneous agents.
- Tick-based simulation: fixed timestep with variable game speed (1x, 2x, 3x, pause). Each system processes its entities per tick.
- Pathfinding at scale: hierarchical pathfinding (room-level, then tile-level), pre-computed flow fields, or navigation meshes. Cache paths and invalidate on world change.
- Save files for simulations are large (Dwarf Fortress saves can be hundreds of MB). Consider compression, delta saves, and async saving.
- Modding support: data-driven design (XML/JSON/Lua for entity definitions, behaviors, recipes) makes modding natural. RimWorld's mod ecosystem is a major selling point.

---

## Genre Hybridization

Hybrid genres combine mechanics from two or more genres to create something greater than the sum. The most successful hybrids identify **compatible core loops** — mechanics that enhance rather than compete with each other.

### Successful Hybrids

#### Roguelike + Deckbuilder: Slay the Spire (2019)
- **What works:** Card drafting replaces item collection. Each card pick is meaningful because the deck is the build. Permadeath gives weight to every card choice. Proc-gen encounters vary the puzzle.
- **Why it works:** Both genres are about build optimization under uncertainty. Cards are just items with clearer interaction rules. The deckbuilder's strategic planning complements the roguelike's tactical adaptation.
- **Spawned:** Monster Train, Inscryption, Roguebook, Griftlands, Across the Obelisk.

#### RPG + Roguelite: Hades (2020)
- **What works:** Narrative persists across deaths. Each run advances story AND unlocks permanent upgrades. Character relationships deepen through repeated interactions. God boons create per-run builds within an RPG framework.
- **Why it works:** Roguelites struggle with narrative because death resets context. Hades made death a narrative device — you're escaping the underworld, so returning makes diegetic sense.
- **Spawned:** Cult of the Lamb (roguelite + management), Hades II, broader acceptance of narrative-driven roguelites.

#### Puzzle + Narrative: Baba Is You (2019)
- **What works:** The rules of the game are objects in the game. "BABA IS YOU" is a pushable sentence. Change the words, change the rules. Each level is a logic puzzle about rewriting the game itself.
- **Why it works:** The puzzle IS the narrative — the player's understanding of what's possible evolves as they encounter new word combinations. Meta-cognition as gameplay.

#### Survival + Building + RPG: Minecraft (2011) / Valheim (2021)
- **What works:** Gather resources (survival), build structures (creative expression), progress through tiers (RPG). Each system feeds the others — better tools enable better gathering, better resources enable better building, better buildings enable safer exploration.
- **Why it works:** The three loops operate at different timescales. Gathering is immediate (seconds), building is medium-term (minutes to hours), progression is long-term (hours to days). Players shift between loops based on mood.

#### Rhythm + Roguelike: Crypt of the NecroDancer (2015)
- **What works:** Every action must happen on the beat. Movement, combat, item use — all synchronized to music. Proc-gen dungeons with rhythm-based enemy patterns.
- **Why it works:** The rhythm constraint transforms familiar roguelike decisions into reflex challenges. The music drives pacing better than any timer.

#### Strategy + Auto-Chess: Teamfight Tactics / Auto Battlers (2019+)
- **What works:** Draft units from a shared pool, position them on a grid, watch them fight automatically. Economy management (interest, streak bonuses), synergy systems (traits/origins), and item crafting add strategic layers.
- **Why it works:** Removes the micro-execution barrier of RTS while preserving strategic depth. Shared draft pool creates player interaction without direct combat control.

#### Management + Narrative: Two Point Hospital / Game Dev Tycoon
- **What works:** Management sim where the scenarios and progression tell a story. Game Dev Tycoon adds the meta-layer of making games about game development.
- **Why it works:** Management sims need context to make decisions meaningful. Narrative provides that context and progression provides goals.

### How to Identify Compatible Mechanics

**Compatible when:**
1. **Different timescales.** One mechanic operates moment-to-moment, another session-to-session. They don't compete for player attention.
2. **Shared resources.** Both mechanics use the same currency/resources, creating interesting allocation decisions.
3. **Complementary tensions.** One mechanic creates a problem (survival pressure), the other provides solutions (crafting tools). Or one creates risk (roguelike permadeath), the other creates reward (RPG progression).
4. **Skill diversity.** One tests reflexes (action), the other tests planning (strategy). Players use different mental modes, preventing fatigue.

**Incompatible when:**
1. **Same timescale, different demands.** Real-time combat + complex inventory management = pause-menu hell.
2. **Conflicting pacing.** Fast-paced action + slow-paced narrative reading creates whiplash.
3. **Redundant systems.** Two progression systems that do the same thing (level up stats AND equip gear that gives the same stats) feel bloated.
4. **Attention competition.** Two systems that both demand moment-to-moment attention (managing a base while fighting enemies in real-time) without the ability to pause or delegate.

### Emerging Hybrid Patterns (2024-2026)
- **Roguelike + Management:** Cult of the Lamb, Against the Storm. Run-based gameplay with a persistent home base.
- **Deckbuilder + RPG:** Inscryption, Griftlands. Cards as the combat system within a narrative RPG framework.
- **Idle + Narrative:** A Dark Room, Spaceplan. Idle mechanics that unlock story chapters.
- **Souls-like + Metroidvania:** Hollow Knight popularized this. 2D action with deliberate combat, interconnected world, ability gating.
- **Survival + Horror:** Subnautica (underwater terror through atmosphere, not jump scares), Phasmophobia (investigation + survival).

---

## Scope by Genre -- Solo Dev Feasibility

Rankings are based on: development time for a "minimum shippable" version, art requirements, content volume needed, technical complexity, and examples of successful solo/small-team releases.

| Rank | Genre | Dev Time (MVP) | Art Needs | Content Volume | Technical Complexity | Solo Feasibility | Notes |
|------|-------|---------------|-----------|---------------|---------------------|-----------------|-------|
| 1 | **Idle/Incremental** | 2-4 weeks | Minimal (UI only) | Low (math-driven) | Low | **Excellent** | Web-deployable. Universal Paperclips is one HTML file. Focus on balancing math, not creating assets. |
| 2 | **Visual Novel** | 2-4 months | Medium (sprites, BGs) | High (writing) | Low (Ren'Py handles everything) | **Excellent** | Writing is the bottleneck, not code. Ren'Py eliminates engine work. Commission art or use AI-assisted art. DDLC was solo dev. |
| 3 | **Tower Defense** | 2-3 months | Low-Medium | Medium (waves, tower types) | Low-Medium | **Very Good** | Well-understood patterns. Small scope per level. 20 levels + 8 tower types = playable game. |
| 4 | **Platformer** | 3-6 months | Low-Medium | Medium (levels) | Medium (physics feel is hard) | **Very Good** | Celeste was a small team. Level design is time-intensive but parallelizable. Movement feel requires iteration. |
| 5 | **Roguelike/Roguelite** | 4-8 months | Low-Medium | Medium (proc-gen reduces manual content) | Medium-High | **Good** | Proc-gen generates content, but designing good proc-gen is hard. Item systems need extensive balancing. Spelunky was solo dev (original). |
| 6 | **Puzzle** | 2-6 months | Low | Medium (level design) | Low-Medium | **Good** | Baba Is You was solo. Puzzle design is creative-intensive. Testing requires fresh-eyes playtesters. |
| 7 | **Metroidvania** | 6-12 months | Medium-High | High (interconnected map) | Medium | **Moderate** | Map design is the bottleneck. Every room must connect meaningfully. Axiom Verge was solo dev but took 5 years part-time. |
| 8 | **Strategy (TBS)** | 6-12 months | Low-Medium | Medium-High | Medium-High (AI) | **Moderate** | Into the Breach was 2-person team but took 5 years. AI development is the hard part. TBS is easier than RTS for solo dev. |
| 9 | **Survival/Crafting** | 8-18 months | Medium | Very High (items, recipes, world) | High (systems integration) | **Difficult** | Content volume is enormous. Hundreds of items, recipes, building pieces. World generation is complex. |
| 10 | **RPG** | 12-36 months | High (if traditional art) | Very High (story, quests, dialogue, items) | High | **Difficult** | Writing + art + combat + systems = massive scope. Undertale succeeded because Toby Fox scoped aggressively (simple art, short game, one town). |
| 11 | **Simulation** | 12-36+ months | Variable | Very High (systems, interactions) | Very High | **Very Difficult** | Dwarf Fortress has been in development for 20+ years. RimWorld took 5+ years. Systems must be deep AND balanced. |
| 12 | **RTS** | 18-36+ months | High | Very High (units, maps, AI, balance) | Very High (pathfinding, networking, AI) | **Very Difficult** | Competitive multiplayer requires extensive balance. AI for RTS is a research-level problem. Networking for real-time sync is hard. |

### Solo Dev Success Patterns

Games that succeeded as solo/2-person dev projects share these characteristics:

1. **Aggressive scope limitation.** Undertale is 6-8 hours. Celeste focuses on one mechanic per chapter. Into the Breach has 3 mechs per squad.
2. **Art style that one person can execute.** Pixel art (Celeste, Undertale), simple vector (Thomas Was Alone), procedural (Dwarf Fortress ASCII). Avoid styles that require a team.
3. **Systemic depth over content breadth.** Proc-gen and emergent systems create variety without manual content creation. One well-designed system > 100 hand-crafted levels.
4. **Clear stopping point.** The game has an ending. Open-ended games with no "done" state are scope traps for solo devs.
5. **Iteration-friendly genre.** Platformers and roguelikes can be tested and tuned incrementally. RPGs and simulations require large systems to be in place before the game is playable.

---

## Accessibility

Accessibility in games is both an ethical imperative and a business opportunity. The population of gamers with disabilities is estimated at 400+ million globally. Accessible games reach larger audiences and often improve the experience for all players.

### Xbox Accessibility Guidelines (XAG)

Microsoft's Xbox Accessibility Guidelines are the industry-standard framework, applicable to all platforms. Key categories:

1. **Text & UI**
   - Minimum text size: 28px at 1080p (4.5% of screen height)
   - High contrast mode option
   - UI narration / screen reader support
   - Resizable text (up to 200%)
   - Avoid conveying information through color alone

2. **Input**
   - Full button remapping
   - Support for alternative input devices
   - No simultaneous button presses required
   - Adjustable input timing
   - One-handed play modes where feasible

3. **Visual**
   - Colorblind modes (protanopia, deuteranopia, tritanopia)
   - High contrast / outline modes
   - Screen shake intensity slider
   - Motion reduction option (reduce or eliminate camera shake, screen effects)
   - Visual alternatives for audio cues

4. **Audio**
   - Subtitles for all speech (with speaker identification)
   - Closed captions for significant sound effects
   - Mono audio option
   - Volume sliders per channel (music, SFX, voice, ambient)
   - Visual indicators for directional audio

5. **Difficulty & Assistance**
   - Multiple difficulty levels
   - Invincibility / assist modes
   - Auto-aim options
   - Adjustable game speed
   - Skip-able content (cutscenes, puzzles, combat)

6. **Communication**
   - Text-to-speech for chat
   - Speech-to-text for chat
   - Ping/marker systems as alternatives to voice
   - Pre-set communication phrases

### Celeste's Assist Mode -- The Gold Standard

Celeste (2018) set the accessibility benchmark with its Assist Mode:

- **Game speed:** Adjustable from 50% to 100% in 10% increments
- **Invincibility:** Toggle on/off
- **Infinite stamina:** Toggle (removes the climbing stamina limit)
- **Infinite dashes:** Toggle (removes dash count limit)
- **Skip chapter:** Jump past any section

**Why it works:**
- **No judgment.** The game presents Assist Mode neutrally — no "easy mode" labeling, no reduced rewards, no locked content.
- **Granular control.** Players tune exactly what they need. A player with motor difficulties might use 70% game speed but no invincibility. A player with anxiety might use invincibility but full speed.
- **Preserved experience.** Even with assists, players complete the same levels and experience the same story. Assist Mode removes barriers without removing the game.
- **The message on enabling Assist Mode:** "Celeste is designed to be a challenging game. We believe that its difficulty is essential to the experience. We recommend playing without Assist Mode your first time. However, we understand that every player is different. If Celeste is inaccessible to you, we hope that Assist Mode will allow you to still enjoy it."

### Colorblind Accessibility

8% of males and 0.5% of females have some form of color vision deficiency. Three types:

| Type | Prevalence | Confusion Colors | Solution |
|------|-----------|-----------------|----------|
| **Deuteranopia** (green-weak) | 6% of males | Red/green | Shift green to blue-green, red to orange |
| **Protanopia** (red-weak) | 2% of males | Red/green | Shift red to orange-yellow, green to blue-green |
| **Tritanopia** (blue-weak) | 0.01% | Blue/yellow | Shift blue to cyan, yellow to pink |

**Implementation approaches:**
1. **Color palette swap:** Pre-designed alternate palettes per CVD type. Most common approach.
2. **Symbol + color:** Use shapes, patterns, or icons in addition to color. Uno added symbols to colored cards.
3. **Customizable colors:** Let players pick their own colors for key game elements.
4. **Daltonization filter:** Post-processing shader that shifts problematic colors. Less precise but covers all game elements.
5. **Avoid red/green critical distinctions.** Enemy (red) vs. ally (green) is the most common accessibility failure. Use blue vs. orange, or add shapes.

### Remappable Controls

**Minimum:** Full remapping of all game actions to any button/key.

**Better:**
- Multiple binding per action (keyboard + mouse + controller simultaneously)
- Axis sensitivity and dead zone configuration
- Toggle vs. hold options for sustained inputs (sprint, aim, crouch)
- Stick swap (left/right)
- Accessibility presets (one-handed, reduced inputs)

**Implementation:**
- Abstract input through an action mapping layer. Never hard-code `if (key == 'W')`. Instead: `if (action == MOVE_FORWARD)`.
- Store mappings in user preferences, not game config. Support import/export.
- Show remapped controls in tutorials and UI prompts.

### Difficulty Options

The "difficulty debate" is largely settled: more options serve more players without diminishing the experience for those who want challenge.

**Spectrum of approaches:**
| Approach | Example | Pros | Cons |
|----------|---------|------|------|
| **Fixed difficulty** | Dark Souls | Unified community experience | Excludes players |
| **Preset levels** | Most games (Easy/Normal/Hard) | Simple to implement | Coarse granularity |
| **Dynamic difficulty** | RE4, Left 4 Dead | Invisible, adapts to player | Can feel manipulative |
| **Granular sliders** | Celeste Assist Mode | Maximum player agency | Complex to implement and test |
| **Modifiers** | Hades Heat system, Bastion idols | Player-chosen challenges | Requires careful balance per modifier |
| **Narrative mode** | Many RPGs | Story access without combat barriers | May reduce mechanical engagement |

**Best practice:** Offer granular options without judgment. Never lock content behind difficulty. Let the player decide their experience.

### Subtitles & Captions

**Minimum standard:**
- Subtitles for all spoken dialogue
- Speaker identification (name or color)
- Font size: minimum 46px at 4K, scalable
- Background: semi-transparent dark backdrop for readability
- Positioning: bottom-center, avoid covering gameplay

**Enhanced:**
- Closed captions for sound effects ("[explosion in distance]", "[door creaking]", "[footsteps approaching from left]")
- Directional indicators for audio cues
- Different colors per speaker
- Caption speed adjustable for reading pace

### Implementation Priority for Solo Devs

Given limited resources, prioritize accessibility features by impact:

1. **Remappable controls** — low effort, high impact. Use an input abstraction layer from day one.
2. **Subtitles** — if game has dialogue, this is table stakes.
3. **Difficulty options** — even a simple "reduce damage by 50%" helps many players.
4. **Text size options** — straightforward to implement if UI is built with scaling in mind.
5. **Colorblind modes** — a post-processing shader or palette swap. Test with colorblind simulation tools (Color Oracle, Coblis).
6. **Screen reader support** — more complex, but critical for menus and UI-heavy games.
7. **Motor accessibility** — toggle vs. hold, adjustable timing, one-handed modes. Game-specific.

### Resources

- **Xbox Accessibility Guidelines:** https://learn.microsoft.com/en-us/gaming/accessibility/guidelines
- **Game Accessibility Guidelines (gameaccessibilityguidelines.com):** Categorized by impairment type and implementation effort
- **AbleGamers Charity:** https://ablegamers.org — consulting, player panels, Includification guide
- **SpecialEffect:** https://specialeffect.org.uk — custom controller solutions, consulting
- **IGDA Game Accessibility SIG:** Industry group for accessibility standards

---

## Open Source Games to Study

These open source games provide accessible codebases for studying game architecture, design patterns, and implementation techniques.

### 1. Cataclysm: Dark Days Ahead (C++)
- **Genre:** Roguelike survival
- **Repo:** https://github.com/CleverRaven/Cataclysm-DDA
- **What to study:** Massive procedural world generation, complex crafting/vehicle/mutation systems, item interaction framework. JSON-driven content definition system allows modding without code changes.
- **Codebase highlights:** Entity-component architecture, turn-based simulation with hundreds of interacting systems, comprehensive save/load system for enormous world states.
- **License:** CC BY-SA 3.0

### 2. Veloren (Rust)
- **Genre:** Multiplayer voxel RPG (inspired by Cube World)
- **Repo:** https://gitlab.com/veloren/veloren
- **What to study:** ECS architecture (specs library), voxel rendering, procedural world generation, multiplayer networking. One of the largest open-source Rust game projects.
- **Codebase highlights:** Clean ECS patterns, chunk-based world loading, server-authoritative multiplayer architecture.
- **License:** GPL 3.0

### 3. Mindustry (Java)
- **Genre:** Factory/tower defense hybrid
- **Repo:** https://github.com/Anuken/Mindustry
- **What to study:** Factory automation logic, conveyor/fluid systems, tower defense wave design, cross-platform deployment (desktop, mobile, web). Solo developer, extremely polished.
- **Codebase highlights:** Custom game framework (Arc), clean separation of game logic and rendering, modding API, multiplayer sync.
- **License:** GPL 3.0

### 4. Shattered Pixel Dungeon (Java/Kotlin)
- **Genre:** Roguelike (turn-based dungeon crawler)
- **Repo:** https://github.com/00-Evan/shattered-pixel-dungeon
- **What to study:** Mobile roguelike design, procedural dungeon generation, item/enemy balance systems, long-term game maintenance (active development since 2014).
- **Codebase highlights:** Clean OOP architecture, well-structured item/enemy hierarchies, save system for complex game state.
- **License:** GPL 3.0

### 5. OpenTTD (C++)
- **Genre:** Transport tycoon simulation
- **Repo:** https://github.com/OpenTTD/OpenTTD
- **What to study:** Large-scale simulation optimization, pathfinding for vehicles on networks, economic modeling, multiplayer sync for simulation games. Mature codebase (20+ years).
- **Codebase highlights:** Signal-based train pathfinding, company AI framework, NewGRF modding system, deterministic simulation for multiplayer.
- **License:** GPL 2.0

### 6. 0 A.D. (C++)
- **Genre:** Real-time strategy
- **Repo:** https://github.com/0ad/0ad
- **What to study:** RTS engine architecture, pathfinding at scale (flow fields), formation movement, AI for strategy games, historical accuracy in game design.
- **Codebase highlights:** Custom engine (Pyrogenesis), JavaScript-based AI and mod scripting, component-based entity system, terrain rendering.
- **License:** GPL 2.0 (code), CC BY-SA 3.0 (art)

### 7. Godot Engine Demo Projects (GDScript/C#)
- **Genre:** Various (platformer, RPG, puzzle, etc.)
- **Repo:** https://github.com/godotengine/godot-demo-projects
- **What to study:** Idiomatic Godot patterns, scene composition, signal-based architecture, 2D and 3D game structure in Godot. Official examples cover most common game patterns.
- **Codebase highlights:** Each demo is self-contained and well-documented. Start with the 2D platformer, then the 3D demos.
- **License:** MIT

### 8. Dungeon Crawl Stone Soup (C++)
- **Genre:** Traditional roguelike
- **Repo:** https://github.com/crawl/crawl
- **What to study:** Classic roguelike design, complex AI behavior, procedural level generation, religious/god systems, decades of game balance iteration. One of the most respected roguelikes.
- **Codebase highlights:** Turn-based game loop, monster AI with personality, dungeon branch system, item identification mechanics.
- **License:** GPL 2.0

### 9. OpenRA (C#)
- **Genre:** Real-time strategy (Command & Conquer engine remake)
- **Repo:** https://github.com/OpenRA/OpenRA
- **What to study:** RTS engine design, modular game definition (YAML-based), multiplayer lockstep networking, unit behavior traits system. Supports Red Alert, Tiberian Dawn, and Dune 2000.
- **Codebase highlights:** Trait-based entity system (like ECS but with inheritance), YAML-driven game data, replay system, comprehensive multiplayer.
- **License:** GPL 3.0

### 10. Ren'Py (Python)
- **Genre:** Visual novel engine
- **Repo:** https://github.com/renpy/renpy
- **What to study:** Not just a game but a game ENGINE. Script parsing, visual novel architecture, save/load systems for narrative state, cross-platform deployment (Windows, Mac, Linux, Android, iOS, Web).
- **Codebase highlights:** Custom scripting language parser, image composition system, rollback save system (undo any action), screen language for UI.
- **License:** MIT (engine), various (bundled libraries)

### 11. Wesnoth (C++)
- **Genre:** Turn-based strategy
- **Repo:** https://github.com/wesnoth/wesnoth
- **What to study:** Turn-based combat system, campaign/scenario design, WML (Wesnoth Markup Language) for content creation, AI framework, multiplayer for TBS.
- **Codebase highlights:** Mature project (20+ years), extensive modding infrastructure, scenario scripting, unit animation system.
- **License:** GPL 2.0

### 12. Endless Sky (C++)
- **Genre:** Space trading/combat (Escape Velocity spiritual successor)
- **Repo:** https://github.com/endless-sky/endless-sky
- **What to study:** 2D space game architecture, event/mission system, faction reputation, economic simulation, data-driven ship/outfit definitions.
- **Codebase highlights:** Clean C++ codebase, text-file-based data definitions, branching storyline system, modding support.
- **License:** GPL 3.0

### 13. Antimatter Dimensions (JavaScript)
- **Genre:** Idle/incremental
- **Repo:** https://github.com/IvarK/AntimatterDimensionsSourceCode
- **What to study:** Incremental game architecture, big number handling, prestige layer design, offline progression calculation, web game deployment.
- **Codebase highlights:** Vue.js frontend, complex game state management, mathematical balancing, save system with export/import.
- **License:** Custom (source available)

### 14. NetHack (C)
- **Genre:** Traditional roguelike (the classic)
- **Repo:** https://github.com/NetHack/NetHack
- **What to study:** The grandfather of roguelikes. Item interaction systems (every item can interact with every other item), dungeon generation, wish system, ascension kit design. 35+ years of development.
- **Codebase highlights:** Extraordinarily dense item/monster interaction code. Historical interest: shows how complex systems were built in C before modern patterns.
- **License:** NGPL (NetHack General Public License)

---

## Design Pattern Catalog

Cross-genre patterns that appear repeatedly in successful games.

### 1. Game Loop Patterns

**Fixed Timestep with Interpolation**
- Update game logic at a fixed rate (e.g., 60Hz), render at whatever rate the hardware supports.
- Prevents physics and gameplay inconsistencies across different hardware.
- Essential for: platformers, physics-based games, anything where timing affects gameplay.
- Reference: Glenn Fiedler's "Fix Your Timestep" (gafferongames.com).

**State Machine**
- Game states (MainMenu, Playing, Paused, GameOver) as discrete states with defined transitions.
- Each state owns its update/render logic.
- Prevents "spaghetti state" where menu code runs during gameplay.
- Hierarchical state machines for complex games (Playing > Combat > Targeting).

### 2. Entity Patterns

**Entity-Component System (ECS)**
- Entities are IDs. Components are data (Position, Health, Sprite). Systems process entities with matching components.
- Solves the inheritance diamond problem (is a FireDragon a Dragon or a FireCreature?).
- Cache-friendly data layout for performance.
- Used by: Unity (DOTS), Bevy (Rust), most simulation games.

**Object Pool**
- Pre-allocate a fixed number of objects (bullets, particles, enemies). Reuse instead of create/destroy.
- Eliminates GC spikes from frequent allocation.
- Essential for: bullet hell, tower defense, particle effects, any high-spawn-rate entity.

**Observer / Event System**
- Entities emit events (OnDeath, OnDamage, OnPickup). Other systems listen and react.
- Decouples systems — the health system doesn't need to know about the UI, score, or sound systems.
- Godot's signals, Unity's UnityEvent, custom event buses.

### 3. Content Patterns

**Data-Driven Design**
- Game content (enemies, items, levels, dialogues) defined in external data files (JSON, YAML, XML, CSV).
- Enables modding, rapid iteration, non-programmer contributions.
- Separate code (how things work) from data (what things are).

**Procedural Generation Techniques**
| Technique | Use Case | Example |
|-----------|----------|---------|
| **BSP Trees** | Room-based dungeons | Roguelikes |
| **Wave Function Collapse** | Tile-based worlds | Townscaper, various |
| **Perlin/Simplex Noise** | Terrain, height maps | Minecraft, Terraria |
| **Cellular Automata** | Cave generation | Spelunky-style caves |
| **L-Systems** | Vegetation, fractal structures | Trees, plants |
| **Markov Chains** | Name generation, text | NPC names, lore text |
| **Grammar-based** | Mission/quest generation | Structured narrative |

**Loot Tables**
- Weighted random selection from item pools. Rarity tiers (common 60%, uncommon 25%, rare 10%, legendary 5%).
- Pity counters: guarantee a rare drop after N non-rare drops. Prevents frustration from bad streaks.
- Loot tables per context (enemy type, chest tier, boss drop, shop stock).

### 4. Progression Patterns

**Skill Gating**
- Player abilities unlock access to new content areas.
- Tight version: Metroidvania ability gates. Loose version: RPG level requirements.
- The ability should feel powerful in itself, not just be a key.

**Prestige / New Game Plus**
- Reset progress in exchange for permanent bonuses.
- Creates a meta-loop above the core loop.
- Works in: idle games, roguelites, RPGs (NG+), any game with replayability goals.

**Difficulty Ratchet**
- Game gets harder as the player progresses or succeeds.
- Terraria's Hardmode, Risk of Rain 2's time-based difficulty, Hades' Heat system.
- Prevents the game from becoming trivial after mastery.

### 5. Feedback Patterns

**Juice**
- Screen shake, hit pause (freeze frames on impact), particle effects, sound effects, camera zoom.
- Makes actions feel impactful. The difference between "click" and "SLAM."
- Jan Willem Nijman's "The Art of Screenshake" (GDC talk) is the canonical reference.

**Progressive Disclosure (Shneiderman)**
- Show basic information first, reveal complexity as the player demonstrates understanding.
- Tutorial that teaches one mechanic at a time.
- UI that starts simple and adds panels/options as the player unlocks systems.

**Telegraphing**
- Communicate what's about to happen before it happens.
- Boss wind-up animations, danger zone indicators, enemy spawn warnings.
- Into the Breach shows every enemy's intended action — perfect telegraphing.

### 6. Save/Load Patterns

**Checkpoint Save**
- Game saves at predetermined points. Player resumes from last checkpoint on death.
- Simple to implement. Can frustrate if checkpoints are sparse.

**Save Anywhere**
- Player saves at will. Requires capturing complete game state.
- More complex but more player-friendly.
- Risk: save-scumming (saving before risky actions, reloading on failure). Some games embrace it; others limit saves.

**Seed-Based Determinism**
- Game state is reproducible from an initial seed + action sequence.
- Enables: replays, daily challenges, competitive runs, bug reproduction.
- Requires: deterministic code (no random calls outside the seeded RNG, no floating-point-dependent branching).

### 7. Camera Patterns

**Lerp Follow**
- Camera smoothly follows the player using linear interpolation. `camera.position = lerp(camera.position, target, t * delta)`.
- Prevents jarring snaps while keeping the player centered.

**Look-Ahead**
- Camera leads in the player's movement direction, showing more of what's ahead.
- Critical for platformers where the player needs to see upcoming obstacles.

**Dead Zone**
- Camera doesn't move until the player crosses a threshold distance from center.
- Prevents jitter on small movements. Important for pixel-perfect games.

**Screen Shake**
- Brief, decaying camera displacement on impact events.
- Parameters: intensity, duration, decay curve, frequency.
- Best practice: let the player adjust intensity (accessibility).

---

## Key Takeaways

### Five Rules for Genre Selection as a Solo Dev

1. **Match scope to capacity.** An idle game can ship in weeks; an RPG takes years. Be honest about your available time and energy. If this is a side project with 10 hours/week, choose genres ranked 1-4 in the feasibility table. If this is a full-time effort for a year, genres 5-8 are viable. Genres 9-12 are multi-year commitments even full-time.

2. **Leverage systems over content.** Proc-gen, emergent behavior, and systemic interactions create variety without hand-crafted assets. A roguelike with 50 items and good synergy rules has more replay value than an RPG with 200 hand-written quests. Choose genres where a small number of well-designed systems produce a large possibility space.

3. **Hybridize strategically.** The most successful indie games of the last decade are hybrids (Slay the Spire = roguelike + deckbuilder, Hades = roguelite + action RPG, Vampire Survivors = bullet hell + idle). Identify two compatible genres and combine them. The novelty of the combination differentiates you from AAA studios who can outspend you on content.

4. **Build accessibility from day one.** Remappable controls, subtitles, difficulty options, and colorblind support are dramatically easier to build into a project from the start than to retrofit later. Input abstraction (action mapping instead of hard-coded keys) costs nothing extra at the start and saves significant refactoring later. Celeste's Assist Mode proves that accessibility and challenge can coexist.

5. **Study open source implementations before designing.** Every genre has open source examples that reveal solved problems, known pitfalls, and proven architectures. Reading 1,000 lines of Shattered Pixel Dungeon teaches more about roguelike architecture than 10 articles about roguelike design. The code reveals what the design docs omit.

---

## References & Further Reading

### Books
- *A Theory of Fun for Game Design* — Raph Koster (2004). Why games are engaging, learning theory applied to game design.
- *The Art of Game Design: A Book of Lenses* — Jesse Schell (2008). 100+ "lenses" for evaluating game design decisions.
- *Level Up! The Guide to Great Video Game Design* — Scott Rogers (2010). Practical level and mechanic design.
- *Game Programming Patterns* — Robert Nystrom (2014). Free online (gameprogrammingpatterns.com). Design patterns specific to game development (game loop, component, observer, command, etc.).
- *Rules of Play* — Katie Salen & Eric Zimmerman (2003). Academic framework for understanding games as designed systems.
- *Procedural Generation in Game Design* — Tanya X. Short & Tarn Adams (2017). Practical PCG across genres.

### GDC Talks (freely available on YouTube)
- "Juice It or Lose It" — Martin Jonasson & Petri Purho. Visual feedback and game feel.
- "The Art of Screenshake" — Jan Willem Nijman (Vlambeer). Making actions feel impactful.
- "Designing Celeste" — Matt Thorson. Difficulty design, assist mode, level design philosophy.
- "Building a Better Centaur: AI at Massive Scale" — Dave Mark. Utility AI systems.
- "Math for Game Programmers: Building a Better Jump" — Kyle Pittman. Platformer physics math.
- "Practical Procedural Generation for Everyone" — Kate Compton. PCG techniques and when to use them.
- "Failing to Fail: The Spiderweb Software Way" — Jeff Vogel. 25 years of indie RPG development as a solo dev business.

### Online Resources
- **Game Programming Patterns** (gameprogrammingpatterns.com) — free book covering core patterns
- **Red Blob Games** (redblobgames.com) — interactive tutorials on pathfinding, hex grids, proc-gen, FOV
- **Game Accessibility Guidelines** (gameaccessibilityguidelines.com) — comprehensive accessibility checklist
- **Roguebasin** (roguebasin.com) — wiki dedicated to roguelike development
- **Game Developer (gamedeveloper.com)** — industry articles and postmortems
- **Itch.io** — indie game marketplace and game jam platform (excellent for studying small-scope games)

---

*Research generated 2026-03-21. Genre analysis based on established design literature, postmortems, and direct study of reference games. Open source game list verified against active repositories.*
