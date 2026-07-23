# Stealth Game Design — Deep Research

**Date:** 2026-03-21
**Scope:** Stealth AI, detection systems, level design, movement mechanics, guard state machines, case studies (MGS, Hitman, Dishonored, Thief, Mark of the Ninja), immersive sim design, social stealth, stealth-action hybrid balance, indie stealth games
**Sources:** 16 web searches across academic papers, GDC talks, developer articles, and design analyses

---

## Table of Contents

1. [Stealth AI Systems](#1-stealth-ai-systems)
2. [Detection Systems](#2-detection-systems)
3. [Guard AI State Machines](#3-guard-ai-state-machines)
4. [Stealth Level Design](#4-stealth-level-design)
5. [Stealth Movement Mechanics](#5-stealth-movement-mechanics)
6. [Case Study: Thief — The Dark Project](#6-case-study-thief--the-dark-project)
7. [Case Study: Metal Gear Solid Series](#7-case-study-metal-gear-solid-series)
8. [Case Study: Hitman — World of Assassination](#8-case-study-hitman--world-of-assassination)
9. [Case Study: Dishonored](#9-case-study-dishonored)
10. [Case Study: Mark of the Ninja](#10-case-study-mark-of-the-ninja)
11. [Immersive Sim Design Philosophy](#11-immersive-sim-design-philosophy)
12. [Social Stealth Systems](#12-social-stealth-systems)
13. [Stealth-Action Hybrid Balance](#13-stealth-action-hybrid-balance)
14. [Indie Stealth Games](#14-indie-stealth-games)
15. [Academic Research — Advanced Guard AI](#15-academic-research--advanced-guard-ai)
16. [Design Frameworks and Principles](#16-design-frameworks-and-principles)
17. [Key Takeaways for Implementation](#17-key-takeaways-for-implementation)

---

## 1. Stealth AI Systems

### 1.1 Vision Cones

Vision cones are the foundational perception mechanic in stealth games. A guard's sight is abstracted by giving it one or multiple calculated angles that represent different layers of visual perception.

**Single vs. Multi-Cone Systems:**
- **Single cone:** Simplest implementation — one angular field of view, binary detection (seen/unseen). Used in simpler or 2D stealth games.
- **Multi-cone (layered):** Multiple view cones represent peripheral vs. direct vision. The inner cone has high detection sensitivity; outer cones detect movement but not stationary targets.
- **Coffin-shaped cone (Splinter Cell: Blacklist):** Rather than a traditional cone, Blacklist uses a coffin-shaped design that ensures NPCs maintain clarity of vision in front while preventing strong peripheral vision at longer distances. This is more anatomically realistic — human peripheral vision detects motion but not detail.

**Detection Variables Within Vision Cones:**
- Distance to target (closer = faster detection)
- Light level on target (lit targets detected faster)
- Target movement speed (moving targets detected faster than stationary)
- Obstruction checks (raycasts to verify line of sight)
- Target stance (crouching/prone reduces visible profile)

**Performance Optimization:**
Rather than running constant raycasts for every AI agent, production systems use events to trigger checks and spatial partitioning (grids, quadtrees, or sectors) so only nearby enemies run heavy detection logic. This keeps frame budgets manageable even with hundreds of NPCs.

### 1.2 Hearing Systems

Sound-based detection adds a second perception channel beyond vision.

**Core Mechanics:**
- Sound sources have a **volume** value and a **travel distance** (radius of propagation)
- Guards have a **hearing radius** around them
- When a sound's propagation radius intersects with a guard's hearing radius, the sound is registered
- Different surfaces produce different noise levels (carpet vs. metal grating vs. gravel)
- Player movement speed affects noise generation (walking vs. running vs. crouching)

**Sound Propagation Models:**
- **Simple radius:** Sound travels in a sphere from the source point. Cheapest to compute.
- **Room-based propagation (Thief):** Sound travels through a "room database" where each room connects to adjacent rooms, allowing sounds to travel around corners and through doorways with appropriate attenuation. More realistic but more expensive.
- **Raycast-based:** Sound rays are cast from the source; walls block or attenuate them. Middle ground between simple radius and room-based.

**AI Response to Sound:**
- Some systems estimate a **bearing** to the sound source, causing the guard to investigate a specific direction
- Others only trigger an **alert state** with generic search behavior around the guard's current area
- More sophisticated systems remember the **type** of sound (footstep, broken glass, gunshot) and respond proportionally

### 1.3 AI Memory and Knowledge

Modern stealth AI maintains internal state about what it knows and remembers.

**Memory Elements:**
- **Last-known player position:** Where the guard last saw or heard the player
- **Last-heard location:** Point of origin of suspicious sounds
- **Timestamps:** When each piece of information was acquired
- **Memory decay:** Memories fade over time — a guard who heard something 30 seconds ago may return to patrol, while a guard who saw the player 5 seconds ago continues searching

**Investigation Behavior:**
Guards investigate an **area around** the remembered spot rather than the exact coordinate. This creates more realistic behavior — the guard doesn't walk to a precise point and stop, but sweeps the general vicinity, checking corners and hiding spots.

**Shared Knowledge:**
- Guards can communicate alerts to nearby guards (radio calls, shouting)
- Finding an unconscious/dead guard can escalate all nearby guards to alert
- Some games track knowledge at a **facility level** — once alarm is raised, all guards in the area know

---

## 2. Detection Systems

### 2.1 Light and Shadow Systems

Light-based detection is one of the genre's defining mechanics, pioneered by Thief: The Dark Project in 1998.

**Binary Light System (Thief, Mark of the Ninja):**
- Light is either on or off — you are either "in shadow" (fully hidden) or "in light" (visible)
- Thief uses a **light gem** UI element that shows the player's current visibility state
- Mark of the Ninja makes visibility completely binary and visually obvious — the player character turns black with red highlights when concealed, and full color when lit
- **Advantage:** Clear, readable, highly predictable for the player
- **Disadvantage:** Less nuanced, can feel gamey

**Gradient/Detection Meter System (Splinter Cell, MGSV, Dishonored):**
- Light is a **spectrum** — visibility is a meter that fills based on light level, distance, and movement
- Splinter Cell's stealth meter uses a brightness indicator on the player character (green light) that becomes brighter the more visible the player is
- **Advantage:** More nuanced, allows for partial concealment and risk/reward decisions
- **Disadvantage:** Can be opaque to the player if feedback is poor

**Dynamic Lighting Considerations:**
- Destructible light sources (shooting out lights in Splinter Cell) create player-modified shadow spaces
- Moving light sources (searchlights, torches carried by guards) create timing-based stealth puzzles
- Day/night cycles (MGSV) provide large-scale visibility changes

### 2.2 The Shadow Space Concept

Shadow Space "creates the perception that one room is actually two: areas within the Shadow and areas in the light." A player can view the contents of the lit room from within the shadow, but an AI cannot see the contents of the shadow space while viewing from the outside. This creates an asymmetric information advantage that is core to the stealth fantasy — the player in darkness sees everything; guards in the light see nothing in the dark.

### 2.3 Noise and Surface Systems

**Surface-Based Noise:**
- Different floor materials produce different noise levels when walked upon
- Thief pioneered this: marble floors are loud, carpet is quiet, water splashes
- This turns floor material into level design language — players learn to read the ground

**Player-Generated Noise Categories:**
- **Footsteps:** Varies by surface, speed, and stance
- **Interaction noise:** Opening doors, picking locks, breaking objects
- **Weapon noise:** Gunshots vs. silenced weapons vs. melee
- **Environmental manipulation:** Throwing objects as distractions, triggering alarms

### 2.4 Visibility Feedback to Player

Feeding back the player's stealth state is critical because **if the player doesn't know whether they're hidden, much of the system doesn't work.**

**Common Feedback Mechanisms:**
- **Light gem (Thief):** Displayed in the lower left corner, indicates shadow level — when black, player is hidden
- **Character color change (Mark of the Ninja):** Player character visually changes between concealed and exposed states
- **Stealth meter (Splinter Cell):** A multi-segment meter showing current visibility
- **Eye icon (various):** An icon that opens wider as detection increases
- **Screen desaturation (MGSV):** Screen color grading shifts when entering/leaving cover
- **Enemy awareness indicators:** Marks above enemy heads showing their alertness state relative to the player

---

## 3. Guard AI State Machines

### 3.1 Finite State Machines (FSMs) vs. Behavior Trees

**Finite State Machines:**
- Define a set of discrete states for an AI agent with transitions between states based on pre-defined conditions
- Simple to implement, debug, and understand
- States are mutually exclusive — the guard is always in exactly one state
- **Weakness:** Can become unwieldy with many states; transitions become a tangled web ("spaghetti state machine")
- **Weakness:** Behavior within states tends to be rigid and predictable

**Behavior Trees:**
- Hierarchical structure of nodes (selectors, sequences, decorators, leaves)
- A simple AI might run a "Normal" behavior tree while patrolling, then switch to an "Attack" behavior tree upon player detection
- More modular and maintainable than FSMs for complex behavior
- Easier to add new behaviors without breaking existing ones
- **Standard in AAA development** — used by Hitman, Halo, Unreal Engine default AI

**Hybrid Approaches:**
- High-level state machine (Patrol / Suspicious / Alert / Combat) with behavior trees governing behavior within each state
- This gives the clarity of discrete alert levels with the flexibility of behavior trees for moment-to-moment decisions

### 3.2 Core Guard States

**State 1: Idle / Patrol (Unaware)**
- The enemy's default behavior — follows a predefined patrol path, scanning surroundings
- Remains vigilant without actively searching for the player
- May include idle animations (leaning against walls, smoking, conversation with other guards)
- Patrol routes can be fixed waypoints, randomized waypoint selection, or area-based wandering

**State 2: Suspicious / Investigate**
- Triggered when the enemy detects suspicious activity (sound, glimpse of movement, open door, missing item)
- Enemy moves toward the source of disturbance, carefully examining the area
- Head turning, flashlight sweeping, verbal callouts ("What was that?")
- If nothing found after a timeout, returns to Patrol state
- May escalate to Alert if more evidence is found during investigation

**State 3: Alert / Alerted**
- Enemy has visually confirmed the player or found strong evidence (dead body, triggered alarm)
- Actively pursues and attempts to engage the player
- May call for reinforcements, trigger alarms, or coordinate with nearby guards
- Movement becomes more aggressive — running, weapon drawn

**State 4: Search**
- Player has broken line of sight after being detected
- Guards search the last-known area, check hiding spots, coordinate search patterns
- Timer-based — after a set duration without re-acquiring the player, guards de-escalate
- More sophisticated systems have guards establish a search perimeter and methodically clear areas

**State 5: Return / Cooldown**
- Guards return to their posts or resume patrol routes
- May maintain elevated alertness for a period (faster detection, wider vision cone)
- Some games have guards permanently change patrol routes after an incident

### 3.3 Transition Conditions

| From | To | Trigger |
|---|---|---|
| Patrol | Suspicious | Noise heard, peripheral glimpse, found open door, missing item |
| Suspicious | Patrol | Investigation timeout, nothing found |
| Suspicious | Alert | Player spotted during investigation, dead body found |
| Alert | Search | Player breaks line of sight |
| Search | Alert | Player re-acquired during search |
| Search | Patrol | Search timeout, player not found |
| Alert | Combat | Player engages in combat |
| Any | Alarm | Alarm triggered — all guards enter Alert |

### 3.4 Challenges with Traditional FSM-Based Systems

An AI guard programmed with an FSM might transition from "patrolling" to "alert" upon hearing a noise, but if the "alert" state always leads to the guard investigating the noise in a fixed pattern, the player can easily **anticipate and exploit** this behavior.

Current guard patrols are usually costly hand-scripted and highly repetitive — enemies follow fixed routes or simple state-machine routines that are easily memorized and hard to adapt to new environments. This predictability is both a feature (players need to learn patterns to plan) and a bug (breaks immersion when patterns become obvious).

### 3.5 Adaptive AI (MGSV Approach)

Metal Gear Solid V introduced AI that adapts to the player's playstyle:
- If the player frequently uses headshots, guards start wearing helmets
- If the player attacks at night, guards deploy more flashlights and night vision
- If the player uses specific approaches repeatedly, guards adapt their equipment and behavior
- This creates a feedback loop where the player must vary their tactics

---

## 4. Stealth Level Design

### 4.1 Core Principles

**Randy Smith's GDC 2006 Definition:**
The common aesthetic goal for stealth games is to "create the illusion of a securely guarded area that the player can sneak through by virtue of leveraging their unique abilities." The level must feel dangerous and well-guarded, but the player must have the tools and paths to overcome it.

**The Core Goal:**
The core goal of the stealth game is **traversal** rather than combat. Tactical movement through space ties the different approaches to stealth together. Every element of level design should serve this traversal goal.

### 4.2 Multiple Paths

Levels must offer multiple viable routes to objectives, allowing players to choose their approach:
- **High path (rooftops, rafters, vents):** Bypass ground-level guards, but exposed to watchtowers or sky patrols
- **Ground path (main corridors):** Most direct but most heavily guarded
- **Low path (sewers, tunnels, basements):** Longer route, fewer guards, but confined spaces
- **Through the middle (social stealth):** Disguises or crowd-blending to walk past guards

Each path should have its own risks and rewards, and no single path should be obviously "correct."

### 4.3 Verticality

Verticality is essential to stealth level design. Assassin's Creed is a master class in using verticality. In Batman and Dishonored, players are given abilities that afford greater mobility (grapnel gun, Blink), permitting access to parts of the level that guards cannot reach.

**Vertical Design Elements:**
- Gargoyles, rafters, chandeliers (Batman: Arkham)
- Rooftops with zip-lines between buildings (Assassin's Creed)
- Balconies, ledges, and window access (Dishonored)
- Vents and crawlspaces at different heights (Deus Ex)
- Climbable walls and surfaces (Assassin's Creed, Uncharted)

**Purpose of Verticality:**
- Creates **asymmetric information** — player above can see guard patterns below
- Provides **safe observation points** for planning
- Enables **dramatic takedowns** (death from above)
- Opens **alternate traversal routes** that bypass ground-level threats

### 4.4 Hiding Spots and Cover

Stealth games require complex geometry with multiple paths, hiding spots, and guard patrol routes.

**Types of Cover:**
- **Hard cover (walls, pillars, crates):** Blocks line of sight completely; some can be used for cover-peeking
- **Soft cover (bushes, foliage, curtains):** Conceals player but may not block all detection
- **Interactive cover (closets, dumpsters, haystacks):** Player can hide inside, fully concealed
- **Shadow cover:** Not physical objects, but dark areas where the player is less visible
- **Environmental cover (crowds, noise sources):** Social or auditory concealment

**Cover Placement Principles:**
- Cover created by objects in the environment alters the guard's line of sight, creating safe-spaces within the detection zone
- Cover should create **loops** — the player should never be stuck with nowhere to run or hide
- Cover chains should allow the player to move from one safe spot to the next with manageable risk gaps

### 4.5 Loop Design

In a stealth game, you want to create "nice loops where you can move around, so you're never stuck somewhere and then see someone is following you and you've got nowhere to run or hide." Level layouts should avoid dead ends and provide circular routes that let the player reposition, flank, or escape.

**Six Level Design Strategies (Enrico Ottonello):**
1. **Safe observation areas** — spots where the player can see without being seen
2. **Branching paths** — multiple routes with different risk profiles
3. **Looping layouts** — circular paths that prevent dead-end traps
4. **Pacing variation** — alternating high-tension and low-tension areas
5. **Layered verticality** — multiple height levels with interconnections
6. **Environmental storytelling** — layout communicates function and danger through visual design

### 4.6 Emotional Pacing Through Design

The pure placement of enemies and level geometry can evoke confidence, trepidation, and fear. Understanding stealth encounters and the emotions they evoke lets designers pace encounters to make gameplay feel less repetitive.

**Encounter Types by Emotional Intent:**
- **Empowerment encounters:** Player has clear advantage (high ground, few guards, many hiding spots)
- **Tension encounters:** Balanced risk — success requires careful observation and timing
- **Dread encounters:** Player is at a disadvantage (open areas, many guards, limited cover)
- **Puzzle encounters:** Solution requires understanding of specific mechanics or environmental interactions

---

## 5. Stealth Movement Mechanics

### 5.1 Stance System

**Crouching:**
- Reduces player's visible profile (smaller hitbox for vision cone checks)
- Reduces footstep noise
- Typically reduces movement speed
- In some games, crouching serves as shorthand for switching into "stealth mode" (Bethesda RPGs like Fallout and Skyrim)
- Military origin: concept derives from "duck walking," representing additional control and stability

**Prone:**
- Lowest visibility and noise profile
- Slowest movement speed
- System Shock pioneered this stance alongside crouching
- Useful for crawling under obstacles and through low openings
- Not present in all stealth games — most common in military-themed titles (MGS, Splinter Cell)

**Standing:**
- Fastest movement, highest noise, most visible
- Required for certain interactions (climbing, combat)
- Some games distinguish between walking (moderate noise) and running (high noise)

### 5.2 Leaning and Peeking

System Shock pioneered a system where players could not only crouch and go prone but also **lean from side to side** to facilitate shooting around corners without fully exposing themselves.

**Lean Mechanics:**
- Left/right lean to peek around corners
- Player body remains mostly behind cover
- Provides visual information at reduced risk
- Some games also support vertical leaning (peeking over cover)

### 5.3 Cover Systems

**Cover System Evolution:**
- **Kill Switch (2003):** First generally recognized cover shooter with a formalized cover system where characters dynamically snap to cover, posing their body and hitboxes to the cover geometry
- **Splinter Cell:** Back-to-wall cover with contextual peeking and shooting
- **Metal Gear Solid:** Wall-hugging with corner peeking and first-person aiming from cover
- **Deus Ex: Human Revolution:** Third-person cover system with contextual transitions

**Cover Interactions:**
- Snap-to-cover (automatic attachment to cover surfaces)
- Free-form cover (player manually positions behind objects)
- Cover-to-cover movement (transitioning between cover points without exposure)
- Blind fire from cover (reduced accuracy, minimal exposure)

### 5.4 Advanced Movement

**Climbing and Mantling:**
- Ledge grabbing and pulling up
- Wall climbing (Assassin's Creed, Spider-Man)
- Pipe sliding and shimmy traversal
- Contextual mantling over low obstacles

**Special Traversal:**
- Blink teleportation (Dishonored)
- Grapnel gun (Batman: Arkham)
- Hookshot/rope mechanics (various)
- Swimming/diving for aquatic traversal

**Movement Noise Relationship:**

| Action | Noise Level | Speed | Visibility |
|---|---|---|---|
| Prone crawl | Very Low | Very Slow | Minimal |
| Crouch walk | Low | Slow | Low |
| Walk | Medium | Medium | Medium |
| Run | High | Fast | High |
| Sprint | Very High | Very Fast | Very High |

---

## 6. Case Study: Thief — The Dark Project

### 6.1 Historical Significance

Thief: The Dark Project (1998) by Looking Glass Studios is the foundational stealth game. It was the **first PC stealth game to use light and sound as game mechanics** and combined complex artificial intelligence with simulation systems to allow for emergent gameplay. Developed with the Dark Engine, a proprietary game engine built at Looking Glass Studios (founded in 1990 by Paul Neurath in Cambridge, Massachusetts, as a successor to the team behind Ultima Underworld: The Stygian Abyss).

### 6.2 Light Gem System

The light gem, displayed in the lower left corner of the screen, indicates whether or not the player is hidden in shadows and dark areas. When the gem is black, the player is less likely to be spotted. This single UI element communicates the entirety of the player's visual detectability — a masterclass in clear feedback design.

**Technical Implementation:**
- The system samples light levels at the player's position
- Multiple light sources are accumulated
- The result maps to the gem's brightness
- Guards use this same value (or a derivative) when checking if they can see the player

### 6.3 Sound Propagation

The game's use of **sound wave propagation**, which allowed sounds to travel around corners and through rooms, became widely considered influential by game developers. The designers created a "room database" for every mission that provided a realistic representation of sound wave propagation.

**How It Works:**
- Each level is divided into rooms/sectors
- Rooms have portals (doorways, windows) connecting them
- Sound propagates from its source room through connected portals
- Sound attenuates as it passes through each portal
- This allows guards in adjacent rooms to hear loud noises while guards many rooms away cannot

### 6.4 Three-Tier AI Awareness

Thief's NPCs allow for three levels of awareness:
1. **Vague acknowledgement:** Caused by mild visual or auditive disturbances — prompts only a startled bit of dialogue ("Hm? What was that?")
2. **Definite acknowledgement:** Caused by significant visual or auditive disturbances — NPC enters "search mode," actively looking around the area
3. **Definite acquisition:** Triggered by visual confirmation of the fully lit player or face-first contact regardless of light level — prompts a direct attack

### 6.5 Design Legacy

Thief established the core vocabulary of stealth game design:
- Light/shadow as gameplay mechanics
- Surface-based noise systems
- AI with multiple awareness states
- Player agency in choosing lethal vs. non-lethal approaches
- Level design emphasizing multiple paths and exploration
- First-person stealth perspective
- Sound as a tool (water arrows to douse torches, moss arrows to quiet footsteps)

---

## 7. Case Study: Metal Gear Solid Series

### 7.1 Series Evolution

The Metal Gear Solid series evolved stealth mechanics across multiple generations:
- **MGS1 (1998):** Fixed camera, radar-based stealth, vision cones on minimap, alert/evasion/caution phases
- **MGS2 (2001):** First-person aiming, lockers as hiding spots, guard AI improvements
- **MGS3 (2004):** Camouflage index system, survival mechanics, jungle environments
- **MGS4 (2008):** OctoCamo adaptive camouflage, stress/psyche systems, battlefield stealth
- **MGSV (2015):** Open world, reflex mode, adaptive AI, buddy system, day/night cycles

### 7.2 MGSV: The Phantom Pain — Stealth Systems

**Reflex Mode:**
When a guard spots the player, time slows dramatically, giving the player a brief window to neutralize the threat before full alert triggers. Kojima initially did not want to implement it because his goal was a realistic and immersive game. However, playtesting revealed that the open-world design made detection far more frequent than in linear MGS levels, causing player frustration. Reflex Mode was added as an opt-in feature — players can disable it and receive score bonuses for completing missions without it.

**Adaptive Enemy AI:**
Every action has a reaction — this is MGSV's most innovative contribution to stealth design:
- Eliminate too many guards with headshots → guards wear helmets
- Attack frequently at night → guards deploy flashlights and night vision
- Use specific approach repeatedly → guards adapt equipment and behavior
- This creates a feedback loop where the player must vary their tactics or face increasingly prepared enemies

**Open-World Stealth:**
MGSV uses day/night cycles and weather systems as stealth tools. Night provides darkness advantage; sandstorms reduce visibility for both player and guards. The open world allows unprecedented freedom in approaching objectives — players can scout outposts with binoculars, choose approach vectors, set up distractions, and call in support.

**Buddy System:**
AI companions (D-Dog, Quiet, D-Horse, D-Walker) each provide different stealth capabilities:
- D-Dog: Marks enemies and resources automatically
- Quiet: Provides sniper cover or scouts ahead
- D-Horse: Rapid infiltration and extraction
- D-Walker: Mobile weapons platform

### 7.3 Alert/Evasion/Caution Phases (Classic MGS)

The original MGS established a three-phase alert system:
1. **Alert:** Guards know the player's position, reinforcements are called, doors are locked
2. **Evasion:** Player has broken line of sight; guards actively search the last-known area
3. **Caution:** Search has not found the player; guards remain on heightened alert with expanded patrols before eventually returning to normal

---

## 8. Case Study: Hitman — World of Assassination

### 8.1 Sandbox Assassination Design

IO Interactive's Hitman titles feature one of the most complex NPC simulations in AAA games. The game uses a **situation-driven behaviour tree system** where over 300 characters in a given level can make decisions about what they should do based on what they know is happening around them.

**NPC Routine Systems:**
NPCs live their lives with established routines — serving drinks, applying makeup, guarding entryways, cooking dinner, whatever fits the fiction of the location. These routines are **predictable and reliable** because players rely on this predictability in stealth games. However, routines can be **interrupted** as NPCs investigate items and objects that players manipulate.

**Opportunity System:**
Rather than a single solution per level, Hitman provides dozens of assassination opportunities:
- Overheard conversations hint at exploitable situations
- Environmental hazards (chandeliers, gas leaks, electrical panels)
- Timed events (fashion shows, meetings, food service)
- Each opportunity is essentially a guided puzzle with multiple possible execution methods

### 8.2 Disguise System

The disguise system is Hitman's signature mechanic and the primary enabler of social stealth:
- Every disguise grants access to specific areas (chef uniform → kitchen, guard uniform → security areas)
- Certain NPCs will **see through** the player's disguise — a chef will recognize an imposter in the kitchen, while regular guards remain oblivious
- Disguises act as keycards, opening access to forbidden areas
- Players can collect disguises from incapacitated NPCs throughout the level

**Disguise Design Rules:**
- Higher-access disguises are harder to obtain (closer to the target, requiring more setup)
- Each disguise has specific "enforcers" — NPCs who can see through it
- Disguise effectiveness varies by location — a waiter in the kitchen is normal; a waiter in the server room is suspicious

### 8.3 Level Design Philosophy

IO Interactive's design evolved from combining Blood Money's sandbox freedom with Absolution's density of detail.

**Design Challenges:**
- Levels must feel alive and reactive while deeply embedding the player as Agent 47
- Recurring events (fashion shows, model rotations) must continue even when interrupted — if a model disappears, the event goes on. This "little system is extremely hard to script"
- Each location (Dartmoor, Miami, Mumbai) features reactive NPCs with independent daily routines

**Replayability as Design Goal:**
Hitman levels are designed to be replayed dozens of times. Each playthrough reveals new routes, opportunities, and disguise chains. The scoring system (Silent Assassin rating) rewards clean, undetected kills.

---

## 9. Case Study: Dishonored

### 9.1 Design Philosophy

Dishonored is Arkane Studios' stealth-action title, a systemic game inspired by immersive sims where objectives are achievable through combat or stealth, and level objectives encourage players to explore different rules and complete them in various ways. Missions can be completed through stealth, combat, or a combination of both.

### 9.2 Supernatural Powers as Stealth Tools

**Blink (Short-Range Teleportation):**
- Allows traversal of rooftops and bypassing guards
- The cheapest ability but arguably the most powerful for any playstyle
- Second-tier upgrade extends range, making no ledge or rooftop unreachable
- Fundamentally changes level design — every balcony, rooftop, and ledge becomes a potential path

**Dark Vision (X-Ray Perception):**
- Allows the player to see enemies through walls
- Tracks the vision cones of enemies (making guard perception transparent)
- Marks noises the player is making (providing audio feedback visually)
- Combined with Blink, creates a powerful intelligence-gathering/traversal loop

**Possession:**
- Inhabit animals (rats, fish) or humans
- Use rats to travel through vents and grates
- Possess a guard to walk through security checkpoints
- One of the most creative stealth tools in any game

**Bend Time:**
- Slow or stop time entirely
- Walk past guards frozen in mid-stride
- Set up elaborate chain reactions
- At maximum upgrade, enables dramatic sequences impossible in real-time

### 9.3 Chaos System

The Chaos System is Dishonored's most distinctive design choice:
- **Low chaos** (stealth, non-lethal): Brighter world, fewer enemies, more hopeful ending
- **High chaos** (violent, lethal): Darker world, more enemies, bleaker ending
- The world literally changes based on the player's approach
- More rat swarms, more plague victims, and darker NPC dialogue in high-chaos runs

**Design Tension:**
Dishonored presents stealth and combat as distinct playstyles but arguably over-incentivizes stealth through the chaos system — players who enjoy combat are "punished" with a darker narrative. This creates a tension between mechanical freedom and narrative consequence.

### 9.4 Level Design

Dishonored's levels are dense, multi-layered spaces:
- Kaldwin's Bridge: Multiple height levels, river access, rooftop paths
- The Clockwork Mansion (Dishonored 2): Rooms that physically reconfigure
- Each level offers at least 3-4 completely distinct paths to the objective
- Rune and bone charm collectibles reward exploration off the critical path

---

## 10. Case Study: Mark of the Ninja

### 10.1 The 2D Stealth Challenge

Mark of the Ninja by Klei Entertainment faced a unique challenge: translating 3D stealth mechanics into a 2D side-scroller. The solution was to make **every system completely transparent** to the player, since the limited perspective of 2D removes spatial awareness cues available in 3D.

### 10.2 Nels Anderson's Five Stealth Design Rules ("Heresies of the Ninja")

Presented at GDC 2013, these rules define Mark of the Ninja's design philosophy:

**Rule 1: Transparent Stealth Systems**
Light and darkness are totally binary — the character's appearance immediately reveals visibility state. In shadow: black with red highlights. In light: fully colored. Additionally, the team "visualized every single noise" so players know exactly how much noise they make and its range (shown as expanding rings).

**Rule 2: Transparent AI**
Guards have three clearly communicated levels of awareness so players know exactly how guard behavior changes and why. Alert indicators above guards' heads show their current state unambiguously.

**Rule 3: Narrowing the "Gulf of Execution"**
The gap between what the player wants to do and what the controls allow. The solution was "focus aiming" — stopping time completely for precise targeting, not limited by resources. This ensures the player can always execute their intended action.

**Rule 4: Frequent Checkpoints**
With Ninja, there is basically a checkpoint between every meaningful encounter. This allows experimentation — players can try aggressive approaches without fearing loss of significant progress. Failed experiments become learning opportunities rather than frustrations.

**Rule 5: Constrained Openness**
Mark of the Ninja has less open level design than traditional stealth games because players found it much more difficult to mentally map 2D space. The team "pushed openness down a level," giving players more movement abilities that were both "precise and predictable" while using plenty of vents and alternative routes. The levels feel open within more constrained boundaries.

### 10.3 Information Feedback Philosophy

The first two rules demand game logic transparency. In Mark of the Ninja:
- You are either lit or shadowed (visual change on character)
- Sounds send out visual pings (rings showing propagation range)
- Guards' behaviors won't change without a signal indicating their awareness level

This encourages **"intentional play"** — empowering players with complete feedback so they can predict outcomes and make informed decisions. Every failure should feel like the player's mistake, not the system's opacity.

### 10.4 Fog of War

The game uses a fog system that prevents the player from seeing things the character cannot see. Areas outside the character's line of sight are darkened, and enemies in those areas are invisible. This solves the 2D problem of the player seeing "too much" — without it, the top-down view of a 2D game would make stealth trivial.

---

## 11. Immersive Sim Design Philosophy

### 11.1 Definition

Immersive sims use **interacting, reactive, and consistent game systems** to create emergent gameplay and a sense of player agency. The core defining trait is the use of simulated systems that respond to a variety of player actions, combined with a comparatively broad array of player abilities, allowing the game to support varied and creative solutions beyond what has been explicitly designed.

### 11.2 Design Principles

**Player Agency:**
Immersive sims typically task the player to complete missions but **do not enforce the means**. Game design that allows for multiple paths and/or multiple solutions in every situation is the key characteristic.

**Systemic Interaction:**
Rather than scripted outcomes, immersive sims build systems (physics, fire propagation, AI perception, environmental hazards) that interact emergently. The player discovers solutions by combining system behaviors:
- Oil + fire = burning barricade cleared
- Wind + sound = carried noise attracting distant guards
- Gravity + loose object = improvised distraction

**Consistent Rules:**
Systems must behave consistently — if fire burns wood, it burns ALL wood, not just scripted wood. This consistency allows players to form hypotheses and test them, creating a scientific approach to problem-solving.

### 11.3 Key Examples

**Deus Ex (2000):**
- Multiple paths through every level (vents, hacking, combat, social)
- Skill system that customizes player capabilities
- Non-linear mission structure with meaningful choices
- Pioneered the modern immersive sim formula

**Prey (2017):**
- Mimic ability (transform into any object in the environment)
- GLOO Cannon (create climbable surfaces anywhere)
- Recycler charges (convert objects into raw materials)
- Station-wide interconnected spaces with Metroidvania-style backtracking

**Dishonored (2012):**
- Supernatural powers as systems (Blink, Possession, Bend Time)
- Chaos system linking playstyle to narrative consequence
- Levels designed as dense, multi-layered puzzles

### 11.4 Philosophy vs. Genre

Referring to the immersive sim as a genre is probably a mistake. What it amounts to is a **collection of ideas** — established by Looking Glass alumni like Neurath, Doug Church, and Warren Spector — that can be attributed to many types of games. These games embrace the ideals that made Deus Ex, Thief, and System Shock so striking: emergent play, player agency, and complex level design. It is a design philosophy that can be applied to any genre.

---

## 12. Social Stealth Systems

### 12.1 Definition

Social stealth is a subgenre requiring the player to blend in with the social environment using disguises, behavior, and social rules rather than shadows and cover. It is a rare and endangered subgenre.

### 12.2 Hitman's Disguise-Based Social Stealth

Agent 47 blends in the spotlight, takes disguises, and makes intricate setups. The World of Assassination trilogy stands as the **pinnacle of the social stealth genre.**

**Mechanics:**
- Players study routine NPC behavior and master social cues
- Watch for opportunities while thinking logically about how NPCs might perceive them
- Each location has reactive NPCs with independent daily routines
- Disguises act as social access keys — each costume opens different areas

**Design Rules:**
- Enforcers: Specific NPCs who can see through a given disguise (same-profession NPCs)
- Trespassing zones: Areas where no disguise grants access
- Suspicious behavior: Running, carrying weapons, being in wrong areas raises suspicion
- Illegal actions: Witnessed crimes escalate to combat/alert

### 12.3 Assassin's Creed's Crowd Blending

**AC1 (2007):** Employed a social element to stealth where the player could hide among crowds by blending in. Originally required specific groups (monks, scholars) for blending.

**AC2 (2009):** Broadened social stealth by allowing the player to blend among **any group** of civilians, not just specific ones. Added social tools:
- Tossing coins to distract guards
- Hiring thieves and courtesans as distractions or cover
- Bench-sitting and blending into scripted social contexts

**AC Valhalla (2020):** Returned social stealth after several entries without it, allowing Eivor to use a cloak to blend into crowds and reduce suspicion.

### 12.4 Other Social Stealth Games

**Spy Party:** Asymmetric multiplayer — one player is a spy trying to complete objectives while acting like an NPC, while the other player is a sniper trying to identify and shoot the spy.

**The Ship:** Multiplayer assassination game where players must identify and eliminate targets while blending in with NPC passengers on a cruise ship.

**Hitman: Freelancer:** Roguelike mode that adds persistent progression and randomized objectives to the social stealth formula.

### 12.5 Design Challenges

Social stealth is hard to design because:
- NPC behavior must be complex enough that the player's behavior can meaningfully differ from it
- The player needs clear feedback on what constitutes "suspicious" behavior
- Disguise systems must be intuitive — which disguise works where, and who can see through it
- Players who understand the rules can trivialize content; players who don't understand feel arbitrary

---

## 13. Stealth-Action Hybrid Balance

### 13.1 The Core Design Tension

The principles of stealth game design are player choice, robust enemy detection rules, and the sense of a dynamic world. The core challenge of hybrid games is making **both stealth and action feel equally valid and well-designed** rather than one being a fallback for the other.

### 13.2 Lethal vs. Non-Lethal Balance

**The Asymmetry Problem:**
- A dead enemy stays dead even if found by a comrade
- An unconscious enemy can be revived and become a threat again
- To balance this, lethal approaches are made riskier by producing more noise
- Without this balance, a rational player will always choose lethal

**Dishonored's Approach (Chaos System):**
- Players have lethal and non-lethal ways to handle each target
- Choosing lethal raises the game's "chaos" level
- Higher chaos increases enemy count and darkens NPC responses
- **Criticism:** Over-incentivizes stealth, making combat feel "punished" narratively

**MGS Approach (Score-Based):**
- Players can approach however they want
- Non-lethal/undetected completions receive higher scores and rankings
- No narrative punishment for combat, but mechanical reward for stealth

**Hitman's Approach (Replay-Based):**
- Silent Assassin rating rewards clean stealth
- But the game only incentivizes different playstyles through mission replays
- No single "correct" approach — different methods are rewarded differently

### 13.3 Design Principles for Balance

**Equal Investment:**
Great stealth-combat games balance both mechanics equally well, with neither approach feeling underdeveloped or secondary. Both stealth and action should have meaningful progression systems.

**Failure Recovery:**
When stealth fails, the transition to action should feel smooth, not punishing. MGSV's Reflex Mode is one solution — a brief slow-motion window to recover from detection. The best hybrid designs make "stealth-to-combat-to-stealth" transitions feel natural.

**Player Identity:**
- Dishonored lets players self-identify as "ghost" or "warrior"
- MGS lets players earn codenames based on playstyle (Fox, Hound, etc.)
- Hitman's Silent Assassin rating creates a target identity for skilled players

### 13.4 Three Philosophies of Stealth Design

According to Game Developer articles, stealth games follow three main philosophies:

1. **The Hider:** Never be seen, never engage with the world. Pure stealth — Thief is the archetype.
2. **The Planner:** All too eager to engage with the world, but on their own terms. Hitman is the archetype — the player orchestrates elaborate setups.
3. **The Predator:** Uses stealth as a tool for more effective combat. Batman: Arkham is the archetype — stealth creates tactical advantages for powerful combat abilities.

---

## 14. Indie Stealth Games

### 14.1 Mark of the Ninja (Klei Entertainment, 2012)

Covered in detail in Section 10. Key innovations:
- Binary visibility with character color change
- Visualized sound propagation as expanding rings
- Focus aiming (time-stop for precision)
- Fog-of-war in 2D to prevent information overload

### 14.2 Invisible Inc. (Klei Entertainment, 2015)

**Innovation:** Turn-based tactical stealth — a fundamentally different approach from real-time stealth.

**Key Mechanics:**
- Procedurally generated levels (every playthrough is different)
- Turn-based movement eliminates reflex requirements
- Hacking systems for cameras, drones, and security
- Alarm level escalates each turn, creating increasing pressure
- Permadeath (roguelike structure) raises stakes
- Follows in the footsteps of Mark of the Ninja but expands into strategy

**Design Significance:**
Proves that stealth doesn't require real-time play — the core of stealth (information gathering, risk assessment, route planning) translates naturally to turn-based systems.

### 14.3 Gunpoint (Tom Francis, 2013)

**Innovation:** Rewiring as a stealth mechanic.

**Key Mechanics:**
- 2D stealth game about "rewiring things and punching people"
- Crosslink system lets players rewire building electronics
- Connect a light switch to a door, a security camera to a trapdoor
- Transform hostile environments into traps for guards
- The rewiring idea came from wanting a game about infiltrating offices with a hacking system that would let players "make bits of the environment work for you"

**Design Significance:**
Demonstrates that stealth can be based on **environmental manipulation** rather than traditional hiding and sneaking.

### 14.4 Heat Signature (Tom Francis, 2017)

**Innovation:** Procedural stealth in space.

**Key Mechanics:**
- Top-down view of procedurally generated spaceships
- Players must infiltrate ships, complete objectives, and escape
- Real-time with pause for planning
- Variety of gadgets for different approaches
- Ships are self-contained stealth puzzles

### 14.5 Aragami (Lince Works, 2016)

**Innovation:** Shadow-based teleportation in third person.

**Key Mechanics:**
- Shadow Leap: Teleport to any shadow within range
- Create shadows using Shadow Creation ability
- Limited by a shadow essence resource
- Pure stealth — one-hit kills work both ways
- Cooperative multiplayer stealth

### 14.6 Volume (Mike Bithell, 2015)

**Innovation:** Top-down stealth with level editor.

**Key Mechanics:**
- Abstract, geometric stealth inspired by Metal Gear Solid VR missions
- Community level creation and sharing
- Focus on pure stealth mechanics without combat
- Clear visual communication of enemy detection

### 14.7 Katana ZERO (Askiisoft, 2019)

**Innovation:** Stealth-action hybrid with time manipulation.

**Key Mechanics:**
- One-hit deaths for both player and enemies
- Slow-motion ability for precise action
- Each level plays as a single continuous "take"
- Replaying levels until a clean run is achieved

### 14.8 Common Indie Stealth Design Patterns

- **Mechanical transparency:** Indie games tend to make all systems visible and predictable
- **Focused scope:** Rather than broad systemic depth, indie stealth games often perfect one or two core mechanics
- **Procedural generation:** Used to increase replayability with smaller content budgets
- **2D perspective:** Reduces development cost while enabling unique design solutions
- **Genre hybridization:** Combining stealth with turn-based tactics, platforming, puzzles, or roguelike elements

---

## 15. Academic Research — Advanced Guard AI

### 15.1 Composite Potential Fields (AAAI 2025)

A recent academic framework proposes a **generic, fully explainable, training-free approach** for guard AI that integrates global knowledge and local information via Composite Potential Fields.

**Three Interpretable Maps:**
1. **Information Map:** Tracks areas the guard has recently observed vs. areas that need coverage
2. **Confidence Map:** Estimates the probability of player presence in different areas
3. **Connectivity Map:** Models spatial relationships and pathfinding costs

These three maps are combined into a single kernel-filtered decision criterion. The parametric, designer-driven approach requires only a handful of decay and weight parameters — no training or machine learning.

**Results:**
Evaluation confirms the method outperforms classical baseline methods in both **capture efficiency** and **patrol naturalness** across five representative game maps, two player-control policies, and five guard modes. Common stealth mechanics (distractions, environmental elements) integrate naturally into the framework.

### 15.2 Dynamic Guard Patrol Research

**Problem Statement:**
Guard patrol behavior is central to immersion and strategic depth, but most existing systems rely on hand-crafted routes or specialized logic that struggle to balance coverage efficiency, responsive pursuit, and believable naturalness.

**Approaches in Literature:**
- **Probabilistic models:** Track player positions using probability distributions. Computationally heavy but responsive.
- **Dynamic coverage:** Avoid repetitive paths by maximizing area coverage over time. Good coverage but sacrifice pursuit efficiency.
- **Reinforcement learning:** Adaptive multi-agent behaviors that learn from player behavior. Most adaptive but lack interpretability, complicating design iteration.

### 15.3 Procedural Guard Placement

Research on "Enhancing Stealth Gameplay Through Procedural Generation" (2024) explores algorithmic approaches to dynamic guard paths and placement in infiltration games. The goal is to reduce designer workload while maintaining quality:
- Guards placed to maximize coverage while ensuring viable stealth paths exist
- Dynamic path generation that adapts to level geometry
- Balance between coverage and player-solvability

### 15.4 Generative Methods for Guard and Camera Placement

AAAI research on generative methods explores automated placement of guards and cameras in stealth game levels:
- Constraint satisfaction approaches ensuring coverage without making levels unsolvable
- Evolutionary algorithms that optimize guard placement for difficulty targets
- Player modeling to predict where players are likely to attempt infiltration

---

## 16. Design Frameworks and Principles

### 16.1 The Four Required Elements of Stealth Game Design

From Game Developer analysis:
1. **Clear rules:** The player must understand how detection works
2. **Fair AI:** Guards must be predictable enough to plan around
3. **Meaningful choice:** Multiple approaches to every situation
4. **Recovery options:** Ways to re-enter stealth after being detected

### 16.2 Splinter Cell: Blacklist — Four Pillars of AI

Martin Walsh's GDC 2014 talk identified four key pillars of enemy AI design:
1. **Visual Perception:** How guards see (vision cones, light sensitivity, distance falloff)
2. **Environmental Awareness:** Knowledge of the space (open doors, missing objects, lights turned off)
3. **Auditory Perception:** How guards hear (sound propagation, source identification)
4. **Contextual Awareness:** Understanding of social context (is this person supposed to be here?)

Modern stealth games require AI perception models beyond simple vision cones and hearing radius — gamers expect realistic vision and hearing with social, environmental, and contextual awareness. But players also need clear feedback to understand the AI model and its current state.

### 16.3 The Stealth Design Spectrum

**Pure Stealth (Thief, Mark of the Ninja):**
- Detection = failure
- Combat is either impossible or severely penalized
- Emphasis on patience, observation, and planning

**Stealth-Action (MGS, Dishonored, Splinter Cell):**
- Detection triggers combat, but combat is viable
- Stealth is rewarded but not required
- Players can shift fluidly between approaches

**Action-Stealth (Batman: Arkham, Far Cry):**
- Stealth is one tool among many
- Combat is the primary loop; stealth provides tactical advantage
- "Predator" fantasy — stealth as empowerment

**Social Stealth (Hitman, Assassin's Creed):**
- Hiding in plain sight rather than in shadows
- Disguise, behavior, and social context replace cover and darkness
- Puzzle-like approach to infiltration

### 16.4 Information Asymmetry

The fundamental dynamic of stealth gameplay is **information asymmetry**:
- The player knows more than the guards (patrol routes, level layout, ability set)
- Guards know more about the defended area (alarm locations, reinforcement routes)
- Gameplay emerges from the player leveraging their information advantage while mitigating their disadvantages
- Tools like binoculars (MGSV), Dark Vision (Dishonored), and marking systems reduce guard information advantage
- Systems like adaptive AI (MGSV) and alarm escalation reduce player information advantage

---

## 17. Key Takeaways for Implementation

### 17.1 Detection System Design Priorities

1. **Make detection rules transparent.** The player must always understand why they were or weren't detected.
2. **Provide continuous feedback.** Light gems, visibility meters, enemy awareness indicators — the player needs real-time information about their stealth state.
3. **Layer multiple perception channels.** Vision + hearing + environmental awareness creates richer, more challenging gameplay than vision alone.
4. **Tune for player experience, not realism.** Guards should be realistic enough to be immersive but forgiving enough to be fun.

### 17.2 AI Design Priorities

1. **Start with clear states.** Patrol → Suspicious → Alert → Search → Return gives players a readable progression.
2. **Make state transitions visible.** UI indicators, audio barks, and behavioral changes should signal state transitions.
3. **Consider behavior trees over FSMs** for complex behavior within states, but use FSMs for high-level state management.
4. **Implement memory and decay.** Guards should remember events but forget over time — this creates temporal pressure and reward.
5. **Consider adaptive systems** if replayability is a priority (MGSV-style equipment adaptation).

### 17.3 Level Design Priorities

1. **Multiple paths are mandatory.** No single "correct" route.
2. **Include verticality** for observation, traversal, and dramatic moments.
3. **Create loops, not dead ends.** Players should always have escape options.
4. **Place cover to create risk gaps.** The tension of crossing open spaces between cover is core to stealth.
5. **Pace encounters emotionally.** Alternate empowerment, tension, dread, and puzzle encounters.

### 17.4 Movement Mechanic Priorities

1. **Stance affects detection.** Crouching = less visible, less noisy, slower.
2. **Surface materials affect noise.** This turns floor design into level design language.
3. **Special traversal creates identity.** Blink, grapnel guns, and wall climbing define what makes YOUR stealth game unique.
4. **Movement speed is a core tradeoff.** Fast = loud + visible, slow = quiet + hidden.

### 17.5 Recommended Reference Games by Design Goal

| Design Goal | Primary Reference | Why |
|---|---|---|
| Pure stealth with transparent systems | Mark of the Ninja | Every system is visible and predictable |
| Light/shadow detection | Thief: The Dark Project | Pioneered the mechanic; light gem is elegant |
| Social stealth / disguises | Hitman: World of Assassination | Deepest disguise system; sandbox assassination |
| Open-world stealth | Metal Gear Solid V | Adaptive AI, day/night, weather, open approach |
| Supernatural stealth | Dishonored | Powers as stealth tools; chaos system |
| Turn-based stealth | Invisible Inc. | Proves stealth works without real-time play |
| Environmental manipulation stealth | Gunpoint | Rewiring as primary stealth mechanic |
| Stealth-action hybrid balance | Dishonored / MGSV | Both handle stealth-to-combat transitions well |
| Procedural stealth | Heat Signature / Invisible Inc. | Procedural generation for replayability |

---

## Sources

### Game Developer (Gamasutra) Articles
- [Examining the Essential Building Blocks of Stealth Play](https://www.gamedeveloper.com/design/examining-the-essential-building-blocks-of-stealth-play)
- [Stealth Game Design](https://www.gamedeveloper.com/design/stealth-game-design)
- [The Anatomy of a Stealth Encounter](https://www.gamedeveloper.com/design/the-anatomy-of-a-stealth-encounter)
- [The 4 Required Elements of Stealth Game Design](https://www.gamedeveloper.com/design/the-4-required-elements-of-stealth-game-design)
- [The Three Philosophies of Stealth Game Design](https://www.gamedeveloper.com/design/the-three-philosophies-of-stealth-game-design)
- [Bringing Balance to Stealth AI in Splinter Cell: Blacklist](https://www.gamedeveloper.com/design/bringing-balance-to-stealth-ai-in-splinter-cell-blacklist)
- [Building the Original Thief's Revolutionary Stealth System](https://www.gamedeveloper.com/design/building-the-original-i-thief-s-i-revolutionary-stealth-system)
- [The AI of Hitman (2016)](https://www.gamedeveloper.com/design/the-ai-of-hitman-2016-)
- [Reinventing Stealth in 2D with Mark of the Ninja](https://www.gamedeveloper.com/design/reinventing-stealth-in-2d-with-i-mark-of-the-ninja-i-)
- [Mark of the Ninja's Five Stealth Design Rules](https://www.gamedeveloper.com/design/-i-mark-of-the-ninja-i-s-five-stealth-design-rules)
- [Key Features of Stealth Games](https://www.gamedeveloper.com/design/key-features-of-stealth-games)
- [From Pen-and-Paper to Blockouts: How Level Designers Craft Iconic Stealthy Encounters](https://www.gamedeveloper.com/design/from-pen-and-paper-to-blockouts-how-level-designers-craft-iconic-stealthy-encounters)
- [We Ask Indies: Tom Francis, Creator of Gunpoint and Heat Signature](https://www.gamedeveloper.com/design/we-ask-indies-tom-francis-creator-of-gunpoint-heat-signature-and-the-grappling-hook-game-)

### GDC Vault
- [Modeling AI Perception and Awareness in Splinter Cell: Blacklist (Martin Walsh, GDC 2014)](https://www.gdcvault.com/play/1020195/Modeling-AI-Perception-and-Awareness)
- [Of Choice and Breaking New Ground: Designing Mark of the Ninja (Nels Anderson, GDC 2013)](https://gdcvault.com/play/1017791/Of-Choice-and-Breaking-New)

### Academic Papers
- [Generic Guard AI in Stealth Game with Composite Potential Fields (AAAI 2025)](https://arxiv.org/abs/2508.18527)
- [Dynamic Guard Patrol in Stealth Games (AAAI)](https://ojs.aaai.org/index.php/AIIDE/article/download/7425/7308/10903)
- [Enhancing Stealth Gameplay Through Procedural Generation (ResearchGate 2024)](https://www.researchgate.net/publication/382186192_Enhancing_Stealth_Gameplay_Through_Procedural_Generation_An_Algorithmic_Approach_to_Dynamic_Guard_Paths_and_Placement_in_Infiltration_Games)
- [Generative Methods for Guard and Camera Placement in Stealth Games (AAAI)](https://ojs.aaai.org/index.php/AIIDE/article/download/12711/12559)
- [Examining the Essentials of Stealth Game Design (Youssef Khatib, Uppsala University)](https://www.diva-portal.org/smash/get/diva2:624222/FULLTEXT01.pdf)

### Design Analysis and Blogs
- [Stealth Game Design (Principles, Mechanics, Template)](https://gamedesignskills.com/game-design/stealth/)
- [Stealth Design Part 2 — AI States](https://www.gamedesigndiary.co.uk/post/design-stealth-part-2-ai-behaviours)
- [The Predictable Problem: Why Stealth Game AI Needs an Overhaul](https://www.wayline.io/blog/predictable-problem-stealth-game-ai-overhaul)
- [How to Make Stealth Game Spaces — 6 Level Design Strategies (Enrico Ottonello)](https://www.artstation.com/artwork/28lPBY)
- [Deep in the Shadows: Thief Design Analysis Part 1 — Light, Sound, and Stealth Systems](http://sneakybastards.net/stealthreview/thief-design-analysis-part-1/)
- [Why Hitman's Sandbox Design Leaves Other Stealth Games Behind](https://medium.com/@aarshkbhavsar/why-hitmans-sandbox-design-leaves-other-stealth-games-behind-fdc116791060)
- [Why Assassin's Creed Series Isn't Social Stealth, and What to Do About That](https://www.gamedeveloper.com/design/why-assassin-s-creed-series-isn-t-social-stealth-and-what-to-do-about-that-)
- [Inside the Revival of Social Stealth Games (GamesRadar)](https://www.gamesradar.com/inside-the-revival-of-social-stealth-games/)
- [Level Design in Hitman (Unsupervised Nerds)](https://www.unsupervisednerds.com/reads-full/2020/8/19/level-design-in-hitman)
- [The Five Rules of Stealth Game Design (PC Gamer)](https://www.pcgamer.com/stealth-game-design-mark-of-the-ninja/)
- [Creating Guard AI Suitable for a Stealth Game (Lewis Wilden)](https://guardaiproject.wordpress.com/)
- [Patrol State — Creating Guard AI Suitable for a Stealth Game](https://guardaiproject.wordpress.com/2017/10/31/patrol-state/)
- [Cover (The Level Design Book)](https://book.leveldesignbook.com/process/combat/cover)
- [Corben Gilbert — Stealth Game Level Design](https://www.corbengilbert.com/stealth-game-level-design)
- [1000 DGD — 134 Stealth Game Sight Cones](https://www.dailygamedesigns.com/games/134-stealth-game-sight-cones/)

### Wikipedia and Reference
- [Stealth Game — Wikipedia](https://en.wikipedia.org/wiki/Stealth_game)
- [Immersive Sim — Wikipedia](https://en.wikipedia.org/wiki/Immersive_sim)
- [Thief: The Dark Project — Wikipedia](https://en.wikipedia.org/wiki/Thief:_The_Dark_Project)
- [Mark of the Ninja — Wikipedia](https://en.wikipedia.org/wiki/Mark_of_the_Ninja)
- [Dishonored — Wikipedia](https://en.wikipedia.org/wiki/Dishonored)
- [Metal Gear Solid V: The Phantom Pain — Wikipedia](https://en.wikipedia.org/wiki/Metal_Gear_Solid_V:_The_Phantom_Pain)
- [Social Stealth — Assassin's Creed Wiki](https://assassinscreed.fandom.com/wiki/Social_stealth)
- [Visibility Meter — TV Tropes](https://tvtropes.org/pmwiki/pmwiki.php/Main/VisibilityMeter)
- [Immersive Sim — TV Tropes](https://tvtropes.org/pmwiki/pmwiki.php/Main/ImmersiveSim)

### Game-Specific Analysis
- [Reassessing Metal Gear Solid V (Medium / Super Jump)](https://medium.com/super-jump/reassessing-metal-gear-solid-v-3206e347e0)
- [The Evolution of Stealth Gameplay Across the Metal Gear Solid Series](https://confusingmiddle.com/2025/01/23/the-evolution-of-stealth-gameplay-across-the-metal-gear-solid-series/)
- [Phantom Choices: Conflicting Design in Metal Gear Solid V (Cloudfall Studios)](https://www.cloudfallstudios.com/blog/2018/9/4/the-potential-of-randomness-ze67p)
- [Immersive Sims and Moral Gameplay: A Case Study from Deus Ex (Paidia)](https://paidia.de/immersive-sims-and-moral-gameplay-a-case-study-from-deus-ex/)
- [IO Interactive Reflects on 25 Years of Hitman Level Design (GamesRadar)](https://www.gamesradar.com/games/hitman/theres-level-design-and-then-theres-hitman-level-design-io-interactive-leads-reflect-on-25-years-with-agent-47-the-ramifications-of-the-world-of-assassination-and-actually-realizing-we-were-about-to-do-this/)
- [25 Games With the Smartest Stealth Design](https://fictionhorizon.com/25-games-with-the-smartest-stealth-design/)
