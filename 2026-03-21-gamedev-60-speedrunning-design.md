# Designing Games for Speedrunning Communities

**Date:** 2026-03-21
**Type:** Deep Research
**Domain:** Game Design / Community Design
**Confidence:** High (multiple authoritative sources, developer interviews, academic research)
**Cynefin:** Complex — speedrunning emerges from player-game interaction; design can invite but not prescribe it

---

## Table of Contents

1. [Speedrun Community Culture](#1-speedrun-community-culture)
2. [Intentional vs. Emergent Skips](#2-intentional-vs-emergent-skips)
3. [Timer Integration](#3-timer-integration)
4. [Leaderboard Systems](#4-leaderboard-systems)
5. [Replay and Ghost Systems](#5-replay-and-ghost-systems)
6. [Speedrun Categories](#6-speedrun-categories)
7. [Routing and Optimization Design](#7-routing-and-optimization-design)
8. [Movement Tech That Enables Speedrunning](#8-movement-tech-that-enables-speedrunning)
9. [Games That Thrived From Speedrunning](#9-games-that-thrived-from-speedrunning)
10. [Designing Levels That Reward Mastery](#10-designing-levels-that-reward-mastery)
11. [New Game+ as Speedrun Feature](#11-new-game-as-speedrun-feature)
12. [Synthesis: Design Principles](#12-synthesis-design-principles)
13. [Sources](#13-sources)

---

## 1. Speedrun Community Culture

### 1.1 Origins and Evolution

Speedrunning traces its roots to the competitive Quake community in the mid-1990s. The first organized speedrun repository, **Speed Demos Archive (SDA)**, was created in April 1998, initially hosting only Quake times before expanding to accept submissions across all games. SDA became the go-to platform for over 1,000 titles, establishing verification standards and community norms that persist today.

The culture shift accelerated with two developments:

- **Speedrun.com (2014):** Created with less stringent submission guidelines than SDA, intended to centralize leaderboards. It rapidly became the community's primary hub, now hosting runs across **16,641+ games by 240,406+ users**. The platform introduced community-moderated leaderboards where game-specific moderators define categories, rules, and verification requirements.
- **Twitch (2011+):** The streaming platform transformed speedrunning from a solitary hobby with uploaded recordings into a live spectator event. Runners could share attempts in real-time, creating communities around specific games.

### 1.2 Games Done Quick (GDQ)

GDQ is the flagship institution of speedrunning culture — a semiannual charity marathon originally organized by the Speed Demos Archive and SpeedRunsLive communities.

**Timeline and growth:**

| Event | Year Started | Charity | Cumulative Impact |
|-------|-------------|---------|-------------------|
| Classic Games Done Quick | 2010 | CARE | $10,000 raised in 3 days |
| Awesome Games Done Quick (AGDQ) | 2011 | Prevent Cancer Foundation | $50,000 first event |
| Summer Games Done Quick (SGDQ) | 2011 | Doctors Without Borders / MSF | — |
| Combined total (through 2025) | — | Multiple | **$50M+ raised for charity** |

GDQ events grew from basement gatherings with a few hundred viewers to hotel ballrooms with over 100,000 concurrent Twitch viewers. The format — live speedruns with commentary explaining techniques — serves as both entertainment and education, introducing casual viewers to the depth of speedrunning.

**Cultural significance:** GDQ provides an inclusive space, notably welcoming LGBTQ+ and women participants in contrast to the broader gaming and Twitch streaming cultures. Openly LGBTQIA+ speedrunners have cultivated what researchers describe as "a culture of queer conviviality that fosters meaningful material support for members of their community" ([Smith ScholarWorks, 2020](https://scholarworks.smith.edu/cgi/viewcontent.cgi?article=1381&context=csc_facpubs)).

### 1.3 Community Values and Structure

Speedrunning communities operate through a distinctive set of values:

- **Collaboration over pure competition:** Runners "constantly share strategies, route optimizations, and new glitch discoveries with one another." A world record holder's strats are public knowledge; hiding techniques is culturally frowned upon.
- **Decentralized governance:** Each game has its own community with moderators who define categories, rules, and verification standards on speedrun.com. There is no central authority — legitimacy comes from community consensus.
- **Knowledge accumulation:** Communities maintain extensive documentation: wikis, route documents, technique tutorials, and frame data. This institutional knowledge persists even as individual runners retire.
- **Mental health benefits:** Researchers have found that many speedrunners report improved mental health due to community involvement. The combination of mastery progression, social connection, and structured goals creates a supportive environment.
- **Inclusivity through skill:** The community primarily values demonstrated skill and knowledge contribution, creating a meritocratic culture where identity matters less than runs.

### 1.4 Design Implications

For game developers, understanding speedrun culture means understanding that:

1. Speedrunners are **collaborators, not adversaries** — they extend your game's lifespan.
2. They create **free, high-quality content** (streams, videos, tutorials) that markets your game.
3. They perform **the most rigorous QA testing** your game will ever receive.
4. Their communities become **self-sustaining ecosystems** that outlast your marketing budget.

---

## 2. Intentional vs. Emergent Skips

### 2.1 Definitions

**Sequence breaking** is the act of performing actions or obtaining items out of the intended linear order, or skipping "required" actions entirely. This is the core mechanic around which most speedrun categories revolve.

Two distinct types exist:

**Intentional (Developer-Intended) Sequence Breaks:**
- Hidden alternative paths that reward skilled or observant players.
- Designed flexibility in progression order.
- Breakable walls, hidden passages, or environmental shortcuts placed deliberately.
- The developer tested for these and ensured they don't break the game.

**Emergent (Unintended) Sequence Breaks:**
- Exploit physics, collision, or logic bugs the developer never anticipated.
- Players discover interactions between systems that create new possibilities.
- Out-of-bounds movement, clipping through walls, wrong-warping.
- Often the foundation of the most dramatic time saves.

### 2.2 The Spectrum in Practice

The distinction between intentional and emergent is not binary — it exists on a spectrum:

| Category | Example | Developer Stance |
|----------|---------|-----------------|
| **Fully Intended** | Super Metroid wall-jumping to early items | Designed and tested |
| **Anticipated** | Hollow Knight hidden paths bypassing abilities | Team Cherry placed these deliberately |
| **Tolerated** | Celeste demodash through narrow gaps | Discovered by community, later officially integrated |
| **Unpatched** | Dark Souls wrong-warps | Known but left in because they don't affect casual play |
| **Patched** | Various game-breaking crashes | Removed because they ruined the casual experience |

### 2.3 The Metroid Legacy

The Metroid series is the canonical example of sequence breaking evolution:

- **Super Metroid (1994):** Early sequence breaks were unintended but became legendary. Wall-jumping and mockball techniques let players skip major items. Nintendo's response: leave them in.
- **Metroid Fusion (2002):** Extremely linear design with minimal sequence break potential — widely considered a step backward for speedrunning.
- **Metroid Zero Mission (2004):** Began incorporating "developer-intended" sequence breaks — hidden alternative paths that rewarded skilled players.
- **Metroid Dread (2021):** MercurySteam explicitly designed sequence breaks as features, with hidden paths and intentional skips that reward players for breaking the intended order. Sequence breaks were "no longer bugs or accidents, but dividends for player ingenuity."

### 2.4 Developer Response Philosophy

The prevailing wisdom from experienced developers:

> "Only fix [a bug] if it interferes with non-speedrunning play." — Consensus view from GDC developer interviews ([Game Developer, 2016](https://www.gamedeveloper.com/business/6-ways-to-make-your-game-more-appealing-to-speedrunners))

Derek Yu (Spelunky) exemplified this by transforming an exploit into a feature — changing a Moai head sprite "to make it look like it was actually broken" rather than fixing the underlying behavior.

**Design recommendation:** Use individual boolean flags for each pickup and plot event rather than a single state counter. This prevents softlocks when players reach areas out of order. If using state counters, ensure plot progression accepts lower-than-expected values and updates independently ([SDA Knowledge Base](https://kb.speeddemosarchive.com/Making_your_game_speedrunner-friendly)).

### 2.5 Designing for Both

The best approach is layered:

1. **Hard gates** for critical story progression (player must have item X to trigger ending).
2. **Soft gates** for optional progression (difficult jumps or enemies that can be overcome with skill instead of abilities).
3. **Hidden paths** that reward exploration with shortcuts.
4. **Robust state tracking** that doesn't break when players arrive somewhere "early."

---

## 3. Timer Integration

### 3.1 External Timers: LiveSplit

**LiveSplit** is the de facto standard timer for speedrunning, used by the vast majority of PC speedrunners. It is open-source, highly customizable, and integrates with speedrun.com.

**Core features:**
- **Splits:** Named segments (usually per-level or per-boss) that track individual section times.
- **Comparison modes:** Compare current run against personal best, sum of best segments, world record, or any saved run.
- **Game Time vs. Real Time:** LiveSplit can display both simultaneously.
- **Speedrun.com integration:** Browse leaderboards, download splits, submit runs directly.

**Autosplitters:** LiveSplit can automatically read game memory to:
- Start the timer when gameplay begins.
- Split at predefined events (boss kills, level transitions).
- Detect loading screens and pause the timer (loadless timing).
- Read and display in-game time (IGT).

Autosplitters are implemented as ASL (Auto Splitter Language) scripts or WebAssembly modules. The autosplitter repository on GitHub contains scripts for thousands of games. Each script defines:

```
State Descriptor → what memory addresses to read
start { }       → when to start the timer
split { }       → when to advance to next segment
isLoading { }   → when to pause (for loadless timing)
gameTime { }    → current game time value
reset { }       → when to reset the timer
```

### 3.2 In-Game Timers: Design Requirements

An in-game timer is one of the simplest and highest-impact features a developer can add for speedrunners.

**Display and access:**
- Make the timer constantly visible during gameplay, or display prominently on ending/results screens.
- Show final time on the save file selection screen after completion.
- Ensure the timer value is at a **fixed, known memory address** so autosplitter software can read it programmatically.

**What to count:**
- Count frames of **active gameplay only** — exclude loading screens, cutscenes, credits, and pause time.
- In menu-heavy games (RPGs), exclude menu time. In menu-driven games (strategy), include it.
- Pause the timer during cutscenes and loading to prevent penalizing players for watching story content or having slower hardware.

**Critical implementation rules:**
- Timer must **count forward only** — never lose fractions on save/reload or pause/unpause cycles.
- Don't delay timer restart after unpausing.
- Don't penalize high scores with long countdown animations that eat real time.
- Provide **separate in-game timer and real-time options** if possible.
- Mark loading states at fixed memory addresses for automatic load time removal.

**Common mistakes to avoid:**
- Only showing the timer during gameplay without a results screen display.
- Timer counting backward (countdown format).
- Losing precision on save/reload cycles (rounding errors compound).
- Delaying timer start after unpause.
- Timer that includes loading time, penalizing players with slower hardware.

### 3.3 Loadless Timing

One of the most important timer features for competitive fairness is **loadless timing** — pausing the clock during loading screens so that hardware differences don't affect competitive rankings.

**Implementation approaches:**
1. **Engine-level:** Set a boolean flag in a known memory location when loading. LiveSplit autosplitters read this flag.
2. **Frame-counting:** Count only frames where gameplay input is processed.
3. **Event-based:** Start counting when control returns to the player, stop when control is taken away.

**Why it matters:** A player with an NVMe SSD should not have a 30-second advantage over a player with an HDD in a game with frequent loading screens. Loadless timing levels the playing field.

### 3.4 Timing Methodology for Developers

The SDA Knowledge Base recommends exposing these variables at fixed memory addresses for autosplitter compatibility:

- **Loading status** (boolean) — is the game currently loading?
- **Current level/area number** — for automatic splitting on area transitions.
- **Boss defeat count** — common split points.
- **Game state** (menu, gameplay, cutscene, loading) — for precise timer control.

Group these into a single fixed-size structure for easy memory scanning.

---

## 4. Leaderboard Systems

### 4.1 Speedrun.com Architecture

Speedrun.com is the primary leaderboard platform, with a REST API that exposes game, category, and run data.

**Data model:**
- **Games** — top-level entity with metadata, rules, and moderators.
- **Categories** — per-game or per-level rulesets (e.g., "Any%", "100%").
- **Variables** — moderator-defined filters that can subdivide categories into sub-categories or add columns.
- **Runs** — individual submissions with time, video proof, player, and platform data.
- **Leaderboards** — automatically aggregated views of non-obsolete runs, sorted by time, grouped by moderator-defined rules.

**API endpoints:**
```
GET /leaderboards/{game}/category/{category}
GET /leaderboards/{game}/level/{level}/{category}
GET /leaderboards/{game}/level/{level}/{category}?var-{id}={value}  (subcategory filter)
```

**Verification:** Runs are submitted with video proof and reviewed by community moderators. Moderators can reject runs for rule violations, suspicious timing, or insufficient evidence.

### 4.2 In-Game Leaderboard Design

For developers building their own leaderboard systems:

**Essential features:**
- **Multiple category support** — at minimum, any% and 100%.
- **Platform separation** — PC, console, and platform-specific leaderboards.
- **Sub-category variables** — difficulty, character, version, etc.
- **Timestamp and version tracking** — when was the run submitted? On which game version?
- **Replay/video attachment** — proof of run validity.
- **Anti-cheat** — server-side validation, checksum verification, replay verification.

**Quality of life:**
- **Personal best tracking** across categories.
- **Delta display** — show time difference from personal best and from top times.
- **Segment comparison** — per-level or per-split breakdowns.
- **Historical tracking** — how has the world record progressed over time?
- **Filter and sort** — by platform, date, region, version.

### 4.3 Leaderboard Considerations

**Version management:** Speedrun communities often maintain separate leaderboards for different game versions because patches can add or remove exploits. Developers should either:
- Maintain access to old game versions (via separate downloads or in-game version selection).
- Clearly communicate patch changes that affect speedrun viability.
- Consult the speedrun community before patching known exploits.

**Cross-platform fairness:** Loading times vary dramatically across platforms. Either implement loadless timing or maintain separate platform leaderboards.

**Community ownership:** The most successful approach is to let the speedrun community define their own categories and rules (via speedrun.com moderation), while providing the technical infrastructure (timers, leaderboards, replay systems) that supports their self-governance.

---

## 5. Replay and Ghost Systems

### 5.1 Ghost Racing

Ghost systems record a player's inputs and replay them as a transparent "ghost" character, allowing players to race against their own previous attempts or against other players' recordings. This is standard in racing games (Mario Kart, Trackmania) and increasingly common in platformers.

**Design requirements:**
- **Deterministic physics:** Identical inputs from identical states must produce identical outcomes. This is the fundamental prerequisite — without determinism, replays desync.
- **State recording:** Record full game state plus input per frame.
- **Playback fidelity:** Ghosts must be visually distinguishable from the player but not distracting.
- **Downloadable ghosts:** Allow players to download and race against world record holders' ghosts.

### 5.2 Replay Systems

**Implementation (per SDA Knowledge Base):**
- Zero all memory before use — don't carry data between levels or from previous program instances.
- Handle "subpixel carryover" by clearing position/velocity fractional components at warps and when velocity reaches zero.
- Make recordings manually saveable and shareable.
- Ensure online features have an explicit offline mode that doesn't affect core gameplay.

### 5.3 TAS (Tool-Assisted Speedrun) Support

Tool-Assisted Speedruns use emulator features (save states, frame advance, slow motion) to create theoretically optimal runs. While not competitive with RTA (Real-Time Attack) runs, TAS runs serve critical functions:

- **Route discovery:** TAS runners find optimal paths that human runners then attempt.
- **Technique validation:** Frame-perfect inputs prove what's theoretically possible.
- **Entertainment:** TAS runs showcase impossible-looking play that generates community interest.
- **Game analysis:** TAS tools help map game mechanics at the frame level.

**Developer support for TAS:**
- Provide debug menus with slow motion, frame advance, and state rewind.
- Expose position, velocity, and hitbox data for analysis.
- Support save states at arbitrary points.
- These features can be locked behind debug modes invisible to casual players.

### 5.4 Notable Implementations

- **Trackmania:** The gold standard for ghost racing — every run is automatically recorded, ghosts are shareable, and the entire competitive ecosystem revolves around racing ghosts.
- **Neon White:** Built-in ghost system with automatic best-time tracking and downloadable friend ghosts. Leaderboards integrated directly into level select.
- **Celeste:** Provides a debug mode with position display, hitbox visualization, and frame advance for community tool development.
- **Spelunky 2:** Daily challenge seeds with shared leaderboards — everyone plays the same generated level, creating natural competition.

---

## 6. Speedrun Categories

### 6.1 Standard Categories

| Category | Definition | Design Implications |
|----------|-----------|-------------------|
| **Any%** | Complete the game as fast as possible with no additional requirements | Must define what "complete" means (credits roll? final boss? specific trigger?) |
| **100%** | Complete all content as defined by the community | Requires clear, trackable completion metrics |
| **Glitchless** | Complete without exploiting bugs or unintended behavior | Requires community consensus on what constitutes a "glitch" |
| **Low%** | Complete with minimum items/upgrades collected | Requires games with optional permanent upgrades |
| **Any% No Major Glitches (NMG)** | Fast completion without game-breaking exploits | Middle ground between any% and glitchless |
| **New Game+** | Speed completion using a save with carried-over items/abilities | Requires NG+ feature and consistent starting state |

### 6.2 Category Design Considerations

**Any%:** The most popular category for most games. "Getting to the end as fast as possible with no qualifier." Design implications:
- Define a clear, unambiguous end state.
- Accept that players will skip everything skippable.
- The entertainment value comes from *how* they skip things.

**100%:** Requires the developer to define what "complete" means. Best practices from the SDA Knowledge Base:
- Implement in-game completion tracking displayed at the end, on results screens, or on save selection.
- Use explicit format like "55/80" rather than percentage if not exactly 100 items.
- Base the definition on one consistent axis — major section completion OR optional challenge completion, not both mixed.
- Include special rewards for full completion within the definition itself.
- Avoid completion tied to scattered minor challenges without design intention.

**Glitchless:** Formally, "a finesse run, as the use of glitches is prohibited in these rulesets, making routing underlie more consistent structures." ([Automating Speedrun Routing, arXiv:2106.01182](https://arxiv.org/pdf/2106.01182)) This category creates the most accessible viewer experience because the game looks "normal."

**Low%:** Only applicable to games with permanent collectible upgrades. Design support:
- Add sequence flexibility: multiple routes to goals.
- Use soft barriers (difficult jumps/enemies) instead of hard gates.
- Enable overcoming early gates with late-game alternatives.
- Avoid accidental barriers (ammo requirements, damage gates for endurance fights).
- Track and display upgrade count separately from other completion metrics.

### 6.3 Individual Level (IL) Timing

Many games support per-level speedruns in addition to full-game runs.

**Best practices:**
- Make each level startable from a consistent initial state via a dedicated IL mode.
- Reset to basic/default equipment; for games with temporary upgrades, start with none.
- Support the fastest possible reset cycle within a single level.
- Disable or seed randomness in IL mode — players shouldn't reset for RNG.
- Use game-world timer perspective (pause stops timer) rather than player perspective.

### 6.4 Categories Can Combine

Categories are modular. A game might have:
- Any%
- Any% Glitchless
- 100%
- 100% Glitchless
- Low%
- Any% NG+
- Individual Level (per level)

The more categories your game naturally supports, the more diverse competitive communities can form around it. Each category attracts different player types and skill profiles.

---

## 7. Routing and Optimization Design

### 7.1 What Is Routing?

Routing is "the act of developing an optimal sequence of actions and stages in a video game" for speedrunning purposes. It involves:
- Mapping all possible paths through the game.
- Identifying which items, abilities, or triggers are truly required.
- Calculating time costs for each segment.
- Finding the optimal ordering that minimizes total time.

Formally, routing can be modeled as forming a **dependency graph** for a given game, then optimizing for maximum time save through the graph ([arXiv:2106.01182](https://arxiv.org/pdf/2106.01182)).

### 7.2 What Makes Good Routing Depth

Games with rich routing depth share these properties:

1. **Multiple simultaneous objectives** creating interdependent choices — "players have freedom to choose to pursue many different goals that each have an effect on completing other goals" ([CritPoints](https://critpoints.net/2020/09/16/designing-for-speedrunners/)).
2. **Dynamic route opening/closing** based on player progression — new paths become available as abilities are gained.
3. **Varied paths across the map** at any given time — not a single linear corridor.
4. **Out-of-the-way teleporters** rather than central hubs connecting everything — forces route optimization.
5. **Resource management tradeoffs** — spending time to get an item that saves more time later.

### 7.3 Non-Linear Progression

The Metroidvania genre exemplifies strong routing design because:
- Multiple valid boss orderings exist.
- Abilities gate some areas but not all.
- Backtracking can be optimized through route planning.
- Sequence breaks create branching dependency graphs.

**Linear games** can still support interesting routing through:
- Optional collectibles that provide combat advantages.
- Multiple paths through individual levels.
- Risk/reward tradeoffs (dangerous shortcut vs. safe detour).
- Movement tech that creates shortcuts in otherwise linear corridors.

### 7.4 RNG and Routing

Randomness interacts with routing in complex ways:

**Good randomness (raises skill ceiling):**
- Reaction-based challenges where random elements test adaptation.
- Manageable variance that rewards flexible play.

**Bad randomness (lowers competitive integrity):**
- Large time variance from uncontrollable RNG (item drops, spawn patterns).
- "Reset for RNG" — runners restart the game until they get favorable random outcomes.

**Design solutions:**
- Provide player-controllable influence mechanisms for random outcomes.
- Implement seeded run modes letting players select or freeze specific seeds.
- Maintain separate seeded and non-seeded leaderboards.
- Ensure all random animation/event variants have identical duration.
- Use randomness to prevent memorization (codes, surprise events) by drawing from large pools.

---

## 8. Movement Tech That Enables Speedrunning

### 8.1 Bunny Hopping

**Origin:** Discovered around 1997-1998 in Quake as an adaptation of zig-zagging. Being airborne did not cause speed loss, and additional jumps could increase speed toward the engine limit. The first documented speedrun using bunny hopping was "Quake done Quick Lite" in September 1998.

**Mechanics:** The technique requires strafing with A/D keys while turning the mouse in the corresponding direction — "if you strafe right, you turn your mouse right." Players must avoid holding forward (W). Speed accumulates with each jump until reaching engine limits.

**Engine variations:**

| Engine | Behavior | Speed Characteristics |
|--------|----------|----------------------|
| **id Tech 2 (Quake)** | Air strafing + jumping | Speed builds indefinitely toward engine cap |
| **GoldSrc (Half-Life)** | Similar to Quake | 2000 ups (original), capped at 544 ups (Steam versions) |
| **Source 2004 (HL2)** | No air strafing speed gain; only continuous jumping | Forward key (W) adds velocity per jump |
| **Source 2011 (Portal 2)** | GoldSrc-like but loses air turning above ~300 ups | Distinct strafe timing required |

**Circle jumping:** A related technique enabling pre-jump acceleration — "480+ ups in only one jump, compared to 352 ups, the speed of a normal jump" through combining forward movement, strafing, and precisely-timed mouse turns.

**Developer response:** John Carmack noted that bunny hopping goes against the intended action-hero fantasy — characters "expected to be similar to action heroes such as Arnold Schwarzenegger or Sigourney Weaver" shouldn't hop like rabbits. Despite this, id Software kept the mechanic in later titles because it made the game more fun.

### 8.2 Strafe Jumping

**Origin:** Quake III Arena and its engine descendants.

**Mechanics:** Combines forward movement with alternating left-right strafes timed to jumps, building speed through the same air acceleration physics that enable bunny hopping. Unlike bunny hopping, strafe jumping uses a specific rhythmic pattern of direction changes.

**Impact:** Became the defining competitive movement skill in Quake III and derivatives (CPMA, Warsow, Diabotical). The skill ceiling is essentially infinite — better strafe jumping always yields more speed.

### 8.3 Wave Dashing

**Super Smash Bros. Melee (2001):** The most famous wavedash. Players air-dodge diagonally into the ground, causing a slide. Originally unintended — Masahiro Sakurai's team did not anticipate the interaction between air-dodge physics and ground friction. Became the defining advanced technique of competitive Melee.

**Celeste (2018):** A deliberately designed mechanic — "a variation of the hyperdash in which the down-diagonal dash is started midair rather than on the ground." Provides the same speed and height as a hyperdash but requires less ground space. Part of Celeste's intentional skill gradient.

### 8.4 Celeste's Movement Tech Hierarchy

Celeste deserves special attention because its movement tech spans a carefully designed difficulty gradient:

| Tier | Technique | Speed (ups) | Difficulty |
|------|-----------|-------------|------------|
| **Foundational** | Coyote jump (5-frame ledge buffer) | — | Beginner |
| **Foundational** | Input buffering (5-frame window) | — | Beginner |
| **Foundational** | Corner correction (4-pixel push) | — | Automatic |
| **Core** | Bunnyhop (frame-perfect ground jump) | Preserves current | Beginner |
| **Core** | Superdash (horizontal ground dash + jump) | 260 | Intermediate |
| **Core** | Hyperdash (diagonal-down dash + jump) | 325 | Intermediate |
| **Core** | Wavedash (mid-air diagonal-down dash + jump) | 325 | Intermediate |
| **Advanced** | Wallbounce (up-dash + wall jump) | 170h + 160v | Intermediate |
| **Advanced** | Ultradash (diagonal-down at high speed) | 1.2x current | Advanced |
| **Advanced** | Demodash (4-frame crouch dash through gaps) | — | Advanced |
| **Expert** | Cornerboost (climbjump with momentum refund) | Variable | Advanced |
| **Expert** | Neutral jump + wallboost (stamina-free climbing) | — | Advanced |
| **TAS-only** | Roboboost, spinner stunning | Extreme | Frame-perfect |

This gradient means casual players use coyote time and input buffering without knowing it, intermediate players learn superdashes and hyperdashes, and top runners chain ultras and demodashes. The same movement system serves all skill levels — the hallmark of well-designed movement tech.

### 8.5 Damage Boosting

A universal speedrun technique across genres: intentionally taking damage to gain invincibility frames, which can be used to pass through obstacles or enemies. Classic examples:
- **Castlevania:** Knockback from damage sends the player backward, which can be exploited to cross gaps or bypass sections.
- **Mega Man:** Invincibility frames allow passing through boss patterns.
- **Dark Souls:** Fall damage taken intentionally to skip intended paths.

**Design implication:** If your game has invincibility frames after damage, speedrunners will find ways to exploit them. This is generally desirable — it rewards risk-taking and health management.

### 8.6 Rocket Jumping / Explosion Boosting

**Origin:** Quake (1996) — players aim explosives at their feet and fire while jumping, sacrificing health for massive vertical/horizontal velocity.

**Evolution:**
- **Team Fortress 2:** Soldier and Demoman classes are built around rocket/sticky jumping as core mechanics.
- **Halo:** Grenade jumping became a standard speedrun technique.
- **Portal:** Fling mechanics are the intended version of this concept — gain velocity from one portal, redirect it through another.

**Design lesson:** When physics systems allow self-damage and knockback, movement exploits emerge naturally. Developers can either fight this or embrace it.

---

## 9. Games That Thrived From Speedrunning

### 9.1 Celeste (2018)

**Developer:** Extremely OK Games (Maddy Thorson, Noel Berry)
**Speedrun community:** 12,000+ runners on speedrun.com

**Why it thrived:**
- **Sound designer Kevin Regamey is a speedrunner himself**, directly influencing design decisions.
- **Built-in timer** included because developers "anticipated and hoped speedrunners would use it."
- **Developer-community collaboration:** Maddy Thorson described their philosophy: "We try to use a light touch for these kinds of changes... Our goal isn't to make the game faster or slower for speedrunners per se but more fun for them, since speedrunning was always a mode of play that we considered as a part of the game's design."
- **Canonized community discoveries:** The demodash was discovered by community member DemoJameson and required frame-perfect timing (4 frames / 0.066 seconds). Previously needed external software (Joy2Key) to bind to a single button. The developers officially integrated it into the game.
- **Beta branch feedback:** The community tests patches before release, preventing unintended disruption to speedrun routes.
- **Ironic honesty:** Developers frequently cannot execute the advanced techniques they implement. Thorson revealed they "modify game code to test discovered tricks they cannot perform consistently themselves."

**Key design lesson:** "Usually we just try to remove unnecessary friction." — Maddy Thorson. Don't fight speedrunners; remove barriers to their enjoyment.

### 9.2 Hollow Knight (2017)

**Developer:** Team Cherry
**Speedrun community:** 5,000+ runners on speedrun.com

**Why it thrived:**
- **Intentional sequence breaks:** Team Cherry "purposely designed a number of sequence breaks to get into areas without the intended abilities with the use of hidden paths, breakable walls/floors, or certain world events."
- **Non-linear Metroidvania design:** Multiple valid boss orderings and ability acquisition paths create deep routing.
- **Bench (save point) system:** Strategically placed benches create natural segment boundaries.
- **Movement depth:** Pogo bouncing (downward nail strike), crystal dash, shade skip, and other techniques create a rich movement vocabulary.

**Contrast with Celeste:** Team Cherry "intentionally patches out skips/tech/glitches that wouldn't affect the casual experience, only the speedrunning one." This more conservative approach still supports a thriving community because the base game design is inherently non-linear.

### 9.3 Super Metroid (1994)

**Developer:** Nintendo R&D1
**Speedrun community:** One of the longest-running speedrun scenes, active for 30+ years.

**Why it thrived:**
- **Accidental masterpiece:** Wall jumping, mockball, and shinespark storage were either unintended or underestimated in their implications. Players discovered they could reach areas far earlier than intended.
- **Non-linear design:** The game's world is interconnected enough that creative players found routes the developers never imagined.
- **Physics depth:** Samus's momentum and physics create emergent movement possibilities.
- **Cultural legacy:** Super Metroid essentially defined the concept of sequence breaking in gaming. It demonstrated that "broken" games can be more beloved, not less.

**Design lesson:** Super Metroid proves that you don't need to design for speedrunning explicitly — you need to design systems with enough depth that speedrunning emerges naturally.

### 9.4 Portal (2007) / Portal 2 (2011)

**Developer:** Valve
**Speedrun community:** Thousands of runners across both games.

**Why it thrived:**
- **Physics-based movement:** Portal flings (conservation of momentum through portals) create a natural speed tech vocabulary.
- **Bunny hopping:** Source engine bunny hopping combined with portal placement creates complex optimization.
- **Short base game:** Portal's ~2-hour casual playtime makes it accessible for new speedrunners.
- **Out-of-bounds potential:** Portal placement on unexpected surfaces creates dramatic sequence breaks.
- **Community tools:** Source engine's console commands and demo recording support TAS and practice.

### 9.5 Other Notable Examples

- **Super Mario 64:** The most iconic speedrun game. 120-star and 16-star categories drove decades of competition. BLJ (Backwards Long Jump) is one of the most famous exploits in gaming.
- **The Legend of Zelda: Ocarina of Time:** Wrong-warping and sequence breaks created one of the deepest any% routes in gaming history, with the run shrinking from hours to under 4 minutes.
- **Dark Souls series:** Wrong-warps, fall damage skips, and boss kill order optimization. The souls-like genre's inherent difficulty makes speedruns compelling to watch.
- **Doom (1993/2016/Eternal):** From the original's strafe running to Eternal's meathook swings, every Doom game has a speedrun community.
- **Spelunky / Spelunky 2:** Roguelike design with daily seeds creates natural speedrun competition.
- **Hades:** Built-in timer, heat system (difficulty modifiers), and speed-focused gameplay. Supergiant explicitly supported the speedrun community.

---

## 10. Designing Levels That Reward Mastery

### 10.1 The Horseshoe Principle

The fundamental level design structure that enables speedrun optimization is the **horseshoe layout** — where the start and end of a path are physically close but separated by walls or terrain, forcing the player through a longer route.

> "Make 'horseshoe' level layouts throughout, leaving it up to speedrunners to find ways to connect the ends." — Celia Wagar ([CritPoints](https://critpoints.net/2020/09/16/designing-for-speedrunners/))

This works because:
- Players can **see their destination** early, creating a clear goal and a sense of "if only I could get over there directly."
- It creates **natural shortcut opportunities** — if players master advanced techniques, they can cut across the horseshoe.
- John Romero documented this principle in Doom level design — give players sight of areas they'll visit in the future.
- It appears naturally in well-designed levels regardless of speedrunning intent.

### 10.2 Multiple Valid Paths

Levels that reward mastery offer **multiple valid routes at different skill levels:**

| Skill Level | Path Type | Example |
|------------|-----------|---------|
| **Beginner** | Intended route, full length | Walk through all rooms in order |
| **Intermediate** | Known shortcuts, minor skips | Use a wall jump to skip a puzzle |
| **Advanced** | Sequence breaks, major skips | Chain movement tech to bypass entire sections |
| **Expert** | Out-of-bounds, frame-perfect tricks | Clip through geometry or execute TAS-adjacent techniques |

Each path should feel rewarding at its skill level. The beginner path should still be fun; the expert path should feel like a creative achievement.

### 10.3 Sight Lines and Foreshadowing

- Let players see areas they'll reach later from early in the level.
- Show the "end" of the horseshoe from the "start" — this invites players to think about shortcuts.
- Place collectibles or rewards in visible-but-not-immediately-accessible locations.
- Use environmental storytelling to suggest alternative paths.

### 10.4 Difficulty as a Gate, Not a Wall

**Soft gates** vs. **hard gates:**
- **Hard gate:** You literally cannot proceed without item X. Use sparingly for critical progression.
- **Soft gate:** You can proceed, but it's extremely difficult without item X. This is the sweet spot — it creates the "low%" and "minimum items" categories that add depth.

Examples:
- A gap that's trivial with double jump but possible with frame-perfect single jump timing.
- An enemy that's a pushover with the fire sword but beatable (with difficulty) using the starter weapon.
- A door that requires a key... unless you can clip through the wall next to it.

### 10.5 Reset Cycle Design

The single most important quality-of-life feature for speedrunners is **fast reset cycles:**

- Enable quick restart that drops players directly into gameplay — no mandatory menus, logos, or cutscenes.
- Implement reset input as a multi-key sequence (e.g., pause + button) to prevent accidental resets.
- Support practice of individual sections via level select.
- Loading screens in the reset cycle are the biggest friction point. Minimize them.

> "If players reset to the menu rather than face an obstacle, it signals a significant flaw worth addressing." — David D'Angelo, Shovel Knight ([Game Developer, 2016](https://www.gamedeveloper.com/business/6-ways-to-make-your-game-more-appealing-to-speedrunners))

### 10.6 Cutscene and Dialog Handling

- Make **all cutscenes skippable** via single keypress.
- For longer cutscenes where accidental skips are a concern, require key sequences.
- Support viewing cutscenes only on first playthrough by tracking watched status.
- **Pause the timer during cutscenes** to prevent penalizing players who watch them.
- Ensure skipping cutscenes produces identical game state results to watching them.
- Text boxes should show full text instantly and allow single-keypress dismissal.

### 10.7 Intrinsic vs. Extrinsic Mastery Rewards

**Intrinsic rewards** (self-motivated mastery):
- Faster completion time is its own reward.
- Movement tech that feels satisfying to execute.
- The "click" moment when a route comes together.
- Community recognition and leaderboard placement.

**Extrinsic rewards** (developer-provided):
- In-game achievements for time-based completion (e.g., "Beat the game in under 2 hours").
- Cosmetic unlocks for speedrun milestones.
- Developer-acknowledged records (in-game leaderboards).
- Time-gated content reveals (e.g., Resident Evil's bonus weapons for fast completion).

The best design uses extrinsic rewards to **invite** players into speedrunning, then lets intrinsic motivation sustain them.

---

## 11. New Game+ as Speedrun Feature

### 11.1 Definition and Purpose

New Game Plus (NG+) allows players to restart the game while carrying over certain progress — skills, equipment, upgrades, or narrative flags — from a completed save file. For speedrunning, NG+ creates a distinct competitive category with different routing and optimization challenges.

### 11.2 NG+ as Speedrun Category

NG+ speedruns differ fundamentally from fresh-file runs:

| Aspect | Fresh File | NG+ |
|--------|-----------|-----|
| **Starting power** | Default | End-game equipment/abilities |
| **Routing focus** | Acquisition order + skip optimization | Pure execution + boss routing |
| **Barrier type** | Ability gates | Mostly removed by carried-over abilities |
| **Viewer experience** | More dramatic (player is vulnerable) | More spectacle (player is powerful) |
| **Skill type** | Route optimization + tech execution | Combat optimization + movement mastery |

### 11.3 Design Considerations for NG+ Speedruns

**Consistent starting state:** The NG+ must begin from a well-defined, reproducible state. If carry-over varies based on the player's previous file, the category becomes ill-defined. Options:
- Carry over everything (most common).
- Carry over a fixed subset (levels, not stats).
- Provide a "max NG+" option with all items unlocked.

**Scaling difficulty:** Many NG+ modes increase enemy health/damage. This affects speedrun routing — tougher enemies may change which fights to take and which to skip.

**Separate leaderboards:** NG+ runs must have their own leaderboard category, clearly separated from fresh-file runs.

### 11.4 Notable NG+ Speedrun Implementations

- **Dark Souls series:** NG+ and NG+7 are distinct speedrun categories. Carried-over equipment enables different boss strategies and route options. The souls community defines specific rules about what constitutes a "clean" NG+ start.
- **Resident Evil 4:** NG+ unlocks special weapons (Infinite Rocket Launcher, Chicago Typewriter) that create dramatically different speedrun strategies. Completion rewards directly enable speedrun categories.
- **Hades:** The heat system functions as a form of NG+ — increasing difficulty modifiers while maintaining all unlocks. This creates a natural progression from casual play to speedrun competition.
- **Nier: Automata:** NG+ is required to see the full story, making it the natural continuation for completionist speedruns.

### 11.5 NG+ Design Recommendations

1. **Define carry-over explicitly** — document exactly what transfers and what resets.
2. **Provide a consistent starting state** — avoid variance in NG+ starting conditions.
3. **Scale meaningfully** — enemy stat increases should change routing decisions, not just make the same route slower.
4. **Track NG+ cycle** — display which NG+ cycle the player is on for category verification.
5. **Separate timer** — NG+ should have its own timer/leaderboard, not cumulative from the first playthrough.
6. **Consider "max start" option** — a debug/unlockable mode that starts with everything for practice purposes.

---

## 12. Synthesis: Design Principles

### 12.1 The Six Pillars (from Developer Interviews)

Drawing from Bryant Francis's developer interviews ([Game Developer, 2016](https://www.gamedeveloper.com/business/6-ways-to-make-your-game-more-appealing-to-speedrunners)):

1. **Involve speedrunners early** — they climb the skill curve faster than any QA team and find flow interruptions automatically.
2. **Spearhead the community yourself** — Ryan Clark (Crypt of the Necrodancer) made his own speedruns and commentated Early Access tournaments.
3. **Accommodate low-power playthroughs** — test with underpowered builds to identify difficulty spikes.
4. **Festoon your game with arcane knowledge** — bury shortcuts, combinations, and power boosts deep. "A secret can never be hidden so well that someone won't figure it out." — Derek Yu.
5. **Embrace mistakes and turn them into mechanics** — only patch bugs that interfere with regular players.
6. **Add an in-game run-tracking clock** — the simplest high-impact feature.

### 12.2 The SDA Knowledge Base Checklist

The Speed Demos Archive's comprehensive guide ([SDA Knowledge Base](https://kb.speeddemosarchive.com/Making_your_game_speedrunner-friendly)) recommends:

**Must-have:**
- Skippable cutscenes (single keypress).
- In-game timer excluding loads and cutscenes.
- Fixed-step physics (deterministic, frame-rate-independent).
- Fast reset cycle (no mandatory menus/logos).
- Timer value at a known memory address (autosplitter support).

**Should-have:**
- Level select for practice.
- Seeded RNG mode.
- Completion percentage tracking.
- Loading state exposed at fixed memory address.
- Windowed/borderless fullscreen mode (streaming support).
- Customizable controls.

**Nice-to-have:**
- Ghost/replay system.
- Debug tools (slow motion, frame advance, position display).
- Individual level timing mode.
- Multiple resolution and aspect ratio options.
- CPU affinity support for capture software compatibility.

### 12.3 The Anti-Patterns

**What kills speedrun communities:**
- Patching exploits that don't affect casual players.
- Online-only DRM that prevents old version access.
- Unskippable cutscenes and animations.
- RNG-heavy progression with no seeding option.
- Forced tutorials on every new file.
- Timer that includes loading time.
- No way to practice individual segments.
- Mandatory online connectivity that introduces latency variance.

### 12.4 The Core Tension

> "It's more important to build a good game than a good speedgame." — Celia Wagar ([CritPoints](https://critpoints.net/2020/09/16/designing-for-speedrunners/))

Games deliberately designed around speedrunning aesthetics often underperform because they miss what makes speedrunning engaging: **complex optimization puzzles with multiple viable approaches** that emerge from deep, well-designed systems. The best speedrun games were designed to be great games first — the speedrunning emerged from the depth of their systems.

The designer's job is not to create a speedrun game. It is to create a game with:
- Deep, consistent physics and movement systems.
- Non-linear progression where possible.
- Robust state management that handles sequence breaks.
- Technical infrastructure (timers, replays, fast resets) that supports competitive play.
- A community relationship built on respect and collaboration.

The speedrunners will do the rest.

---

## 13. Sources

### Primary Sources (Developer Interviews and Design Articles)
- [6 Ways to Make Your Game More Appealing to Speedrunners — Bryant Francis, Game Developer (2016)](https://www.gamedeveloper.com/business/6-ways-to-make-your-game-more-appealing-to-speedrunners)
- [What Game Designers Can Learn From Speedrunners — Josh Bycer, Game Developer (2016)](https://www.gamedeveloper.com/design/what-game-designers-can-learn-from-speedrunners)
- [Designing for Speedrunners — Celia Wagar, CritPoints (2020)](https://critpoints.net/2020/09/16/designing-for-speedrunners/)
- [How Celeste Found Success in Embracing Speedrunners — VICE (2019)](https://www.vice.com/en/article/how-celeste-found-success-in-embracing-speedrunners-who-broke-the-game/)
- [Lunistice's Developer Built the Game for Speedrunning — Game Rant](https://gamerant.com/lunistice-interview-balance-speedrunning-casual-game-design/)

### Technical References
- [Making Your Game Speedrunner-Friendly — SDA Knowledge Base](https://kb.speeddemosarchive.com/Making_your_game_speedrunner-friendly)
- [LiveSplit GitHub Repository](https://github.com/LiveSplit/LiveSplit)
- [LiveSplit AutoSplitters Repository](https://github.com/LiveSplit/LiveSplit.AutoSplitters)
- [LiveSplit Official Site](http://livesplit.org/)
- [Speedrun.com API — Categories](https://github.com/speedruncomorg/api/blob/master/version1/categories.md)
- [Speedrun.com API — Leaderboards](https://github.com/speedruncomorg/api/blob/master/version1/leaderboards.md)
- [Speedrun.com API — Games](https://github.com/speedruncomorg/api/blob/master/version1/games.md)

### Academic and Research
- [Automating Speedrun Routing: Overview and Vision — arXiv:2106.01182](https://arxiv.org/pdf/2106.01182)
- [A Practiced Practice: Speedrunning Through Space — Game Studies (2014)](https://gamestudies.org/1401/articles/scullyblaker)
- [Saving Speedrunning and Digital Communities — The Strong National Museum of Play (2020)](https://museumofplay.org/blog/2020/07/saving-speedrunning-and-digital-communities)
- [Smith ScholarWorks: Speedrunning Community Research](https://scholarworks.smith.edu/cgi/viewcontent.cgi?article=1381&context=csc_facpubs)

### Community and History
- [Games Done Quick Official Site](https://gamesdonequick.com/)
- [Speedrunning — Wikipedia](https://en.wikipedia.org/wiki/Speedrunning)
- [Sequence Breaking — Wikipedia](https://en.wikipedia.org/wiki/Sequence_breaking)
- [Games Done Quick — Wikipedia](https://en.wikipedia.org/wiki/Games_Done_Quick)
- [The Rise of Speedrunning — Benjamin Parker, Medium](https://medium.com/@bparks918/the-rise-of-speedrunning-gamings-fastest-phenomenon-283da6436fae)
- [The History of Speedrunning — Bleacher Brothers](https://www.bleacherbrothers.com/esports/the-history-of-speedrunning/)
- [The Role of Speedrunning in Shaping Gaming Culture — JoyPlayX](https://www.joyplayx.com/article/the-role-of-speedrunning-in-shaping-gaming-culture)
- [Speedrun.com Leaderboard Editing Guide](https://www.speedrun.com/support/learn/editing-a-leaderboard)

### Movement Tech
- [Bunny Hopping — Quake Wiki](https://quake.fandom.com/wiki/Bunny_Hopping)
- [Bunnyhopping — SourceRuns Wiki](https://wiki.sourceruns.org/Bunnyhopping.html)
- [Celeste Tech Wiki](https://celeste.ink/wiki/Tech)
- [Generic Speedrun Techniques — SDA Knowledge Base](https://kb.speeddemosarchive.com/Generic_techniques)
- [Speedrunning FAQ/Glossary — GitHub](https://gist.github.com/0xabad1dea/0e2ac7119a543547e05cb51ed1aa5601)

### Game-Specific
- [Speedruns and Sequence Breaks in Metroid Dread — BlizzardWatch (2021)](https://blizzardwatch.com/2021/10/20/sequence-breaking-metroid-dread/)
- [Celeste — Speedrun.com](https://www.speedrun.com/celeste)
- [Hollow Knight — Speedrun.com](https://www.speedrun.com/hollowknight)
- [Replayability in Game Design — Blood Moon Interactive](https://www.bloodmooninteractive.com/articles/replayability.html)
- [Sequence Breaking — TV Tropes](https://tvtropes.org/pmwiki/pmwiki.php/Main/SequenceBreaking)

### Conference and Industry
- [GDC Vault — Free Talks](https://gdcvault.com/free)
- [GDC 2025 Schedule](https://schedule.gdconf.com/)
- [Best Design Talks of GDC — Game Developer](https://www.gamedeveloper.com/design/the-best-design-talks-of-gdc)
