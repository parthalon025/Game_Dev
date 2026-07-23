# Space Game Design: Comprehensive Research

**Date:** 2026-03-21
**Scope:** 12-domain survey of space game design patterns, mechanics, and implementation strategies
**Method:** Web research across developer talks, postmortems, wikis, community analysis, and technical documentation

---

## Table of Contents

1. [Space Flight Mechanics: Newtonian vs Arcade](#1-space-flight-mechanics-newtonian-vs-arcade)
2. [Orbital Mechanics in Games](#2-orbital-mechanics-in-games)
3. [Space Combat Design](#3-space-combat-design)
4. [Procedural Universe Generation](#4-procedural-universe-generation)
5. [Space Station & Colony Management](#5-space-station--colony-management)
6. [Space Exploration & Discovery](#6-space-exploration--discovery)
7. [Starmap & Galaxy Map Design](#7-starmap--galaxy-map-design)
8. [Resource Harvesting in Space](#8-resource-harvesting-in-space)
9. [Space Trading Economies](#9-space-trading-economies)
10. [Ship Customization & Building](#10-ship-customization--building)
11. [Roguelike Space Games](#11-roguelike-space-games)
12. [Space Horror](#12-space-horror)
13. [Solo Dev Space Game Scope](#13-solo-dev-space-game-scope)

---

## 1. Space Flight Mechanics: Newtonian vs Arcade

### The Spectrum of Realism

Space flight games exist on a spectrum from pure arcade (Wing Commander, Star Wars: Squadrons) to hard Newtonian simulation (Frontier: Elite II, Independence War, Children of a Dead Earth). Most successful games land somewhere in between, using what can be called "Newtonian-lite" or "assisted Newtonian" models.

### Pure Arcade Model

- **No inertia.** Ship stops when thrust stops (airplane-in-space).
- **Speed caps feel natural.** Players never question why there is a max speed.
- **Orientation = direction of travel.** Nose always points forward.
- **Examples:** Wing Commander, X-Wing/TIE Fighter, Freespace, Star Wars: Squadrons, Everspace 2.
- **Design rationale:** Makes dogfighting intuitive. Players can apply airplane/helicopter mental models. Accessibility is high. Combat pacing is predictable.

### Newtonian Model

- **Inertia is king.** Objects in motion stay in motion. Thrust changes velocity vector, not position directly.
- **6DOF (Six Degrees of Freedom).** Pitch, yaw, roll + translate on X/Y/Z axes independently.
- **Decoupled orientation from travel direction.** Ship can face one way while moving another (flight-assist-off strafing).
- **No drag.** Speed accumulates until counter-thrust applied.
- **Examples:** Frontier: Elite II, Independence War 1 & 2, Children of a Dead Earth, Rogue System, Fly Dangerous.

### The "Flight Assist" Compromise (Elite: Dangerous Model)

Elite: Dangerous implements the most commercially successful hybrid approach:

- **Flight Assist ON (default):** The fly-by-wire system constrains angular and linear velocity, making the ship behave like an airplane. The flight computer automatically applies counter-thrust to stop rotation and translation when the player releases controls. Speed is capped per-ship.
- **Flight Assist OFF:** Inertia takes over. Speed and rotation continue until the player provides counter-thrust. The flight control computer still prevents acceleration to "unsafe speeds" and spins that could damage the frame. This is a partial Newtonian mode — there is still an absolute speed cap enforced by the computer.
- **Design insight:** The speed limit exists because "dogfighting is basically WW2 style, so all the ships are kept at similar speed restrictions or dogfighting won't work right." Pure Newtonian combat at realistic speeds makes engagement windows too brief for human reaction times.

Sources:
- [Elite Dangerous Flight Model Wiki](https://elite-dangerous.fandom.com/wiki/Flight_Model)
- [Elite Dangerous Flight Assist Wiki](https://elite-dangerous.fandom.com/wiki/Flight_Assist)
- [Newtonian Flight — Giant Bomb Concept](https://www.giantbomb.com/newtonian-flight/3015-8649/games/)

### Independence War: The Gold Standard for Newtonian Combat

Independence War (I-War, 1997) was the first major game to prove Newtonian physics could work for combat:

- Full Newtonian flight model subject to inertia caused by ship mass and absence of drag.
- Unlike Wing Commander and Descent: Freespace, momentum was persistent and realistic.
- The sequel (Independence War 2: Edge of Chaos) retained the Newtonian model but simplified and made combat more accessible.
- **Stealth missions** required players to drift to mission areas without using thrusters to avoid detection — a mechanic only possible with true Newtonian physics.
- The flight computer provided assist layers similar to what Elite: Dangerous later adopted.

Sources:
- [I-War Wikipedia](https://en.wikipedia.org/wiki/I-War_(1997_video_game))
- [Independence War 2 Wikipedia](https://en.wikipedia.org/wiki/Independence_War_2:_Edge_of_Chaos)
- [Newtonian Modelling — Elite Wiki](https://wiki.alioth.net/index.php/Newtonian_modelling)

### Frontier: Elite II — The Divisive Pioneer

Frontier: Elite II (1993) introduced Newtonian flight to a mainstream audience:

- Objects set on a given course remain at that speed and direction unless deflected by collision or thruster activation.
- The implementation proved "very divisive" — some felt it was brilliant for realism, others felt it ruined the game.
- This divisiveness directly informed David Braben's later design for Elite: Dangerous, which defaulted to assisted flight.

### Speed Limits in Newtonian Games: Why They Exist

Every Newtonian space game imposes some form of speed limit, even when it breaks physics:

| Game | Speed Limit Mechanism | Justification |
|------|----------------------|---------------|
| Elite: Dangerous | Flight computer caps speed | Frame integrity / "fly-by-wire safety" |
| Star Citizen | SCM (Space Combat Maneuvering) speed | Ship computer / thruster balance |
| Rixer | Speed-capped Newtonian physics | "Pilot G-force simulation" |
| Everspace 2 | Progressive speed reduction (drag) | Arcade compromise |

**Design takeaway:** Without speed limits, combat doesn't work. Engagement windows become sub-second at realistic delta-v. The best games justify their speed limits diegetically (in-universe computer systems) rather than ignoring the contradiction.

### Atmospheric vs Vacuum Flight

Games that feature both atmospheric and vacuum flight face a design fork:

- **Star Citizen:** Different flight model in atmosphere (lift, drag, stall) vs vacuum (pure thrust).
- **Elite: Dangerous (Odyssey):** Planetary landing introduces gravity and rudimentary atmospheric effects.
- **Kerbal Space Program:** Full aerodynamic simulation in atmosphere, pure Newtonian in vacuum. Fairings, heat shields, and wing surfaces matter.
- **No Man's Sky:** Simplified — flight feels similar in atmosphere and vacuum with minor handling changes.

### Key Design Decisions for Flight Mechanics

1. **Pick your audience.** Sim enthusiasts want Newtonian. Action gamers want arcade. The market for pure Newtonian is small but passionate.
2. **Flight assist toggle** is the standard compromise. Default to assisted, let enthusiasts toggle off.
3. **Speed limits are mandatory** for combat to work. Justify them in-universe.
4. **6DOF is essential** for space feel — even arcade games should allow lateral/vertical thrust.
5. **Thrust vectoring and mass** create ship personality. Heavy ships with low thrust-to-weight ratio feel different from light fighters.

Sources:
- [Modeling Newtonian Physics in Space](https://jmpdrv.com/2015/04/10/modeling-newtonian-physics-in-space/)
- [Newtonian Physics in Space RTS — GameDev.net](https://www.gamedev.net/forums/topic/471190-newtonian-physics-in-space-rts/4095492/)
- [Space Flight Simulation Game — Wikipedia](https://en.wikipedia.org/wiki/Space_flight_simulation_game)
- [Fly Dangerous — SpaceSimCentral](https://spacesimcentral.com/community/pc-and-console-gaming/fly-dangerous-new-free-game-on-steam-offering-full-newtonian/)

---

## 2. Orbital Mechanics in Games

### Patched Conics vs N-Body Simulation

The fundamental architectural decision for any game featuring orbital mechanics is whether to use **patched conic approximation** or **full N-body simulation**.

#### Patched Conic Approximation (Kerbal Space Program)

- Divides space into "spheres of influence" (SOIs) around each celestial body.
- Within each SOI, only the gravity of that body affects the spacecraft.
- Orbits are always perfect conic sections (circles, ellipses, parabolas, hyperbolas).
- Transitions between SOIs are "patched" — the exit state from one becomes the entry state for the next.
- **Advantages:** Computationally cheap. Orbits are analytically solvable (no numerical integration needed for basic trajectories). Time warp is trivial. Predictable and learnable.
- **Limitations:** No Lagrange points, no orbital perturbation, no tidal forces, no Lissajous orbits, no halo orbits. Three-body problems are impossible.
- KSP's physics engine simulates all non-celestial objects using Newtonian dynamics; only the gravitational model is simplified.

Sources:
- [Kerbal Space Program — Wikipedia](https://en.wikipedia.org/wiki/Kerbal_Space_Program)
- [KSP Physics — Quora](https://www.quora.com/What-is-the-physics-behind-the-orbit-calculations-done-in-Kerbal-Space-Program)
- [KSP Realism Discussion — Steam](https://steamcommunity.com/app/220200/discussions/0/3140616601480965945/)

#### N-Body Simulation (Children of a Dead Earth)

- All gravitational forces from all bodies in the system are computed at each time step.
- Uses a **Fourth Order Symplectic Integrator (Forest and Ruth method)** — chosen for energy conservation over long simulations.
- Enables orbital perturbation, Lagrange points, gravitational slingshots with full accuracy, and chaotic orbits.
- **Cost:** Computationally expensive. Time warp requires careful integration. Trajectory prediction is approximate (must be numerically integrated forward).
- The developer explicitly tested patched conics and found they "diverged very heavily from the N-Body Simulator."

Sources:
- [Fun with Orbital Mechanics — Children of a Dead Earth Dev Blog](https://childrenofadeadearth.wordpress.com/2016/05/17/fun-with-orbital-mechanics/)
- [Orbital Mechanics Tag — Children of a Dead Earth](https://childrenofadeadearth.wordpress.com/tag/orbital-mechanics/)

#### Other Approaches

| Game | Orbital Model | Notes |
|------|--------------|-------|
| Kerbal Space Program | Patched conics | SOI-based, "on rails" for non-focused vessels |
| Children of a Dead Earth | Full N-body | Forest-Ruth symplectic integrator |
| Principia (KSP mod) | N-body | Adds N-body to KSP; demonstrates feasibility |
| Elite: Dangerous | Stellar Forge (seed-based) | Orbits are pre-computed, planets move on rails |
| Outer Wilds | Simplified N-body | Small system, handcrafted orbital dynamics |
| SpaceEngine | Patched conics + Keplerian | Universe explorer, not gameplay-focused |
| Simple Rockets 2 | Patched conics | Mobile-friendly KSP-like |

### Kerbal Space Program: Design Lessons

KSP is the most successful orbital mechanics game ever made. Key design decisions:

1. **Scaled-down solar system.** Kerbin (Earth analog) is 1/10th Earth's radius. This makes orbital velocities lower and orbits achievable with smaller rockets, dramatically lowering the learning curve.
2. **Visual orbit prediction.** The map view shows your projected orbit in real-time as you thrust. This is the single most important UX decision — it makes orbital mechanics visually intuitive.
3. **Maneuver nodes.** Players can plan burns ahead of time by placing nodes on their orbit and dragging prograde/retrograde/normal/anti-normal vectors. This turns orbital mechanics into a puzzle rather than a math problem.
4. **Delta-v readouts.** Later versions added delta-v budgets per stage in the VAB, letting players verify mission feasibility before launch.
5. **Time warp.** Essential for any orbital game — real orbits take hours. KSP uses physics warp (slow, maintains simulation) and on-rails warp (fast, freezes physics).

### KSP 2: Cautionary Tale

KSP 2 (Intercept Games, 2023) demonstrates the risks of orbital mechanics games:
- Development plagued by delays, COVID disruptions, and eventually studio closure in 2024.
- Technical challenges included delta-v accuracy bugs that blocked maneuver planning, trajectory visualization issues, and staging reliability problems.
- The game last received an update in June 2024, with development status unknown after Take-Two layoffs.

Sources:
- [Kerbal Space Program 2 — Wikipedia](https://en.wikipedia.org/wiki/Kerbal_Space_Program_2)
- [Games Depicting Realistic Orbital Mechanics — Quora](https://www.quora.com/Besides-Kerbal-Space-Program-are-there-any-videogames-that-realistically-depict-orbital-mechanics)

### Children of a Dead Earth: Hard Science Combat Orbits

CDE pushes orbital mechanics to its logical extreme for combat:

- **All technologies are real.** Conventional cannons, railguns, coilguns, linear induction motors, arc-lamp pumped solid-state lasers — all have working real-world prototypes.
- **Propulsion systems** include nuclear thermal rockets, combustion rockets, resistojets, and magnetoplasmadynamic thrusters.
- **Every subsystem is simulated in real time.** Reactors draw power, radiators expel heat, turrets and guns drain power.
- **Weapons are physically accurate:** Railgun projectiles are smaller, less damaging but more accurate — making them ideal for point defense. Lasers are invisible except for vaporization effects on target.
- **Player agency:** The developer's stated objective is to see what space warfare looks like after players design optimal ships and tactics, not to prescribe a "fun" combat model.
- **"No amount of realism was compromised to make things more fun, or to make things prettier. It is science first, everything else second."**

Sources:
- [Space Guns — CDE Dev Blog](https://childrenofadeadearth.wordpress.com/2016/06/14/space-guns/)
- [Weapons Tag — CDE Dev Blog](https://childrenofadeadearth.wordpress.com/tag/weapons/)
- [Children of a Dead Earth — TV Tropes](https://tvtropes.org/pmwiki/pmwiki.php/VideoGame/ChildrenOfADeadEarth)

---

## 3. Space Combat Design

### Combat Paradigms

Space combat in games falls into several distinct paradigms, each with different design requirements:

#### Paradigm 1: Dogfighting (Fighter-Scale)

- **Player controls a single fighter** in first-person or third-person view.
- Combat is fast, personal, reflex-driven.
- **Examples:** Wing Commander, Freespace 2, Star Wars: Squadrons, Everspace, Elite: Dangerous.
- **Design keys:** Weapon convergence, lead indicators, missile lock/countermeasures, shield management, power distribution (weapons/engines/shields triangle).
- **Freespace 2** is considered the gold standard: "hectic combat, complex controls, and abundance of things to worry about during dogfights."

#### Paradigm 2: Capital Ship Command

- **Player commands a large vessel** or fleet, managing subsystems rather than piloting directly.
- Combat is slower, more strategic, about positioning and system management.
- **Examples:** FTL, Cosmoteer, Star Trek: Bridge Commander, Nexus: The Jupiter Incident, Capital Command.
- **Design keys:** Shield facing, weapon arcs, power routing, crew management, damage control, boarding actions.

#### Paradigm 3: Fleet Tactics (RTS-Scale)

- **Player commands multiple ships** from a strategic/tactical view.
- Combat is about composition, formation, positioning, and engagement rules.
- **Examples:** Homeworld, Stellaris, Sins of a Solar Empire, Battlefleet Gothic: Armada, Starsector.
- **Design keys:** Unit counters (fighters < flak frigates < capital ships < bombers < fighters), formation bonuses, engagement ranges, retreat conditions.

#### Paradigm 4: Auto-Battle / Setup-Based

- **Player designs ships/fleets pre-battle** but does not directly control combat.
- Victory is determined by design decisions, not reflexes.
- **Examples:** Gratuitous Space Battles, Starsector (partially — player controls flagship, AI handles fleet).
- **Design keys:** Ship loadout optimization, AI behavior scripting, formation design, resource budgets.

Sources:
- [SF Worldbuilding: Space Combat Part 1](http://sfworldbuilding.blogspot.com/2016/01/space-combat-part-1-tactical-manoeuvres.html)
- [The Mechanics of Huge Space Battles — Positech/Cliffski](https://www.positech.co.uk/cliffsblog/2009/01/31/the-mechanics-of-huge-space-battles/)
- [15 Sci-Fi Games With The Best Space Combat — GameRant](https://gamerant.com/sci-fi-games-best-space-combat/)

### Homeworld: 3D Fleet Combat Innovation

Homeworld (1999) was the first RTS to allow full 3D unit movement:

- **Formations** provide tactical bonuses: ships in Hostile formation bunch tighter for accuracy but take more damage from area weapons. Evasive tactics break formations as ships juke unpredictably.
- **Ballistic weapons** have true physical behavior — missed rounds continue past targets and can hit friendly or other enemy ships. This replaced RNG hit/miss rolls with skill-based accuracy.
- **Tactics settings** split into Rules of Engagement (when to engage) and Stances (how to fight), giving granular control.
- **Strike Groups** organize mixed unit types for coordinated attacks.
- **Persistent fleet** across missions — losses carry forward, creating real consequences for tactical mistakes.

Sources:
- [Homeworld — Wikipedia](https://en.wikipedia.org/wiki/Homeworld)
- [Formations — Homeworld Wiki](https://homeworld.fandom.com/wiki/Formations)
- [Homeworld Remastered Collection — Steam](https://store.steampowered.com/app/244160/Homeworld_Remastered_Collection/)

### Starsector: Combat Readiness and Fleet Logistics

Starsector bridges strategic fleet management with tactical ship combat:

- **Combat Readiness (CR):** Connects campaign logistics to combat performance. Ships lose CR over time away from port, through combat damage, and through sustained deployment. Low CR reduces weapon accuracy, speed, and can cause malfunctions.
- **Deployment Points:** Battle scale determined by fleet size difference and officer quality. Players choose which ships to deploy within a point budget.
- **Damage system:** Five damage types (Kinetic, High-Explosive, Energy, Fragmentation, EMP) with different multipliers against shields vs armor, creating meaningful weapon selection.
- **Ordnance Points (OP):** Each ship has a budget for weapons, fighters, hullmods, and vents/capacitors. Allocation is the core ship-building puzzle.
- **Logistics soft caps:** Fleet has cargo, fuel, and personnel capacity. Exceeding caps costs extra supplies daily and risks accidents — not a hard wall, but a tax on overextension.
- **Mothballing:** 90% maintenance reduction for stored ships, allowing fleet flexibility without crippling logistics.

Sources:
- [Starsector Logistics & Fleet Management — Dev Blog](https://fractalsoftworks.com/2013/05/25/logistics-fleet-management/)
- [Starsector Combat Guide — Wiki](https://starsector.wiki.gg/wiki/Combat_guide)
- [Starsector Game Design Tag — Dev Blog](https://fractalsoftworks.com/tag/game-design/)

### Gratuitous Space Battles: The Auto-Battler Prototype

GSB (2009) by Cliff Harris (Positech Games) pioneered the auto-battler genre:

- **No mid-battle control.** Players design ships, set formations, configure AI behavior rules, then watch the battle play out.
- **Ship design is the gameplay.** Fixed budget and ship count limits. All depth comes from loadout optimization and positioning.
- **Sold 150,000 copies** as a solo-dev project.
- Harris acknowledged in 2024 that GSB was the first example of the auto-battler genre, predating its mainstream development in the late 2010s.

Sources:
- [Gratuitous Space Battles — Wikipedia](https://en.wikipedia.org/wiki/Gratuitous_Space_Battles)
- [Indie Innovation Spotlight: GSB — Rampant Games](https://rampantgames.com/blog/?p=4658)
- [Gratuitous Space Battles — Positech Blog](https://www.positech.co.uk/cliffsblog/category/gratuitous-space-battles/)

### The Shield Question

Combat design fundamentally branches based on shields:

- **With regenerating shields:** Combat becomes about burst damage vs sustained DPS, shield-stripping weapons, flanking to hit weak facings, and timing attacks. Skilled play can win "clean" victories with no hull damage.
- **Without shields (armor only):** Combat is attritional. Every hit does permanent damage. Positioning to minimize hits matters more than DPS optimization. More realistic but less dramatic.
- **Hybrid (Elite: Dangerous, Starsector):** Shields absorb most damage but can be overwhelmed or bypassed. Creates two-phase combat: shield-stripping phase then hull-shredding phase.

### 3D vs 2D Combat Space

- **True 3D** (Homeworld, Elite: Dangerous, Star Citizen): More realistic but harder to read tactically. UI challenges for showing unit positions. Players often flatten combat to a plane unconsciously.
- **Effectively 2D** (FTL, Starsector, Stellaris): Easier to parse, better for fleet tactics, supports top-down strategic view. Most RTS space games use this.
- **Design insight:** "In deep space environments with insignificant gravitational acceleration, movement in any direction is equally easy, making fights truly 3D." But 3D tactical interfaces are hard to make legible. Most successful fleet games compromise to 2D.

---

## 4. Procedural Universe Generation

### No Man's Sky: The Benchmark

No Man's Sky is the most ambitious procedural universe ever shipped, generating 18 quintillion planets. Key technical details:

#### Generation Pipeline

1. **Voxel-based world generation** — terrain is volumetric, allowing caves, overhangs, and destructible geometry.
2. **Polygonization** — voxels converted to renderable mesh in real-time.
3. **Texturing** — procedural texture generation based on biome parameters.
4. **Population** — flora, fauna, structures placed according to biome rules.
5. **Simulation** — weather, day/night, creature behavior.

All steps happen continuously in real-time as the player moves through the world.

#### Key Algorithms

- **L-systems (Lindenmayer systems, 1968):** Used for plant and tree generation. Recursive branching rules create natural-looking vegetation from simple grammars.
- **Fractal equations:** Terrain height, erosion patterns, and geological features.
- **Part-based creature generation:** Creatures assembled from modular parts (heads, bodies, limbs) with predetermined probability values. Parts are combined and interpolated to create novel species.
- **Superformula controversy:** Sean Murray initially credited Johan Gielis's Superformula in a 2015 New Yorker interview, but later denied using it: "No Man's Sky doesn't use superformula." Hello Games likely created their own algorithms, perhaps inspired by but legally distinct from Gielis's patented equation.

#### GDC Presentation: "Building Worlds Using Math(s)"

Sean Murray's GDC talk covered:
- The challenge of testing a game with more planets than all players combined could ever visit.
- Techniques for continuous world generation — streaming terrain as the player moves with no loading screens.
- The philosophical challenge of ensuring procedural variety doesn't become procedural sameness.

Sources:
- [GDC Vault — Continuous World Generation in No Man's Sky](https://www.gdcvault.com/play/1024265/Continuous-World-Generation-in-No)
- [Procedural Generation — No Man's Sky Wiki](https://nomanssky.fandom.com/wiki/Procedural_generation)
- [What the Code of No Man's Sky Says About Procedural Generation — Game Developer](https://www.gamedeveloper.com/programming/what-the-code-of-i-no-man-s-sky-i-says-about-procedural-generation)
- [The Algorithms of No Man's Sky — Rambus](https://www.rambus.com/blogs/the-algorithms-of-no-mans-sky-2/)

### Elite: Dangerous — Stellar Forge

The Stellar Forge generates 400 billion star systems in a 1:1 scale Milky Way:

#### Seed-Based Architecture

- A **64-bit integer** encodes: x/y/z sector coordinates, octree layer (8 levels), star system ID within sector, and body ID within system.
- When jumping to a system, galactic coordinates derive a seed for a pseudo-random number generator, producing a deterministic but "random" sequence of parameters fed to the Stellar Forge.
- **Every player sees the same system** at the same coordinates because the seed is deterministic.

#### Planetary Formation Simulation

- The Stellar Forge doesn't just place random planets — it **simulates planetary formation from first principles**.
- Takes information about known mass distribution, rolls time backward toward the Big Bang, then simulates forward.
- Bodies are "gradually aggregated over a very long simulated time from available matter, taking into account chemical composition."
- Angular momentum determines whether matter forms a single body or multiple co-orbiting bodies.

#### Real Data Integration

- **160,000 real star systems** from Hipparcos and Gliese catalogs seed the galaxy.
- ~7,000 stars visible to the naked eye are in their correct positions.
- Procedural generation fills the remaining 399.99+ billion systems.

Sources:
- [Stellar Forge — Elite Dangerous Wiki](https://elite-dangerous.fandom.com/wiki/Stellar_Forge)
- [Our Entire Galaxy Re-created in Elite: Dangerous — CONTROL500](https://ctrl500.com/tech/how-frontier-managed-to-re-create-our-entire-galaxy-in-elite-dangerous/)
- [Generating The Universe in Elite: Dangerous — 80.lv](https://80.lv/articles/generating-the-universe-in-elite-dangerous)
- [Myth Busting on Stellar Forge — Frontier Forums](https://forums.frontier.co.uk/threads/myth-busting-on-stellar-forge-and-the-generation-of-everything-from-stars-to-rocks.517029/)

### Star Citizen: Planet Tech Evolution

Star Citizen has iterated through five major versions of planetary technology:

| Version | Key Features |
|---------|-------------|
| v1 | Basic heightmap planets |
| v3 | Artist-placed landmarks on procedural terrain |
| v4 | Temperature/humidity biome maps, volumetric clouds, weather systems (snow, wind, dust, sandstorms via rotating planet-scale textures) |
| v5 (Genesis) | Added geology, soil type, soil depth data maps; alien biome support |

- **Artists carve specific areas** (ruins, mine shafts) into procedurally generated terrain, then populate with handcrafted assets. The final product is "manually based on procedurally generated content."
- **Volumetric clouds** (introduced in v4) enabled the gas giant Crusader.
- **CitizenCon 2025** showcased Nyx I: dynamic flora, alien wetlands, wind-responsive vegetation, shadow-casting craters.

Sources:
- [Planet Tech v4 — Star Citizen Wiki](https://starcitizen.tools/Planet_Tech_v4)
- [Planet Tech v5 — Star Citizen Wiki](https://starcitizen.tools/Planet_Tech_v5)
- [Genesis (Star Engine) — Star Citizen Wiki](https://starcitizen.tools/Genesis_(Star_Engine))
- [Star Citizen Procedural Planets — PC Gamer](https://www.pcgamer.com/star-citizens-procedurally-generated-planets-showcased-at-citizencon/)

### The Procedural Generation Spectrum

| Approach | Examples | Pros | Cons |
|----------|----------|------|------|
| Fully procedural | No Man's Sky, Elite: Dangerous | Infinite content, small storage footprint | Sameness, lack of hand-crafted moments |
| Procedural + hand-painted | Star Citizen, Starfield | Best of both worlds | Expensive, doesn't scale infinitely |
| Fully hand-crafted | Outer Wilds | Maximum quality, every location meaningful | Tiny scope, years of work per planet |
| Seed + rules | Dwarf Fortress, Caves of Qud | Deep emergent storytelling | Complex systems, hard to debug |

### Key Lessons in Procedural Generation

1. **The quality ceiling of procedural content is lower than handcrafted.** No algorithm matches a skilled level designer. The value is in quantity and surprise, not quality.
2. **Seed-based determinism is essential for multiplayer.** All players must see the same world at the same coordinates.
3. **Formation simulation beats random placement.** Elite's Stellar Forge produces more believable systems than random parameter selection because it models the physical processes that create real systems.
4. **Player-visible generation kills immersion.** Streaming and LOD must be seamless. No Man's Sky solved this with continuous generation that has no loading screens.
5. **Procedural generation needs rules, not randomness.** L-systems, fractal equations, and physics simulations produce coherent content. Pure randomness produces noise.

---

## 5. Space Station & Colony Management

### Oxygen Not Included: The Systems Masterclass

ONI (Klei Entertainment) is widely regarded as the deepest colony management simulation:

#### Core Design Philosophy

- **Closed-system thermodynamics.** The colony exists in a sealed asteroid. Nothing enters or leaves without player action. Every resource is either being consumed or accumulating as waste.
- **No resource disappears.** Duplicants breathe out CO2 that doesn't simply vanish — it accumulates and must be dealt with. Water is consumed, becomes polluted water, which can be filtered or boiled.
- **Cascading failure states.** A broken pipe doesn't just waste water — it floods a room, which drowns crops, which cuts food supply, which starves colonists, which reduces labor, which delays repairs.

#### Simulation Systems

1. **Gas simulation:** Per-tile gas composition, pressure, and diffusion. Multiple gas types (O2, CO2, hydrogen, chlorine, natural gas) interact and layer by density.
2. **Thermal simulation:** Per-tile temperature with conduction between adjacent tiles. Every material has thermal conductivity, specific heat capacity, and state-change temperatures. Heat management is the late-game challenge.
3. **Liquid simulation:** Fluids flow, pool, and interact with gases and temperatures. Piping system for controlled liquid routing.
4. **Power grid:** Generators, batteries, wires with load limits. Overloaded wires cause damage.
5. **Automation circuits:** Boolean logic gates for player-designed control systems.

#### Piping and Loop Design

- Piping can behave in "unobvious and unrealistic ways due to the nature of a simulation" but these quirks enable powerful player-designed systems.
- **Loop filters:** A loop of pipe with a bridge creates flow direction that can accept and circulate packets indefinitely.
- **Reservoir-based circulation:** Connecting two reservoirs in a loop (inlet1→outlet2, inlet2→outlet1) creates powerless circulation — an emergent exploit that became a legitimate strategy.
- **Cooling loops:** Players design petroleum cooling loops, SPOM (Self-Powering Oxygen Module) systems, and multi-stage thermal regulators using these pipe mechanics.

#### Design Lessons from ONI

- **Push to improve:** The game is designed to force players to "constantly improve their technology and build better systems" because resources are limited, need refreshing/recycling, or produce waste requiring intervention.
- **Overlay system:** Multiple visualization overlays (temperature, gas composition, power, piping, automation) let players inspect individual simulation layers without visual overload.
- **Soft failures:** Systems degrade gradually rather than failing instantly, giving players time to respond.

Sources:
- [ONI Is a Masterclass in Colony Sim Design — NeoGAF](https://www.neogaf.com/threads/oxygen-not-included-is-a-masterclass-in-colony-sim-design.1685195/)
- [The Genius Design of ONI — Gideon's Gaming](https://gideonsgaming.com/the-genius-design-of-oxygen-not-included-a-review/)
- [Piping — ONI Wiki](https://oxygennotincluded.fandom.com/wiki/Piping)
- [Guide/Loop Filters — ONI Wiki](https://oxygennotincluded.wiki.gg/wiki/Guide/Loop_Filters)

### Space Colony Games: The Genre Map

| Game | Focus | Unique Mechanic |
|------|-------|-----------------|
| Oxygen Not Included | Underground asteroid colony | Gas/thermal/liquid simulation per-tile |
| RimWorld | Colony storytelling | AI storyteller drives events |
| Space Haven | Spaceship colony | ONI-style gas sim + RimWorld storytelling on a ship |
| Stardeus | AI-managed ship colony | Ship is a character; AI tries to help crew |
| Dwarf Fortress | Fantasy colony sim | Deepest simulation ever made; inspired ONI and RimWorld |
| Surviving Mars | Mars surface colony | Dome management, Earth supply chain |
| Startopia | Space station management | Three-deck station design, alien species management |
| Ixion | Generation ship management | Sector-by-sector ship expansion while traveling |

### Key Design Patterns in Colony Management

1. **Resource chains, not resource pools.** The most engaging colony sims have production chains (ore → smelting → alloy → components → product) rather than flat resource accumulation.
2. **The closed-system constraint** is what makes space colony games special vs terrestrial ones. Everything must be recycled or you die.
3. **Overlay systems** are essential for managing complex simulations. Players need to see one system at a time.
4. **Soft caps with escalating consequences** (not hard walls) create more interesting decisions than binary pass/fail states.
5. **Colonist autonomy + player infrastructure** is the standard interaction model. Players don't directly control colonists — they build systems that colonists use.

---

## 6. Space Exploration & Discovery

### Outer Wilds: Knowledge as Progression

Outer Wilds (Mobius Digital) is the definitive example of knowledge-based game design:

#### Core Design Philosophy

- **The only progress is knowledge.** No upgrades, no new abilities, no experience points. The player character is identical at hour 1 and hour 20. Everything that changes is in the player's head.
- **The goal was to make a game where curiosity was the only motivation.** Director Alex Beachum explicitly removed collectibles, upgrades, and tangible progress markers to ensure exploration was intrinsically motivated.
- **Every secret is accessible from the start.** The entire solar system is open immediately. The 22-minute time loop resets everything except what the player has learned.

#### Solar System Design

- **Six handcrafted celestial bodies,** each with environmental puzzles that evolve over the 22-minute loop cycle.
- **The Hourglass Twins:** Sand flows from one planet to its sibling over the loop, gradually revealing buried structures on one while burying locations on the other. This creates time-sensitive exploration windows.
- **Compact, concentrated solar system** — "favors depth over sprawl." Each location is dense with discoveries rather than vast with empty space.
- **The player character is not the center of the game world.** Things happen whether or not the player is there to see them.

#### Design Insights (from developer interviews)

- "Designing for smaller moments of curiosity and discovery took perhaps thousands of hours of playtesting."
- "If you want people to care about the text they're reading, it helps if the people they're reading about are going through the same things as the player character."
- The ship log tracks discoveries but doesn't tell the player where to go — it's a memory aid, not a quest marker.

Sources:
- [Live, Die, Repeat: How Outer Wilds Piques Curiosity — Game Developer](https://www.gamedeveloper.com/design/live-die-repeat-how-i-outer-wilds-i-piques-curiosity-in-an-ambivalent-solar-system)
- [Outer Wilds: Progress and Purpose — First Person Scholar](https://www.firstpersonscholar.com/outer-wilds-progress-and-purpose/)
- [Outer Wilds — Wikipedia](https://en.wikipedia.org/wiki/Outer_Wilds)

### The Exploration Spectrum

| Game | Approach | Scale | Discovery Model |
|------|----------|-------|----------------|
| Outer Wilds | Handcrafted, knowledge-gated | 1 small solar system | Every discovery is meaningful, curated |
| No Man's Sky | Procedural, scan-based | 18 quintillion planets | Breadth over depth, catalog completion |
| Starfield | Hybrid (procedural + handcrafted) | 1,000 planets | Main quests handcrafted, filler procedural |
| Elite: Dangerous | Procedural, first-discovery claims | 400 billion systems | Explorer's log, community cartography |
| Subnautica | Handcrafted, depth-gated | 1 ocean planet | Technology unlocks deeper exploration zones |

### Scanning Systems: Design Tradeoffs

Scanning is the primary exploration mechanic in most space games, but implementation varies dramatically:

- **Starfield (criticized):** "A single scan reveals all the resources and which regions of the globe are richest in what. There's zero sense of wonder." Revealing everything instantly removes motivation to explore the surface.
- **No Man's Sky:** Scanning rewards credits and catalog entries. Each creature/plant must be individually scanned. Discovery uploads provide resources.
- **Elite: Dangerous:** Detailed scanning requires flying close to bodies and using FSS (Full Spectrum Scanner) and DSS (Detailed Surface Scanner). Multi-step process rewards patience.
- **Subnautica:** Scanner reveals blueprint fragments progressively. Scanning is how you learn to build new technology.

**Design principle:** Scanning should **reward curiosity, not replace it.** The best scanning systems reveal partial information that motivates further exploration, not complete information that eliminates it.

### Scale vs Depth: The Fundamental Tension

The #1 design tension in space exploration is between **scale** (how much space) and **depth** (how much meaning):

- **Outer Wilds** proves that a tiny solar system can feel more vast than 1,000 planets "because you're feeling every step of it and how dangerous it is far more intimately."
- **Starfield** demonstrates that 1,000 planets with nothing to do is worse than 6 planets packed with secrets.
- **No Man's Sky** resolves the tension with post-launch updates adding bases, NPCs, missions, and multiplayer — layering depth onto breadth.
- **Elite: Dangerous** accepts that most of its 400 billion systems will never be visited and leans into the explorer fantasy of being the first human to see something.

**Recommendation for indie devs:** Default to depth. A single well-designed star system with 3-5 distinct planets, each with handcrafted secrets, will create a better exploration experience than 100 procedural systems with random terrain.

Sources:
- [Starfield Guide: Frictionless Game Design — Barrel Drill](https://www.barreldrill.com/starfield-guide-frictionless-game-design/)
- [The Ways Different Space Games Have Handled Traversal and Scale — ResetEra](https://www.resetera.com/threads/the-ways-different-space-games-have-handled-traversal-and-scale.932520/)
- [10 Best Space Exploration Games — Space.com](https://www.space.com/best-space-exploration-games)

---

## 7. Starmap & Galaxy Map Design

### Design Challenges

Galaxy maps must solve several UX problems simultaneously:

1. **3D navigation in a 2D interface.** Space is three-dimensional but screens are two-dimensional.
2. **Scale management.** Zooming from galaxy scale to system scale to planetary scale.
3. **Information density.** Star types, faction control, trade routes, resource availability, player history — all competing for visual space.
4. **Pathfinding visualization.** Players need to see routes, fuel ranges, and jump distances.
5. **Orientation.** Players must maintain a sense of "where am I?" at all scales.

### Implementation Patterns

#### No Man's Sky Galaxy Map

- **Path types** distinguished by color: Red (Atlas), Purple (Black Hole), Orange (Galaxy Center), Green (Current Mission).
- **Map modes:** Path to Center (Yellow), Atlas Path (Red), Path to Waypoint (Blue), Free Exploration.
- **Known issues:** Waypoints set to saved systems get wiped on save reload. Zoom level criticized as too close, making navigation disorienting.
- **Community feedback:** "Decrease the zoom level — if we were zoomed out more, it would be infinitely easier and less disorienting to navigate."

#### Elite: Dangerous Galaxy Map

- **Realistic 3D star field** at multiple zoom levels (local cluster → sector → galactic).
- **Filtering system:** Stars filterable by type, allegiance, services, trade data.
- **Route planning:** Auto-routing with fuel range constraints.
- **Trade data overlay:** Shows import/export goods per system.
- **Bookmarks and visited system history.**

#### Stellaris Galaxy Map

- **2D projected galaxy** with lane-based connections between systems.
- **Rich overlay system:** Political, diplomatic, trade, migration, and military map modes.
- **Information hierarchy:** Galaxy view → system view → planet view with consistent UI language.

### Best Practices for Starmap Design

1. **Multiple zoom levels** with distinct visual languages at each scale.
2. **Color coding** for navigation path types (main quest, side content, unexplored, danger zones).
3. **Bookmarking and waypoint persistence** — players must be able to mark destinations and have them survive save/load.
4. **Filter systems** to reduce visual clutter (show only systems with X resource, Y faction, Z services).
5. **Minimap + full map** — a persistent minimap for orientation, full map for planning.
6. **Fuel/range circles** showing which destinations are reachable from current position.
7. **Progressive disclosure** — don't show everything at once. Reveal system details as players zoom in or scan.
8. **Breadcrumb trails** showing where the player has been, reducing revisitation of empty space.

Sources:
- [No Man's Sky Galaxy Map Navigation — Steam Community](https://steamcommunity.com/app/275850/discussions/0/595140012858695656/)
- [Galaxy Navigation — Dyson Sphere Program — Steam](https://steamcommunity.com/app/1366540/discussions/0/3110269213852771857/)
- [Star Map Generator — The Expanding Frontier](https://expandingfrontier.com/2020/04/star-map-generator-gui-edition/)

---

## 8. Resource Harvesting in Space

### EVE Online: The Player-Driven Resource Economy

EVE Online has the most mature space mining system, running for 20+ years:

#### Mining Mechanics

- **Mining lasers, strip miners, and ice harvesters** extract ore from asteroids over time.
- **Critical successes** can occur (starting at 1% chance), granting 200% bonus yield without depleting the asteroid — a lottery-like excitement mechanic.
- Ore is **refined into minerals** at stations, which are the base materials for all player-created items (ships, modules, structures).
- **Asteroid belts are contested territory** — corporations and alliances fight over them to fuel empires. Mining is PvP-adjacent content because miners are targets.

#### Mining Specialization

- **Venture** (cheap mining frigate) → **Mining Barges** (Procurer, Retriever, Covetor) → **Exhumers** (Skiff, Mackinaw, Hulk).
- Ships specialize in different profiles: tank (survive attacks), yield (maximum extraction), capacity (stay on-field longer).
- **Rorqual** (capital ship) enables industrial-scale mining with fleet bonuses.

Sources:
- [Mining — EVE University Wiki](https://wiki.eveuniversity.org/Mining)
- [Asteroids and Ore — EVE University Wiki](https://wiki.eveuniversity.org/Asteroids_and_ore)

### Elite: Dangerous: Multi-Layer Mining

Elite delivers the most mechanically varied mining experience:

#### Mining Types

1. **Laser Mining:** Point mining laser at asteroid surface, extract fragments, scoop them up. Simple but effective.
2. **Core Mining:** The signature mechanic. Use pulse-wave analyzer to identify asteroids with valuable cores. Fire seismic charges into fissures (different fissure strengths require matched charge strengths). Get the charge right, and the asteroid cracks open revealing the core. Get it wrong, and you lose the deposit.
3. **Sub-surface Mining:** Drill into specific deposits on asteroid surfaces for targeted extraction.
4. **Surface Mining:** Use abrasion blaster to knock off surface deposits.

#### Design Insight

"Elite: Dangerous delivers one of the most intricate asteroid mining systems in any space sim — from scanning for hotspots with a pulse-wave analyzer to cracking open asteroid cores with seismic charges, every step demands planning and the right equipment."

The key design innovation is that **mining is skill-based, not just time-based.** Core mining in particular requires:
- Pattern recognition (identifying valuable asteroids)
- Precision (matching charge strength to fissure strength)
- Risk/reward (overcharging destroys the deposit)

Sources:
- [Elite Dangerous Mining Mechanics — EdMining](https://edmining.com/elite-dangerous-mining-mechanics/)
- [Core Mining — EdMining](https://edmining.com/core-mining/)
- [Elite Dangerous Space Mining — PCGamesN](https://www.pcgamesn.com/elite-dangerous/elite-dangerous-mining)

### Resource Harvesting Patterns Across Games

| Game | Harvesting Model | Key Innovation |
|------|-----------------|----------------|
| EVE Online | Time-based extraction, refining chain | Player economy drives value; PvP risk |
| Elite: Dangerous | Skill-based multi-method mining | Core mining mini-game |
| No Man's Sky | Scan + laser extraction | Simple, accessible, feeds crafting |
| Space Engineers | Drill-based voxel removal | Physically destructive — asteroid shape changes |
| Avorion | Laser mining + salvaging wrecks | Material tiers (iron→titanium→naonite→trinium→xanion→ogonite→avorion) |
| Deep Rock Galactic | FPS mining in procedural caves | Team roles, environmental hazards, time pressure |
| Astroneer | Terrain deformation tool | Satisfying physical interaction with landscape |

### Design Principles for Space Mining

1. **Mining must serve a purpose.** Resources must feed a crafting/building/trading system that players care about.
2. **Skill-based mining > time-based mining.** Active engagement (core cracking, precise drilling) beats passive waiting (laser pointed at rock for 60 seconds).
3. **Risk/reward balances engagement.** EVE's mining in dangerous space and Elite's mining in hazardous rings create meaningful choices.
4. **Visual feedback matters.** Seeing the asteroid crack, watching resources stream into cargo, hearing the hull fill — these are the moments that make mining satisfying.
5. **Material tiers create progression.** Better materials deeper/farther/more dangerous drives exploration.

---

## 9. Space Trading Economies

### X4: Foundations — The Simulated War Economy

X4: Foundations has the deepest single-player space economy simulation:

#### Economic Architecture

- **Full supply chain simulation:** Raw materials → refined goods → components → finished products → ships/stations.
- **Every station, ship, and piece of equipment exists in the economy.** Wares are traded, prices rise and fall based on supply/demand, resources flow into shipyards.
- **Everything the player uses — from ammo to carriers — is produced within the economic network.** Nothing materializes from nowhere.

#### Economic Drivers

- **War drives the economy.** Ships are constantly built because the universe has ongoing wars (faction conflicts, Xenon invasions, Kha'ak raids). Ships get destroyed, creating demand for replacements, which creates demand for components, which creates demand for raw materials.
- **"War time" economy:** Miners collect resources → factories produce parts → shipyards build ships → ships get destroyed → cycle repeats.

#### Supply and Demand

- Purchasing a ship creates a **deficit in the station's resource account**, immediately generating buy orders to sector traders.
- Those buy orders drive purchases at stations, which need inputs to replenish outputs.
- **Price elasticity:** Prices for goods rise when supply is scarce and fall when oversupplied.
- Players can manipulate the economy by establishing monopolies on critical goods.

#### Player Economic Participation

- Own multiple ships and stations operated by hired NPC pilots and managers.
- Build factory complexes, trading networks, mining fleets, and military forces — all functioning autonomously within the simulation.
- Eventually command huge fleets of trading ships, mining ships, production stations, and military ships.

Sources:
- [X4: Foundations Economy Primer — Steam Guide](https://steamcommunity.com/sharedfiles/filedetails/?id=2968249103)
- [X4: Foundations — Steam](https://store.steampowered.com/app/392160/X4_Foundations/)
- [Economy Simulation — X4 Steam Discussions](https://steamcommunity.com/app/392160/discussions/0/733658398226259846/)

### EVE Online: The Real-World Virtual Economy

EVE's economy is the most studied virtual economy in academic literature:

#### Key Economic Features

- **Player-driven market.** Almost every item in the game is crafted and sold by players.
- **ISK (Interstellar Kredits)** is the primary currency, generated through NPC bounties, mission rewards, and other "faucet" activities.
- **PLEX (Pilot License Extension)** bridges real money and in-game economy. Players buy PLEX with real money, sell for ISK. This creates a real-money floor for ISK value.
- **ISK sinks and faucets** maintain economic balance:
  - **Faucets:** Bounties, mission rewards, insurance payouts, blue loot (generate ISK from nothing).
  - **Sinks:** Market transaction taxes, broker fees, repair costs, sovereignty costs (remove ISK from circulation).
- **Professional economist on staff.** CCP employed Dr. Eyjolfur Gudmundsson as Chief Economist to monitor and adjust the economy.

#### Design Lessons from EVE

1. **Destruction drives economic health.** Ships lost in combat create demand for replacements. Without destruction, supply infinitely accumulates and prices crash.
2. **Regional markets, not global.** Goods must be physically transported between stations. This creates trade opportunities and logistics challenges.
3. **Market manipulation is gameplay.** Cornering markets, price manipulation, and economic warfare are legitimate strategies.
4. **Inflation control requires active faucet/sink management.** Even with professional economists, EVE has experienced inflation events.

Sources:
- [The Counterintuitive Economy of EVE Online — INN](https://imperium.news/the-counterintuitive-economy-of-eve-online/)
- [ISK Sink or ISK Faucet — FasterCapital](https://fastercapital.com/content/ISK-Sink-or-ISK-Faucet--The-Economic-Balance-in-EVE-Online.html)
- [Designing Game Economies: Inflation, Resource Management, and Balance — Medium](https://medium.com/@msahinn21/designing-game-economies-inflation-resource-management-and-balance-fa1e6c894670)

### Trading Economy Design Patterns

| Pattern | Example | Mechanism |
|---------|---------|-----------|
| **Supply chain simulation** | X4: Foundations | Raw → refined → manufactured, all simulated |
| **Player-driven market** | EVE Online | Players set prices, no NPC price floors |
| **NPC-driven with player participation** | Elite: Dangerous | Background Simulation drives economy, players influence |
| **Simple buy low/sell high** | Freelancer, Rebel Galaxy | Static price tables, geography-based arbitrage |
| **Barter/reputation** | No Man's Sky | Trade goods at stations, unlock items via reputation |
| **Abstract resource** | FTL, Stellaris | Resources are currencies, not physical goods |

### Design Principles for Trading Economies

1. **Consumption must exist.** Without something destroying or consuming goods, supply accumulates infinitely and trade becomes pointless.
2. **Geography creates opportunity.** Goods produced cheaply in one region and demanded in another create natural trade routes.
3. **Information asymmetry drives engagement.** Players who scout prices, identify gaps, and transport goods should be rewarded for that knowledge work.
4. **Risk proportional to reward.** The most profitable trade routes should pass through dangerous space.
5. **The economy must be readable.** Players need dashboards, price history charts, and supply/demand indicators to make informed decisions.
6. **NPC economic actors prevent player-caused collapse.** In pure player economies, player exodus kills the economy. NPC buyers/sellers provide a floor.

---

## 10. Ship Customization & Building

### Cosmoteer: Starship Architect & Commander

Cosmoteer is the current standard-bearer for modular ship design:

#### Design System

- **Block-based modular construction.** Ships are assembled from individual modules on a grid: weapons, engines, reactors, hallways, crew quarters, cargo bays, armor.
- **Module placement affects performance.** Weapon placement determines firing arcs. Engine placement affects maneuverability. Reactor proximity to weapons reduces power delivery time.
- **Each module is individually targetable and destructable.** Whole ships can break apart into multiple pieces during combat.
- **Intuitive tools, deep mastery.** "Easy to learn but hard to master" — basic ships are trivial to build, optimal ships require deep understanding of internal logistics.

#### Crew and Logistics Simulation

- **Crew are individually simulated** (from half-dozen to 1,000+). They are autonomous but customizable with roles and priorities.
- **Crew deliver everything.** Power moves through the ship via crew carrying batteries from reactors. Ammo moves from factories to weapons via crew hands. Missiles are assembled in factories, then individual missile parts are hand-carried by crew to launchers.
- **Pathfinding matters.** Crew use fastest paths. Corridor layout is an "indirect control" mechanism — players influence crew behavior by designing efficient hallways.
- **Fire simulation.** Fires spread to neighboring rooms, crew move slower through fire, modules burn until destroyed or extinguished.

#### Tactical Targeting

- Target enemy weapons to eliminate offensive capability.
- Destroy shields to lower defenses.
- Go for the kill by taking out the reactor.
- This creates a natural decision tree during combat.

Sources:
- [Cosmoteer Official Site](https://cosmoteer.net/)
- [Cosmoteer Ultimate Ship Design Guide — Steam Community](https://steamcommunity.com/sharedfiles/filedetails/?id=2866401542)
- [Crew — Official Cosmoteer Wiki](https://cosmoteer.wiki.gg/wiki/Crew)
- [Cosmoteer 0.12.0 — Dev Blog](https://blog.cosmoteer.net/2017/06/cosmoteer-0120-missiles-fires-and-more.html)

### Space Engineers: Voxel-Based Construction

Space Engineers (Keen Software House) focuses on engineering simulation:

#### Construction System

- **Block-based grids** form the foundation of all constructs (ships, stations, rovers).
- **Volumetric objects** have real mass, inertia, and velocity.
- **Individual blocks have real volume and storage capacity** — can be assembled, disassembled, deformed, repaired, or destroyed.
- **Voxel terrain** is destructible by drills, explosions, collisions, and meteors.
- **Collisions are simulated** — impacts devastate ships, rovers, voxels, and player characters equally.

#### Engineering Focus

- Players must consider structural integrity, center of mass, thruster balance, power generation, and cargo capacity.
- Conveyors move resources between connected blocks — creating an engineering puzzle for resource routing.
- Programmable blocks allow in-game scripting for automation.
- **Over 5 million copies sold** as of 2024.

Sources:
- [Space Engineers — Wikipedia](https://en.wikipedia.org/wiki/Space_Engineers)
- [Damage Mechanics — Space Engineers Wiki](https://spaceengineers.wiki.gg/wiki/Damage_Mechanics)
- [Space Engineers Voxel Sandbox — NWN](https://nwn.blogs.com/nwn/2019/08/space-engineers-voxel-sandbox-game.html)

### Avorion: Scalable Block Building

Avorion (Boxelware) combines block-based ship building with procedural galaxy exploration:

- **Dynamically scalable blocks** — no fixed block size, allowing fine detail or broad construction.
- **No limits on size or complexity** beyond resources available.
- **Material tiers** (iron → titanium → naonite → trinium → xanion → ogonite → avorion) unlock as players explore deeper into the galaxy toward the center.
- **Co-op multiplayer** allows collaborative ship and station construction.
- **Procedural galaxy** with factions, trade, and combat. Ships must function in all contexts.

Sources:
- [Avorion Official Site](https://www.avorion.net/)
- [Avorion — Steam](https://store.steampowered.com/app/445220/Avorion/)

### Empyrion: Galactic Survival

Empyrion combines Space Engineers-style building with survival gameplay:

- **Voxel-based terrain** — players can flatten, dig, and tunnel through planetary surfaces.
- **Multiple vessel classes:** Small vessels, capital vessels, hover vessels, bases — each with distinct construction rules and capabilities.
- **Planetary exploration** with gravity, atmosphere, terrain, vegetation, climate, and resources unique to each world.
- Uniquely combines "space simulations, construction games, survival games, and ego-shooters."

Sources:
- [Empyrion: Galactic Survival — Steam](https://store.steampowered.com/app/383120/Empyrion__Galactic_Survival/)

### Ship Building Design Patterns

| Pattern | Games | Key Feature |
|---------|-------|-------------|
| **Modular block grid** | Cosmoteer, FTL | 2D grid, functional blocks, crew simulation |
| **Voxel engineering** | Space Engineers, Empyrion | 3D blocks with physics, structural integrity |
| **Scalable blocks** | Avorion | Variable-size blocks for detail control |
| **Component slots** | Elite: Dangerous, Everspace 2 | Pre-designed hulls with swappable components |
| **Part-based assembly** | KSP, Simple Rockets 2 | Physics-realistic assembly from engines, tanks, capsules |

### Key Design Principles for Ship Building

1. **Internal logistics are the secret sauce.** Cosmoteer's crew carrying ammo and power makes ship layout meaningful. Without logistics, block placement is just aesthetic.
2. **Destructibility rewards good design.** When modules can be individually destroyed, armor placement, redundant reactors, and protected internals matter.
3. **Material tiers drive exploration.** Avorion's material progression toward the galaxy center gives players a reason to push deeper.
4. **The building tool IS the game.** In ship-building games, the editor/builder should be the most polished, intuitive, and satisfying part of the experience.
5. **Test immediately.** Players should be able to go from building to combat testing in seconds, not minutes. Fast iteration loops are essential.

---

## 11. Roguelike Space Games

### FTL: Faster Than Light — The Genre Definer

FTL (Subset Games, 2012) defined the space roguelike and is one of the most influential indie games ever made.

#### Origin and Design Philosophy

- Created by **Matthew Davis and Justin Ma** as a "three-month side project" — no design document.
- **Core fantasy:** "What would it feel like to be the captain of a starship?" Not a pilot — a captain. "Make the player feel like they were Captain Picard yelling at engineers to get the shields back online."
- **Intended success rate:** 10% win rate. The game was designed as a "suicide mission."
- **GDC 2013 postmortem:** "Designing Without a Pitch" — Davis and Ma discussed how not having a design document forced them to test ideas against their core fantasy rather than a spec.

#### Core Mechanics

- **8 procedurally-generated sectors** with events, shops, and encounters.
- **Pausable real-time combat** — pause at any moment to issue orders, then unpause.
- **Ship subsystems** (shields, weapons, engines, medbay, doors, sensors, piloting, oxygen) that can be individually powered, crewed, damaged, and repaired.
- **Crew management** — crew members assigned to stations provide bonuses. Crew gain experience. Crew can die permanently.
- **Rebel fleet pursuit** — a "doom clock" that prevents turtling. Linger too long and the rebel fleet catches you.
- **Permadeath** — ship destruction ends the run. No saves, no reloads.
- **Ship unlocks** — beating the game (or achieving specific goals) unlocks new ship layouts with different starting configurations.

#### Why FTL Works

1. **Every run tells a story.** Emergent narrative from random events, crew deaths, and desperate combat decisions.
2. **Meaningful choices with incomplete information.** Resource scarcity forces agonizing tradeoffs.
3. **Quick run time** (~1-2 hours) makes permadeath tolerable — you lose progress, not an evening.
4. **Depth in simplicity.** Only a handful of systems to manage, but their interactions create enormous decision space.

Sources:
- [GDC Vault — Designing Without a Pitch: FTL Postmortem](https://gdcvault.com/play/1018034/Designing-Without-a-Pitch-FTL)
- [Designing Without a Pitch — FTL Postmortem — Game Developer](https://www.gamedeveloper.com/design/designing-without-a-pitch---an-em-ftl-em-postmortem)
- [FTL: Faster Than Light — Wikipedia](https://en.wikipedia.org/wiki/FTL:_Faster_Than_Light)
- [The Making of FTL — PocketGamer](https://www.pocketgamer.biz/feature/58956/ftw-the-making-of-faster-than-light/)

### Into the Breach: Perfect Information Roguelike

Into the Breach (Subset Games, 2018) — FTL's successor — takes a radically different approach:

- **Turn-based combat** with telegraphed enemy moves. Players see exactly what enemies will do next turn.
- **Procedurally-generated scenarios** on preset map templates, broken into island sequences.
- **Permadeath with time travel:** If the player loses, one pilot can be sent back in time to the start, retaining experience and abilities. This creates meta-progression where pilot quality carries across runs.
- **Core design difference from FTL:** Into the Breach is about **preventing damage** (pushing enemies out of attack positions) rather than dealing damage. It's a puzzle game wearing a tactics game's skin.

Sources:
- [Into the Breach — Wikipedia](https://en.wikipedia.org/wiki/Into_the_Breach)
- ['Into the Breach' vs 'FTL' — The New Subset of Roguelikes — Fandom](https://www.fandom.com/articles/into-the-breach-vs-ftl)

### Everspace: FTL in 3D

Everspace (Rockfish Games, 2017) transplants FTL's structure into a 3D space shooter:

- **Sector map with point-to-point jumps** — structurally identical to FTL.
- **Pursuing enemies** that pressure forward movement — same doom clock mechanic.
- **Rogue-lite, not roguelike:** Death is expected. Credits earned during runs purchase permanent upgrades (perks) that improve future runs. This is the key difference from FTL — you're always making permanent progress.
- **Procedural course plotting** ensures each run encounters different settings.
- **Crafting and upgrading** during runs with found materials.
- **Overarching story** revealed progressively across runs as the player reaches new milestones.
- **Commercial success:** $475K Kickstarter, 1+ million copies sold.
- **Sequel pivot:** Everspace 2 abandoned the roguelike formula entirely for an open-world RPG/looter-shooter, demonstrating the tension between roguelike structure and broader market appeal.

Sources:
- [Everspace — Wikipedia](https://en.wikipedia.org/wiki/Everspace)
- [EVERSPACE — Kickstarter](https://www.kickstarter.com/projects/rockfishgames/everspace)
- [Everspace 2 CEO Interview — GameRant](https://gamerant.com/everspace-2-rockfish-ceo-series-roguelike-looter-shooter-transformation-explained/)

### Roguelike Space Game Design Patterns

| Element | FTL | Into the Breach | Everspace | Crying Suns |
|---------|-----|-----------------|-----------|-------------|
| **Combat** | Real-time pausable | Turn-based | Real-time action | Real-time pausable |
| **Permadeath** | Full | Pilot survives | Credits survive | Full |
| **Meta-progression** | Ship unlocks only | Pilot XP carries over | Permanent upgrades | Ship unlocks |
| **Run length** | 1-2 hours | 3-5 hours | 2-4 hours | 6-10 hours |
| **Information** | Partial (fog of war) | Perfect (telegraphed) | Partial | Partial |
| **Core loop** | Manage ship systems | Solve combat puzzles | Dogfight + loot | Manage fleet |

### Key Design Principles for Roguelike Space Games

1. **The doom clock is essential.** Without forward pressure (rebel fleet, time limit, resource depletion), players turtle and the roguelike structure collapses.
2. **Run length must match permadeath severity.** Shorter runs = more acceptable permadeath. FTL's 1-2 hour runs make death tolerable. A 20-hour permadeath game would be cruel.
3. **Meta-progression keeps players coming back.** Pure roguelike (no permanent progress) requires very tight design. Rogue-lite (permanent upgrades) is more forgiving and commercially successful.
4. **Every run should be winnable.** Random generation must be fair. Players should never feel a run was doomed from the start by bad RNG.
5. **Emergent narrative replaces authored narrative.** The story of each run is created by player decisions meeting random events. This is the genre's storytelling superpower.

---

## 12. Space Horror

### Dead Space: Diegetic UI as Horror Mechanic

Dead Space (Visceral Games, 2008) revolutionized horror game design through its interface:

#### Diegetic UI Design

- **No traditional HUD.** All gameplay information exists in the game world:
  - **Health:** A light bar on Isaac Clarke's back armor shows health status. Players must look at their character's back, not a corner of the screen.
  - **Ammo:** Projected as holograms when Isaac aims a weapon. No permanent ammo counter.
  - **Inventory/map:** Holographic projections from Isaac's suit. The game world continues while browsing inventory — no pause menu safety.
  - **Objective marker:** A beam projected from Isaac's suit pointing toward the next objective.

#### Design Philosophy

- **The Ishimura (ship) is treated as a character.** Its voice is conveyed through the UI — the ship's state is communicated through environmental and interface design.
- **Vulnerability through UI:** The lack of HUD makes every moment require attention. "No time to distract yourself or feel safe." Players can't glance at a health bar in peripheral vision — they must actively check.
- **Fourth wall preservation:** Diegetic UI "bolsters suspension of disbelief" by never breaking the fiction.

#### GDC Presentation

Dino Ignacio, lead UI designer, gave a GDC talk: "Crafting Destruction: The Evolution of the Dead Space User Interface," detailing the philosophy, early attempts, and development process that led to the diegetic system.

Sources:
- [Markers I: A Deep Dive Into Dead Space's UI — Giant Bomb](https://www.giantbomb.com/profile/gamer_152/blog/markers-i-a-deep-dive-into-dead-spaces-ui/249377/)
- [Dead Space: The UI Art That Disappears — Medium](https://medium.com/@lorenzoardeni/dead-space-the-ui-art-that-disappears-in-the-game-world-289718133c29)
- [Diegetic UI Lessons: Dead Space vs Callisto Protocol — Medium](https://medium.com/@jaiwanthshan/designing-effective-diegetic-ui-lessons-learned-from-dead-spaces-success-and-the-callisto-dbf803639dd6)
- [GDC Vault — Crafting Destruction: Dead Space UI Evolution](https://gdcvault.com/play/1017723/Crafting-Destruction-The-Evolution-of)
- [Beyond the HUD: Diegetic Interfaces in Game Design — Wayline](https://www.wayline.io/blog/diegetic-interfaces-game-design)

### Alien: Isolation — AI Director and Adaptive Horror

Alien: Isolation (Creative Assembly, 2014) has the most sophisticated horror AI ever created:

#### Two-Tier AI System

1. **Director AI (Macro Level):** Always knows both the xenomorph's and the player's location. Periodically tells the xenomorph to head toward the player's **general area** — critically, it never reveals the player's exact position.

2. **Xenomorph AI (Micro Level):** Over 100 behavior tree nodes. Top level has ~30 nodes selecting behavior types, branching into large sub-sections for specific tasks.

#### Menace Gauge System

- **Measures perceived player tension** based on:
  - Whether the creature is nearby
  - Whether the player can hear it moving
  - Whether the player can actually see it
  - How quickly the alien can reach the player
  - How long it has been close by
- **When menace peaks too long,** the alien enters "backstage" mode and backs off, preventing the tension from becoming numbing.
- **Difficulty levels** dramatically affect backstage duration:
  - Higher difficulty = less backstage time, increased menace gauge duration, reduced patrol radius around player.

#### Two Operational States

- **Front Stage (Active):** Xenomorph sweeps areas after noise or triggers, actively hunting.
- **Backstage (Passive):** Alien retreats to vents, moves through hidden paths, gives the player breathing room before the next encounter.

#### Adaptive Behavior

The xenomorph **learns from player behavior:**
- If the player hides in lockers frequently, the alien starts checking lockers.
- If the player uses the motion tracker constantly, the alien notices the beeping.
- If the player uses fire (flamethrower, flares), the alien initially fears fire but gradually becomes more aggressive around it.

Sources:
- [Revisiting the AI of Alien: Isolation — AI and Games](https://www.aiandgames.com/p/revisiting-alien-isolation)
- [The Perfect Organism: The AI of Alien: Isolation — Game Developer](https://www.gamedeveloper.com/design/the-perfect-organism-the-ai-of-alien-isolation)
- [The Illusion of Intelligence: Alien: Isolation AI Breakdown — Medium](https://medium.com/@aetosdios27/the-illusion-of-intelligence-a-technical-breakdown-of-alien-isolations-ai-b2d7c9927d02)

### Space Horror Design Principles

#### Environmental Design

- **Claustrophobic corridors** create tension through restricted movement and sightlines. Dead Space 2's space station levels are "both restricting and frightening, but never feel unfair."
- **Lighting balance:** Dark enough for atmosphere, light enough to see "immense detail and disconcerting smears of blood." Pure darkness is annoying, not scary.
- **Vertical spaces:** Vents, shafts, and multi-level rooms create the sense that threats can come from any direction.

#### Audio Design

- **Sound design is the primary horror tool.** Dead Space's "level and sound design are some of the best ever experienced in a horror title."
- **Ambient audio** carries environmental storytelling — distant screams, metallic groaning, air system hissing.
- **Silence is a weapon.** The absence of sound creates dread. Music ramps up tension at the right moments.
- **Player-generated sound** (footsteps, weapon reloads, motion tracker beeping) can attract enemies, creating tension from the player's own actions.

#### Combat vs. Stealth

- **Dead Space:** Full combat with strategic dismemberment (shoot limbs, not center mass). "Dead Space had actual combat and the enemies are really cool."
- **Alien: Isolation:** Stealth-primary with limited combat against human and android enemies. The xenomorph is functionally invincible — the player can only hide, distract, or temporarily drive it away.
- **Design tension:** Combat empowerment reduces fear. Stealth vulnerability amplifies it. The balance point depends on the horror subgenre.

#### The Space Horror Toolbox

| Tool | Dead Space | Alien: Isolation | System Shock 2 |
|------|-----------|------------------|-----------------|
| **Diegetic UI** | Full (health bar on suit) | Partial (motion tracker) | Partial (HUD with audio logs) |
| **Enemy AI** | Scripted spawns + pathing | Adaptive director + learning AI | Patrol routes + alert states |
| **Combat** | Full (strategic dismemberment) | Limited (stealth-primary) | Full (RPG-style) |
| **Resource scarcity** | Medium (ammo is limited) | High (very few weapons) | High (degrading weapons) |
| **Save system** | Checkpoints + save stations | Manual save stations only | Manual save anywhere |
| **Sound** | Environmental + music | Environmental (minimal music) | Audio logs + environmental |

---

## 13. Solo Dev Space Game Scope

### The Scope Problem

Space games are among the most ambitious genres in gaming. They tempt developers with vast universes, complex physics, deep economies, and multiple gameplay pillars. For solo developers, this is a trap.

#### The Graveyard

Most abandoned space games fail because of scope, not talent. Common over-scoping patterns:

1. **"I'll build Elite: Dangerous but better"** — Attempting to match AAA scope with solo resources.
2. **Multiple gameplay pillars** — Combat AND trading AND mining AND colony building AND ship building. Each pillar is its own game.
3. **Realistic physics** — N-body simulation, realistic weapon ballistics, thermal management. Each system is a research project.
4. **Procedural everything** — Galaxy generation, ship generation, quest generation, economy simulation. Procedural systems are deceptively complex.

### Scope Management Strategies

#### Define Your MVP Ruthlessly

- **Write your purpose statement** before coding: Who you're making it for, why you're making it, what message you're sending.
- **Identify the single most engaging mechanic** and build outward from there. One pillar, polished.
- **Prototype the core loop first.** Get a playable version of your core mechanic running before building any surrounding systems.
- **"A finished, polished smaller game is always better than an unfinished, ambitious one."**

Sources:
- [Solo Game Dev: Master Scope to Finish Your Game — Wayline](https://www.wayline.io/blog/solo-game-dev-master-scope-finish-game)
- [Managing the Scope of Your Video Game Project — IndieGameDev](https://indiegamedev.net/2020/01/13/managing-scope/)

#### The 18-Month Rule

Multiple successful solo devs converge on 12-18 months as the maximum development timeline:

- **Beyond 18 months,** motivation decays, technology drifts, and the project becomes a burden.
- **Break large projects into phases** with shippable milestones. Ship Early Access at 12 months if the core loop works.
- **Time block your work:** Dedicate specific hours to coding, art, sound, and testing. Consistency beats marathon sessions.

Sources:
- [Bass Monkey Postmortem: Zero Experience to Solo Dev in 18 Months — Game Developer](https://www.gamedeveloper.com/game-platforms/bass-monkey-postmortem-from-zero-experience-to-solo-game-dev-in-18-months-without-quitting-your-day-job-)
- [Solo Dev Success: Practical Strategies — Wayline](https://www.wayline.io/blog/solo-dev-success-practical-strategies-indie-game-developers)

#### What Solo Space Games Can Successfully Be

Based on analysis of shipped solo/small-team space games:

| Viable Scope | Examples | Why It Works |
|-------------|----------|-------------|
| **Single-mechanic space game** | Vampire Survivors (not space, but model), Balatro | One deep mechanic, minimal art, maximum polish |
| **Roguelike/rogue-lite** | FTL (2-person team), Into the Breach | Procedural generation extends content. Short runs. Limited art needs. |
| **Auto-battler/setup** | Gratuitous Space Battles (solo dev) | No real-time control = simpler code. Fleet design is the game. |
| **2D space combat** | Starsector (small team) | 2D reduces art requirements dramatically. Top-down avoids 3D modeling. |
| **Space colony sim** | RimWorld (initially solo) | Tile-based. AI storyteller generates content. Minimal animation. |
| **Narrative space game** | Outer Wilds (small team) | Handcrafted content, small scope, deep experience. |

#### What Solo Space Games Should Avoid

1. **3D open-world space** — Art requirements alone are prohibitive. Skyboxes, ship models, space stations, planetary surfaces, VFX.
2. **Multiplayer/MMO** — Server infrastructure, netcode, anti-cheat, ongoing operations.
3. **Realistic physics simulation** — N-body, thermal, fluid dynamics. Each is a career's worth of engineering.
4. **Full economy simulation** — Dynamic supply/demand across hundreds of systems. Testing alone takes months.
5. **Multiple gameplay pillars** — Pick one. Master it. Ship it.

### Success Stories: Key Lessons

#### FTL (2-person team, $200K Kickstarter)

- **Shipped in ~2 years** from concept to release.
- **No design document.** Tested ideas against the core fantasy ("be a starship captain").
- **10% win rate by design.** Embraced difficulty as a feature.
- **One of the best-selling indie games ever** — millions of copies.

#### Gratuitous Space Battles (solo dev)

- Cliff Harris (ex-Lionhead programmer) built the entire game solo.
- **Removed real-time control entirely** — the innovation that made it achievable. Setup-only gameplay is dramatically simpler to code than real-time combat AI.
- **150,000 copies** — commercially successful for a solo project.
- **First auto-battler** — created a new genre by embracing constraints.

#### Starsector (small team, long development)

- In development since 2011, still in alpha, commercially successful through direct sales.
- **Deep but narrow.** 2D top-down, focused on combat + fleet management. Doesn't try to be a flight sim, economy sim, or colony sim simultaneously.
- **Regular dev blog updates** maintain community engagement over a decade-long development.

#### Balatro / Vampire Survivors (scope models)

- Neither is a space game, but both demonstrate the solo-dev formula:
  - **One mechanic, infinitely deep.** Balatro = poker roguelike. Vampire Survivors = auto-attacking survival.
  - **Minimal art requirements.** Cards and pixel sprites respectively.
  - **Addictive core loop** discovered through prototyping, not designed on paper.
  - **Both sold millions.** Balatro: 7+ million. Vampire Survivors: 10+ million.

Sources:
- [Solo Developer Success Stories — Indie Game World](https://indiegameworld.com/features/solo-developer-success-stories-gamings-most-impressive-one-person-projects/)
- [How Do You Find and Scale an Indie Hit Like Balatro? — Deconstructor of Fun](https://www.deconstructoroffun.com/blog/2025/10/06/how-do-you-find-and-scale-an-indie-hit-like-balatro)
- [Most Successful Solo Game Devs — Dual Shockers](https://www.dualshockers.com/most-successful-solo-game-devs/)
- [Solo Dev's Playbook — Wayline](https://www.wayline.io/blog/solo-dev-playbook-first-indie-game-without-burnout)

### Burnout Prevention

- **Schedule regular breaks.** Your well-being is as important as your game's progress.
- **Consistency > intensity.** Short daily sessions beat sporadic all-nighters.
- **Playtesting is non-negotiable.** Get your game into others' hands as early and often as possible.
- **Cut features that aren't working.** Don't fall into the sunk cost fallacy.
- **Ship, then iterate.** Early Access exists for a reason.

Sources:
- [9 Tips on Making an Indie Game — GameDev.net](https://www.gamedev.net/tutorials/business/production-and-management/9-tips-on-making-an-indie-game-from-a-solo-developer-r5074/)
- [A Solo Game Dev's Guide — Medium](https://dusksharp.medium.com/a-solo-game-devs-guide-how-to-successfully-finish-your-indie-game-project-4c2d3d6572a3)

---

## Cross-Cutting Design Patterns

### Pattern 1: The Simulation Depth Dial

Every space game system sits on a dial from "abstract" to "fully simulated":

```
Abstract ←————————————————→ Fully Simulated
  FTL        Elite:D        KSP       CDE
(resources  (flight model  (orbital   (every subsystem
 are numbers) is Newtonian-  mechanics  simulated from
              lite)         are real)   first principles)
```

**Design principle:** Pick your depth level per system and be consistent. A game with KSP-level orbital mechanics but FTL-level combat feels incoherent. Match simulation depth across systems.

### Pattern 2: The Doom Clock

Nearly every successful space roguelike has a mechanism that prevents indefinite stalling:

- **FTL:** Rebel fleet advances each jump
- **Outer Wilds:** 22-minute time loop and supernova
- **Into the Breach:** Limited turns per mission
- **Everspace:** Pursuing enemies per sector
- **Crying Suns:** Threat level increases per sector

Without a doom clock, players optimize the fun out of the game by grinding to maximum strength before engaging with challenges.

### Pattern 3: Diegetic Integration

The most immersive space games present game systems as in-universe technology:

- **Dead Space:** Health bar is a spine-mounted display
- **Elite: Dangerous:** Flight assist is a ship computer you can toggle
- **Alien: Isolation:** Motion tracker is a physical device with audible beeping
- **KSP:** Maneuver nodes are a navball interface
- **Star Citizen:** MobiGlas (wrist computer) replaces menus

### Pattern 4: The Pillar Count Rule

Based on shipped games, the maximum number of deep gameplay pillars scales with team size:

| Team Size | Max Deep Pillars | Examples |
|-----------|-----------------|----------|
| Solo | 1 | GSB (fleet design only), Balatro (poker only) |
| 2-5 | 2-3 | FTL (combat + exploration), Starsector (combat + fleet management) |
| 10-30 | 3-5 | KSP (building + flying + orbital mechanics) |
| 50+ | 5+ | Elite: Dangerous, Star Citizen (everything) |

### Pattern 5: The Economy Destruction Requirement

Every functional space economy requires a destruction/consumption mechanism:

- **EVE Online:** Ship destruction in PvP
- **X4:** Faction wars destroy ships
- **Elite: Dangerous:** Background Simulation consumes goods
- **Starsector:** Attrition, supply consumption

Without destruction, economies inflate and trade becomes meaningless.

---

## Comprehensive Game Reference Table

| Game | Developer | Flight | Combat | Economy | Building | Exploration | Horror | Roguelike |
|------|-----------|--------|--------|---------|----------|-------------|--------|-----------|
| Elite: Dangerous | Frontier | Newtonian-lite | Dogfight | NPC-driven | Component slots | Procedural 400B systems | — | — |
| Star Citizen | CIG | Newtonian-lite | Dogfight + FPS | Simulated (WIP) | Component slots | Procedural + handcrafted | — | — |
| No Man's Sky | Hello Games | Arcade | Arcade | Simple trade | Base building | Procedural 18Q planets | — | — |
| Kerbal Space Program | Squad | Newtonian | — | — | Part-based rockets | Handcrafted solar system | — | — |
| Children of a Dead Earth | Q Switched | Full Newtonian + N-body | Hard science | — | Full ship design | N-body orbital | — | — |
| FTL | Subset Games | — | Real-time pausable | Abstract | — | Procedural sectors | — | Full roguelike |
| Into the Breach | Subset Games | — | Turn-based tactics | — | — | — | — | Rogue-lite |
| Everspace | Rockfish | Arcade | Action shooter | Loot | — | Procedural sectors | — | Rogue-lite |
| Dead Space | Visceral/Motive | — | 3rd person shooter | — | — | Linear | Full horror | — |
| Alien: Isolation | Creative Assembly | — | Stealth + limited | — | — | Semi-linear | Full horror | — |
| Homeworld | Relic/BBI | — | 3D RTS fleet | — | — | Linear campaign | — | — |
| Starsector | Fractal Softworks | — | 2D top-down fleet | Trade + production | Component slots | Procedural sectors | — | — |
| X4: Foundations | Egosoft | Arcade-ish | Dogfight + fleet | Full simulation | Station building | Handcrafted sectors | — | — |
| EVE Online | CCP Games | — | Fleet PvP/PvE | Full player-driven | — | Player-mapped universe | — | — |
| Oxygen Not Included | Klei | — | — | Resource chains | Colony construction | — | — | — |
| Space Engineers | Keen SWH | Newtonian-lite | Physics-based | — | Voxel blocks | Procedural + scenarios | — | — |
| Cosmoteer | Walternate | — | 2D ship combat | Simple | Modular blocks | — | — | — |
| Avorion | Boxelware | — | Ship combat | Trade | Scalable blocks | Procedural galaxy | — | — |
| Outer Wilds | Mobius Digital | Simplified Newtonian | — | — | — | Handcrafted solar system | Existential dread | Time loop |
| Gratuitous Space Battles | Positech | — | Auto-battle | — | Ship loadouts | — | — | — |
| Starfield | Bethesda | Arcade | Dogfight + FPS | Simple trade | Outpost building | Procedural + handcrafted | — | — |
| RimWorld | Ludeon Studios | — | Indirect combat | Colony resources | Colony building | — | — | — |
| Space Haven | Bugbyte | — | Ship combat | Trade + production | Ship building | Procedural sectors | — | — |

---

## Key Takeaways

1. **Flight mechanics:** The Flight Assist toggle (Newtonian when off, arcade when on) is the industry-standard compromise. Speed limits are always necessary for combat viability.

2. **Orbital mechanics:** Patched conics (KSP) work for 95% of games. N-body (CDE) is only justified for hard-science simulators. Visual orbit prediction and maneuver nodes make orbital mechanics accessible.

3. **Combat:** Choose one paradigm (dogfight, capital ship, fleet tactics, auto-battle) and go deep. The shield question (regenerating vs armor-only) fundamentally shapes combat feel.

4. **Procedural generation:** Seed-based determinism is mandatory for multiplayer. Formation simulation (Stellar Forge) beats random parameter placement. Handcrafted content always beats procedural for quality — procedural wins on quantity.

5. **Colony management:** Closed-system thermodynamics is what makes space colonies unique. Overlay systems are essential for complex simulations. Cascading failures create the most dramatic gameplay moments.

6. **Exploration:** Knowledge-based progression (Outer Wilds) is the most elegant design but hardest to execute. Depth beats breadth — 6 amazing planets > 1,000 empty ones. Scanning should motivate further exploration, not replace it.

7. **Economy:** Destruction/consumption is mandatory for economic health. Supply chains beat flat resources. Information asymmetry and geographic price variation drive trading gameplay.

8. **Ship building:** Internal logistics (Cosmoteer's crew carrying ammo) make layout decisions meaningful. Destructibility rewards good design. The editor must be the most polished tool in the game.

9. **Roguelikes:** Doom clocks prevent grinding. Run length must match permadeath severity. Meta-progression keeps players returning. Every run must be theoretically winnable.

10. **Horror:** Diegetic UI amplifies immersion and vulnerability. Adaptive AI (Alien: Isolation's director) maintains tension without numbing. Sound design is the primary horror tool. Combat empowerment reduces fear.

11. **Solo dev scope:** Pick one pillar, master it, ship it. 2D dramatically reduces art requirements. Roguelike structure extends content cheaply. 12-18 months maximum development timeline. Cut ruthlessly.

---

## Source Index

### Developer Talks & Postmortems
- [GDC: Continuous World Generation in No Man's Sky](https://www.gdcvault.com/play/1024265/Continuous-World-Generation-in-No)
- [GDC: Designing Without a Pitch — FTL Postmortem](https://gdcvault.com/play/1018034/Designing-Without-a-Pitch-FTL)
- [GDC: Crafting Destruction — Dead Space UI](https://gdcvault.com/play/1017723/Crafting-Destruction-The-Evolution-of)
- [GDC: FTL Postmortem (2012)](https://www.gdcvault.com/play/1017061/FTL-Faster-Than-Light)

### Technical Analysis
- [The Perfect Organism: AI of Alien: Isolation — Game Developer](https://www.gamedeveloper.com/design/the-perfect-organism-the-ai-of-alien-isolation)
- [Revisiting Alien: Isolation AI — AI and Games](https://www.aiandgames.com/p/revisiting-alien-isolation)
- [Children of a Dead Earth: Orbital Mechanics — Dev Blog](https://childrenofadeadearth.wordpress.com/2016/05/17/fun-with-orbital-mechanics/)
- [Children of a Dead Earth: Space Guns — Dev Blog](https://childrenofadeadearth.wordpress.com/2016/06/14/space-guns/)
- [What NMS Code Says About Procedural Generation — Game Developer](https://www.gamedeveloper.com/programming/what-the-code-of-i-no-man-s-sky-i-says-about-procedural-generation)
- [Stellar Forge — Elite Dangerous Wiki](https://elite-dangerous.fandom.com/wiki/Stellar_Forge)
- [Generating the Universe in Elite: Dangerous — 80.lv](https://80.lv/articles/generating-the-universe-in-elite-dangerous)

### Game Design Analysis
- [Starsector Dev Blog — Game Design Tag](https://fractalsoftworks.com/tag/game-design/)
- [Starsector: Logistics & Fleet Management — Dev Blog](https://fractalsoftworks.com/2013/05/25/logistics-fleet-management/)
- [Outer Wilds: Piquing Curiosity — Game Developer](https://www.gamedeveloper.com/design/live-die-repeat-how-i-outer-wilds-i-piques-curiosity-in-an-ambivalent-solar-system)
- [Dead Space UI Deep Dive — Giant Bomb](https://www.giantbomb.com/profile/gamer_152/blog/markers-i-a-deep-dive-into-dead-spaces-ui/249377/)
- [Diegetic UI Design Lessons — Medium](https://medium.com/@jaiwanthshan/designing-effective-diegetic-ui-lessons-learned-from-dead-spaces-success-and-the-callisto-dbf803639dd6)
- [Mechanics of Huge Space Battles — Positech](https://www.positech.co.uk/cliffsblog/2009/01/31/the-mechanics-of-huge-space-battles/)

### Economy & Systems
- [EVE Online Economy — INN](https://imperium.news/the-counterintuitive-economy-of-eve-online/)
- [ISK Sinks and Faucets — FasterCapital](https://fastercapital.com/content/ISK-Sink-or-ISK-Faucet--The-Economic-Balance-in-EVE-Online.html)
- [X4 Economy Primer — Steam Guide](https://steamcommunity.com/sharedfiles/filedetails/?id=2968249103)
- [Mining — EVE University Wiki](https://wiki.eveuniversity.org/Mining)
- [Elite Dangerous Mining Mechanics — EdMining](https://edmining.com/elite-dangerous-mining-mechanics/)

### Solo Dev & Scope
- [Solo Dev: Master Scope — Wayline](https://www.wayline.io/blog/solo-game-dev-master-scope-finish-game)
- [Solo Dev Success Strategies — Wayline](https://www.wayline.io/blog/solo-dev-success-practical-strategies-indie-game-developers)
- [Managing Scope — IndieGameDev](https://indiegamedev.net/2020/01/13/managing-scope/)
- [Bass Monkey Postmortem — Game Developer](https://www.gamedeveloper.com/game-platforms/bass-monkey-postmortem-from-zero-experience-to-solo-game-dev-in-18-months-without-quitting-your-day-job-)
- [9 Tips for Solo Indie Dev — GameDev.net](https://www.gamedev.net/tutorials/business/production-and-management/9-tips-on-making-an-indie-game-from-a-solo-developer-r5074/)

### Wikis & Reference
- [Space Flight Simulation Game — Wikipedia](https://en.wikipedia.org/wiki/Space_flight_simulation_game)
- [Kerbal Space Program — Wikipedia](https://en.wikipedia.org/wiki/Kerbal_Space_Program)
- [FTL: Faster Than Light — Wikipedia](https://en.wikipedia.org/wiki/FTL:_Faster_Than_Light)
- [Outer Wilds — Wikipedia](https://en.wikipedia.org/wiki/Outer_Wilds)
- [Homeworld — Wikipedia](https://en.wikipedia.org/wiki/Homeworld)
- [Elite Dangerous Flight Model Wiki](https://elite-dangerous.fandom.com/wiki/Flight_Model)
- [Cosmoteer Official Site](https://cosmoteer.net/)
- [Cosmoteer Crew Wiki](https://cosmoteer.wiki.gg/wiki/Crew)
- [Oxygen Not Included Piping Wiki](https://oxygennotincluded.fandom.com/wiki/Piping)
- [Planet Tech v4 — Star Citizen Wiki](https://starcitizen.tools/Planet_Tech_v4)
- [Newtonian Modelling — Elite Wiki](https://wiki.alioth.net/index.php/Newtonian_modelling)
