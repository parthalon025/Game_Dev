# Shooter Game Design: FPS, TPS, and Adjacent Genres

**Date:** 2026-03-21
**Type:** Deep Research
**Domain:** Game Design / Shooter Mechanics
**Confidence:** High (multiple authoritative sources per topic)

---

## Table of Contents

1. [Weapon Design: Feel, Stats, Roles, Audio](#1-weapon-design-feel-stats-roles-audio)
2. [Weapon Balancing: TTK, DPS, Recoil Patterns](#2-weapon-balancing-ttk-dps-recoil-patterns)
3. [FPS Movement Systems](#3-fps-movement-systems)
4. [FPS Level Design](#4-fps-level-design)
5. [Hit Registration and Netcode](#5-hit-registration-and-netcode)
6. [Aim Assist Systems](#6-aim-assist-systems)
7. [Recoil Systems](#7-recoil-systems)
8. [Health Systems](#8-health-systems)
9. [Enemy AI for Shooters](#9-enemy-ai-for-shooters)
10. [Boomer Shooter Revival](#10-boomer-shooter-revival)
11. [Extraction Shooters](#11-extraction-shooters)
12. [Twin-Stick, Bullet Hell, and Shmup Design](#12-twin-stick-bullet-hell-and-shmup-design)

---

## 1. Weapon Design: Feel, Stats, Roles, Audio

### The Feel Problem

Whether a weapon feels good to use has more to do with the SFX and VFX than its raw damage numbers. A weapon can deal massive DPS yet feel weak if its audiovisual feedback is anemic. Bungie discovered this during Halo development: one weapon was chronically underused because players perceived it as underpowered. The actual problem was audio only — increasing the bass in its firing sound immediately increased usage. The lesson: **feel is perception, not stats**.

Sources: [Room 8 Studio - Secrets of Weapon Design](https://room8studio.com/news/the-secrets-of-weapon-design-for-video-games/), [GameDev.net - Making a Weapon Feel Powerful](https://gamedev.net/forums/topic/657954-making-a-weapon-feel-powerful/)

### Components of Weapon Feel

| Component | What It Does | Design Lever |
|-----------|-------------|--------------|
| **Camera shake** | Communicates recoil force to the player | Amplitude, frequency, decay curve |
| **Screen flash / muzzle flash** | Instant visual confirmation of firing | Duration, color, opacity |
| **Recoil animation** | Physical movement of the weapon model | Kick angle, return speed, lateral drift |
| **Hit markers** | Confirms damage dealt to target | Visual + audio hit confirm |
| **Impact effects** | Shows effect on the world (sparks, blood, debris) | Scale, particle count, destructibility |
| **Hitstop / hit freeze** | Microsecond pause on impact | Duration (typically 30-80ms) |
| **Environmental destruction** | Strong weapons destroy more world geometry | Destructible tiers per weapon class |

"Juice" — the collective term for these feedback layers — should echo core gameplay. The intensity scale should have defined meanings: a shotgun blast at point-blank gets maximum screenshake; a silenced pistol headshot gets a precise, tight pulse. Screenshakes without intentional language become noise.

Sources: [Blood Moon Interactive - Juice in Game Design](https://www.bloodmooninteractive.com/articles/juice.html), [Medium - Juice It Good: Adding Camera Shake](https://gt3000.medium.com/juice-it-adding-camera-shake-to-your-game-e63e1a16f0a6), [Gamedeveloper.com - Tools of Destruction](https://www.gamedeveloper.com/design/tools-of-destruction-creating-the-perfect-shooter-firearm)

### Audio Design: The Five Layers

Weapon sound effects are typically built from five discrete audio layers, each serving a different perceptual function:

1. **Body** — The main gunshot sound. Provides the fundamental character of the weapon (rifle crack vs. shotgun boom vs. SMG chatter).
2. **Transient** — The initial sharp attack. High-frequency content that gives the sound its "snap." Critical for differentiating weapons at a subconscious level.
3. **Sub/Bass (Punch)** — Low-frequency boom that sells power. Implemented as a pure sine wave with a fast descending pitch envelope (starting ~1kHz, dropping to sub-bass). Bigger guns = more prominent sub layer.
4. **Mechanical** — Bolt cycling, magazine insertion, safety clicks, shell ejection. These sounds ground the weapon in physical reality and provide rhythm between shots.
5. **Tail** — Environmental reverb and decay. Changes based on location (indoor echo vs. outdoor dissipation). Provides spatial context.

Design principle: cut unused frequencies with EQ to create spectral space between layers. The sub layer should occupy 20-80Hz exclusively; the body sits 200Hz-2kHz; the transient peaks above 4kHz.

The game *Black* (Criterion, 2006) is still cited as a gold standard for weapon audio. Its "choir of guns" concept treated each weapon as an instrument in an orchestra, with distinct timbral signatures that remained identifiable even in chaotic combat.

Sources: [Splice - How to Design Weapon Sound for Video Games](https://splice.com/blog/design-weapon-sound-video-games/), [Pro Sound Effects - FPS Gunshot Sound Effects with Mark Kilborn](https://blog.prosoundeffects.com/how-to-sound-design-first-person-shooter-gunshot-sound-effects-with-mark-kilborn), [Designing Sound - Chuck Russom: Gun Sound Design](https://designingsound.org/2010/04/29/chuck-russom-special-gun-sound-design/)

### Weapon Roles and Archetypes

Weapons serve as verbs in the player's combat vocabulary. Each weapon should elicit distinct gameplay behaviors:

| Archetype | Range | Behavior Elicited | Example |
|-----------|-------|-------------------|---------|
| **Shotgun** | Close | Aggressive push, ambush, room clearing | Doom SSG, Halo shotgun |
| **Assault Rifle** | Mid | Versatile engagement, sustained fire | Halo MA5B, COD M4 |
| **Sniper Rifle** | Long | Positional play, patience, one-shot opportunity | AWP (CS2), Widowmaker |
| **SMG** | Close-Mid | High mobility, flanking, spray-down | MP5, P90 |
| **LMG** | Mid-Long | Area denial, suppression, entrenched defense | M249, Spitfire |
| **Rocket Launcher** | Any | Area damage, anti-vehicle, zone control | Quake RL, RPG-7 |
| **Pistol/Sidearm** | Mid | Backup, precision secondary, swap speed | Deagle (CS2), Wingman |
| **Melee** | Touch | Last resort, stealth, high-risk/high-reward | Energy Sword, knife |

**Halo's Golden Triangle** — Bungie's foundational combat design: Weapons + Grenades + Melee. These three tools are always available, always interact, and define the combat sandbox. The two-weapon limit forces strategic selection.

**Overwatch's Role System** — Hero shooters extend weapon archetypes into full character identities. Weapons are inseparable from abilities. The role taxonomy (Tank / DPS / Support) with sub-roles creates compositional depth. DPS splits further into hitscan characters (Cassidy, Widowmaker, Soldier: 76) and projectile characters (Genji, Pharah, Echo), each requiring different aim skills.

Sources: [ACM - Weapon Design Patterns in Shooter Games](https://dl.acm.org/doi/10.1145/2427116.2427119), [Halopedia - Weapons (gameplay)](https://www.halopedia.org/Weapons_(gameplay)), [Overwatch Wiki - Roles](https://overwatch.fandom.com/wiki/Roles)

### Stat Dimensions

Every weapon can be decomposed into a stat vector. Common dimensions:

- **Damage per shot** — Raw damage value per bullet/pellet
- **Rate of fire (RPM)** — Shots per minute; determines DPS alongside damage
- **Magazine size** — Shots before reload; governs burst window
- **Reload time** — Vulnerability window; risk/reward lever
- **Range / damage falloff** — Effective distance; defines engagement envelope
- **Spread / accuracy** — Base cone of fire; tighter = more precise
- **Recoil magnitude** — How much the weapon kicks; skill tax
- **Handling speed** — Draw, ADS (aim down sights), swap time
- **Penetration** — Through walls, through enemies, through cover
- **Special properties** — Elemental damage, headshot multiplier, unique mechanics

Sources: [Game-Ace - How to Design Weapons for Games](https://game-ace.com/blog/how-to-design-weapons-for-games/), [Onix Systems - Designing Game Weapons](https://onix-systems.com/blog/game-weapon-design)

---

## 2. Weapon Balancing: TTK, DPS, Recoil Patterns

### Time to Kill (TTK)

TTK is the most consequential single number in a competitive shooter's design. It defines the fundamental character of combat:

| Game | Approx. TTK | Category | Design Consequence |
|------|------------|----------|--------------------|
| **Escape from Tarkov** | ~0.1-0.3s | Ultra-low | Positioning is everything; reaction time rarely saves you |
| **CS2 / Valorant** | ~0.2-0.5s | Low | First-shot accuracy dominates; peeking/angles matter most |
| **Call of Duty** | ~0.3-0.6s | Low-Mid | Accessible for casual play; reaction time + tracking both matter |
| **Apex Legends** | ~1.0-1.5s | Mid-High | Movement and tracking skill shine; engagements are extended |
| **Overwatch** | ~0.8-2.0s | High | Team coordination > raw aim; ability combos define fights |
| **Halo Infinite** | ~1.2-1.8s | High | Sustained tracking, positioning, and power weapon control |

**Low TTK advantages:** Positional play matters enormously. Ambushes are deadly. Map knowledge and game sense are highly rewarded. Every corner is dangerous. Creates tension.

**High TTK advantages:** Mechanically skilled players can outplay ambushes. Extended duels allow for more decision-making during combat. Favors tracking aim over flick aim. More readable for spectators.

**The critical tradeoff:** In low-TTK games, the first player to see the other wins. In high-TTK games, the more mechanically skilled player wins more consistently, even from disadvantage. The choice shapes what "skill" means in your game.

Sources: [Ethan Davison - Time to Kill is the New Aim Assist](https://urscrubb.substack.com/p/time-to-kill-is-the-new-aim-assist), [Game Design Skills - FPS Game Design](https://gamedesignskills.com/game-design/fps/), [Medium - Art and Science of Video Game Weapon Balancing](https://medium.com/@henswillns/the-art-and-science-of-video-game-weapon-balancing-1b61954e0809)

### DPS Balancing Methodology

DPS (Damage Per Second) is the raw throughput metric, but it is insufficient alone. Effective balancing requires the full stat vector:

```
Effective DPS = (Damage × Accuracy × Headshot_Rate) / (Time_Per_Burst + Reload_Penalty)
```

Jaime Griesemer (Bungie) and Chet Faliszek (Valve) recommend **balancing for competitive multiplayer first**. Gear balanced for competition is already suitable for casual modes or singleplayer. The reverse is not true.

**Bungie's "30 Seconds of Fun":** The full concept is a "3-second loop inside a 30-second loop inside a 3-minute loop that is always different." The 3-second loop is the moment-to-moment gunplay (shoot, grenade, melee). The 30-second loop is the tactical encounter (choose weapon, position, engage group). The 3-minute loop is the mission context (objective, environment, enemy composition). No 30-second stretch of Halo is ever repeated; missions constantly change the context.

Sources: [Engadget - Half-Minute Halo: Interview with Jaime Griesemer](https://www.engadget.com/2011-07-14-half-minute-halo-an-interview-with-jaime-griesemer.html), [Clarity Potion - 30 Seconds of Fun is a Brilliant Focusing Principle](https://claritypotion.com/2024/04/15/30-second-fun-focusing-principle/)

### Balancing Levers

When a weapon is over/underperforming, designers adjust these levers in priority order:

1. **Damage falloff curves** — Most surgical. Changes effective range without touching close-range feel.
2. **Rate of fire** — Small adjustments have large DPS impact. Changing RPM by 5% shifts TTK noticeably.
3. **Magazine size** — Affects burst potential and reload frequency. Indirect nerf.
4. **Recoil / spread** — Affects effective accuracy at range. Raises or lowers the skill floor.
5. **Handling speeds** — ADS time, swap time, sprint-to-fire. Affects reactive gameplay.
6. **Raw damage** — Last resort. Changing damage per shot is the most noticeable and least elegant nerf/buff.

**Counter-design principle:** Every weapon or ammo type should have a counter. If a weapon dominates all engagement ranges, it violates the weapon role system.

Sources: [Game Design Skills - FPS Game Design](https://gamedesignskills.com/game-design/fps/), [Medium - Art and Science of Video Game Weapon Balancing](https://medium.com/@henswillns/the-art-and-science-of-video-game-weapon-balancing-1b61954e0809)

---

## 3. FPS Movement Systems

### Movement as the First Mechanic

Movement is the most critical mechanic in any FPS. The player's position governs their sightlines, their engagement options, and their survival. Movement is not just locomotion — it is the primary expression of player skill in many shooters.

### The Movement Spectrum

| Game / Engine | Movement Style | Key Techniques | Skill Expression |
|--------------|---------------|----------------|-----------------|
| **Quake / id Tech** | Arena / momentum | Strafe jumping, bunnyhopping, rocket jumping | Speed control, air control mastery |
| **Source Engine (CS2)** | Tactical / precision | Counter-strafing, bunnyhopping (limited), peeking | Movement accuracy tradeoff |
| **Titanfall / Apex** | Momentum / parkour | Wall running, slide hopping, grapple, double jump | Traversal chaining, vertical play |
| **COD (recent)** | Hybrid tactical | Slide canceling, dolphin dive, tactical sprint | Animation cancel exploitation |
| **Doom Eternal** | Arena / aggressive | Dash, meathook grapple, jump pads, monkey bars | Combat mobility, resource chase |
| **Ultrakill** | Character action | Slide, wall jump, slam, dash | Style meter + combat momentum |

Sources: [Gamedeveloper.com - Smooth Operator: Designing a Fluid FPS Movement Model](https://www.gamedeveloper.com/design/smooth-operator-designing-a-fluid-and-handy-fps-movement-model), [Rempton Games - Run, Jump and Climb: Designing Fun Movement](https://remptongames.com/2019/06/29/run-jump-and-climb-designing-fun-movement-in-games/)

### Strafe Jumping and Bunnyhopping (Technical)

These techniques emerged from a bug in Quake's air acceleration code and became defining features of arena shooters:

**How it works:**
1. The Quake engine applies friction only when the player is grounded. There is a 1-frame window on landing where friction is not applied — jumping during this frame preserves all accumulated speed.
2. Air acceleration is applied in the direction the player is currently moving (the "wish direction"). By strafing (moving sideways) while turning the mouse in the same direction, the player's velocity vector gains magnitude without being capped.
3. The player rapidly alternates left/right strafing synchronized with mouse movement: mouse left + strafe left, then mouse right + strafe right. Each strafe adds velocity.
4. Result: exponential speed increase, far exceeding the engine's intended maximum. Skilled players reach 2-3x normal speed.

**Why it matters for design:** Strafe jumping creates a massive skill ceiling. New players walk; intermediate players run; experts fly. The gap between movement speeds creates asymmetric encounters that reward mastery. Games that preserve this (Quake Champions, Diabotical) maintain hardcore communities. Games that remove it (most modern tactical shooters) choose a different skill axis.

Sources: [Adrian B - Bunnyhopping from the Programmer's Perspective](https://adrianb.io/2015/02/14/bunnyhop.html), [Quake Wiki - Bunny Hopping](https://quake.fandom.com/wiki/Bunny_Hopping), [Wikipedia - Strafing (gaming)](https://en.wikipedia.org/wiki/Strafing_(gaming))

### Titanfall's Movement Revolution

Titanfall 2 represents the apex of movement shooter design. Its innovations:

- **Wall running** grants a speed boost. Jumping off a wall boosts further. Surfaces are deliberately angled to encourage fluid traversal chains.
- **Slide** from sprint provides a speed boost and lowers the player's profile. Chaining slide → jump → wall run → jump creates sustained high-speed movement.
- Pilots can traverse levels at **~30 mph** through acrobatics — over double sprint speed.
- Maps feature multiple vertical layers. Windows become routes. Buildings have interior and rooftop engagement spaces.
- The design philosophy: **incentivize players to navigate over and through obstacles rather than around them.**

The movement system earned the descriptor "movement shooter" as a subgenre. Its legacy lives in Apex Legends (same studio), which retained sliding and verticality but removed wall running for competitive balance.

Sources: [Gamedeveloper.com - Getting Titanfall's Controls Just Right](https://www.gamedeveloper.com/design/designer-interview-getting-i-titanfall-i-s-controls-just-right), [Medium - Titanfall 2: Dimensions of Mobility](https://medium.com/@jackpbenjamin18/titanfall-2-dimensions-of-mobility-the-creation-of-the-movement-shooter-ee03c028eecd), [Clarity Potion - Why Is Titanfall 2's Movement System So Good](https://claritypotion.com/2022/07/11/titanfall-movement-system-so-good/)

### Movement Design Principles

1. **Movement tech should combine with other abilities in predictable ways.** Adding depth without adding buttons is the gold standard.
2. **Momentum preservation** rewards mechanical skill but requires careful collision handling and network smoothing.
3. **The movement-accuracy tradeoff** is a fundamental design choice. CS2: movement kills accuracy. Quake: movement IS accuracy. Each creates different gameplay.
4. **Multiple movement verbs** encourage players to create their own strategies and replay loops.
5. **Movement speed defines map scale.** Fast movement needs larger maps. Slow movement needs tighter, more detailed maps.

Sources: [Hopeful Homies - Movement Mechanics: The First Building Block](https://hopefulhomies.com/2017/02/18/movement-mechanics/), [Medium - Titanfall 2: How Design Informs Speed](https://medium.com/@abhishekiyer_25378/titanfall-2-how-design-informs-speed-f14998d7f470)

---

## 4. FPS Level Design

### Core Principles

Level design in FPS games is fundamentally about **controlling information** — what the player can see, where they can go, and what decisions they face at each moment.

### Sightlines

- **No single vantage point should reveal everything.** Every powerful sightline needs proportional risk or opportunity cost.
- **Sightline length defines engagement type.** Long sightlines favor snipers and precision weapons; short sightlines favor shotguns and SMGs. Mix both to force weapon switching.
- **Cross-sightlines create risk.** A player holding one angle should be exposed from another direction. This prevents static camping.
- **The Ambiguity→Resolution cycle** is the level designer's primary tool. The player enters a space uncertain about threats, then resolves that uncertainty through exploration and combat. This cycle repeats across the map.

Sources: [Josh Foreman - Level Design for PvP FPS](https://joshforeman.artstation.com/blog/PrbL/level-design-for-pvp-fps), [CritPoints - Good FPS Map Design](https://critpoints.net/2018/02/18/good-fps-map-design/)

### Cover Design

Cover depends on **angles** — the combatants' sightlines as they rotate around corners. Key principles:

- **Low cover > tall cover.** A waist-high wall allows players to peek over, shoot from either side, and vault across. A full wall limits interaction to its ends and separates the player from the action.
- **Cover should be porous, not binary.** Partial cover (windows, broken walls, vegetation) creates interesting decisions about exposure.
- **Cover placement defines combat rhythm.** Dense cover = slow, methodical play (tactical shooters). Sparse cover = fast, aggressive play (arena shooters).
- **Every cover position should have a flank route.** No position should be permanently safe.

Sources: [The Level Design Book - Cover](https://book.leveldesignbook.com/process/combat/cover), [The Level Design Book - Map Balance](https://book.leveldesignbook.com/process/combat/balance)

### Map Flow and Circulation

Map flow is how players move through the space over time. The best FPS maps are **layered loop systems**:

- **Three-lane structure** — The most common competitive map template (CS2, Valorant). Two bomb sites connected by three main paths with connectors. Simple, readable, deeply strategic.
- **Circular loops** — Popular CS maps are usually 3 large circular loops overlaid on each other, with smaller loops between them. This ensures continuous circulation and prevents dead ends.
- **Three-exit minimum** — Every major area should have at least three ways in and/or out. Two exits = binary prediction. Three exits = genuine uncertainty about enemy approach.
- **Verticality** — Height differences create asymmetric engagements. The high ground has advantage (sightlines, gravity-assisted movement) but also exposure.
- **Choke points** — Narrow passages where team coordination matters most. Good maps have 1-2 chokes per lane, never more.

Sources: [The Level Design Book - Flow](https://book.leveldesignbook.com/process/layout/flow), [On Game Design - Designing FPS Multiplayer Maps](https://www.ongamedesign.net/designing-fps-multiplayer-maps-part-1/), [Gaming Acumen - Effective Map Design in FPS](https://gamingacumen.com/map-design-in-fps/), [Mimic Gaming - How FPS Games Use Environment Design to Shape Player Flow](https://www.mimicgaming.com/post/how-fps-games-use-environment-design-to-shape-player-flow)

### Arena Design (Single-Player)

Doom Eternal's arenas represent the gold standard for singleplayer FPS combat spaces:

- **Asymmetrical layouts** with high verticality. More akin to multiplayer maps than traditional campaign corridors.
- **Resource pickups placed to pull the player forward** into danger, reinforcing "push forward" combat.
- **Jump pads, monkey bars, and dash resets** integrated into arena geometry, making movement part of the combat puzzle.
- **No safe corners.** Every position is exposed to at least one threat vector.
- **"Combat chess"** — the player's job is figuring out which demon to kill first and how to get there. Weapon choice, movement path, and priority targeting are simultaneous decisions.

Sources: [Gamedeveloper.com - Pushing Push Forward Combat](https://www.gamedeveloper.com/game-platforms/pushing-push-forward-combat-with-gameplay), [GDC Vault - Embracing Push Forward Combat in DOOM](https://www.gdcvault.com/play/1024940/Embracing-Push-Forward-Combat-in), [Gamedeveloper.com - Aggressive Resource Management of Doom Eternal](https://www.gamedeveloper.com/design/the-aggressive-resource-management-of-i-doom-eternal-i-)

---

## 5. Hit Registration and Netcode

### Hitscan vs. Projectile

| Aspect | Hitscan | Projectile |
|--------|---------|------------|
| **Implementation** | Raycast on fire; instant hit determination | Physical simulation; bullet has travel time and trajectory |
| **Latency behavior** | Integrates cleanly with lag compensation / rewinding | Requires predictive simulation and reconciliation |
| **Skill axis** | Pure aim (flick, tracking) | Aim + leading (predicting target movement) |
| **Netcode complexity** | Lower — server rewind validates shooter's view | Higher — projectile state must be synced across clients |
| **Feel** | Instant, responsive, "what you see is what you get" | More realistic, but can feel "off" at high latency |
| **Examples** | CS2, Valorant, COD (most weapons), Overwatch (hitscan heroes) | Battlefield, Tarkov, TF2 (rockets/pipes), Overwatch (projectile heroes) |

Most modern shooters use hitscan for primary weapons and projectiles for explosives, grenades, and special weapons. Some (Battlefield, Tarkov) use projectiles for all ballistics for realism.

Sources: [Daniel Jimenez Morales - The Art of Hit Registration](https://danieljimenezmorales.github.io/2023-10-29-the-art-of-hit-registration/), [Aiming.Pro - Hit Scan vs Projectiles in FPS](https://aiming.pro/hit-scan-projectiles-fps), [Wikipedia - Hitscan](https://en.wikipedia.org/wiki/Hitscan)

### Lag Compensation

Even with hitscan weapons, the client-server round trip creates a temporal gap. The fundamental problem: the shooter fires at where they see the target, but the target has already moved on the server.

**Server-side rewind (the dominant solution):**
1. When the server receives a "fire" command, it rewinds all player positions to what the shooter saw at their ping offset.
2. The hit detection algorithm runs against the rewound state.
3. Positions are restored to current state.
4. If the hit is valid in the rewound frame, damage is applied.

This means: **the shooter always hits what they aimed at** (within reason), but the target occasionally dies "behind cover" from their own perspective. This is the fundamental tradeoff of lag compensation — favoring the shooter's experience over the victim's.

**Latency concealment:** Even before server validation, the client plays muzzle flash, tracer VFX, and hit sounds immediately. This masks the round-trip delay and makes the game feel responsive. The actual hit confirmation arrives 20-100ms later.

Sources: [Medium - Netcode Series Part 4: Projectiles](https://medium.com/@geretti/netcode-series-part-4-projectiles-96427ac53633), [Liu University - Implementation and Evaluation of Hit Registration](https://liu.diva-portal.org/smash/get/diva2:1605200/FULLTEXT01.pdf), [GitHub - fps-netcode: Quake-style Multiplayer FPS Demo](https://github.com/minism/fps-netcode)

### Server Architecture

**Server-authoritative model:** The server is the single source of truth. Clients send inputs; the server simulates and sends results. Prevents most cheating but adds latency.

**Client-side prediction:** The client locally simulates movement and actions using its own inputs without waiting for server confirmation. When server snapshots arrive, the client corrects its state and resimulates from the correction point to the present. This is how modern shooters achieve responsive feel despite network latency.

**Tick rate:** The frequency at which the server processes game state. Higher tick rate = more granular simulation = better hit registration, but higher CPU and bandwidth costs.

| Tick Rate | Games | Latency Resolution |
|-----------|-------|-------------------|
| **128 Hz** | Valorant, CS2 | ~7.8ms per tick |
| **64 Hz** | CS:GO (legacy), Overwatch | ~15.6ms per tick |
| **30 Hz** | Fortnite, Battlefield V (console) | ~33.3ms per tick |
| **20 Hz** | Some battle royales | ~50ms per tick |

Valorant's 128Hz servers process everything within ~7.8ms per tick, providing among the best hit registration in competitive FPS. The tradeoff is significant server infrastructure cost.

Sources: [Riot Games - Peeking into Valorant's Netcode](https://technology.riotgames.com/news/peeking-valorants-netcode), [Wikipedia - Netcode](https://en.wikipedia.org/wiki/Netcode), [Medium - What Are Server-Authoritative Realtime Games](https://medium.com/mighty-bear-games/what-are-server-authoritative-realtime-games-e2463db534d1)

---

## 6. Aim Assist Systems

### Why Aim Assist Exists

Controller thumbsticks provide approximately **2 axes of absolute position** with limited range of motion (~25mm of travel). A mouse provides **relative position** with unlimited range. The precision gap is fundamental to the input devices. Aim assist bridges this gap to make cross-platform play viable.

### Implementation Types

| Type | Mechanism | Effect | Example Games |
|------|-----------|--------|---------------|
| **Slowdown / Friction** | Reduces sensitivity when crosshair passes over a target | Player's crosshair "sticks" to enemies | Nearly all console FPS |
| **Magnetism / Pull** | Subtly adjusts crosshair position toward nearest valid target | Crosshair drifts toward enemy center | Halo, COD, Valorant (console) |
| **Rotational Aim Assist** | When the player moves (strafes), the camera automatically rotates to track a nearby target | Crosshair follows target during player movement | COD, Apex Legends |
| **Bullet Magnetism** | Slightly curves bullet trajectory toward target hitbox | Shots that would barely miss instead hit | Halo (all entries) |
| **Snap-to / Target Lock** | Crosshair snaps to a target on ADS (aim down sights) | Instant target acquisition on scope-in | COD (legacy), some single-player |

### Design Considerations

- **Aim assist should enhance usability without overriding player intent.** The player should always feel like they earned the kill.
- **Valorant uses the weakest aim assist in competitive shooters** — friction/slowdown only, no rotational component. This preserves the tactical shooter identity where first-shot precision matters most.
- **COD's rotational aim assist** is the strongest and most controversial. It tracks targets during strafe, which at close range can feel like an aimbot to M&K players. This is why many competitive scenes separate input pools.
- **Halo's bullet magnetism** is unique — the assist is on the projectile, not the camera. This preserves the player's aim agency while reducing punishment for near-misses.
- Developers should allow customization so skilled console players can reduce assist strength. Transparency about active aim assist builds trust.

Sources: [GameDev Pensieve - Aim Assist](https://www.gamedevpensieve.com/design/design_mechanics/design_mechanics_aim-assist), [Wikipedia - Aim Assist](https://en.wikipedia.org/wiki/Aim_assist), [The Spike - Valorant Console Aim Assist](https://www.thespike.gg/valorant/console/is-there-aim-assist-in-valorant-console)

---

## 7. Recoil Systems

### Recoil vs. Spread vs. Bloom

These three terms are often confused. They are distinct mechanics:

| Mechanic | What Moves | Learnable? | Skill Axis |
|----------|-----------|------------|------------|
| **Recoil** | The crosshair/camera moves (usually up and sideways) | Yes — fixed patterns can be memorized | Pattern compensation (pull-down) |
| **Spread** | The bullet deviates from the crosshair randomly within a cone | No — random per shot | Burst discipline (fire fewer shots) |
| **Bloom** | The cone of fire expands over sustained fire, resetting on pause | Partially — timing-based | Burst timing and fire discipline |

Sources: [CritPoints - Bullet Bloom: An FPS Tragedy](https://critpoints.net/2018/02/21/bullet-bloom-an-fps-tragedy/), [GameDev.net - FPS Games, Recoil and Spread](https://gamedev.net/forums/topic/658928-fps-games-recoil-and-spread/)

### Recoil System Approaches

**1. Fixed Spray Patterns (Counter-Strike model)**
- Each weapon has a predetermined recoil pattern (e.g., AK-47 goes up, then drifts right, then left in a reverse-7 shape).
- All CS2 weapons have a pre-generated table of horizontal and vertical recoil values per shot.
- Common pattern: climb vertically at the start, then spread to the sides.
- **Skill floor:** Low (anyone can pull down a little). **Skill ceiling:** Extremely high (memorizing and mirror-compensating the full 30-round pattern).
- Produces the largest gap between novice and expert play of any recoil system.
- Compensation technique: move the crosshair in a "reverse spray pattern" — the pattern flipped vertically and horizontally.

Sources: [DMarket - CS2 Spray Patterns & Recoil Compensation](https://dmarket.com/blog/csgo-spray-patterns/), [Counter-Strike Wiki - Recoil](https://counterstrike.fandom.com/wiki/Recoil), [Skin.land - CS2 Spray Patterns & Recoil Compensation](https://skin.land/blog/csgo-and-cs2-spray-patterns-recoil-compensation/)

**2. Procedural / Dynamic Recoil**
- Recoil is generated by spring-driven physics systems rather than lookup tables.
- Each shot applies force to a spring model; the weapon oscillates and settles.
- More natural-feeling but less learnable. Common in military sims (Insurgency, Squad, Tarkov).
- Camera recoil values are fed as rotations to the animation controller, framing bullets within the sights.

Sources: [Fab - Procedural FPS Recoil System](https://www.fab.com/listings/c664053f-900b-4f33-aa26-4bdb46959e4c), [Dev Unallocated - Procedural Weapon Animations](https://www.devunallocated.com/projects/project-killhouse/procedural-weapon-animations-condensed)

**3. Random Spread (Bloom model)**
- Bullets deviate randomly from the crosshair within a cone that expands during sustained fire.
- Common criticism: "Bloom is anti-skill" — it adds RNG to what should be a skill-based interaction.
- Some designers argue bloom encourages burst discipline, which is its own skill. However, the community consensus leans toward fixed patterns being more satisfying.
- Bloom is distinct from recoil: bloom moves the *bullets*, recoil moves the *camera*. A game can have both.

Sources: [CritPoints - Bullet Bloom: An FPS Tragedy](https://critpoints.net/2018/02/21/bullet-bloom-an-fps-tragedy/), [GameDev.net - FPS Games, Recoil and Spread](https://gamedev.net/forums/topic/658928-fps-games-recoil-and-spread/)

### Design Recommendations

- **Recoil is only fun if the player can master it.** Without learnable patterns, hitscan weapons lack a skill dimension beyond raw tracking.
- **First-shot accuracy should always be 100%** (or very close). Punishing a player's first shot with spread feels unfair.
- **Recoil magnitude should match weapon role.** Sniper = high per-shot recoil, low volume. SMG = low per-shot recoil, high cumulative drift.
- **Visual recoil should match mechanical recoil.** If the sight picture bounces wildly but bullets are accurate, the player loses trust in the feedback system.

---

## 8. Health Systems

### Major Paradigms

**1. Medkit / Pickup-Based (Classic)**
- Originated with Wolfenstein 3D (1992). Health pickups restore HP instantly or over time.
- **Advantages:** Creates resource management decisions. Players must weigh pushing forward vs. backtracking for health. Map knowledge (knowing pickup locations) is rewarded. Attrition creates tension — a player at 10% HP must play differently than one at 100%.
- **Disadvantages:** Can create "dead save" situations where a player saves at low HP with no pickups available. Harder to balance for varying skill levels.
- **Examples:** Doom (1993), Quake, Half-Life, DUSK, Ultrakill.

Sources: [Sapphire Nation - Health Systems in Videogames](https://www.sapphirenation.net/health-systems-in-videogames), [Top Tier Tactics - Regenerating Health vs Health Kits](https://www.toptiertactics.com/8627/grahf-games-guest-article-are-health-kits-obsolete/)

**2. Regenerating Health (Modern Standard)**
- Popularized by Halo: Combat Evolved's regenerating shield layer (2001), then universalized by Call of Duty 2 (2005).
- **Advantages:** Solves unwinnable states. Easier to balance. Each encounter starts fresh. Removes need to learn pickup locations.
- **Disadvantages:** Reduces tension between encounters. Eliminates resource management as a skill axis. Can encourage passive "hide and heal" play. Critics argue it reduces FPS to a series of disconnected duels rather than a continuous survival experience.
- **Examples:** Halo (shields), COD series, Battlefield (partial), most modern AAA shooters.

Sources: [GamesRadar - Stop, Drop, and Heal: History of Regenerating Health](https://www.gamesradar.com/stop-drop-and-heal-history-regenerating-health/), [Gamedeveloper.com - The Great Game Design Debate](https://www.gamedeveloper.com/design/the-great-game-design-debate-regenerating-health-vs-items-edition-), [CritPoints - What Ruined FPS Games: Regenerating Health](https://critpoints.net/2016/04/09/what-ruined-fps-games-regenerating-health/)

**3. Segmented / Partial Regeneration (Hybrid)**
- Health bar divided into segments. Each segment regenerates if not fully depleted; once a segment is fully lost, only pickups restore it.
- **Advantages:** Best of both worlds — short-term forgiveness, long-term attrition. Encourages moment-to-moment aggression while maintaining strategic health management.
- **Examples:** Resistance: Fall of Man (4-segment bar), F.E.A.R. (regenerates to ~25%), Wolfenstein: The New Order.

**4. Overshield / Armor Layer**
- A secondary health pool (shield, armor) that regenerates or is replenished separately from base HP.
- Creates a "buffer zone" that absorbs initial damage. The player's true health is protected until the buffer breaks.
- **Examples:** Halo (recharging shield + static HP), Doom Eternal (armor from Flame Belch), Apex Legends (shield cells/batteries + health syringes).

**5. Aggressive Resource Recovery (Push Forward)**
- Health is recovered through offensive actions, not passive waiting or pickups.
- Doom Eternal's system: Glory Kills restore health, Flame Belch drops armor, Chainsaw drops ammo. "The solution to all problems is to be aggressive."
- This inverts the traditional health system: instead of retreating when hurt, the player must push forward and kill to survive. It creates the most aggressive, high-tempo gameplay of any health system.

Sources: [Gamedeveloper.com - Aggressive Resource Management of Doom Eternal](https://www.gamedeveloper.com/design/the-aggressive-resource-management-of-i-doom-eternal-i-), [Medium - Doom Eternal: The Epitome of Game Design](https://medium.com/@josegarzavsmedia/doom-eternal-the-epitome-of-game-design-89063996d425)

### Design Decision Matrix

| System | Tension | Pacing | Skill Axis | Best For |
|--------|---------|--------|------------|----------|
| Medkit | High | Variable (backtracking) | Resource knowledge | Retro / boomer shooters |
| Regen | Low between fights | Consistent (encounter-based) | Per-fight aim/positioning | AAA multiplayer |
| Segmented | Medium | Moderate attrition | Short-term + long-term planning | Hybrid singleplayer |
| Overshield | Medium | Shield management layer | Engagement timing | Arena / hero shooters |
| Aggressive recovery | Very high | Extremely fast | Offense as defense | Action-focused singleplayer |

---

## 9. Enemy AI for Shooters

### AI Architecture: Sense → Think → Act

The standard combat AI pipeline has three phases:

1. **Sense** — Perception systems (sight cones, hearing radius, damage notification). Determines what the AI "knows."
2. **Think** — Decision-making (behavior trees, GOAP, utility systems). Determines what the AI "wants to do."
3. **Act** — Execution (pathfinding, animation, shooting). Determines what the AI "does."

Sources: [GitHub - AI_FPS: Behavior Trees in UE4](https://github.com/mtrebi/AI_FPS), [The Level Design Book - Enemy Design](https://book.leveldesignbook.com/process/combat/enemy)

### Decision-Making Systems

**Behavior Trees (Industry Standard)**
- Hierarchical structure of selectors, sequences, and leaf nodes.
- Subsections activate to run specific behaviors seeded with objectives (target destinations, cover positions, threats).
- Assessment chains: Is the AI in danger? → Seek cover → Is cover safe? → Return fire. Multi-layered decision-making makes NPCs feel intelligent and adaptive.
- Used in: The Division, Halo, most modern AAA shooters.

Sources: [Gerlogu - Tech Combat Design: Enemy AI & Behavior Trees](https://gerlogu.com/game-design/tech-combat-design-enemy-ai-behavior-trees/), [Medium - Mastering Enemy Behavior in Game Development](https://thomassteffen.medium.com/mastering-enemy-behavior-in-game-development-b8b43f102df8)

**Goal-Oriented Action Planning (GOAP) — F.E.A.R.'s System**
- Monolith's F.E.A.R. (2005) remains the gold standard for combat AI, presented at GDC 2006 by Jeff Orkin.
- The FSM has only **three states** (idle, alert, combat), and **A* search** is used to plan actions (not just paths).
- Each AI has goals with priorities. The planner searches the action space to find a sequence that satisfies the current highest-priority goal.
- Plans are typically short (1-2 actions, occasionally 3-4), keeping behavior responsive.
- **Key innovation:** Real-time replanning. If the player slams a door on a pursuing enemy, the soldier dynamically replans — fire through the window, or flank through an alternate entrance.
- Squad-level behaviors (suppression fire, advancing cover, search patterns) emerge from individual GOAP agents coordinating through shared world state.
- Legacy: GOAP adopted by S.T.A.L.K.E.R., Just Cause 2, Deus Ex: Human Revolution, Shadow of Mordor/War.

Sources: [Gamedeveloper.com - Building the AI of F.E.A.R. with GOAP](https://www.gamedeveloper.com/design/building-the-ai-of-f-e-a-r-with-goal-oriented-action-planning), [GDC Vault - Three States and a Plan: The AI of F.E.A.R.](https://gdcvault.com/play/1013282/Three-States-and-a-Plan), [AI and Games - Building the AI of FEAR with GOAP](https://www.aiandgames.com/p/building-the-ai-of-fear-with-goal)

### Key Combat Behaviors

**Cover Seeking:**
- AI executes breadth-first search on navmesh nodes, stopping when it finds a node with valid cover from the threat direction.
- Line-of-sight checks verify that "covered" nodes actually block the threat vector.
- Dynamic cover: AI re-evaluates cover validity when the player moves or when cover is destroyed.

**Flanking:**
- NPCs act as squads. While one group suppresses (pins the player), another navigates to a flanking position.
- Advanced pathfinding avoids unsafe positions and predicts player movement.
- Flanking requires: (1) knowledge of player position, (2) alternate paths, (3) suppression from allies. All three must be present for the behavior to emerge.

**Suppression:**
- AI fires at the player's last known position to pin them in cover.
- Creates windows for flanking teammates to reposition.
- Suppression fire is typically less accurate — the AI trades hit probability for psychological pressure.

Sources: [Gamedeveloper.com - Enemy AI Design in The Division](https://www.gamedeveloper.com/design/enemy-ai-design-in-tom-clancy-s-the-division), [GameDev.net - Close Quarters Development: Realistic Combat AI](https://www.gamedev.net/tutorials/programming/artificial-intelligence/close-quarters-development-realistic-combat-ai-part-1-r5156/), [itch.io - Bot Improvements: Cover System, State Trees and Flanking](https://desertfoxdev.itch.io/longestfront/devlog/950435/bot-improvements-cover-system-state-trees-and-flanking)

### Left 4 Dead's AI Director

A fundamentally different approach to AI — the AI Director doesn't control individual enemies but orchestrates the **entire experience**:

- **Dynamic spawning:** Enemy count and composition based on team performance. Low health/ammo → fewer enemies + more pickups. Performing well → scarcer supplies + fiercer hordes.
- **Dramatic pacing:** Operates in phases — Build Up (tension rises), Peak (maximum intensity), Relax (recovery window). This ebb-and-flow creates natural narrative arcs.
- **Emotional cues:** Dynamic music, visual effects, and character dialogue respond to the Director's pacing decisions.
- **Special Infected placement:** High-impact enemies (Tank, Witch) appear at dramatically appropriate moments, not random intervals.

Criticism: The Director can feel like "rubber banding" — artificial difficulty adjustment that undermines player agency. The best players sometimes feel punished for playing well.

Sources: [Left 4 Dead Wiki - The Director](https://left4dead.fandom.com/wiki/The_Director), [Valve - The AI Systems of Left 4 Dead (PDF)](https://steamcdn-a.akamaihd.net/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf), [Xen Gamer - The AI Director: How L4D2's Adaptive System Works](https://xengamer.com/content/the-ai-director-how-left-4-dead-2s-adaptive)

### Doom Eternal's Demon AI

Doom Eternal takes a different approach: enemies are designed as **combat puzzles**, not realistic soldiers:

- Each demon has a defined role: Imps are fodder, Mancubi are area denial, Marauders are skill checks, Arch-Viles are priority targets.
- Enemies have **weak points** that specific weapons exploit (e.g., Arachnotron turret → Precision Bolt, Revenant launchers → Precision Bolt, Cacodemon mouth → frag grenade).
- The AI doesn't need to be "smart" — it needs to create pressure that forces the player into the movement-weapon-resource optimization loop.
- **"Speed chess"** — every encounter is a rapid-fire prioritization puzzle with split-second decisions.

Sources: [80.lv - Cyber Demons: The AI of DOOM](https://80.lv/articles/cyber-demons-the-ai-of-doom), [Medium - Doom Eternal: The Epitome of Game Design](https://medium.com/@josegarzavsmedia/doom-eternal-the-epitome-of-game-design-89063996d425)

---

## 10. Boomer Shooter Revival

### What Defines a "Boomer Shooter"

The term (sometimes considered pejorative) describes indie FPS games that revive 1990s design principles abandoned by AAA after ~2005. Key characteristics:

- **Speed.** Player movement speed 2-5x faster than modern military shooters.
- **Level-based campaigns** structured as explorable mazes with colored keys, hidden secrets, and nonlinear paths.
- **Large weapon arsenals** (7-10+ weapons) carried simultaneously — no two-weapon limit.
- **Bombastic gunplay** with responsive, exaggerated weapon feedback. Emphasis on rocket launchers, shotguns, explosive action.
- **Enemy variety over enemy intelligence.** Demons, cultists, aliens — each with distinct silhouettes and attack patterns.
- **Bunnyhopping / air control** as intended movement mechanics, not exploits.
- **Minimal narrative interruption.** Cutscenes are rare or skippable. The player is always in control.
- **Lo-fi aesthetics** (often deliberately). Pixel art, low-poly models, or PSX-era rendering. The visual simplicity improves gameplay clarity.

Sources: [Grokipedia - Boomer Shooter](https://grokipedia.com/page/Boomer_shooter), [Game Informer - Inside the Rise of Boomer Shooters](https://gameinformer.com/2023/10/13/inside-the-rise-of-boomer-shooters), [Reality Remake - 8 Best Boomer Shooters](https://www.realityremake.com/articles/best-boomer-shooters-retro-fps-games-that-redefine-old-school-mayhem)

### Key Titles and Their Innovations

**DUSK (2018, David Szymanski / New Blood Interactive)**
- Kicked off the modern boomer shooter renaissance.
- Inspired by Quake, Blood, and Heretic. Tight gunplay, clever level design, surreal narrative.
- Goes beyond homage: identifies the "Doom clone" as its own form distinct from other shooters, exploring what the genre could have become if hardware had evolved differently.
- Movement: full bunnyhopping, flip jumps, high base speed.

**Ultrakill (2020-present, Hakita / New Blood Interactive)**
- Fuses boomer shooter design with **character action game** mechanics (Devil May Cry 3 influence).
- Core loop: slide, double-jump, wall-jump across arenas, racking combos and trick shots.
- **Health through carnage** — the player heals by dealing damage at close range. This forces aggressive play beyond even Doom Eternal's system.
- **Mechanical depth:** Players can punch their own shotgun pellets for a shotgun-punch combo, parry projectiles back at enemies, ricochet coins off surfaces for trick-shot headshots.
- Style meter rewards creativity and aggression. The skill ceiling is nearly limitless.

**Other Notable Entries:**
- **Amid Evil** (2019) — Fantasy setting, spell-based weapons, Heretic/Hexen lineage.
- **Ion Fury** (2019) — Built on the actual Build Engine (Duke Nukem 3D engine). Pure 90s authenticity.
- **Wrath: Aeon of Ruin** (2024) — Built on the original Quake engine.
- **Turbo Overkill** (2023) — Cyberpunk setting, leg-chainsaw, extensive movement tech.
- **Prodeus** (2022) — Modern rendering over retro gameplay, robust level editor.

Sources: [Zero Punctuation Wiki - The Revival of the So-Called Boomer Shooter](https://zeropunctuation.fandom.com/wiki/The_Revival_of_the_So-Called_%22Boomer_Shooter%22), [Steam Community - Ultrakill Discussion](https://steamcommunity.com/app/1229490/discussions/0/3318610798943521969/), [Game Informer - Inside the Rise of Boomer Shooters](https://gameinformer.com/2023/10/13/inside-the-rise-of-boomer-shooters)

### Why the Revival Works

1. **Player agency.** No cutscenes, no hand-holding, no "press F to pay respects." The player is always in control.
2. **Mechanical depth over production value.** Small teams can't compete on graphics; they compete on gameplay systems and level design.
3. **Reaction against modern AAA trends.** No live-service, no battle passes, no matchmaking. Buy the game, play the game.
4. **Speed as differentiator.** Modern military shooters feel slow to players who grew up on Quake. Boomer shooters fill a speed niche that AAA abandoned.
5. **Community-driven content.** Many include level editors and mod support, extending longevity.

---

## 11. Extraction Shooters

### Genre Definition

An extraction shooter is a hybrid genre combining first-person combat with survival mechanics and persistent inventory systems. The core loop:

1. **Gear up** — Select equipment from persistent stash (weapons, armor, consumables, containers).
2. **Deploy** — Enter a shared map instance with AI enemies and other player teams.
3. **Loot** — Collect valuable items from the environment, AI kills, and player kills.
4. **Extract** — Reach a designated extraction point within a time limit to keep everything.
5. **Lose** — If you die, you lose everything you brought in and found (with limited secure container exceptions).

The genre is fundamentally a **risk-reward economy**. Better gear = higher survival chance = more loot extraction, but also = more to lose on death.

Sources: [Wikipedia - Extraction Shooter](https://en.wikipedia.org/wiki/Extraction_shooter), [GamesRadar - Escape from Tarkov Review](https://www.gamesradar.com/games/fps/escape-from-tarkov-review/)

### Escape from Tarkov: The Genre Definer

Tarkov established the template (though it wasn't originally designed as an "extraction shooter" — the genre label emerged retroactively):

**Core Mechanics:**
- **Realistic ballistics:** Projectile simulation with bullet velocity, drop, penetration values, and ricochets. Ammunition types matter enormously — a cheap bullet won't penetrate high-tier armor regardless of weapon.
- **Detailed damage model:** Limb-specific damage, bleeding, fractures, pain effects, hydration/energy systems.
- **Asymmetric encounters:** Players progress at different rates. A level-40 player with endgame armor may encounter a level-5 player with a pistol. This is by design — it mirrors the risk/reward of gear commitment.
- **Raids:** 20-50 minute sessions with up to 14 players per map. Time pressure forces decisions about looting vs. extracting.
- **Secure container:** A small slot that retains items on death. Creates a guaranteed minimum extraction but limits what can be saved.
- **Insurance:** Items can be insured; if not looted by another player, they're returned after a cooldown.
- **Player-driven economy (Flea Market):** Every item has real economic value determined by supply/demand. A roll of blue tape might be worth more than a gun because a quest requires it.

**Why It Works:**
- **Every item has genuine value.** Unlike most games where loot is abstract, Tarkov loot represents real economic investment. Losing it hurts; gaining it elates.
- **Tension is structural, not scripted.** The permadeath-for-gear creates tension that no scripted sequence can match. Every footstep, every door opening, every gunshot could mean loss.
- **Knowledge as progression.** Map knowledge, spawn timing, loot routes, ammo ballistics — learning the game IS the game. The knowledge gap between novice and expert is enormous.

Sources: [Wikipedia - Escape from Tarkov](https://en.wikipedia.org/wiki/Escape_from_Tarkov), [Rosebud AI - Escape from Tarkov Explained](https://lab.rosebud.ai/blog/escape-from-tarkov-the-hardcore-shooter-that-redefined-tension-in-games), [Medium - Tarkov: Breaking the Rules](https://fischerdesign.medium.com/tarkov-breaking-the-rules-ae67fde10848), [Vocal Media - Did Tarkov Create the Extraction Genre by Accident?](https://vocal.media/gamers/did-tarkov-create-the-extraction-genre-by-accident)

### Genre Variations

| Game | Setting | Unique Twist |
|------|---------|-------------|
| **Hunt: Showdown 1896** | Gothic American frontier | PvPvE bounty hunting. Sound design as core mechanic — every action creates noise that reveals position. Monsters are objectives, players are threats. |
| **Dark and Darker** | Fantasy dungeon crawler | Melee-focused extraction with swords, spells, crossbows. Proves the loop works outside military settings. RPG class system adds role diversity. |
| **The Cycle: Frontier** (sunset) | Sci-fi planet | More accessible, lower-stakes extraction. Demonstrated genre accessibility challenges. |
| **ARC Raiders** (2025) | Sci-fi co-op | RPG/MMORPG progression systems blended with extraction loop. Points toward genre evolution. |
| **DMZ (COD)** | Military | AAA attempt at extraction within an existing franchise. Simplified loot/risk model for broader audience. |
| **Gray Zone Warfare** | Military sim | Squad-focused, task-based extraction with faction loyalty systems. |

### Genre Challenges

- **New player experience.** The knowledge gap is punishing. Experienced players dominate through map/meta knowledge.
- **Player population dependency.** The PvP element requires healthy matchmaking. Declining populations create death spirals.
- **Session length.** 20-50 minute raids are a significant time commitment. Partial extraction or shorter raid options (Tarkov's "Scav" mode) help.
- **Cheating impact is amplified.** In a game where you lose real progress to death, dying to a cheater is exponentially more frustrating than in a respawn shooter.

Sources: [Gaming.news - Extraction Shooters Explained](https://gaming.news/codex/extraction-shooters-explained-niche-genre-full-of-dead-games/), [Gamigion - The Future of Extraction Shooters](https://www.gamigion.com/the-future-of-extraction-shooters/), [K4G - Hunt: Showdown 1896](https://k4g.com/blog/action/gamers-must-play-hunt-showdown-1896-a-thrilling-extraction-shooter), [Dual Shockers - Dark and Darker Preview](https://www.dualshockers.com/hands-on-preview-dark-and-darker/)

---

## 12. Twin-Stick, Bullet Hell, and Shmup Design

### Taxonomy

The "shooter" umbrella extends far beyond FPS/TPS. These adjacent genres have decades of design knowledge:

```
Shoot 'em up (shmup/STG)
├── Scrolling shooters (horizontal/vertical)
│   ├── Classic shmup (Gradius, R-Type, Darius)
│   └── Bullet hell / Danmaku (Touhou, CAVE titles, Ikaruga)
├── Twin-stick shooters (Geometry Wars, Enter the Gungeon, Hades)
├── Fixed-screen shooters (Space Invaders, Galaga)
└── Survivors-like / Auto-shooters (Vampire Survivors, Brotato)
```

Sources: [Wikipedia - Shoot 'em up](https://en.wikipedia.org/wiki/Shoot_'em_up), [Wikipedia - Bullet Hell](https://en.wikipedia.org/wiki/Bullet_hell)

### Classic Shmup Design (Gradius, R-Type)

**Power-Up Systems — The Defining Mechanic:**
- **Gradius's power-up bar** (1985, Konami): Collecting capsules advances a cursor along a power-up bar. The player chooses when to activate, selecting between Speed Up, Missile, Double, Laser, Option (drone), and Shield. This gives the player agency over progression within each life.
- **R-Type's Force Pod** (1987, Irem): A detachable weapon pod that can be attached to the front or rear of the ship, or launched independently. Creates a positioning mini-game layered on top of the dodging game.
- **Death penalty:** Losing a life means losing power-ups. At high difficulty, dying can create an unwinnable state — the player is too weak to survive the current wave. This "death spiral" is a known design problem in classic shmups.

**Scrolling and Pacing:**
- Horizontal scrollers (R-Type, Gradius) tend toward environmental hazards and obstacle navigation.
- Vertical scrollers (1942, Raiden) tend toward pure bullet dodging.
- Auto-scrolling creates constant time pressure. The player cannot retreat or pause.

Sources: [Shmups Wiki - Gradius](https://shmups.wiki/library/Gradius), [Shmup Fandom - Ikaruga](https://shmup.fandom.com/wiki/Ikaruga), [Game Designing - 10 Best Shoot 'Em Up Games](https://gamedesigning.org/gaming/shoot-em-up/)

### Bullet Hell / Danmaku Design

The defining subgenre of modern shmups. Emerged in the mid-1990s, primarily from Japanese arcade developers (CAVE, Team Shanghai Alice / ZUN).

**Core Design Philosophy:**
- The screen fills with hundreds or thousands of bullets arranged in aesthetic, geometric patterns.
- **The hitbox is smaller than the sprite.** Player collision boxes are typically a few pixels across — far smaller than the ship graphic. This accommodates navigating through dense curtain fire.
- **The differentiating factor is NOT the number of bullets.** Thoughtful pattern design matters more than density. A well-designed 50-bullet pattern is better bullet hell than a random 500-bullet spray.

**Bullet Pattern Types:**

| Type | Description | Counter-Strategy |
|------|-------------|-----------------|
| **Fixed angle** | Bullets spawn at predetermined angles. Pattern is the same every time. | Memorization ("routing") |
| **Aimed** | Bullets target the player's current position at time of firing. | **Streaming** — move slowly in one direction to cluster aimed bullets into a narrow trail |
| **Random (RNG)** | Bullets spawn at random angles within constraints. | Reactive dodging; no memorization possible |
| **Hybrid** | Combinations of fixed + aimed + random in the same pattern. | Mixed strategy; read the pattern type and adapt |

**Streaming (Critical Technique):**
Most enemy shots are aimed directly at the player. By standing still or moving very slowly, the player "lures" aimed bullets to their position, then moves away — leaving a tight cluster of bullets behind rather than a scattered field. This converts a chaotic screen into manageable corridors.

Sources: [Sparen's Danmaku Design Studio - Guide A2](https://sparen.github.io/ph3tutorials/ddsga2.html), [Sparen's Danmaku Design Studio - Guide A3](https://sparen.github.io/ph3tutorials/ddsga3.html), [Touhou Wiki - Danmaku](https://en.touhouwiki.net/wiki/Danmaku), [Shmups Wiki - Boghog's Bullet Hell 101](https://shmups.wiki/library/Boghog's_bullet_hell_shmup_101)

**Ikaruga's Polarity System:**
Ikaruga (Treasure, 2001) is the most influential single-mechanic shmup:
- The ship toggles between black and white polarity.
- Same-color bullets are absorbed (converted to special weapon energy). Opposite-color bullets kill.
- Shooting opposite-color enemies deals double damage.
- The player constantly switches between defense (absorb same color) and offense (shoot opposite color).
- No power-ups exist. The entire skill expression is polarity management + positioning.
- Chain scoring: destroying 3 same-color enemies consecutively builds combo multipliers.

Sources: [Shmups Wiki - Ikaruga](https://shmups.wiki/library/Ikaruga), [Wikipedia - Ikaruga](https://en.wikipedia.org/wiki/Ikaruga), [Cardinal Virtual - Power-Ups and Pitfalls: Ikaruga](https://cardinalvirtual.wordpress.com/2012/09/21/power-ups-and-pitfalls-ikaruga-and-nights-into-dreams/)

**Focus Shot Mechanic (CAVE Standard):**
- Two firing modes: tap for wide, fast shot; hold for narrow, slow "focus" shot (usually a laser).
- Focus mode also slows player movement, enabling precise micro-dodging through dense patterns.
- The tradeoff: wide shot clears faster but you move too fast for precision dodging. Focus shot dodges better but clears slower.

**Anti-Frustration Design:**
- **Bullet sealing:** Ground enemies stop shooting when the player is directly above/on top of them. Prevents unfair deaths from overlapping threat sources.
- **Deathbombing:** A brief window after being hit where the player can activate a bomb to cancel the death. Forgives momentary lapses.
- **Skewing in the player's favor:** "Give the player a hand & compensate for their small positioning/timing mistakes, while focusing on punishing big ones."

Sources: [Shmups Wiki - Boghog's Bullet Hell 101](https://shmups.wiki/library/Boghog's_bullet_hell_shmup_101), [Touhou Wiki - General Strategy](https://touhou.fandom.com/wiki/General_Strategy), [Sparen's Danmaku Design Studio - Guide A4: Bullet Density](https://sparen.github.io/ph3tutorials/ddsga4.html)

### Twin-Stick Shooters

Twin-stick shooters use one stick for movement and one for aiming/shooting, creating simultaneous dual-axis control:

**Key Design Principles:**
- **Omnidirectional threat.** Unlike shmups (threats come from one direction), twin-sticks surround the player with enemies from all angles.
- **Crowd management** replaces pattern memorization. The core skill is kiting — maintaining distance from groups while picking off individuals.
- **Roguelike integration** is the dominant modern template. Enter the Gungeon, Nuclear Throne, and Hades all use twin-stick controls with procedural generation and permadeath.
- **Hades' innovation:** Twin-stick combat in an isometric action-RPG with a boon system that creates build diversity. Each run plays differently based on god-granted upgrades.

Sources: [Rogueliker - Games like Hades](https://rogueliker.com/games-like-hades/)

### The Survivors-Like / Auto-Shooter Subgenre

Vampire Survivors (2022) created a new subgenre by removing one stick from twin-stick shooters:

- **Movement only.** The player controls position; attacks fire automatically.
- **Build via level-up choices.** The player selects from random weapon/upgrade options on each level-up.
- **Exponential power scaling.** The player starts weak against few enemies and ends godlike against thousands.
- **Core loop:** Survive → collect XP → level up → choose weapon/upgrade → survive longer.
- The genre is also called "Reverse Bullet Hell" or "Bullet Heaven" — the player creates the curtain fire, enemies try to walk through it.
- **Accessibility is the killer feature.** One-hand playable, no aim skill required, short sessions, infinite replayability through build variety.

**Genre variants:**
- **Brotato** — adds twin-stick aiming back in, creating a hybrid.
- **Halls of Torment** — Diablo-inspired aesthetics with survivors-like gameplay.
- **Death Must Die** — Blends Hades' boon system with Vampire Survivors' auto-combat.

Sources: [Wikipedia - Vampire Survivors-like](https://en.wikipedia.org/wiki/Vampire_Survivors%E2%80%93like), [Rogueliker - Bullet Heavens: Auto-Shooters and Games Like Vampire Survivors](https://rogueliker.com/bullet-heaven-games-like-vampire-survivors/), [Lords of Gaming - Survivors-like is the New Wave](https://lordsofgaming.net/2025/12/roguelike-thats-old-news-survivors-like-is-the-new-wave/)

---

## Cross-Cutting Design Patterns

### Pattern 1: The Skill Floor / Skill Ceiling Tension

Every mechanic has a skill floor (minimum competence to engage) and a skill ceiling (maximum mastery). The gap between them determines the longevity and accessibility of the game:

| Mechanic | Low Floor, Low Ceiling | Low Floor, High Ceiling | High Floor, High Ceiling |
|----------|----------------------|------------------------|-------------------------|
| **Recoil** | Bloom (random) | Moderate pattern + burst | CS2 spray patterns |
| **Movement** | Walk/sprint only | Slide + jump | Strafe jumping chains |
| **Health** | Full regen | Segmented regen | Medkits only |
| **Aim assist** | Heavy magnetism | Friction only | None (M&K only) |

### Pattern 2: Information Asymmetry Drives Tension

The best shooter moments come from incomplete information:
- **Extraction shooters:** You don't know who else is on the map or what gear they have.
- **FPS map design:** Sightlines reveal some areas but not others. Every corner could hide a threat.
- **Bullet hell:** Patterns are visually overwhelming but have readable solutions — the skill is finding them under pressure.
- **AI Director (L4D):** The player never knows what's coming next.

### Pattern 3: Aggression Reward Systems

The most satisfying modern shooters reward offensive play:
- **Doom Eternal:** Health, armor, and ammo come from killing.
- **Ultrakill:** Health regenerates through close-range damage.
- **Halo:** Power weapons and map control go to the aggressive team.
- **Extraction shooters:** The best loot is in the most dangerous areas.

### Pattern 4: The Weapon Sandbox

A well-designed weapon sandbox means every weapon has:
1. A situation where it's the **best** choice.
2. A situation where it's the **worst** choice.
3. A skill axis that rewards mastery.
4. A clear audiovisual identity (recognizable by sound alone).

If any weapon is always best (or never best), the sandbox is broken.

---

## Master Source Index

### Game Design Analysis
- [Game Design Skills - FPS Game Design Fundamentals](https://gamedesignskills.com/game-design/fps/)
- [Gamedeveloper.com - Tools of Destruction: Creating the Perfect Shooter Firearm](https://www.gamedeveloper.com/design/tools-of-destruction-creating-the-perfect-shooter-firearm)
- [ACM - Weapon Design Patterns in Shooter Games](https://dl.acm.org/doi/10.1145/2427116.2427119)

### Weapon Feel and Audio
- [Room 8 Studio - The Secrets of Weapon Design](https://room8studio.com/news/the-secrets-of-weapon-design-for-video-games/)
- [Splice - How to Design Weapon Sound for Video Games](https://splice.com/blog/design-weapon-sound-video-games/)
- [Pro Sound Effects - FPS Gunshot Sound Design with Mark Kilborn](https://blog.prosoundeffects.com/how-to-sound-design-first-person-shooter-gunshot-sound-effects-with-mark-kilborn)
- [Designing Sound - Chuck Russom: Gun Sound Design](https://designingsound.org/2010/04/29/chuck-russom-special-gun-sound-design/)
- [Blood Moon Interactive - Juice in Game Design](https://www.bloodmooninteractive.com/articles/juice.html)

### Weapon Balancing and TTK
- [Medium - The Art and Science of Video Game Weapon Balancing](https://medium.com/@henswillns/the-art-and-science-of-video-game-weapon-balancing-1b61954e0809)
- [Substack - Time to Kill is the New Aim Assist](https://urscrubb.substack.com/p/time-to-kill-is-the-new-aim-assist)
- [Engadget - Half-Minute Halo: Interview with Jaime Griesemer](https://www.engadget.com/2011-07-14-half-minute-halo-an-interview-with-jaime-griesemer.html)

### Recoil and Spray Patterns
- [DMarket - CS2 Spray Patterns & Recoil Compensation](https://dmarket.com/blog/csgo-spray-patterns/)
- [Counter-Strike Wiki - Recoil](https://counterstrike.fandom.com/wiki/Recoil)
- [CritPoints - Bullet Bloom: An FPS Tragedy](https://critpoints.net/2018/02/21/bullet-bloom-an-fps-tragedy/)

### Movement Systems
- [Adrian B - Bunnyhopping from the Programmer's Perspective](https://adrianb.io/2015/02/14/bunnyhop.html)
- [Gamedeveloper.com - Smooth Operator: Designing a Fluid FPS Movement Model](https://www.gamedeveloper.com/design/smooth-operator-designing-a-fluid-and-handy-fps-movement-model)
- [Gamedeveloper.com - Getting Titanfall's Controls Just Right](https://www.gamedeveloper.com/design/designer-interview-getting-i-titanfall-i-s-controls-just-right)
- [Medium - Titanfall 2: Dimensions of Mobility](https://medium.com/@jackpbenjamin18/titanfall-2-dimensions-of-mobility-the-creation-of-the-movement-shooter-ee03c028eecd)
- [Clarity Potion - Why Is Titanfall 2's Movement System So Good](https://claritypotion.com/2022/07/11/titanfall-movement-system-so-good/)

### Level Design
- [The Level Design Book - Cover](https://book.leveldesignbook.com/process/combat/cover)
- [The Level Design Book - Map Balance](https://book.leveldesignbook.com/process/combat/balance)
- [The Level Design Book - Flow](https://book.leveldesignbook.com/process/layout/flow)
- [Josh Foreman - Level Design for PvP FPS](https://joshforeman.artstation.com/blog/PrbL/level-design-for-pvp-fps)
- [CritPoints - Good FPS Map Design](https://critpoints.net/2018/02/18/good-fps-map-design/)
- [On Game Design - Designing FPS Multiplayer Maps](https://www.ongamedesign.net/designing-fps-multiplayer-maps-part-1/)

### Netcode and Hit Registration
- [Riot Games - Peeking into Valorant's Netcode](https://technology.riotgames.com/news/peeking-valorants-netcode)
- [Daniel Jimenez Morales - The Art of Hit Registration](https://danieljimenezmorales.github.io/2023-10-29-the-art-of-hit-registration/)
- [Medium - Netcode Series Part 4: Projectiles](https://medium.com/@geretti/netcode-series-part-4-projectiles-96427ac53633)
- [GitHub - fps-netcode: Quake-style Multiplayer FPS Demo](https://github.com/minism/fps-netcode)

### Aim Assist
- [GameDev Pensieve - Aim Assist](https://www.gamedevpensieve.com/design/design_mechanics/design_mechanics_aim-assist)
- [Wikipedia - Aim Assist](https://en.wikipedia.org/wiki/Aim_assist)

### Health Systems
- [Sapphire Nation - Health Systems in Videogames](https://www.sapphirenation.net/health-systems-in-videogames)
- [Gamedeveloper.com - The Great Game Design Debate: Regen vs Items](https://www.gamedeveloper.com/design/the-great-game-design-debate-regenerating-health-vs-items-edition-)
- [CritPoints - What Ruined FPS Games: Regenerating Health](https://critpoints.net/2016/04/09/what-ruined-fps-games-regenerating-health/)
- [Gamedeveloper.com - Aggressive Resource Management of Doom Eternal](https://www.gamedeveloper.com/design/the-aggressive-resource-management-of-i-doom-eternal-i-)

### Enemy AI
- [Gamedeveloper.com - Building the AI of F.E.A.R. with GOAP](https://www.gamedeveloper.com/design/building-the-ai-of-f-e-a-r-with-goal-oriented-action-planning)
- [GDC Vault - Three States and a Plan: The AI of F.E.A.R.](https://gdcvault.com/play/1013282/Three-States-and-a-Plan)
- [Valve - The AI Systems of Left 4 Dead (PDF)](https://steamcdn-a.akamaihd.net/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
- [Gamedeveloper.com - Enemy AI Design in The Division](https://www.gamedeveloper.com/design/enemy-ai-design-in-tom-clancy-s-the-division)
- [The Level Design Book - Enemy Design](https://book.leveldesignbook.com/process/combat/enemy)
- [80.lv - Cyber Demons: The AI of DOOM](https://80.lv/articles/cyber-demons-the-ai-of-doom)

### Boomer Shooters
- [Game Informer - Inside the Rise of Boomer Shooters](https://gameinformer.com/2023/10/13/inside-the-rise-of-boomer-shooters)
- [Grokipedia - Boomer Shooter](https://grokipedia.com/page/Boomer_shooter)
- [GDC Vault - Embracing Push Forward Combat in DOOM](https://www.gdcvault.com/play/1024940/Embracing-Push-Forward-Combat-in)

### Extraction Shooters
- [Wikipedia - Extraction Shooter](https://en.wikipedia.org/wiki/Extraction_shooter)
- [Medium - Tarkov: Breaking the Rules](https://fischerdesign.medium.com/tarkov-breaking-the-rules-ae67fde10848)
- [Rosebud AI - Escape from Tarkov Explained](https://lab.rosebud.ai/blog/escape-from-tarkov-the-hardcore-shooter-that-redefined-tension-in-games)
- [Gaming.news - Extraction Shooters Explained](https://gaming.news/codex/extraction-shooters-explained-niche-genre-full-of-dead-games/)

### Bullet Hell / Shmup / Twin-Stick
- [Sparen's Danmaku Design Studio - Guides A2, A3, A4](https://sparen.github.io/ph3tutorials/ddsga2.html)
- [Shmups Wiki - Boghog's Bullet Hell 101](https://shmups.wiki/library/Boghog's_bullet_hell_shmup_101)
- [Touhou Wiki - Danmaku](https://en.touhouwiki.net/wiki/Danmaku)
- [Shmups Wiki - Ikaruga](https://shmups.wiki/library/Ikaruga)
- [Wikipedia - Vampire Survivors-like](https://en.wikipedia.org/wiki/Vampire_Survivors%E2%80%93like)
- [Rogueliker - Bullet Heavens: Auto-Shooters](https://rogueliker.com/bullet-heaven-games-like-vampire-survivors/)
- [Gamedeveloper.com - Breaking the Shmup Dogma](https://www.gamedeveloper.com/design/-breaking-the-shmup-dogma)

### Overwatch / Hero Shooters
- [Overwatch Wiki - Roles](https://overwatch.fandom.com/wiki/Roles)
- [Halopedia - Weapons (gameplay)](https://www.halopedia.org/Weapons_(gameplay))

### GDC Talks (Primary Sources)
- [GDC Vault - Embracing Push Forward Combat in DOOM](https://www.gdcvault.com/play/1024940/Embracing-Push-Forward-Combat-in)
- [GDC Vault - Three States and a Plan: The AI of F.E.A.R.](https://gdcvault.com/play/1013282/Three-States-and-a-Plan)
- [GDC Vault - Goal-Oriented Action Planning: Ten Years Old](https://www.gdcvault.com/play/1022019/Goal-Oriented-Action-Planning-Ten)
- [GDC Vault - 1000 Hours of Difficulty: How Destiny Builds Systemic Challenge](https://gdcvault.com/play/1027550/1000-Hours-of-Difficulty-How)
- [Valve - The AI Systems of Left 4 Dead (PDF)](https://steamcdn-a.akamaihd.net/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf)
