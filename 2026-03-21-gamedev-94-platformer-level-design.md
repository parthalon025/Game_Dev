# Platformer Level Design — Deep Research

**Date:** 2026-03-21
**Context:** GameDev-94 project reference — comprehensive platformer level design principles
**Confidence:** High (synthesis of academic research, GDC talks, shipped game analyses, and practitioner guides)
**Cynefin Domain:** Complex (level design is emergent — principles interact nonlinearly with player psychology)

---

## Table of Contents

1. [Obstacle Composition and Spacing](#1-obstacle-composition-and-spacing)
2. [Jump Arc Geometry](#2-jump-arc-geometry)
3. [Difficulty Ramps and S-Curves](#3-difficulty-ramps-and-s-curves)
4. [Checkpoint Placement](#4-checkpoint-placement)
5. [Speedrun-Friendly Design](#5-speedrun-friendly-design)
6. [Teaching Mechanics Through Obstacles](#6-teaching-mechanics-through-obstacles)
7. [Secret and Collectible Placement](#7-secret-and-collectible-placement)
8. [Visual Theming Per World](#8-visual-theming-per-world)
9. [Boss Arena Design](#9-boss-arena-design)
10. [Case Studies: Celeste, Mario, Dead Cells, and More](#10-case-studies)
11. [Precision Platformer Design and Game Feel](#11-precision-platformer-design-and-game-feel)
12. [Sources](#sources)

---

## 1. Obstacle Composition and Spacing

### Fundamental Element Taxonomy

Gillian Smith's academic framework (UC Santa Cruz, 2008) defines five fundamental level components for 2D platformers:

| Component | Definition | Examples |
|-----------|-----------|----------|
| **Platforms** | Surfaces the player stands on or moves across | Ground, floating blocks, moving platforms |
| **Obstacles** | Objects that cause damage or block progress | Spikes, enemies, crushers, saw blades |
| **Movement aids** | Objects that augment player movement | Springs, trampolines, ladders, ziplines |
| **Collectible items** | Optional or required pickups | Coins, gems, keys, health |
| **Triggers** | State-change objects | Switches, doors, checkpoints |

Every obstacle in a platformer exists on a spectrum from **static** (spikes, pits) to **dynamic** (patrolling enemies, timed hazards). The interaction between static and dynamic obstacles is where composition becomes interesting.

### Simple vs. Composite Patterns

**Simple patterns** test a single skill:
- A gap tests jump distance estimation
- A timed spike tests timing judgment
- A patrolling enemy tests spatial awareness

**Composite patterns** layer two or more simple patterns so close together that they require coordinated action the individual patterns would not demand. A timed spike placed at the edge of a gap forces the player to synthesize timing judgment with distance estimation simultaneously. This is the core engine of difficulty escalation — not making individual elements harder, but requiring players to coordinate solutions to multiple problems at once.

Examples of composite patterns:
- Gap + moving platform = timing + spatial judgment
- Enemy + narrow corridor = combat + precise movement
- Disappearing platform + spike ceiling = timing + vertical awareness
- Wall jump section + projectile enemy = movement chain + threat avoidance

### Spacing Principles

**Rhythm-based spacing** is the most critical spacing principle. Smith's framework introduces "rhythm groups" — non-overlapping sets of level components analogous to musical phrases. Each rhythm group has:

1. **Start** — A visual or spatial cue that a challenge is beginning
2. **Middle** — The core challenge sequence
3. **End/Cadence** — A resolution point where rhythm changes

A **cadence** is where the rhythm of the player's movement significantly changes. This can be a safe platform to rest on, a change in obstacle type, or a shift in movement direction. Cadences are critical in difficult levels because long periods of action without rest increase the probability of player error.

**Practical spacing guidelines:**

- **Breathing room:** Place 1-2 character widths of safe ground between composite obstacles. This gives the player a micro-moment to process the next challenge.
- **Consistent gap sizing:** Within a single level, keep similar gaps at similar sizes. Players calibrate their jump timing to the level's vocabulary. Inconsistent gaps break this calibration.
- **Escalation through density, not randomness:** Increase difficulty by placing obstacles closer together or combining more patterns — never by randomly scattering hazards.
- **Enemy spacing:** Space enemies so the player encounters them one at a time initially, then introduce simultaneous threats only after the player has learned each enemy type individually.
- **Vertical spacing:** Platforms stacked vertically should respect the character's jump height. The gap between platforms should be clearable with a standard jump (not requiring max-height input) unless the challenge specifically tests jump height mastery.

### The Interest Curve

Every level should honor the **interest curve** — alternating between peaks of intensity and troughs of rest. The peaks are where composite obstacles live. The troughs are safe zones, collectible rewards, or scenic moments. Without troughs, the level becomes exhausting. Without peaks, it becomes boring.

A common mistake is making levels that are uniformly intense. This doesn't feel challenging — it feels tedious. The contrast between difficulty and relief is what creates the sensation of challenge.

---

## 2. Jump Arc Geometry

### The Parabolic Foundation

The jump is the defining mechanic of every platformer. Physically, a jump follows projectile motion: the character launches with an initial vertical velocity, decelerates under gravity, reaches an apex, then accelerates downward. This produces a **parabolic arc**.

The fundamental equations:

```
y(t) = v₀t + ½gt²          (vertical position over time)
x(t) = vₓt                  (horizontal position over time — constant speed)
H = v₀² / (2g)              (max jump height from initial velocity and gravity)
T = 2v₀ / g                 (total air time for symmetric arc)
```

Where:
- `v₀` = initial vertical velocity (upward)
- `g` = gravitational acceleration (downward)
- `vₓ` = horizontal velocity
- `H` = maximum jump height
- `T` = total time in air

Humans are surprisingly attuned to parabolic motion from real-world experience. When a jump arc deviates significantly from a parabola (e.g., linear ascent or abrupt direction changes), players report that something "feels off" even if they cannot articulate what.

### Asymmetric Jump Physics

Almost no shipped platformer uses a perfectly symmetric parabola. The industry standard is **asymmetric jumps** where fall speed is faster than rise speed. This is achieved by applying a higher gravity multiplier when the character is descending.

```
gravity_up   = base_gravity × 1.0
gravity_down = base_gravity × 2.0 to 3.0   (typical range)
```

Why asymmetric jumps feel better:
- **Faster landing = more control.** Players spend less time floating helplessly and more time on surfaces where they have full control.
- **Snappier feel.** The quick descent creates a sense of weight and responsiveness.
- **Better platform targeting.** The steeper descent arc makes it easier for players to judge where they will land.

Super Mario Bros. pioneered this technique in 1985. Mario's fall speed is approximately 1.5x his rise speed. Celeste, Hollow Knight, and virtually every modern precision platformer uses some variant of this asymmetry.

### Variable Jump Height

Players expect to control jump height by holding or releasing the jump button. The standard implementation:

1. **On button press:** Apply initial vertical velocity upward
2. **While button held:** Apply reduced gravity (or normal gravity)
3. **On button release (while rising):** Immediately increase gravity multiplier (often 3-5x normal) to cut the jump short
4. **Alternative:** Some games suppress gravity entirely while the button is held, creating a more "floaty" feel

The ratio between minimum jump height (tap) and maximum jump height (hold) is a key design parameter. A common ratio is approximately **1:2 to 1:3**. Too small a ratio makes the mechanic feel pointless; too large makes short hops feel imprecise.

### Jump Arc as Level Design Tool

The jump arc defines the **design space** for every platform placement:

- **Horizontal reach** at max height determines the widest gap that can be crossed
- **Max height** determines the tallest single-jump platform
- **Arc width at specific heights** determines platform placement for precision challenges
- **Time in air** determines how long enemies have to threaten the player during jumps

Level designers should map out the character's jump arc as a **reference overlay** and use it to validate every platform gap and height differential in the level. If a gap is wider than the character's maximum horizontal reach at the required height, the level is impossible without additional movement mechanics (double jump, dash, etc.).

### Jump Feel Parameters (Common Values)

| Parameter | Casual Platformer | Precision Platformer | Heavy/Weighty |
|-----------|------------------|---------------------|---------------|
| Max jump height | 3-4 tiles | 3-5 tiles | 2-3 tiles |
| Max horizontal reach | 5-7 tiles | 6-10 tiles | 3-5 tiles |
| Rise time | 0.3-0.5s | 0.2-0.4s | 0.4-0.6s |
| Fall gravity multiplier | 1.5-2.0x | 2.0-3.0x | 1.5-2.5x |
| Air control | High | Medium-High | Low-Medium |

---

## 3. Difficulty Ramps and S-Curves

### Difficulty Curve Types

Game difficulty curves describe how challenge scales across the play experience. The primary models:

**1. Linear Ramp**
Difficulty increases at a constant rate. Simple to implement but often feels either too easy early or too hard late. Most players experience an S-shaped learning curve, so a linear difficulty ramp creates a growing gap between difficulty and skill in the middle of the game.

**2. Exponential Curve**
Difficulty accelerates — each level is significantly harder than the last. Works for arcade-style games targeting experienced players but quickly alienates newcomers. Many classic NES platformers used this and were infamous for their "difficulty walls."

**3. Square Root / Logarithmic Curve**
Difficulty rises steeply at first, then plateaus. Good for tutorial-heavy games where early mechanics need to be established quickly, but late-game content can feel stale without additional mechanics to maintain engagement.

**4. S-Curve (Sigmoid)**
The most recommended model. Difficulty starts slowly (establishing fundamentals), accelerates through the middle (mastery phase), then levels off near the end (allowing players to enjoy their mastery). The S-curve mirrors the natural human learning curve.

```
Difficulty
    │          ╭────────
    │         ╱
    │        ╱
    │       ╱
    │      ╱
    │─────╯
    └──────────────────── Progress
      Intro  Ramp  Mastery
```

**5. Sawtooth / Wave Pattern**
Difficulty oscillates — each world or chapter starts easier and ramps up to a peak (usually a boss), then resets partially at the start of the next world. This is the **Super Mario model** and is extremely effective because it:
- Provides regular relief after difficulty spikes
- Introduces new mechanics at lower difficulty before ramping
- Creates a sense of accomplishment at each peak
- Prevents fatigue from monotonic increase

### Designing the Ramp

**Mechanics as difficulty levers.** The most effective way to increase difficulty is not to make existing obstacles harder, but to introduce new mechanics that layer onto existing skills. Each Mario game gives the player access to all movement tech from the start but formally introduces it as a requirement for progress gradually — the level design doesn't always get harder in a "raising the number" sense; it requires more of the character's abilities at any given time.

**The 4-beat introduction pattern:**
1. **Safe introduction** — New mechanic in a zero-risk environment
2. **First challenge** — Simple application with low penalty for failure
3. **Combination** — New mechanic combined with a previously mastered mechanic
4. **Mastery test** — New mechanic under time pressure, in a composite pattern, or with high penalty

**Micro-ramps within levels.** Even within a single level, difficulty should ramp. The opening section should be the easiest, with the hardest section typically occurring at 70-80% through the level (not at the very end — the final section should be a climactic but slightly more controlled experience).

### Common Pitfalls

- **Difficulty walls:** Sudden spikes that gate progress. If a difficulty wall is necessary (e.g., a boss), it should be preceded by a section that specifically trains the skills needed to overcome it.
- **False difficulty:** Increasing difficulty through unfair means — hidden traps, pixel-perfect jumps without visual cues, or enemies that appear from off-screen. This feels punishing, not challenging.
- **Plateau fatigue:** When difficulty stops increasing, players lose engagement. Even in late-game content, introduce micro-variations to maintain interest.
- **Forgetting the floor:** New mechanics should not make earlier content trivially easy. The baseline difficulty should remain engaging.

### Dynamic Difficulty Adjustment (DDA)

Some modern platformers adjust difficulty based on player performance:
- **Celeste's Assist Mode:** Lets players modify game speed, stamina, number of dashes, and invincibility independently
- **Implicit DDA:** Placing optional harder paths alongside the standard route so skilled players self-select into higher difficulty
- **Death-count adjustments:** Some games subtly reduce difficulty after repeated deaths (e.g., offering power-ups, extending timers, or adding platforms)

---

## 4. Checkpoint Placement

### Core Principles

Checkpoints serve two purposes: **frustration mitigation** (reducing repetition after death) and **pacing structure** (creating natural segments within a level).

**Rule of thumb:** The player should never lose more than 30-60 seconds of progress on death. In precision platformers where deaths are frequent and expected (Celeste, Super Meat Boy), this window shrinks to 5-15 seconds per attempt.

### Placement Strategies

**Before difficulty spikes.** Place a checkpoint immediately before any section that is significantly harder than what preceded it. The player should not have to replay mastered content to attempt the hard section again.

**After mastery demonstrations.** When a player successfully completes a complex sequence, checkpoint immediately after. Replaying a hard section they already proved they can do is pure frustration with no learning value.

**At pacing transitions.** When the level shifts from one type of challenge to another (e.g., platforming to combat, horizontal to vertical), a checkpoint at the boundary lets each section be evaluated independently.

**At narrative beats.** If the level has story moments — NPC dialogue, environmental storytelling, cutscenes — checkpoint after them so the player doesn't have to re-watch on death.

### Spacing Considerations

| Game Style | Checkpoint Frequency | Rationale |
|-----------|---------------------|-----------|
| Casual platformer | Every 20-40 seconds of gameplay | Low frustration tolerance in target audience |
| Standard platformer | Every 45-90 seconds | Balance of challenge and progress retention |
| Precision platformer | Per-screen (Celeste model) | Deaths are expected; replay loops must be tight |
| Roguelike-platformer | Per-run only | Death is the core loop; checkpoints would undermine it |
| Metroidvania | Save rooms + auto-saves at transitions | Exploration focus; checkpoints at decision points |

### Anti-Patterns

- **Checkpoint deserts:** Long stretches with no checkpoints. Even if the section is moderate difficulty, the accumulated progress at risk creates anxiety rather than engagement.
- **Checkpoints before unskippable content:** Placing a checkpoint before a slow dialogue section or a safe walking segment means the player replays boring content on every death.
- **Checkpoints that reset resources:** If a checkpoint restores the player to a weaker state than they died in (less health, fewer power-ups), it creates a negative spiral. Generous checkpoints restore the player to a competent state.
- **Invisible checkpoints:** Players should know they've hit a checkpoint. Visual and audio feedback (a flag, a glow, a sound) reduces anxiety about progress loss.

### The Celeste Model

Celeste treats each screen as a discrete challenge. Death returns the player to the start of the current screen, which is typically 5-15 seconds of gameplay. This creates an incredibly tight **attempt-death-retry loop** that:
- Minimizes frustration (very little progress lost)
- Encourages experimentation (low cost of failure)
- Maintains momentum (players attempt dozens of times per minute on hard screens)
- Supports the game's message that failure is part of growth

This per-screen checkpoint model works because Celeste's levels are designed as sequences of self-contained challenges. It would not work in a game with long, interconnected level sections where segmentation is artificial.

---

## 5. Speedrun-Friendly Design

### Designing for Two Audiences

The best platformers serve both casual players and speedrunners simultaneously. This is not a compromise — it's a design philosophy where the "intended path" is obvious and accessible, while faster/harder paths exist for skilled players who discover them.

### Key Principles

**1. Interesting Movement**
The most important factor for speedrun appeal is whether movement itself is engaging at high skill levels. Games with rich movement systems (Celeste's dash chains, Mario's momentum mechanics, Hollow Knight's pogo jumps) naturally attract speedrunners because optimization involves mastering movement, not just memorizing layouts.

Long empty corridors are the enemy of speedrun design — they have a very low skill ceiling and become pure dead time. Every section of a level should offer something to optimize.

**2. Skill-Expressive Shortcuts**
Design levels so that higher skill allows faster completion without explicitly marking "speedrun paths." Techniques:
- **Sequence skips:** Rooms designed so a skilled player can bypass intended platforming with precise movement (Celeste's levels include skip routes for speedrunners)
- **Momentum conservation:** Allow speed preservation through sections (not resetting velocity on every landing)
- **Risk-reward tradeoffs:** Dangerous shortcuts that save time but increase death risk (tight gaps near hazards, enemy bouncing, skip-jumps)

**3. Determinism**
Speedrunners need **deterministic behavior** — given the same inputs, the game should produce the same outputs. Randomness in enemy behavior, platform timing, or physics undermines speedrun viability because it replaces skill with luck. If randomness is present, it should be in non-critical elements (visual effects, background events) rather than obstacle behavior.

**4. Routing Freedom**
Games where players can choose their path through content are more interesting to speedrun. Metroidvanias are popular speedrun targets because they afford freedom in boss order and route selection. Even in linear platformers, multiple paths through a level create routing decisions.

**5. Timer and Feedback Systems**
Optional speedrun-support features:
- Built-in timers (level completion time, split times)
- Ghost replays (race against your best time)
- Par times (developer-set target times per level)
- Leaderboards (community competition)

### Maintaining Casual Accessibility

Speedrun-friendly design should never compromise the casual experience:
- Shortcuts should be **non-obvious** — skilled players discover them; casual players never notice their absence
- The intended path should be the **most visually guided** route
- Speedrun techniques should emerge from mastery of core mechanics, not from exploiting bugs
- Difficulty of the "fast path" should be genuinely harder than the standard path

---

## 6. Teaching Mechanics Through Obstacles

### The Nintendo School of Silent Tutorials

The gold standard for teaching game mechanics is the approach pioneered by Shigeru Miyamoto and refined by studios like Matt Makes Games (Celeste) and Yacht Club Games (Shovel Knight): **teach through level design, not through text.**

The player should never need to read instructions to understand a mechanic. Instead, the level itself creates situations where:
1. The mechanic is demonstrated or naturally discovered
2. The mechanic is practiced in safety
3. The mechanic is tested under pressure
4. The mechanic is combined with previously learned skills

### The 4-Stage Teaching Pattern

This pattern appears consistently across the most successful platformers:

**Stage 1: Safe Introduction**
Present the new mechanic in an environment where failure is impossible or inconsequential. The player encounters the mechanic and can experiment without punishment.

- *Example (Celeste):* New dash crystal introduced in a room with solid ground beneath — the player can experiment with the dash without falling into a pit.
- *Example (Mario):* First Goomba appears on flat ground with space to react — even if the player fails, they respawn immediately with minimal progress loss.

**Stage 2: First Challenge**
The player now uses the mechanic to overcome a simple obstacle. The challenge is real but the solution is straightforward. The player knows the mechanic exists from Stage 1, so this is a confidence-building application.

- *Example:* A gap that requires the new dash to cross, with no other threats present.

**Stage 3: Escalation**
The mechanic appears in harder contexts — faster timing, smaller windows, or combined with a previously mastered mechanic. The player is synthesizing knowledge.

- *Example:* The dash must be timed to avoid a moving obstacle while crossing a gap.

**Stage 4: Mastery Test**
The mechanic is presented at its most demanding — in a composite pattern with multiple other mechanics, under time pressure, or in a sequence requiring multiple consecutive uses. This is often the section before a checkpoint or the climax of a level.

- *Example:* A chain of dash-wall jump-dash sequences with precision timing.

### The "WTF / A-HA" Moment

Beyond the 4-stage pattern, experienced designers also create "WTF/A-HA" levels — sections where a known mechanic is presented in an unexpected context. The player initially thinks "WTF, that's not how this works" and then realizes "A-HA, I can use it THIS way too." These moments create some of the most memorable experiences in platformers because they reframe the player's understanding.

### Shovel Knight's Teaching Approach

Yacht Club Games formalized a rule: **never ask the player to overcome an obstacle they've never seen before.** Every new enemy type, hazard, and mechanic is introduced in isolation before appearing in combination. The progression is:
1. See the obstacle in a safe context
2. Overcome it alone
3. Overcome it with minor complications
4. Overcome it in full combat/platforming scenarios

This approach extends to the shovel's three core actions (swing, dig, bounce). Each level introduces scenarios that explore new applications of these actions rather than introducing new actions entirely.

### Visual Affordances

Effective mechanic teaching relies on clear visual communication:
- **Consistent visual language:** Things that hurt look dangerous (spikes, fire, red glows). Things that help look inviting (golden, glowing, bouncy).
- **Contrast with environment:** New interactive elements should visually stand out from the background. If everything is brown, the interactive element should be a different color.
- **Animation telegraphing:** Moving hazards should have clear wind-up animations. The player needs time to read the threat before reacting.
- **Negative space guidance:** The shape of empty space around obstacles guides the player's path. A corridor with a spike on the bottom and a gap above clearly communicates "jump here."

---

## 7. Secret and Collectible Placement

### Design Philosophy

Secrets and collectibles serve multiple purposes:
- **Reward exploration** — Encourage players to look beyond the obvious path
- **Extend play time** — Provide optional content for completionists
- **Increase replayability** — Give reasons to return to completed levels
- **Teach environmental awareness** — Train players to read the level more carefully
- **Gate bonus content** — Unlock additional levels, characters, or lore

### Placement Strategies

**1. Off the Critical Path**
Collectibles should reward deviation from the obvious route. Place them:
- Behind the direction of travel (players naturally look forward, so backward placement rewards those who explore)
- Above or below the main platform line
- Down dead-end paths that branch from the main route
- In areas visible but not obviously reachable (creating "how do I get there?" moments)

**2. Risk-Reward Positioning**
Place collectibles near hazards so that obtaining them requires skill:
- Floating over a pit (requires precise jump timing)
- Near enemies (requires combat skill or evasion)
- On moving platforms or timed surfaces
- Behind a challenging optional platforming sequence

**3. Breadcrumb Trails**
Use collectibles (coins, gems) to **guide the player** along the intended path. A line of coins through the air indicates where to jump. A trail of coins leading down a pipe suggests the player should enter. This doubles as teaching (the player learns to follow collectible trails) and reward (collecting them feels good).

**4. Hidden Area Indicators**
Secrets should be findable without a guide, but not obvious:
- **Visual hints:** A slightly different wall texture, a crack in a surface, an out-of-place decoration
- **Environmental logic:** A visible area behind a wall suggests a hidden path exists
- **Mechanical hints:** An enemy placement that seems odd might be protecting a secret
- **Audio cues:** A different sound when passing a certain area
- **Fake walls:** Walls that look solid but can be passed through — these should be hinted at through visual inconsistency

**5. Reward Escalation**
Not all collectibles should be equally hard to find. Create a hierarchy:
- **Easy collectibles (70%):** On the main path or just off it, requiring minimal skill
- **Medium collectibles (20%):** Require exploration or moderate platforming skill
- **Hard collectibles (10%):** Require significant skill, secret knowledge, or revisiting with later abilities

### Celeste's Strawberry System

Celeste's strawberries are entirely optional and explicitly have no gameplay effect (the game tells you this). Their purpose is pure skill expression and completionist satisfaction. Key design decisions:
- Strawberries are visible, so the player knows they exist
- Collecting them often requires harder platforming than the main path
- Some require returning with abilities learned later (winged strawberries)
- They serve as self-selected difficulty — pursuing strawberries is the player choosing a harder experience
- The game does not judge players for skipping them

### Mega Man's Reward Design

The Mega Man series uses boss weapons as the primary collectible/reward system. Each level's theme and boss produce a unique weapon that creates advantages in other levels. The "weakness chain" — where each boss is weak to another boss's weapon — creates a metagame of optimal routing that layers on top of the core platforming.

---

## 8. Visual Theming Per World

### Purpose of World Themes

Visual theming serves three critical functions:
1. **Orientation:** Players instantly know where they are and can navigate mentally
2. **Emotional tone:** Colors, lighting, and art direction set the mood for each world
3. **Mechanical communication:** Theme-specific hazards and obstacles are visually tied to the world's identity

### Establishing a Theme

Before beginning the art pass for a world, define:

| Element | Question | Example (Ice World) |
|---------|----------|-------------------|
| **Climate/Setting** | What is the physical environment? | Frozen caves, glacial surfaces |
| **Color palette** | What are the dominant and accent colors? | Blues, whites, cyan accents |
| **Lighting** | What time of day? What light quality? | Cool blue ambient, crystal reflections |
| **Unique hazards** | What threats are specific to this world? | Slippery ice, falling icicles, frozen enemies |
| **Unique platforms** | What surfaces are world-specific? | Ice platforms (slippery), snow (slow movement) |
| **Audio identity** | What does this world sound like? | Wind, ice cracking, muffled ambience |

### Parallax and Depth

Modern 2D platformers use **parallax scrolling** — multiple background layers moving at different speeds — to create depth. Each world's theme should extend through all parallax layers:

- **Far background:** Establishes setting (mountains, sky, structures)
- **Mid background:** Provides atmospheric elements (clouds, trees, ruins)
- **Near background:** Contains interactive-looking but non-interactive elements (pipes, windows)
- **Gameplay layer:** The platforms, obstacles, and characters
- **Foreground:** Atmospheric overlays (fog, rain, particles)

### Consistency Within, Contrast Between

Each world should have a **consistent internal visual language** — the same types of platforms, similar color temperatures, consistent hazard appearances. But between worlds, the contrast should be stark. A common world progression:

1. **Green/Nature** — Tutorial world, inviting and bright (grasslands, forests)
2. **Underground/Cave** — Darker, more constrained (introduces limited visibility)
3. **Water/Ice** — Movement modification world (slippery, underwater physics)
4. **Industrial/Factory** — Mechanical hazards (gears, conveyor belts, crushers)
5. **Fire/Lava** — High-danger world (rising lava, flame jets, timed safe zones)
6. **Sky/Cloud** — Vertical focus (falling hazards, wind, small platforms)
7. **Dark/Shadow** — Late-game atmosphere (limited visibility, tricky enemies)
8. **Castle/Fortress** — Final world (combines elements from all previous worlds)

### Hollow Knight's Biome Design

Hollow Knight exemplifies interconnected world theming in a Metroidvania context. Each area of Hallownest has:
- **Distinct color palette:** Greenpath is lush green, Crystal Peak is pink/purple, Deepnest is dark and oppressive
- **Unique enemy designs:** Enemies are visually tied to their biome (mantises in Mantis Village, fungi in Fungal Wastes)
- **Environmental storytelling:** Architecture and decay communicate the history of each area
- **Audio identity:** Each area has its own ambient soundtrack and sound effects
- **Smooth transitions:** Biome boundaries blend gradually rather than switching abruptly, creating a sense of a connected, living world

### Ori's Approach

Ori and the Blind Forest uses visual theming to convey emotional narrative:
- **Lush forest** = hope and wonder
- **Decaying areas** = loss and corruption
- **Restored zones** = triumph and healing

The visual progression mirrors the emotional arc of the story, making the world itself a storytelling device.

### Practical Guidelines

- **Silhouette readability:** The player character and interactive elements must be readable as silhouettes against any background. If a platform blends into the background in a specific world's palette, it needs a visual edge treatment (outline, highlight, shadow).
- **Hazard clarity over aesthetics:** Never sacrifice readability for beauty. Every element that can damage the player must be visually distinct from safe surfaces.
- **Color-blind accessibility:** Don't rely solely on color to differentiate hazards from safe elements. Use shape, animation, or pattern differences as redundant signals.
- **Theme-specific mechanics:** The best world themes introduce a unique mechanic tied to the visual theme (ice = slippery physics, water = swim mechanics, wind = altered jump arcs). This makes each world mechanically distinct, not just visually distinct.

---

## 9. Boss Arena Design

### Arena Layout Principles

The boss arena is as important as the boss itself. A poorly designed arena can make a fair boss feel unfair, and a well-designed arena can elevate a simple boss into a memorable encounter.

**1. Size and Shape**
- The arena must be large enough for the player to maneuver around the boss's attacks. A common minimum is 3-4 screen widths for a side-scrolling platformer boss.
- The shape should serve the boss's movement patterns. A boss that charges horizontally needs a wide arena. A boss that attacks from above needs vertical space.
- Avoid arena shapes that create dead zones where the boss can trap the player with no escape route.

**2. Platform Layout**
The simplest effective arena for a platformer boss consists of multiple rows of platforms providing vertical movement options:
- **Flat ground** — For bosses where the challenge is lateral dodging
- **Tiered platforms** — For bosses with aerial attacks, giving the player vertical escape routes
- **Circular/wraparound** — For chase bosses where the player runs in loops
- **Destructible platforms** — For escalation (the arena itself degrades over time)

**3. No Safe Spots**
The boss must be able to threaten every position in the arena. If there's a corner where the player can stand and the boss can never reach them, the fight becomes trivial. However, temporary safe spots are acceptable — positions that are safe during specific attack patterns but vulnerable during others.

**4. Environmental Hazards**
Arena hazards add dynamism and prevent the fight from becoming a simple dodge-and-attack loop:
- **Rising lava/acid** that gradually reduces the arena
- **Falling debris** triggered by the boss's attacks
- **Electrified surfaces** that cycle on and off
- **Moving platforms** that the player must track while fighting

### Phase Transitions

Multi-phase boss fights are the modern standard. Each phase should modify the encounter in a meaningful way:

**Phase 1: Learning**
- The boss uses 2-3 attack patterns with clear telegraphs
- The arena is at its most spacious and safe
- The player learns to read the boss's tells

**Phase 2: Escalation**
- Existing attacks become faster or have shorter telegraph windows
- 1-2 new attacks are added
- Arena hazards may activate (platforms break, lava rises, new obstacles appear)
- The boss's appearance may change to signal the transition

**Phase 3: Desperation (optional)**
- The boss becomes aggressive — shorter cooldowns, wider attack areas
- The arena may be significantly reduced
- The player must use everything they've learned
- Often introduces one final, powerful attack that the player must learn to dodge in real-time

### Platformer-Specific Boss Patterns

Bosses in platformers should involve platforming. Common patterns:

- **Jump-to-hit:** The boss's weak point is above ground level, requiring jumps to attack (Mega Man bosses)
- **Bounce attacks:** The player attacks by jumping on the boss's head (Mario boss fights)
- **Chase sequences:** The boss pursues the player through a platforming gauntlet (escape sequences)
- **Projectile reflection:** The player redirects the boss's projectiles back at it using timing (Link's tennis matches)
- **Environmental exploitation:** The player uses arena elements (switches, falling objects, hazard zones) to damage the boss
- **Pattern windows:** The boss is invulnerable except during specific attack recovery frames, requiring the player to learn the rhythm

### Telegraphing

Boss attacks must be telegraphed clearly enough that a player who has learned the pattern can dodge consistently:
- **Visual wind-up:** 0.3-0.8 seconds of animation before the attack lands
- **Audio cues:** A distinct sound for each attack type
- **Screen effects:** Screen shake, flash, or particle effects as warnings
- **Positional tells:** The boss moves to a specific position before certain attacks

The telegraph window should be generous in Phase 1 and tighter in later phases. The player learns to read short telegraphs by first practicing with long ones.

### Boss Arena Anti-Patterns

- **Camera issues:** The arena is so large that the boss goes off-screen, or so small that the player can't see incoming attacks
- **Unavoidable damage:** Attacks with no dodge window (unless the design explicitly intends chip damage as a timer mechanic)
- **RNG-dependent phases:** Phases where the boss randomly becomes easier or harder undermine skill-based play
- **Resource starvation:** If the player needs ammunition or health pickups during the fight, the arena should provide them — but not so generously that the fight has no tension
- **Backtracking to the arena:** If the player dies, they should respawn at or very near the arena entrance, not 2 minutes of gameplay away

---

## 10. Case Studies

### 10a. Super Mario Bros. — World 1-1

World 1-1 of Super Mario Bros. (1985) is arguably the most analyzed level in gaming history. Designed by Shigeru Miyamoto, it functions as a complete tutorial without a single word of text.

**Opening sequence teaching chain:**

1. **The Goomba:** The first enemy walks slowly toward Mario on flat ground. The player has time to react. If they die (likely for first-time players), they respawn with almost no progress lost. The death itself teaches: mushroom-shaped things are dangerous. The solution teaches: jumping can defeat enemies.

2. **The Question Blocks:** After the Goomba, Mario encounters a row of blocks, some gold-colored. Bumping a gold block releases a coin with a satisfying sound. The player learns: gold blocks contain rewards. Hit more blocks.

3. **The Mushroom Power-up:** A second gold block releases a Mushroom. The player has just learned that mushroom-shaped Goombas are bad, so they may try to avoid it. But the corridor of blocks funnels them toward the Mushroom. Contact makes Mario grow — positive reinforcement overrides the previous lesson: not all mushrooms are enemies.

4. **The Pipes:** A series of four pipes with increasing heights teaches jump height control. Holding the button longer produces higher jumps. The varying heights force the player to calibrate.

5. **The Pit:** The first bottomless pit appears after the player has had multiple opportunities to practice jumping. It introduces permanent death consequences for a mechanic they've already practiced.

**Design principles demonstrated:**
- Mechanics taught through encounter design, not text
- Safe failure (Goomba death has minimal progress cost)
- Positive reinforcement before negative consequences
- Progressive complexity (jump → hit blocks → avoid enemies → cross pits)
- Environmental guidance (block corridors funnel movement)

### 10b. Celeste — Chapter Design Philosophy

Matt Thorson's 2017 GDC presentation outlined Celeste's level design approach:

**Each screen is a "small, self-contained story."** The screen has a clear problem (how do I get from here to there?) and a clear solution path. Multiple solutions may exist, but the intended path is visually guided.

**Chapters introduce mechanics through worlds.** Each of Celeste's chapters introduces a new movement mechanic (dash crystals, dream blocks, wind, etc.) and builds an entire chapter of challenges around that mechanic. This is the "one mechanic per chapter" philosophy — a longer-form version of Mario's "one mechanic per level."

**B-Sides and C-Sides as difficulty layers.** The base game is accessible to most players. B-Sides are remixed versions of each chapter with significantly increased difficulty. C-Sides are ultra-hard single-screen challenges. This layered difficulty allows the game to serve players from casual to extreme without compromising either experience.

**Assist Mode as philosophical commitment.** Celeste's Assist Mode lets players reduce game speed, add extra dashes, enable invincibility, or skip chapters. Thorson's philosophy: "We gently push the player to do things they thought were impossible, but we also accept that every player is different." The mode was renamed from "Cheat Mode" because the team felt that name was judgmental.

**Strawberries as opt-in difficulty.** Collectible strawberries are entirely optional and have no gameplay effect. They exist as pure skill expression — pursuing them is the player choosing to challenge themselves.

### 10c. Dead Cells — Procedural Platformer Levels

Dead Cells (Motion Twin, 2018) solves the hardest problem in procedural platformer generation: making randomly assembled levels feel hand-crafted.

**The hybrid approach:**

Dead Cells does not generate levels from scratch. Instead, it uses a **graph-driven assembly system:**

1. **Level skeleton:** A human-designed graph describes the structure of each biome — how many rooms, their connectivity, where keys and locked doors go, where the critical path runs
2. **Room templates:** Designers hand-build individual room segments (platform layouts, enemy encounters, traversal puzzles)
3. **Assembly algorithm:** The procedural generator picks room templates that match each node in the graph, assembling them into a coherent level
4. **Enemy placement:** Enemies are distributed based on combat tile density. If a biome's generated layout has 250 combat tiles and the design spec is 1 enemy per 5 tiles, 50 enemies are placed. Each enemy type has placement constraints (some can't appear on the same platform as other enemies, some require minimum clearance, some are limited to one per tile or per level).

**Why this works:**
- Individual rooms feel hand-crafted because they *are* hand-crafted
- The graph ensures structural coherence (proper pacing, key-door progression)
- The randomization provides replayability without sacrificing quality
- Enemy placement rules prevent impossible or trivially easy encounters

**Development note:** Motion Twin initially tried fully hand-designed levels but lacked the team size to create enough content. The hybrid system was born from practical constraints, not theoretical preference — and it turned out to be one of the game's greatest strengths.

### 10d. Shovel Knight — Modernized Retro Design

Yacht Club Games' Shovel Knight (2014) intentionally evokes NES-era design while applying modern design principles.

**Key design decisions:**

- **Three-action core:** The shovel can swing (attack), dig (interact), and bounce (platforming). Every level explores new applications of these three verbs rather than introducing new mechanics.
- **Calculated movement:** Yacht Club calculated Shovel Knight's movement speed (approximately 3 mph) and designed scenarios around it. Bouncing on cannonballs was tuned to approximately 3.5 mph — fast enough to feel stressful, slow enough to be controllable.
- **Progressive obstacle introduction:** No obstacle appears in a dangerous context before being shown in a safe one. Players always have a learning opportunity before being tested.
- **Generous checkpoints with opt-out:** Checkpoints are frequent, but players can destroy them for bonus gold — a risk-reward choice that lets hardcore players self-select into higher difficulty.

### 10e. Hollow Knight — Interconnected World Design

Hollow Knight's Hallownest is a master class in interconnected biome design:

- **15+ distinct areas** with unique visual identities, enemy types, and atmosphere
- **Gradual biome transitions** — areas blend at their borders rather than switching abruptly
- **Ability-gated exploration** — new movement abilities open previously inaccessible paths in earlier areas, creating "a-ha" moments of recognition
- **Environmental lore** — each area tells its own story through architecture, NPC placement, and environmental detail, all contributing to the larger world narrative
- **Non-linear progression** — multiple valid paths through the game, with player choice driving exploration order

---

## 11. Precision Platformer Design and Game Feel

### What Makes Controls Feel "Tight"

The difference between a precision platformer and a frustrating platformer often comes down to **invisible assistance systems** — mechanics that make the game more forgiving without the player noticing.

### Coyote Time

**Definition:** A brief window (typically 60-150ms, or 4-9 frames at 60fps) after the player walks off a platform edge during which they can still jump. Named after Wile E. Coyote's ability to run off a cliff and hang in midair before falling.

**Why it matters:** Without coyote time, a player who presses jump one frame after leaving a platform edge simply falls. This feels like the game cheated them — they were "on the platform" visually when they pressed jump. Coyote time aligns the game's response with the player's perception.

**Implementation:** When the player leaves the ground (without jumping), start a timer. If the player presses jump before the timer expires, execute the jump as if they were still grounded.

**Typical values:**
- Casual platformer: 100-150ms
- Precision platformer: 60-100ms
- Ultra-hard platformer: 40-80ms (still present, just shorter)

### Input Buffering (Jump Buffering)

**Definition:** If the player presses jump a few frames before landing, the jump executes immediately on landing rather than being ignored.

**Why it matters:** Players press jump slightly before they expect to land (they're anticipating the ground). Without buffering, the input is lost and the player lands, stands still for a frame, and then must press jump again — creating a perceptible delay that feels "sticky."

**Implementation:** When the player presses jump while in the air and close to the ground, store the input. On landing, check if a buffered jump exists and execute it.

**Typical buffer window:** 60-120ms (3-7 frames at 60fps)

### Corner Correction

**Definition:** When the player jumps and barely clips the corner of a platform (by 1-3 pixels), the game nudges them past the corner instead of blocking them.

**Why it matters:** Hitting a platform corner and losing all upward momentum feels punishing and arbitrary. The player intended to clear the platform — they were off by 2 pixels. Corner correction forgives small spatial errors.

### Wall Slide and Grab Assist

In games with wall mechanics, similar assists exist:
- **Wall snap:** The player doesn't need to be pixel-perfectly adjacent to a wall to grab it
- **Wall jump window:** The player has a few frames after leaving a wall to still execute a wall jump (wall coyote time)
- **Directional leniency:** The player doesn't need to hold perfectly horizontal toward the wall — a diagonal input still registers

### Speed and Acceleration

Precision platformers typically use **acceleration-based movement** rather than instant velocity:

```
Movement model:
- Press right → accelerate from 0 to max_speed over ~100ms
- Release right → decelerate to 0 over ~50-100ms (ground friction)
- Air control → reduced acceleration (50-80% of ground acceleration)
- Ice surfaces → greatly reduced friction (slide continues after release)
```

The acceleration curve affects how "responsive" vs. "weighty" the character feels:
- **Short acceleration time** (~50ms) = snappy, responsive (Celeste, Super Meat Boy)
- **Medium acceleration time** (~100-150ms) = balanced, slightly weighty (Shovel Knight)
- **Long acceleration time** (~200ms+) = heavy, momentum-based (classic Castlevania)

### Frame-Rate Independence

In precision platformers, physics must be deterministic across frame rates. This typically means:
- Fixed timestep physics updates (e.g., 60 updates per second regardless of render frame rate)
- Integer-based position tracking in retro-style games (avoid floating-point drift)
- Input polling synchronized with physics updates

### The Sum Effect

None of these individual systems is perceptible to the player. Together, they create the feeling that the game "does what I wanted." This is the definition of tight controls — not that the game is hard, but that when you fail, you know it was your mistake, not the game's.

Games that lack these assists (particularly coyote time and input buffering) are universally described as having "floaty" or "unresponsive" controls, even when the raw physics are identical to games with assists. The assists are the difference between a student project and a professional-feeling platformer.

---

## Design Checklist Summary

### Per-Level Checklist

- [ ] Does the level honor the interest curve (peaks and troughs)?
- [ ] Are new mechanics introduced in the 4-stage pattern (safe → challenge → combine → mastery)?
- [ ] Are composite obstacles built from simple patterns the player already understands?
- [ ] Is the difficulty ramp smooth within the level (no sudden walls)?
- [ ] Are checkpoints placed before every difficulty spike and after every mastery demonstration?
- [ ] Do collectibles reward exploration without being required for progression?
- [ ] Are secrets hinted at through visual, audio, or environmental cues?
- [ ] Can a skilled player find faster routes through the level?
- [ ] Is every hazard visually distinct from safe surfaces?
- [ ] Does the level have a unique visual identity consistent with its world theme?

### Per-Boss Checklist

- [ ] Does the arena allow the player to dodge every attack?
- [ ] Are there no permanent safe spots?
- [ ] Are attack patterns telegraphed with sufficient warning?
- [ ] Does the fight escalate through phases?
- [ ] Does the arena itself change or degrade during the fight?
- [ ] Is platforming integrated into the boss encounter?
- [ ] Does the checkpoint respawn the player at or near the arena?
- [ ] Does the boss test skills the player learned in the preceding level?

### Player Controller Checklist

- [ ] Coyote time implemented (60-150ms window)
- [ ] Input buffering implemented (60-120ms window)
- [ ] Asymmetric jump physics (fall faster than rise)
- [ ] Variable jump height (tap vs. hold)
- [ ] Corner correction for platform edges
- [ ] Consistent physics at variable frame rates

---

## Sources

### Academic Papers

- [A Framework for Analysis of 2D Platformer Levels — Gillian Smith et al. (UCSC, 2008)](https://eis.ucsc.edu/papers/smith-sandbox-08.pdf)
- [Rhythm-Based Level Generation for 2D Platformers — Smith et al. (UCSC, 2009)](https://eis.ucsc.edu/papers/smith-fdg-09.pdf)
- [Procedural Level Design for Platform Games — Compton & Mateas (UCSC, 2006)](https://users.soe.ucsc.edu/~michaelm/publications/compton-aiide2006.pdf)
- [A Comprehensive Model of Automated Evaluation of Difficulty in Platformer Games (ACM, 2025)](https://dl.acm.org/doi/10.1145/3705013)
- [Transforming Game Difficulty Curves Using Function Composition (ACM CHI 2019)](https://dl.acm.org/doi/fullHtml/10.1145/3290605.3300781)
- [Inferring and Comparing Game Difficulty Curves (PMC, 2021)](https://pmc.ncbi.nlm.nih.gov/articles/PMC8336693/)
- [Towards a Celeste AI Framework: Automated 2D Level Generation (ACM FDG 2025)](https://dl.acm.org/doi/10.1145/3723498.3723796)
- [Mechanics Automatically Recognized via Interactive Observation: Jumping (arXiv, 2017)](https://arxiv.org/pdf/1707.03865)

### GDC Talks and Developer Presentations

- [Level Design Workshop: Designing Celeste — Matt Thorson (GDC 2017)](https://www.gdcvault.com/play/1024307/Level-Design-Workshop-Designing-Celeste)
- [Video: The Level Design of Celeste — Gamedeveloper.com](https://www.gamedeveloper.com/design/video-the-level-design-of-i-celeste-i-)
- [Level Design in Celeste As Told By Matt Thorson — GameDev.net](https://www.gamedev.net/news/level-design-in-celeste-as-told-by-matt-thorson-r1022/)
- [3 Tips from GDC 2017 Level Design Workshop: Designing Celeste — Sepehr Pajouhesh](https://www.linkedin.com/pulse/3-tips-from-gdc-2017-level-design-workshop-designing-sepehr-pajouhesh)

### Developer Articles and Guides

- [Designing a 2D Jump — Gamedeveloper.com](https://www.gamedeveloper.com/design/designing-a-2d-jump)
- [Physics for Game Dev: A Platformer Physics Cheatsheet — Bruno Guedes](https://medium.com/@brazmogu/physics-for-game-dev-a-platformer-physics-cheatsheet-f34b09064558)
- [Platformer Physics 101 and The 3 Fundamental Equations — error454](https://error454.com/2013/10/23/platformer-physics-101-and-the-3-fundamental-equations-of-platformers/)
- [Boss Battle Design and Structure — Gamedeveloper.com](https://www.gamedeveloper.com/design/boss-battle-design-and-structure)
- [Difficulty Curves — Gamedeveloper.com](https://www.gamedeveloper.com/design/difficulty-curves)
- [Dissecting Design: Shovel Knight's Modern Retro Design — Gamedeveloper.com](https://www.gamedeveloper.com/design/dissecting-design-shovel-knight-s-modern-retro-design)
- [How Shovel Knight's Developers Modernized NES Game Design — Kotaku](https://kotaku.com/how-shovel-knights-developers-modernized-nes-game-desig-1829767941)
- [The Level Design of Dead Cells: A Hybrid Approach — Deepnight Games](https://deepnight.net/tutorial/the-level-design-of-dead-cells-a-hybrid-approach/)
- [Building the Level Design of a Procedurally Generated Metroidvania — Dead Cells (IndieDB)](https://www.indiedb.com/games/dead-cells/news/the-level-design-of-a-procedurally-generated-metroidvania)
- [Making Your Game Speedrunner-Friendly — SDA Knowledge Base](https://kb.speeddemosarchive.com/Making_your_game_speedrunner-friendly)
- [Designing for Speedrunners — Celia Wagar's CritPoints](https://critpoints.net/2020/09/16/designing-for-speedrunners/)
- [5 Games, 5 Jumps — Celia Wagar's CritPoints](https://critpoints.net/2015/05/18/5-games-5-jumps/)
- [How to Design Breathtaking 2D Platformer Levels — Tadeas Jun](https://www.tadeasjun.com/blog/2d-level-design/)
- [Platformer Level Design Tips You Didn't Know About — Retro Style Games](https://retrostylegames.com/blog/platformer-level-design-tips/)
- [The Art of Platformer Level Design: Crafting Engaging Fun Gameplay — iD Tech](https://www.idtech.com/blog/platformer-level-design-made-simple)
- [Crafting a Platformer Game — GameDev.net](https://www.gamedev.net/tutorials/game-design/game-design-and-theory/crafting-a-platformer-game-r3171/)
- [Boss Design: How to Make an Unforgettable Boss Battle — Game Design Skills](https://gamedesignskills.com/game-design/game-boss-design/)
- [Anatomy of a Boss Fight — UnrealSP.org](https://www.unrealsp.org/articles/level-design/anatomy-of-a-boss-fight)

### Level Design Books and Reference

- [Pacing — The Level Design Book](https://book.leveldesignbook.com/process/preproduction/pacing)
- [Environment Art — The Level Design Book](https://book.leveldesignbook.com/process/env-art)
- [Single Player Level Design Pacing and Gameplay Beats — World of Level Design](https://www.worldofleveldesign.com/categories/wold-members-tutorials/peteellis/level-design-pacing-gameplay-beats-part1.php)

### Game-Specific Analysis

- [Analyzing Super Mario's Level and Tutorial Design — Abhishek Iyer](https://medium.com/swlh/the-perfect-game-tutorial-analyzing-super-marios-level-design-92f08c28bdf7)
- [Analysis of Super Mario Bros. 1-1 — Tavish (Medium)](https://medium.com/creating-immersive-worlds/analysis-of-super-mario-bros-1-1-2eb9a70fbeb4)
- [World 1-1 — Wikipedia](https://en.wikipedia.org/wiki/World_1-1)
- [How Super Mario Bros. World 1-1 Teaches You Everything — Mainstream404](https://mainstream404.wordpress.com/2018/01/03/how-super-mario-bros-world-1-1-teaches-you-everything-you-need-to-know/)
- [Celeste: The Philosophy of Game Design — pointnthink.fr](https://www.pointnthink.fr/en/celeste-philosophy/)
- [Why the Very Hard Celeste is Perfectly Fine With You Breaking Its Rules — Vice](https://www.vice.com/en/article/celeste-difficulty-assist-mode/)
- [How to Design a Great Metroidvania Map — PC Gamer](https://www.pcgamer.com/how-to-design-a-great-metroidvania-map/)
- [The World Design of Hollow Knight: Silksong — GMTK](https://gmtk.substack.com/p/the-world-design-of-hollow-knight)
- [Analysis: Progression and Level Design of Hollow Knight — Mikko Kuitunen](https://www.behance.net/gallery/79996085/Analysis-Progression-and-Level-Design-of-Hollow-Knight)
- [Hollow Knight: How to Design an Immersive World](https://hookshotchargebeamrevive.wordpress.com/2018/10/29/hollow-knight-how-to-design-an-immersive-world/)
- [Weakness Wisdom: Mega Man 3's Weakness Chain — The Mega Man Network](https://themmnetwork.com/2014/02/14/weakness-wisdom-a-look-into-mega-man-3s-weakness-chain/)

### Implementation Guides

- [Celeste-Like Platformer in Godot with C#: Jump Physics — Godot Mentor](https://www.godotmentor.com/en/tutorials/celeste-like-godot-csharp-jump-physics/)
- [Jumping Controls in 2D Pixel-Perfect Platformers — Pav Creations](https://pavcreations.com/jumping-controls-in-2d-pixel-perfect-platformers/)
- [Devlog 2: Jump Arcs — Rhythm Quest](https://rhythmquestgame.com/devlog/02.html)
- [You Need to Implement These in Your Character Controller — James Cameron](https://medium.com/@jharoldcameron/you-need-to-implement-these-in-your-character-controller-b74bdd7f5d6)
- [How Celeste's Coyote Time Mechanic Elevates the Platforming Experience — GameRant](https://gamerant.com/celeste-coyote-time-mechanic-platforming-impact-hidden-mechanics/)
- [Coding Imprecise Controls to Feel Precise — Amazon Developer](https://developer.amazon.com/blogs/appstore/post/9d2094ed-53cb-4a3a-a5cf-c7f34bca6cd3/coding-imprecise-controls-to-make-them-feel-more-precise)
- [Kinematic Jump Formulas for 2D and 3D Games — GDQuest](https://www.gdquest.com/library/kinematic_jump_formulas/)
- [Making Difficulty Curves in Games — davetech.co.uk](http://www.davetech.co.uk/difficultycurves)

### Visual Design and Theming

- [Theme-Based Game Level Design — Yanina Games](https://yaninagames.com/blog/theme-based-game-level-design-to-make-realistic-worlds/)
- [Visual Storytelling in Game Art — Pixune](https://pixune.com/blog/visual-storytelling-in-game-art/)
- [Pixel Art Platformer Level Design Full Guide — Sandro Maglione](https://www.sandromaglione.com/articles/pixel-art-platformer-level-design-full-guide)

### Procedural Generation

- [How to Make Insane Procedural Platformer Levels — Gamedeveloper.com](https://www.gamedeveloper.com/design/how-to-make-insane-procedural-platformer-levels)
- [Dead Cells Dev Diary: How Levels Are Done — IndieDB](https://www.indiedb.com/games/dead-cells/news/second-dev-diary-how-dead-cells-levels-are-done-lets-talk-procedural-generation)
- [Patterns and Procedural Content Generation: Revisiting Mario (ResearchGate)](https://www.researchgate.net/publication/235974388_Patterns_and_Procedural_Content_Generation_Revisiting_Mario_in_World_1_Level_1)
