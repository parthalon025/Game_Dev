# Level Design Fundamentals — Deep Research

**Date:** 2026-03-21
**Domain:** Game Development (GD-93)
**Scope:** Comprehensive reference covering level design principles, techniques, vocabulary, and methodology
**Confidence:** High (synthesized from 30+ professional sources including GDC talks, published designers, and The Level Design Book)

---

## Table of Contents

1. [Core Principles of Level Design](#1-core-principles-of-level-design)
2. [Pacing, Flow, and Intensity](#2-pacing-flow-and-intensity)
3. [Landmarks, Weenies, and Spatial Orientation](#3-landmarks-weenies-and-spatial-orientation)
4. [Teaching Through Level Design](#4-teaching-through-level-design)
5. [Guiding the Player's Eye](#5-guiding-the-players-eye)
6. [Critical Path vs. Exploration](#6-critical-path-vs-exploration)
7. [Gating Types and Progression Control](#7-gating-types-and-progression-control)
8. [Level Design Vocabulary](#8-level-design-vocabulary)
9. [The Kiss/Kill/Reward Loop](#9-the-kisskillreward-loop)
10. [Nintendo's Four-Step Method (Kishotenketsu)](#10-nintendos-four-step-method-kishotenketsu)
11. [Greyboxing Methodology](#11-greyboxing-methodology)
12. [Level Design Documentation](#12-level-design-documentation)
13. [Source Index](#13-source-index)

---

## 1. Core Principles of Level Design

### Dan Taylor's Ten Principles

Dan Taylor's widely-cited framework establishes ten foundational rules for level design. Each principle builds on the others to create cohesive player experiences.

#### Principle 1: Good Level Design is Fun to Navigate

Levels must guide players intuitively through careful layout, lighting, and visual cues that create natural flow. The environment itself should communicate direction without relying on explicit markers. *Mirror's Edge* exemplifies this — its consistent art direction uses color (red objects on white surfaces) so that even screensavers point players in the right direction. The goal is to balance intuitive progression with strategic hiding of areas to encourage exploration and replayability.

#### Principle 2: Good Level Design Doesn't Rely on Words

Stories should be told through environment (mise en scene), implicit narrative details, and player emergent actions rather than exposition. *BioShock's* Rapture tells its story through environmental props — posters, graffiti, corpses, audio logs — letting players fill narrative gaps with imagination and gameplay choices. Environmental storytelling is not decoration; it is communication.

#### Principle 3: Tell Players What, Not How

Objectives must be crystal clear, but players should choose their own methods to achieve them. *Skyrim's* Dark Brotherhood missions specify assassination targets but leave completion methods open. Present concurrent objectives completable in any order, giving players control and agency. The level designer defines the destination; the player defines the route.

#### Principle 4: Constantly Teach Something New

Each level should introduce fresh mechanics or twist established ones to maintain engagement and prevent boredom. *Legend of Zelda* dungeons serve as tutorials for new equipment, with bosses testing mastery. Measure learning across the entire game to ensure each level delivers novel gameplay experiences. Stagnation is the enemy of engagement.

#### Principle 5: Good Level Design is Surprising

Move beyond predictable pacing patterns to create rapid uncertainty spikes that generate memorable moments. Surprise represents a "rapid surge in uncertainty" — the essence of engaging gameplay. Use unexpected intensity shifts rather than repeating standard high-low intensity cycles. Predictability breeds disengagement.

#### Principle 6: Good Level Design Empowers the Player

Actions must visibly impact the game world. *Red Faction Guerrilla* features destructible environments where weapons have tangible effects. *inFAMOUS* integrates a karma system where NPC behavior changes based on player choices. Every action should feel significant — avoid mundane tasks. Games are escapism; the player should feel powerful.

#### Principle 7: Good Level Design Allows Player-Controlled Difficulty

Rather than forcing difficulty selection upfront, embed challenge options within level design through risk/reward choices. *Burnout Paradise* uses visible shortcuts with increasing difficulty clearly telegraphed through level design. Secondary objectives and optional paths serve as difficulty modulators. The risk and resultant reward should be clearly identifiable.

#### Principle 8: Good Level Design is Efficient

Maximize limited resources through modular design — creating reusable mechanic-driven encounters that can be recombined with modifiers rather than rebuilding from scratch. *Halo 3* reuses desert terrain by returning through it with a tank, maintaining freshness. Collectibles extend gameplay without additional production costs. Use "the whole animal, from nose to tail."

#### Principle 9: Good Level Design Creates Emotion

Apply architectural principles to level design. Manipulate spatial metrics and environmental elements to evoke specific emotional responses — similar to how architects use ceiling heights, window placement, and spatial proportions to create sensations of power, intimacy, dread, or freedom. Architecture is the most analogous art form to level design.

#### Principle 10: Good Level Design Synthesizes All Principles

No single principle operates in isolation. The best levels balance player empowerment, emotional resonance, efficient resource utilization, and intuitive navigation into cohesive experiences where every element serves multiple purposes.

**Source:** [Ten Principles of Good Level Design (Part 1)](https://www.gamedeveloper.com/design/ten-principles-of-good-level-design-part-1-) | [Part 2](https://www.gamedeveloper.com/design/ten-principles-of-good-level-design-part-2-)

### Additional Core Principles

Beyond Taylor's ten, several other principles emerge consistently across professional literature:

- **Player-Centric Design** — Every decision serves the player experience, not the designer's aesthetic preference
- **Clear Communication** — The environment must communicate rules, dangers, and opportunities without ambiguity
- **Balance and Difficulty** — Challenge should escalate thoughtfully, never arbitrarily
- **Variety and Surprise** — Alternate between different types of gameplay to prevent monotony
- **Affordance** — Visual and contextual clues must indicate how objects and spaces function. A partially open door signals usability; a blocked door communicates unavailability. "Perception drives action."
- **Show, Don't Tell** — Levels should communicate requirements through available tools and mechanics rather than explicit instructions

**Source:** [Mastering Level Design Fundamentals](https://www.numberanalytics.com/blog/mastering-level-design-fundamentals) | [Level Design: Understanding a Level](https://www.gamedeveloper.com/design/level-design-understanding-a-level)

---

## 2. Pacing, Flow, and Intensity

### Defining Pacing

Pacing is "the general order and rhythm of activities and events in a level." It addresses scope, hierarchy, causality, information delivery, and intensity management. Effective pacing controls the player's emotional state throughout the experience.

There is no universally "good" or "bad" pacing — the best pacing is whatever supports the intended experience design goals. A horror game benefits from slow, suffocating pacing that a racing game would find fatal.

### Beat Structure

Beats are self-contained chunks — individual areas, events, or activities. They are the atomic units of pacing. Musical composition principles apply directly:

| Beat Concept | Definition | Example |
|---|---|---|
| **Pulse** | Recurring patterns that establish rhythm | Distinctive exit doors at regular intervals |
| **Accent/Stress** | Intensified beats that stand out | A difficult-to-reach exit requiring a puzzle |
| **Rest** | Weaker moments that sensitize players to accents | A quiet vista after a combat arena |
| **Motif** | Short recurring sequences | Combat-corridor-combat pattern |
| **Variation** | Repeated sequences with different rhythm | Same enemies in new arena layout |
| **Syncopation** | Deliberately going off-beat | False exit, unexpected boss mid-corridor |

#### Valve's Four Beat Categories (Half-Life 2, Left 4 Dead)

Valve categorized all level beats into four types:

1. **Explore** — Walk around, navigate the space, take in the environment
2. **Combat** — Fight enemies, engage with threat systems
3. **Choreo** — Dialogue, scripted sequences, cutscenes
4. **Puzzle** — Find items, unlock doors, solve spatial problems

Every moment in a level falls into one of these categories. Effective pacing alternates between them.

**Source:** [Pacing — The Level Design Book](https://book.leveldesignbook.com/process/preproduction/pacing)

### The Three-Act Structure Applied to Levels

Film's three-act model maps directly to individual levels:

- **Act 1 (Setup)** — Introduce core mechanics, establish context, orient the player
- **Act 2 (Confrontation)** — Escalate challenges, present obstacles, develop complexity
- **Act 3 (Resolution)** — Deliver climactic payoff and conclusion

Pete Ellis demonstrates this with *Killzone: Mercenary's* opening mission:

- **Prologue:** Tutorial mechanics culminating in a wingsuit flight sequence as memorable visual showcase
- **Act 1 climax:** Teaching the demolition-charge mechanic in isolation before combat distraction
- **Act 2 climax:** Rescue sequence with heightened tension (injured companion reduces combat support)
- **Act 3:** Tank boss encounter as unexpected challenge

**Source:** [Single Player Level Design Pacing and Gameplay Beats Part 1](https://www.worldofleveldesign.com/categories/wold-members-tutorials/peteellis/level-design-pacing-gameplay-beats-part1.php)

### The Intensity Curve

The intensity curve plots player engagement over time. An ideal curve is NOT a smooth upward arc — that lacks contrast and causes player numbness. Instead, effective intensity follows a **sawtooth pattern**: peaks of action followed by valleys of rest, with each successive peak slightly higher than the last.

#### Why the Sawtooth Works

- Constant high-octane action quickly becomes dull without breaks
- After sustained intensity, players cannot appreciate highs if everything is the same
- Well-timed rests make subsequent action moments feel intense again
- "It is the contrast between the peaceful calm and the intense action that punctuates and maximizes the impact of events"

#### The Sawtooth Pattern in Detail

```
Intensity
    ^
    |        /\         /\
    |       /  \       /  \        /\
    |      /    \     /    \      /  \
    |     /      \   /      \    /    \
    |    /        \ /        \  /      \
    |   /          v          \/        \
    |  /                                 \
    | /                                   \
    +----------------------------------------> Time
    Start                               End
```

The pattern shows:
- An initial spike to hook the player
- A wavelike pattern with incrementally increasing peaks and troughs
- Greater amplitude differences between highs and lows as the experience progresses
- A climactic peak followed by brief falling action before conclusion

#### Poor Pacing Patterns to Avoid

- **Flatline** — Unvaried difficulty throughout; monotonous
- **Linear ramp** — Predictable linear increase without variation; exhausting
- **Repetitive** — Same combat sections without mechanical variety; boring
- **Maximum-intensity finale** — Classical narrative employs falling action after climax; the final boss should feel inevitable rather than merely mechanically demanding

**Source:** [Gameplay Fundamentals Revisited: Harnessed Pacing & Intensity](https://www.gamedeveloper.com/design/gameplay-fundamentals-revisited-harnessed-pacing-intensity) | [Pacing — The Level Design Book](https://book.leveldesignbook.com/process/preproduction/pacing)

### Set Pieces

Set pieces are elaborate, memorable beats featuring unique concepts. They are:

- **Expensive** — Require unique assets and heavy iteration
- **Unskippable** — Tied to core game pillars
- **Heavily scripted** — Somewhat linear or on-rails

Typical set piece elements include boss fights, complex puzzles, choreographed sequences, arena typology encounters, and hero props. Keep set pieces infrequent to preserve their impact — overuse dilutes the spectacle.

### Flow

Flow describes "how it generally feels to move along different paths / between different parts of a level." It is about designing movement — whether paths are simple or complicated, straight or curved, slow or fast.

**Important distinction:** Level design flow differs from the psychological concept of "flow state" (Csikszentmihalyi's optimal engagement between skill and challenge).

#### Types of Flow

**Horizontal Flow** — Movement across the level's terrain, influenced by:
- Speed of traversal
- Direction and path continuity
- Wayfinding clarity
- Movement mechanics and distance tuning

**Vertical Flow** — Movement up and down via stairs, ramps, slopes, elevators, ladders, platforms, and jump pads. Restraint is key — random verticality without purpose creates confusion, not engagement.

#### Three Techniques for Creating Good Flow

1. **Desire Lines** — Compare the ideal path players naturally want to take versus actual available routes. Switchback stairs feel less direct than single-turn corner stairs. The gap between desire line and actual path creates either frustration (too large) or interesting navigation (just right).

2. **Critical Path** — Map the minimum/main route for single-player completion, highlighting mandatory content and important gameplay beats.

3. **Circulation** — Organize multiplayer layouts into connective "lanes" that mirror real-world architectural logic for intuitive wayfinding.

#### Context Determines "Good" Flow

Apparently "bad" flow (narrow passages, sharp turns, maze-like layouts) suits horror games and strategic combat. Arcade games benefit from smooth, generous paths. The *de_dust2* "Dust Doors" in Counter-Strike use narrow zigzag passages to create drama and strategic bottlenecks — directionally inefficient but experientially powerful.

**Source:** [Flow — The Level Design Book](https://book.leveldesignbook.com/process/layout/flow)

### Tension and Release

The tension-release cycle is fundamental to all entertainment media. In level design:

- **Tension** comes from atmosphere, perceived danger, unresolved goals, restricted resources, and unknown territory
- **Release** comes from completing objectives, reaching safe areas, acquiring resources, and mastering challenges

Four key elements drive level tension:
1. **Movement Impetus** — The player's will to move through the level
2. **Threat** — The notion of danger
3. **Tension** — The atmosphere and mood, or perceived danger reflected in the player
4. **Tempo** — The level of actual action currently being experienced

The troughs (lulls) are as important as the peaks (spikes). Removing intensity through intentional lulls amplifies subsequent action more effectively than relentless escalation. As Pete Ellis notes: "Careful consideration of where the lulls are placed amplifies the peaks."

**Source:** [Addressing Conflict: Tension and Release in Games](https://www.gamedeveloper.com/design/addressing-conflict-tension-and-release-in-games) | [Examining Game Pace](https://www.gamedeveloper.com/design/examining-game-pace-how-single-player-levels-tick)

---

## 3. Landmarks, Weenies, and Spatial Orientation

### Landmarks

Landmarks are elements of level architecture that stand out visually and serve as reference points. They are unique, memorable shapes or locations that orient players within the game world. Effective landmarks:

- Catch the player's eye and help them navigate
- Provide personality and identity to the game world
- Help players remember areas and recognize proximity ("I'm near the clock tower")
- Must feel "relevant and useful" rather than functioning as mere set dressing

A tall thing only seems special if surrounded by short things. Local contrast is what makes a landmark work — a lighthouse in a flat landscape, a red building in a grey city, a massive tree in a dense forest.

### The Weenie (Disney Imagineering)

The "weenie" is a design concept originated by Walt Disney and the Imagineers. Walt Disney named them "weenies" because he argued these visual landmarks (sausages) attracted visitors (dogs). The concept has been adopted extensively in game level design.

#### Definition

A weenie is a large, highly visible landmark with long sightlines that draws players toward it. It functions as a visual magnet that subconsciously guides people toward specific locations by promising worthwhile experiences.

#### The Five Properties of Effective Weenies

1. **Staging** — Visible at the correct place and time only; controlled revelation
2. **Size** — Scale large enough to command attention from a distance
3. **Form** — Shape that invites exploration and implies reward
4. **Color** — Hues that draw the eye through contrast with surroundings
5. **Motion** — Movement that sparks curiosity (flags waving, lights blinking, smoke rising)

#### Disneyland as Level Design

Disneyland organizes each themed area around a central weenie with long sightlines:

- **Main Street USA** → Sleeping Beauty Castle (the ultimate weenie — visible from the entrance)
- **Adventureland** → Indiana Jones Temple
- **Tomorrowland** → Space Mountain
- **Frontierland** → Big Thunder Mountain

Each weenie promises that where you're traveling is worth the effort and that there will be a payoff when you arrive.

#### Weenies in Game Design — Super Mario Odyssey

In *Super Mario Odyssey's* Tostarena (Sand Kingdom), weenies create a linear narrative path:

1. **Town** — Starting point with vibrant colors (initial orientation)
2. **White Stone Tower** — Background mystery (mid-level goal)
3. **Inverted Pyramid** — Dramatic scale and form (climactic destination)

Each successive weenie becomes visible upon completing the previous objective, with escalating rewards (outfits -> cutscenes -> boss battles). The Seaside Kingdom (Bubblaine) uses weenies differently for open-ended exploration — a giant champagne glass as primary weenie surrounded by four secondary weenies (cork lids) for non-linear guidance.

#### Implementation Strategy

- **Rewarding payoffs** — Reaching weenies must deliver meaningful rewards
- **Immersion maintenance** — Weenies must match environmental themes
- **Progressive revelation** — Staging controls information presentation
- **Choice architecture** — Weenies influence rather than mandate direction

**Source:** [What Mario Learned from Mickey Mouse Part 3](https://www.gamedeveloper.com/design/what-mario-learned-from-mickey-mouse---part-3-decision-making-and-weenies) | [Theory of Theme Parks: Wayfinding](http://theoryofthemeparks.blogspot.com/2015/08/wayfinding-in-themed-design-weenie.html) | [Disneyland — The Level Design Book](https://book.leveldesignbook.com/studies/irl/disneyland)

### Mental Map Formation

Players develop conceptual representations of spaces using five elements (Kevin Lynch's urban design framework):

1. **Paths** — Movement routes through the space
2. **Edges** — Boundary definitions (walls, cliffs, water)
3. **Districts** — Thematic areas with distinct identity
4. **Nodes** — Intersection points and decision spaces
5. **Landmarks** — Identifiable reference objects

Players also use **dead reckoning** — estimating position through movement direction, speed, and elapsed time when landmarks are not available.

**Source:** [Wayfinding — The Level Design Book](https://book.leveldesignbook.com/process/blockout/wayfinding)

---

## 4. Teaching Through Level Design

### The Philosophy: Show, Don't Tell

The gold standard of level design is teaching mechanics through environmental design rather than explicit instruction. Text boxes, tutorial voiceovers, and blinking prompts are crutches. The best levels communicate through play.

### Case Study: Super Mario Bros. World 1-1

World 1-1 is considered one of the most well-crafted tutorial levels in gaming history. It teaches all core mechanics within the first few seconds through experimentation, not instruction.

#### How 1-1 Teaches

**Movement and Direction:**
- Mario starts on the left side of a mostly empty screen
- The only direction to go is right — the level communicates direction through constraint
- The player's first instinct is to press buttons, discovering movement through the D-pad

**Enemies and Jumping:**
- The first Goomba walks toward Mario on a collision course
- The player must either jump over it (discovering jumping) or collide (discovering death and consequences)
- Jumping on the Goomba kills it (discovering the primary attack mechanic)

**Power-ups:**
- Question mark blocks above the Goomba area invite jumping from below
- Hitting a block releases a Mushroom that moves right
- The Mushroom's movement forces interaction — Mario grows, teaching the power-up system

**Coins as Guides:**
- Coins are strategically placed to show the player where to jump and where areas of interest are
- They act as breadcrumbs, training the player to follow reward placement

**Progressive Gap Difficulty:**
- A section with two gaps teaches pit navigation safely: the first gap has solid ground between sections (safe practice), the second has a bottomless pit (real stakes)
- This sequence gives a gentle indication of what's to come while naturally increasing stakes

#### UX Principles in 1-1

The *Crooked Pixels* analysis identifies three UX concepts embedded in 1-1:

1. **Forgiveness** — "There's a thin line between difficult and unfair." The game introduces mechanics gradually through manageable challenges before testing mastery. No cheap surprises or unfair dead-ends.

2. **Aesthetics** — Symmetry, contrast, and gestalt design make levels feel polished and purposeful. Less is more — each element serves a function rather than cluttering the experience.

3. **Affordance** — Coins indicate jump paths, pipe configurations telegraph entrances vs. decoration, and block shapes communicate interactivity. The environment tells you what to do.

**Source:** [Analyzing Super Mario's Level and Tutorial Design](https://medium.com/swlh/the-perfect-game-tutorial-analyzing-super-marios-level-design-92f08c28bdf7) | [The UX of Super Mario Bros.](https://crookedpixels.com/the-ux-of-super-mario-bros-three-concepts-found-in-good-level-design/)

### Case Study: Mega Man X — Central Highway

Mega Man X's intro stage (Central Highway) is considered the perfect example of implicit learning through level design. The entire first level teaches without a single word of instruction.

#### How Central Highway Teaches

**Movement (Safe Space):**
- A flat stretch with no enemies provides low-stakes exploration
- The player discovers movement controls through experimentation
- "You're dropped onto a highway surrounded by explosions, and your only real option is to move forward"

**Jumping (Progressive Gaps):**
- Small gaps appear, allowing players to discover the jump mechanic through trial
- Gap size increases gradually, building confidence before requiring precision

**Combat (Immediate Feedback):**
- Simple enemies with clear visual language appear after movement is mastered
- Shooting produces satisfying visual and audio feedback
- "The game quietly responds. You shoot. You jump. You move left and right. Each action gets a reaction"

**Wall Jumping (Environmental Discovery):**
- A vertical section creates a scenario where the player gets stuck
- Jumping near a wall causes a slide — the player accidentally discovers wall sliding
- Repeated experimentation reveals wall jumping
- "The 'aha' moment happens naturally. You just discovered the wall jump"

**Boss as Narrative Teacher:**
- Vile defeats the player in a scripted, unwinnable sequence
- This engineered failure creates emotional investment and motivation: "You've seen your goal. You've felt the sting of loss"
- The defeat establishes the game's stakes and the player's growth trajectory

#### The Scaffolding Principle

Each new element assumes mastery of the previous one, layering complexity without overwhelming. This is Vygotsky's Zone of Proximal Development applied to game design — always teaching at the edge of current ability, never below it (boring) or far above it (frustrating).

**Source:** [What Mega Man X Teaches Us About Learning Design](https://www.txdla.org/mega-man-x-intuitive-learning-design-lessons/) | [7 Introductory Levels That All Game Developers Should Study](https://www.gamedeveloper.com/design/7-introductory-levels-that-all-game-developers-should-study)

### Seven Introductory Levels Every Designer Should Study

| Game | Key Design Lesson |
|---|---|
| **Super Mario 64** | Safe learning environment for 3D controls; Bob-omb Battlefield tests all platforming elements |
| **Resident Evil 4** | Immediate tension with gradual mechanical acclimation; high stakes without hand-holding |
| **Final Fantasy VI** | Start with climactic action (mech suits), not slow buildup; establish tone before exploration |
| **Mega Man X** | Implicit learning through obstacle placement and enemy design; discovery over instruction |
| **Thumper** | One-stick, one-button simplicity with layered audio cues; smooth onramp signaling future difficulty |
| **Super Metroid** | Environmental storytelling sets tone; platform placement forces learning of unique physics |
| **Circles** | Language-free iterative learning; each level builds upon or subverts previous lessons |

**Source:** [7 Introductory Levels That All Game Developers Should Study](https://www.gamedeveloper.com/design/7-introductory-levels-that-all-game-developers-should-study)

### The Teach-Test-Twist Pattern

A universal three-beat progression for introducing mechanics:

1. **Teach** — Introduce an activity in a safe, low-consequence environment
2. **Test** — Player repeats the activity with prompting but increased challenge
3. **Twist** — Player must recall and apply the skill with less guidance in an unexpected context

This pattern appears at both micro scale (a single room) and macro scale (an entire level or game arc).

**Source:** [Pacing — The Level Design Book](https://book.leveldesignbook.com/process/preproduction/pacing)

---

## 5. Guiding the Player's Eye

### Wayfinding: Beyond "Guiding"

Modern level design theory reframes "guiding the player" as "wayfinding" — providing navigation tools that respect player agency and diverse playstyles. Rather than controlling where players look, designers provide information that enables players to co-author their experience.

### Wayfinding Aids by Effectiveness

The Level Design Book categorizes wayfinding methods by certainty level:

#### Subtle Methods (1-20% certainty)
- Allegory and thematic coherence
- Architectural patterns and style consistency
- NPC behavior and movement
- Unusual environmental details
- Sound design (distant sounds attracting attention)
- Level typology conventions (corridors suggest forward movement)

#### Coarse Methods (35-60% certainty)
- **Composition and sightlines** — Framing distant goals through architectural openings
- **Lighting and color contrast** — Bright areas attract; dark areas repel or create mystery
- **In-world signage** — Directional signs, maps, informational displays
- **Gamer tropes** — Players recognize patterns from previous games
- **Environmental storytelling** — Trail of blood on floor, destruction patterns suggesting direction
- **Ground composition markers** — Wear patterns, road markings, tile changes
- **Pattern repetition** — Consistent visual language across the level

#### Situational Methods (70-93% certainty)
- Scripted sequences drawing attention to landmarks
- **Breadcrumb trails** — Collectibles or power-ups visible in the distance (weenies)
- Cutscenes revealing goals
- Dynamic HUD/UI elements
- Active threats pulling player attention

#### Direct Methods (95-98% certainty)
- Static barriers preventing wrong turns
- Always-on objective markers
- Hard physical blockades (walls, cliffs, locked doors)

### Three Rules of Player Attention

1. **Players don't look upwards** unless something draws their eye (sound, movement, light from above)
2. **Players look in the direction they are moving** — place important information along the movement axis
3. **Players focus on contrast** — in color, shape, lighting, and movement

*Half-Life 2* demonstrates all three: a door frame pointing outward with birds flying upward draws attention to The Citadel landmark, combining direction of movement, upward eye draw, and contrast against the sky.

**Source:** [Wayfinding — The Level Design Book](https://book.leveldesignbook.com/process/blockout/wayfinding)

### Composition in Level Design

Composition in level design has two distinct types:

**Spatial Composition (3D)** — The arrangement of masses accounting for multiple viewing angles. This is the primary concern for level designers.

**Shot Composition (2D)** — How the level appears in a specific camera frame. The Level Design Book argues this is overemphasized in theory.

#### Building Spatial Hierarchy Through Contrast

Methods for making certain areas feel more important:

| Contrast Type | How It Creates Hierarchy |
|---|---|
| **Height** | Tall towers in crowded spaces; short objects in open areas |
| **Density** | Open spaces surrounded by narrow structures |
| **Orientation** | Angled objects breaking grid patterns |
| **Shape** | Contrasting geometric forms (round vs. rectangular) |

"A tall thing only seems special if it is surrounded by short things."

#### Sightlines vs. Leading Lines

The Level Design Book draws a critical distinction:

- **Sightlines** — Real empty spaces enabling player vision. Functional navigation tools that players use when relevant. A vista is an exceptionally deep sightline providing an overview of upcoming areas.
- **Leading lines** — The traditional compositional concept. The book argues these are overemphasized: "Every hallway converges in the distance" through foreshortening — a perspective phenomenon, not deliberate guidance. Research (eye-tracking studies) suggests leading lines don't actually direct player attention as traditionally theorized.

#### What Works: Color and Contrast

Color is the most effective eye-catching tool. Picking an intense color or making heavy contrasts can make a massive impact on composition and navigation. The key is contrast with surroundings, not absolute brightness — a red door in a grey corridor, a lit window in a dark street, a green tree in a desert.

**Source:** [Composition — The Level Design Book](https://book.leveldesignbook.com/process/blockout/massing/composition) | [Composition in Level Design — LEVEL-DESIGN.org](http://level-design.org/?page_id=2274)

### Signage Types

In-world signage falls into four categories:

1. **Informational** — Location context details (room names, area maps)
2. **Directional** — Arrow-based routing at decision points
3. **Identification** — Recognition of arrival destinations ("You are here")
4. **Regulatory** — Behavioral restrictions (danger warnings, access denied)

### Anti-Wayfinding

Sometimes designers intentionally minimize navigation aids. Bennett Foddy: "You can't crack out the Good Game Design if you want players to experience route-finding." Excessive signposting creates artificial, theme-park-like environments. For wilderness authenticity or immersion, anti-wayfinding forces players to actively route-find, creating genuine exploration.

**Source:** [Wayfinding — The Level Design Book](https://book.leveldesignbook.com/process/blockout/wayfinding)

---

## 6. Critical Path vs. Exploration

### Definition

The **critical path** (or **golden path**) is the main intended player route through a level — the minimum sequence of actions required to complete the level and progress. It represents an idealized player flow highlighting the most important ("critical") parts of the level and mandatory game content.

The critical path is a design tool, not player reality. It represents ideal design goals and requirements, but players will deviate, explore, backtrack, and get lost.

### Characteristics of the Critical Path

- Represents the minimum viable route through mandatory content
- Highlights the most important gameplay beats
- Usually intended for single-player levels with scripted progressions
- Not really used in multiplayer levels/games
- Ignores optional side content and exploration spaces

### Planning a Critical Path

To mark a critical path in layout drawings:

1. Create an initial layout sketch
2. Mark and label start and exit points
3. Mark, label, and number major gameplay beats along the route
4. Draw arrows showing the player's intended route
5. Identify where the path branches and reconnects

### Exploration and Optional Content

Linear levels do not preclude optional content. Designers can implement dead-ends and looped spaces alongside the critical path, but these must not be equal alternatives to the main path — they are supplements.

The value of optional content lies in **personal connection**: "The more variance you can add between two players' experience, the more personal connection they'll feel — 'I decided to go here, I decided to explore this extra space, I found something that other people didn't.'"

### Guiding Players Toward the Critical Path

Level designers use subtle tricks to draw players toward the critical path:

- **Lighting** — Bright areas suggest the correct direction
- **Object placement** — Enemies, pickups, and interactive elements breadcrumb the route
- **Landmarks** — Visible goals keep players oriented toward progress
- **Sight lines** — Architectural framing reveals the next destination
- **Environmental narrative** — Destruction patterns, blood trails, and evidence suggest direction

### As a Scoping Tool

Critical paths help determine project minimums by revealing which elements are truly necessary. Designers can evaluate whether removing all side areas still fulfills experience goals, or if the core path itself needs redesign. This makes critical path analysis a powerful scope management technique.

### Design Philosophy Tension

Some designers (notably the *GoldenEye 007* team) preferred building realistic, non-linear layouts first, then deriving critical paths afterward. This preserves spatial plausibility and player freedom. Others (Valve, Naughty Dog) design the critical path first and build the world around it.

Neither approach is inherently superior — the choice depends on whether the game prioritizes spatial authenticity or narrative control.

**Source:** [Critical Path — The Level Design Book](https://book.leveldesignbook.com/process/layout/criticalpath) | [Flow — The Level Design Book](https://book.leveldesignbook.com/process/layout/flow)

---

## 7. Gating Types and Progression Control

### What is Gating?

Gating describes methods for controlling when and how players access content and areas. It creates structure in what might otherwise be overwhelming open spaces, and it paces the delivery of mechanics, narrative, and challenge.

A gate is any mechanism that prevents or discourages the player from proceeding until a condition is met.

### Hard Gates vs. Soft Gates

**Hard Gates** prevent players from proceeding forward and must be completed with no shortcuts:
- Waiting until a timer elapses
- Defeating all enemies in an encounter
- Finding a specific key item
- Completing a puzzle sequence
- Reaching a story milestone

**Soft Gates** slow the player's progress but the criteria to bypass is not particularly challenging:
- Environmental obstacles that require minor detours
- Enemies that can be bypassed with effort
- Breakable barriers

### Gate Taxonomy

#### Lock-and-Key Gates
A hard gate that prevents passage until the player finds the "key" elsewhere in the level. The key is abstract — it can be a literal key, a button, an NPC interaction, or a narrative trigger.

**Best practices:**
- Show the lock before the key (establish the problem before the solution)
- If multiple keys are required, the lock's visual design should hint at the count (three keyholes for three keys)
- Make the connection between lock and key clear through visual language

#### Ability Gates (Metroidvania-Style)
Block progression until the player acquires a specific ability or tool. These are the backbone of Metroidvania design.

Examples:
- **Double jump** — High ledges become barriers requiring the ability to reach
- **Wall climbing** — Vertical shafts demand the ability to ascend
- **Dash** — Wide gaps require horizontal speed to cross
- **Specific weapons** — Blue crystals in *Darksiders* require a particular weapon to destroy

Ability gates create empowerment — they make new abilities feel genuinely meaningful because they unlock previously inaccessible areas. *Hollow Knight* uses terrain as gating, making each new ability a key to an entire class of previously blocked spaces.

#### Skill Gates
Require the player to demonstrate mastery of a mechanic to proceed. Unlike ability gates, the player already has the tools — they must execute at a higher level.

Examples:
- Precision platforming sections
- Timing-based obstacle courses
- Combat encounters requiring specific strategies

#### Knowledge Gates
The player has all abilities needed but must figure out the solution through observation, deduction, or experimentation.

Examples:
- Environmental puzzles
- Pattern recognition challenges
- Hidden pathways revealed by environmental clues

#### Resource Gates
Require accumulation of currency, items, or collectibles to proceed.

Examples:
- Star gates in *Super Mario 64* (collect X stars to unlock doors)
- Toll bridges requiring currency
- Crafting requirements for progression items

#### Encounter Gates (Combat Arenas)
Prevent escape from combat areas until all enemies are defeated. Common in brawlers and action games.

Examples: *Okami*, *Devil May Cry*, *God of War* use either artificial arenas or obstructed exits. Players should receive clear notifications when gates activate and release.

#### Region Gates
Restrict access to game world areas until specific story milestones. Used to stagger player progression over time and avoid overwhelming the player with too large a world.

Implementation: Story-based progression (broken bridge repaired in *Red Dead Redemption*), skill/weapon requirements, narrative triggers.

#### Forward Gates vs. Backward Gates

- **Forward Gates** — Block the player's forward progress until a condition is met
- **Backward Gates (One-Way Entrances)** — Prevent the player from backtracking. Useful for streaming level data, preventing sequence-breaking, and maintaining narrative momentum.

### Synchronization Gates (Co-op)
Require cooperative partners to progress through coordinated interaction. Enforce cooperative play by preventing solo advancement (*Army of Two*, *It Takes Two*).

**Source:** [Gates — The Level Design Book](https://book.leveldesignbook.com/process/layout/typology/gates) | [Technical Game Design: Gating](https://technicalgamedesign.blogspot.com/2011/04/gating.html) | [Examining Gating in Game Design](https://www.gamedeveloper.com/design/examining-gating-in-game-design) | [Gating in Level Design](https://shaunspalding.co.uk/gating-in-level-design/)

### Gating Design Principle

"The more vital and immediate use of a mechanic, the earlier you should show the player." Never give the player a new item and then have nothing related to it — players need immediate context to understand purpose.

---

## 8. Level Design Vocabulary

### Room Typologies (Single-Area Patterns)

#### Corridor
A straight-on linear progression through space — a hallway, river, canyon, or any space with a one-way trajectory through a predictable sequence. Corridors offer high authorship and control. They can be:

- **Accelerated** — Slopes, bright lighting, wide paths
- **Slowed** — Alcoves, dimmer lighting, narrow paths, environmental detail inviting observation

*P.T.* (2014) uses repeating hallways with tight sightline control to create dread through the corridor typology.

#### Valve (Connector)
A specific type of corridor that connects two major areas of a level. Valves serve a dual purpose: they provide transition space AND enable technical streaming (unloading one area's data while loading the next). Named after the company that popularized the concept, not the plumbing fixture.

#### Switchback / Hairpin
A dead-end corridor with a visible exit upon backtracking. Creates "brief confusion, mild sense of exploration and navigation" while maintaining designer control. The player goes in, hits a dead end, and returns — but the return path reveals something new (a door that opened, an enemy that spawned, an item that appeared).

#### Combat Bowl (Ring Around the Rosie)
A small open area with cover in the middle — usually full cover like a pillar or column — resulting in a spinning/rotating flow. Common in fast-paced combat for circle-strafing mechanics. Adding verticality and one-way drops enhances the combat bowl's tactical depth.

#### Arena / Point of Interest (POI)
An open area with several lanes of circulation and some cover in the middle. Arenas are non-linear spaces offering players multiple options in combat and opportunities to explore. They can include sandbox elements allowing unique tactical approaches and multiple completion methods.

In open-world design, POIs are large arenas anchored by a landmark with multiple entrances and exits. In single-player, arenas require gating to prevent early exits or enemy manipulation.

**Arena design principles (Michael Barclay):**
- Non-linear spaces with multiple combat and exploration options
- Well-defined borders preventing unintended escape
- Sandbox elements enabling personalized play styles
- Vantage points for overview, observation, planning, execution, and reward

### Level Typologies (Multi-Room Patterns)

#### Linear / String of Pearls
Rooms connected in a single sequence. Maximum authorial control, minimum player agency. Each room must be traversed in order.

#### Loopback
Linear progression that loops back on itself — the most common pattern in open-world dungeons and Metroidvania design. Maintains designer control while feeling structurally nonlinear. Subtle loops feel natural; overly convenient ones feel artificial.

Example: A dungeon where you progress through rooms A -> B -> C -> D, and D has a shortcut back to A, creating a circuit.

#### Hub-and-Spoke
A central area (hub) with extending passages (spokes). Players return to the hub between explorations. Creates a unifying identity but requires hub updates or transformations to avoid backtracking fatigue.

Gated versions unlock shortcuts progressively — early visits show locked doors; later visits with new abilities open new spokes.

Example: *BioShock 1's* Medical Pavilion — a central lobby with corridors branching to distinct areas.

#### Branch and Bottleneck
Multiple paths diverge from a common point and reconverge at a bottleneck before diverging again. Offers choice within structure. Players choose their route but all paths lead to the same progression gates.

#### Time Cave
Highly branching structure where choices lead to genuinely different outcomes. Rare in level design due to massive content requirements. More common in narrative design (interactive fiction, visual novels).

### Multiplayer-Specific Typologies

| Type | Description | Example |
|---|---|---|
| **Three Lane** | Two side lanes plus central connector; team-based standard | Most MOBA maps, *Call of Duty* maps |
| **Figure 8** | Symmetric layout with crossing paths | *Blood Gulch* (Halo CTF) |
| **Base/Spawn Room** | Safe areas where players join/respawn | Team-based shooters |
| **Connector/Pivot** | Routes between bases and objectives | Battlefield series |

### Gameplay Beat Vocabulary

| Term | Definition |
|---|---|
| **Beat** | A self-contained gameplay event or activity |
| **Encounter** | A specific challenge the player must overcome (usually combat) |
| **Set Piece** | An elaborate, memorable, often scripted gameplay moment |
| **Vantage Point** | An elevated position enabling overview, planning, and tactical advantage |
| **Hero Prop** | A key environmental structure requiring significant art/design resources |
| **Denial Space** | An area that obscures a goal, making reaching it more rewarding |
| **Wow Moment** | A scripted spectacle creating cinematic impact |
| **Hard Gate** | A one-way passage point blocking backtracking |
| **Valve** | A corridor connecting two major areas; often used for technical streaming |
| **Directed Sequence** | A linear scripted section controlling pacing tightly |
| **Exotic Gameplay** | A sequence using non-core mechanics for one level only |

### Spatial Design Terms

| Term | Definition |
|---|---|
| **Sightline** | A trajectory of empty space offering a view into another area |
| **Vista** | An exceptionally deep sightline providing an area overview |
| **Approach** | A path with a vista (you see the destination as you walk toward it) |
| **Weenie** | A large visual landmark that draws players toward it |
| **Breadcrumb** | A collectible or pickup placed to lure players along a path |
| **Cover (Half/Full)** | Obstacles protecting players from enemy fire (partial or complete) |
| **Cover (Hard/Soft)** | Solid protection vs. visual obscuration without protection |
| **Flanking Route** | An alternate path allowing approach from an unexpected angle |
| **Chokepoint** | A narrow passage forcing players into close proximity |
| **Dead End** | A path that terminates, requiring backtracking |

### Cover Design (Michael Barclay)

Cover is a critical element of encounter spaces. Key principles:

- Mix **full-height** and **half-height** hard cover (solid protection)
- Include **soft cover** (obscures but doesn't protect — bushes, smoke, curtains)
- Cluster strategically rather than scatter repetitively
- **"Rope swinging"** describes the risk/reward of moving between cover points — the space between cover matters as much as the cover itself
- Interior spaces need 3+ entry points, crossfire opportunities, and multiple exits

**Source:** [Typology — The Level Design Book](https://book.leveldesignbook.com/process/layout/typology) | [My Level Design Guidelines — Michael Barclay](https://mikebarclay.co.uk/my-level-design-guidelines/) | [Single Player Level Design Pacing — Pete Ellis](https://www.worldofleveldesign.com/categories/wold-members-tutorials/peteellis/level-design-pacing-gameplay-beats-part1.php)

---

## 9. The Kiss/Kill/Reward Loop

### Concept

The Kiss/Kill/Reward loop (also called the tension-release-reward cycle) describes the fundamental rhythm of player engagement within encounter design:

1. **Kiss** (Setup/Tease) — Present the player with a promise or preview of what's ahead. Show them the goal, the threat, or the prize. Build anticipation.
2. **Kill** (Challenge/Threat) — Force the player to engage with a challenge. Create tension through danger, skill requirements, resource pressure, or time constraints.
3. **Reward** (Payoff/Release) — Deliver satisfaction upon overcoming the challenge. This can be loot, story progression, a new ability, a spectacular view, or simply the relief of surviving.

### The Cycle in Practice

This loop operates at every scale:

**Micro scale (seconds):**
- See an enemy (kiss) → fight it (kill) → collect drops (reward)
- Spot a gap (kiss) → jump across (kill) → land safely with a coin (reward)

**Meso scale (minutes):**
- Enter a new area with visible treasure (kiss) → navigate through enemies and obstacles (kill) → reach the treasure room (reward)

**Macro scale (hours):**
- See the villain's fortress on the horizon (kiss) → battle through the game's levels (kill) → confront and defeat the final boss (reward)

### Connection to Pacing

The Kiss/Kill/Reward loop maps directly to the sawtooth intensity curve:

- **Kiss** = the rising edge (anticipation builds intensity)
- **Kill** = the peak (maximum engagement and tension)
- **Reward** = the falling edge (release and satisfaction)

The key insight: the reward phase is not just a payoff — it is also the kiss for the next cycle. The treasure you find in room 3 is both the reward for clearing room 3 and the teaser for what room 4 will demand of you.

### Reward Pacing

Offering mini-achievements gives players a sense of progress even during tougher moments. Reward pacing must match intensity pacing:

- **After high-intensity encounters:** Substantial rewards (new weapons, major story beats, significant resources)
- **After medium encounters:** Moderate rewards (collectibles, minor upgrades, environmental storytelling)
- **During exploration:** Small, frequent rewards (coins, health pickups, visual discoveries)

Constant rewards without challenge feel hollow. Constant challenge without reward feels punishing. The ratio matters.

**Source:** [Pacing and Progression in Game Design](https://www.bloodmooninteractive.com/articles/pacing-and-progression.html) | [Core Gameplay Loop Design](https://blog.gamedistribution.com/core-gameplay-loop-design-small-tweaks-big-engagement/) | [Pacing — The Level Design Book](https://book.leveldesignbook.com/process/preproduction/pacing)

---

## 10. Nintendo's Four-Step Method (Kishotenketsu)

### Origin

Kishotenketsu is a four-act narrative structure from Japanese, Chinese, and Korean storytelling traditions. The structure was introduced to Nintendo game design by Shigeru Miyamoto, who drew manga comics in his youth and applied the panel structure to level design.

The name comes from four kanji characters:
- **Ki** (起) — Introduction
- **Sho** (承) — Development
- **Ten** (転) — Twist (literally "turn")
- **Ketsu** (結) — Conclusion

### The Four Steps in Level Design

According to Koichi Hayashida (director of *Super Mario 3D Land* and *Super Mario Galaxy 2*), Nintendo structures each level around a single gameplay concept using four stages:

#### Step 1: Introduction (Ki)

Present the level's main mechanic. The player is provided a **safe place** to use it and understand it with **no risk** of suffering any penalty.

- First encounter with a new platform type, enemy, or environmental mechanic
- No enemies, no pits, no time pressure
- The player can experiment freely
- "First, you have to learn how to use that gameplay mechanic"

**Example:** In a level featuring rotating platforms, the first platform rotates slowly over safe ground.

#### Step 2: Development (Sho)

Develop the main mechanic by presenting it in different contexts. The player learns and understands different aspects of the concept.

- The mechanic appears in combination with basic challenges
- Slightly more complicated scenarios that build on the introduction
- Multiple variations reveal the mechanic's properties
- "The stage will offer you a slightly more complicated scenario in which you have to use it"

**Example:** The rotating platform now appears over a pit, or with coins placed to require specific timing.

#### Step 3: Twist (Ten)

Use the mechanic in an **unexpected way**. The player must use their knowledge to find a new solution. This is the heart of kishotenketsu — the surprise.

- The mechanic is combined with another mechanic in an unexpected way
- Or the mechanic behaves differently than expected
- Or the environment changes the context dramatically
- "Something crazy happens that makes you think about it in a way you weren't expecting"

Hayashida: "That 'ten' that really surprises people. That's something that has always been very close to our philosophy of level design."

**Example:** The rotating platform now carries enemies, or rotates in the opposite direction, or is invisible.

#### Step 4: Conclusion (Ketsu)

The player demonstrates mastery of the concept. The final challenge requires full understanding of the mechanic and its variations.

- Tests all knowledge gained in the level
- Often the hardest section, but fair because the player has been prepared
- May combine the level's mechanic with running, jumping, or other core skills
- "You get to demonstrate, finally, what sort of mastery you've gained over it"

**Example:** A gauntlet of rotating platforms over pits with enemies, requiring precise timing and all previously learned skills.

### Key Design Principle: One Concept Per Level

Each level maintains a clear, singular gameplay concept enforced rigorously from beginning to end. The level does one thing and does it thoroughly across all four stages. This constraint forces depth over breadth and ensures every level teaches something specific.

### Contrast with Western Three-Act Structure

| Aspect | Three-Act (Western) | Kishotenketsu (Nintendo) |
|---|---|---|
| **Driver** | Conflict and resolution | Surprise and development |
| **Core mechanic** | Dramatic tension | Juxtaposition |
| **Act 3** | Climax through confrontation | Twist through unexpected combination |
| **Act 4** | N/A (falling action in act 3) | Explicit conclusion/mastery demonstration |
| **Antagonist** | Required | Not required |

### Hakoniwa (Box Garden) — The Open-World Extension

While kishotenketsu governs linear levels, Nintendo uses **hakoniwa** ("miniature garden" or "box garden") for open-world design in games like *Super Mario Odyssey*. In hakoniwa design, the player is placed in a contained sandbox where multiple kishotenketsu sequences coexist as discoverable challenges. The player chooses which sequences to engage with and in what order.

### Application Beyond Mario

The kishotenketsu structure appears in *Zelda* dungeons (each dungeon introduces, develops, twists, and tests a specific item), *Pikmin* levels (each area introduces a new Pikmin type or mechanic), and has been adopted by studios worldwide as a framework for mechanic-focused level design.

**Source:** [The Secret to Mario Level Design](https://www.gamedeveloper.com/design/the-secret-to-i-mario-i-level-design) | [Nintendo's Four Step Stage Design — Nintendo Life](https://www.nintendolife.com/news/2015/03/video_nintendos_four_step_stage_design_is_why_you_love_super_mario_games_so_much) | [Kishotenketsu — Wikipedia](https://en.wikipedia.org/wiki/Kish%C5%8Dtenketsu) | [Kishotenketsu & Hakoniwa — Chris Norman](https://openedsource.medium.com/kish%C5%8Dtenketsu-hakoniwa-dd5a568da169)

---

## 11. Greyboxing Methodology

### Definition

A greybox (also called blockout, blockmesh, or whitebox) is a rough draft 3D level built from simple geometric shapes without polished art assets. The purpose is to prototype, test, and adjust the foundational spatial design before committing to detailed artwork.

The core economic principle: "It is 'cheap' to delete or rebuild some rough blockout geometry, but throwing away finalized art is 'expensive' and wasteful."

### When to Greybox

Greyboxing works best when spatial design drives the experience. It is less effective when:

- Art-dependent aesthetics are fundamental to the game's appeal
- Narrative pacing depends on environmental art quality
- Authentic spatial recreation (location scouting for realistic settings) is the primary design method

### The Greyboxing Workflow

#### Step 1: Sketch the Layout

Create a simple drawing showing space relationships and scale. This can be minimal — any sketch helps planning. The sketch is not the level; it is a thinking tool.

#### Step 2: Establish Base Elements

- Create a ground plane with a gridded texture (for scale reference)
- Add a humanoid scale figure to establish consistent proportions
- Build initial walls at 150-200% of the scale figure's height
- Use contrasting colors or textures for different planes (floor vs. wall vs. ceiling)

#### Step 3: Rapid Playtesting

- Walk through the space **in-engine** with full gravity and collision
- **Never** fly around in editor mode — this will not reveal the player experience
- Evaluate three things immediately:
  - **Massing:** Do the shapes make visual sense? Do spaces feel right?
  - **Metrics:** Can the player fit through every door and passage?
  - **Flow:** Does movement feel appropriately paced?

"You can't playtest a design document or a layout sketch, but you can playtest a blockout."

#### Step 4: Iterate Based on Findings

- Freely delete, rebuild, or restructure sections
- Respond to playtest observations without attachment to original plans
- Don't be precious — the whole point is that greybox geometry is disposable

#### Step 5: Continuous Iteration

Repeat building -> playtesting -> modifying throughout development. Allow the design to evolve based on real player movement feedback. "We are making new iterations that build off of the strengths of the previous version."

### Construction Methods

| Method | Best For | Limitations | Tools |
|---|---|---|---|
| **Primitives** | Quick initial blockout | Limited for complex architecture | Built-in engine tools |
| **Brushes / Low-Poly Modeling** | Controlled, handmade geometry | Slower iteration than primitives | ProBuilder (Unity), TrenchBroom |
| **Modular Kit** | Architectural consistency | Requires pre-made pieces | Asset store kits, grid snapping |
| **Sculpting** | Organic terrain | Poor for buildings | Built-in terrain tools |
| **Splines** | Roads, rivers, bridges | Can distract beginners | Unreal (built-in), Unity (plugins) |

**Grid sizing:** Use a grid based on player width (e.g., 32-64 units in Doom/Quake-derived engines). The grid ensures consistent spacing and modularity.

**Why not external 3D tools (Blender, Maya, SketchUp)?** They significantly slow the playtesting iteration cycle. The value of greyboxing comes from building and testing in rapid succession — exporting from external tools breaks that loop.

### Common Mistakes

**Scale problems (most frequent):**
- Use multiple scale figures throughout construction
- Playtest more frequently to catch scaling issues early
- If too small: expand outmost walls
- If too large: compress or remove unnecessary rooms

**Blank canvas anxiety:**
- Follow a layout sketch
- Build one simple room as a starting point
- Return later if overwhelmed

**Over-detailing too early:**
- Resist the urge to add art before the layout is proven
- Details distract from spatial problems
- "Sculpting is often a distraction for beginners"

**Flying instead of playing:**
- Always test as the player would experience it
- Editor flythrough gives a false sense of space
- Walk. Jump. Crouch. Test every metric.

### Transition to Final Art

After blockout validation, the level progresses through:

1. **Scripting pass** — Adding interactive systems, triggers, events
2. **Lighting pass** — Atmospheric refinement, wayfinding support
3. **Art pass** — Blockout shapes receive detailed texturing and modeling

Blockout geometry often transforms dramatically during the art pass. A grey block becomes a stack of barrels, or gets deleted entirely based on insights gained during playtesting. The blockout is a scaffold, not a foundation.

### Design Philosophy

The blockout will surprise you as it develops. Embrace unexpected changes that emerge through playtesting rather than rigidly following pre-production plans. Iteration is central — each version builds on the strengths of the previous version while correcting its weaknesses.

**Source:** [Blockout — The Level Design Book](https://book.leveldesignbook.com/process/blockout) | [How to Graybox/Blockout a 3D Video Game Level](https://www.blog.radiator.debacle.us/2017/09/how-to-graybox-blockout-3d-video-game.html) | [What is Greyboxing?](https://jackw-gamedesign.tumblr.com/post/139960850160/what-is-greyboxing) | [3D Level Design Workflow Explained](https://hadiosh.com/3d-level-design-workflow-explained-story-whiteboxing-worldbuilding/)

---

## 12. Level Design Documentation

### The Documentation Pipeline

Level design documentation follows a five-phase pipeline, each progressively more detailed:

```
Pre-Production → Parti Thumbnails → Bubble Diagrams → Floor Plans → Gameplay Markup
```

### Phase 1: Pre-Production Planning

Establish experience goals and pacing beats before any visual design begins. Define:

- What emotion should this level evoke?
- What mechanics does this level introduce or test?
- Where does this level sit in the overall game pacing?
- What is the critical path?
- What are the key gameplay beats?

### Phase 2: Parti Thumbnails

Generate 5-10 small conceptual sketches exploring core structural ideas. Parti (from "parti pris" — a guiding idea) thumbnails capture the essential spatial concept in tiny drawings. They answer: "What is the fundamental spatial idea of this level?"

Examples of parti concepts:
- A spiral ascending a tower
- A hub with four radiating corridors
- A figure-8 loop crossing over itself
- A linear canyon opening into an arena

### Phase 3: Bubble Diagrams

A bubble diagram is a simple map of the whole level — circles representing areas and arrows showing flow and connections between them. It is the most important early documentation tool.

#### How to Create Bubble Diagrams

1. Draw a bubble (circle) for each area in the level
2. Label each bubble with the area's name or function
3. Draw arrows to show connections, flow direction, and emphasis
4. Indicate relative size through bubble diameter
5. Mark gates, locks, and progression requirements

#### Bubble Diagram Best Practices

- **Draw at least 3** to imagine multiple arrangements and sizes
- "A bad bubble diagram is good. That means you found the design problem early."
- Focus on proportion and relationship, not detail
- What needs to connect to what? This is about spatial logic, not visual design
- Don't worry about geometry or architecture yet

### Phase 4: Floor Plans

A floor plan is a top-down drawing with walls, floors, doorways, and key features. The transition from bubble diagram to floor plan is where abstract relationships become concrete spatial arrangements.

#### Floor Plan Best Practices

- **START BIG** — Use the entire page. Begin with big main shapes.
- Gradually work down to smaller features like doors and windows
- Use rectangular geometry aligned to grids (~90% of corners at 90 degrees)
- Employ multiple line weights to differentiate wall types
- Shade floor areas to distinguish rooms from corridors
- Draw with pen or pencil for quick iteration
- For vertical complexity, supplement with isometric or perspective sketches

### Phase 5: Gameplay Markup

Annotate the floor plan with player experience information:

#### What to Mark

- **Flow arrows** — Critical path for single-player; spawn areas and circulation for multiplayer
- **Area labels** — Named landmarks enabling team communication and callouts
- **Beat numbers** — Numbered gameplay events along the critical path
- **Object placement** — Vital objectives, NPCs, hazards, and collectibles
- **Design notes** — Written intentions explaining design rationale
- **Gate locations** — Where and what type of gating mechanisms are used
- **Elevation changes** — Stairs, ramps, drops, and vertical transitions

#### Markup Principle

"Don't clutter your layout drawing with unnecessary design features." Layout drawings prioritize core experience goals over architectural fidelity. Mark what matters for gameplay, not what matters for art.

### Beat Sheets

Simple text lists or project boards arranging narrative and gameplay events in sequence. A beat sheet is the textual companion to the bubble diagram — it lists WHAT happens, while the bubble diagram shows WHERE it happens.

Example beat sheet for a dungeon level:
```
1. Enter through destroyed gate (Explore)
2. First enemy patrol — 3 grunts (Combat)
3. Find locked door requiring keycard (Puzzle)
4. Navigate collapsed hallway (Explore)
5. Mini-boss guarding keycard (Combat/Set Piece)
6. Return to locked door with keycard (Explore)
7. Boss arena beyond door (Combat/Set Piece)
8. Exit through opened shortcut to hub (Explore)
```

### Flowcharts

Visual diagrams showing cause-effect logic between beats. Useful for:

- Puzzle games with multiple solutions
- Branching narrative levels
- Levels where player choices affect routing
- Complex gate dependencies (key A opens door B which reveals key C)

### Intensity Graphs

Plot beats against player metrics (typically time vs. intensity). The intensity score is subjective — "just a gut feeling" — rather than a precise measurement. Intensity encompasses suspense, player stakes, and engagement, not merely difficulty.

Create the graph by:
1. List beats along the X-axis (time)
2. Assign each beat an estimated intensity (1-10) on the Y-axis
3. Connect the dots
4. Evaluate the resulting curve against the sawtooth ideal
5. Adjust beat sequence, duration, and intensity to improve the curve

### Documentation Limitations

A critical caveat from The Level Design Book: "You can't playtest a document; design docs never survive reality." Documentation establishes shared language and initial direction, but must yield to actual gameplay iteration. Many experienced level designers skip directly from pre-production to blockout, treating the engine as their sketchbook.

"A layout drawing cannot tell you if your level works, only a blockout and playtest can begin answering that question. A layout is NOT a level; the player never plays your drawing."

**Source:** [Layout — The Level Design Book](https://book.leveldesignbook.com/process/layout) | [A Beginner's Guide to Designing Video Game Levels — Envato Tuts+](https://code.tutsplus.com/a-beginners-guide-to-designing-video-game-levels--cms-25662t) | [Game Level Design Template — Milanote](https://milanote.com/templates/game-design/level-design)

---

## 13. Source Index

### Primary Reference

- [The Level Design Book](https://book.leveldesignbook.com/) — Open-source, community-maintained textbook covering the entire level design process. The single most comprehensive free resource on the topic.

### Articles and Tutorials

- [Ten Principles of Good Level Design (Part 1) — Dan Taylor, Gamedeveloper.com](https://www.gamedeveloper.com/design/ten-principles-of-good-level-design-part-1-)
- [Ten Principles of Good Level Design (Part 2) — Dan Taylor, Gamedeveloper.com](https://www.gamedeveloper.com/design/ten-principles-of-good-level-design-part-2-)
- [The Secret to Mario Level Design — Gamedeveloper.com](https://www.gamedeveloper.com/design/the-secret-to-i-mario-i-level-design)
- [What Mario Learned from Mickey Mouse Part 3: Weenies — Gamedeveloper.com](https://www.gamedeveloper.com/design/what-mario-learned-from-mickey-mouse---part-3-decision-making-and-weenies)
- [7 Introductory Levels That All Game Developers Should Study — Gamedeveloper.com](https://www.gamedeveloper.com/design/7-introductory-levels-that-all-game-developers-should-study)
- [Examining Gating in Game Design — Gamedeveloper.com](https://www.gamedeveloper.com/design/examining-gating-in-game-design)
- [Gameplay Fundamentals Revisited: Harnessed Pacing & Intensity — Gamedeveloper.com](https://www.gamedeveloper.com/design/gameplay-fundamentals-revisited-harnessed-pacing-intensity)
- [The Art and Science of Pacing and Sequencing Combat Encounters — Gamedeveloper.com](https://www.gamedeveloper.com/design/the-art-and-science-of-pacing-and-sequencing-combat-encounters)
- [Examining Game Pace: How Single-Player Levels Tick — Gamedeveloper.com](https://www.gamedeveloper.com/design/examining-game-pace-how-single-player-levels-tick)
- [Addressing Conflict: Tension and Release in Games — Gamedeveloper.com](https://www.gamedeveloper.com/design/addressing-conflict-tension-and-release-in-games)
- [Level Design: Understanding a Level — Jonathon Wilson, Gamedeveloper.com](https://www.gamedeveloper.com/design/level-design-understanding-a-level)

### Professional Designer References

- [My Level Design Guidelines — Michael Barclay](https://mikebarclay.co.uk/my-level-design-guidelines/)
- [Single Player Level Design Pacing and Gameplay Beats (Parts 1-3) — Pete Ellis, World of Level Design](https://www.worldofleveldesign.com/categories/wold-members-tutorials/peteellis/level-design-pacing-gameplay-beats-part1.php)
- [Technical Game Design: Gating](https://technicalgamedesign.blogspot.com/2011/04/gating.html)
- [Gating in Level Design — SaraJS](https://shaunspalding.co.uk/gating-in-level-design/)
- [The Narrative Toolbox for Level Designers — Corben Gilbert](https://www.corbengilbert.com/level-design-toolbox)

### Case Studies and Analysis

- [Analyzing Super Mario's Level and Tutorial Design — Abhishek Iyer, Medium](https://medium.com/swlh/the-perfect-game-tutorial-analyzing-super-marios-level-design-92f08c28bdf7)
- [The UX of Super Mario Bros. — Crooked Pixels](https://crookedpixels.com/the-ux-of-super-mario-bros-three-concepts-found-in-good-level-design/)
- [What Mega Man X Teaches Us About Learning Design — TXDLA](https://www.txdla.org/mega-man-x-intuitive-learning-design-lessons/)
- [Mega Man X's Tutorial Is The Perfect Intro — Nintendo Life](https://www.nintendolife.com/features/soapbox-mega-man-xs-tutorial-is-the-perfect-intro-to-capcoms-sublime-sub-series)
- [How to Design Levels With the Super Mario World Method — Envato Tuts+](https://gamedevelopment.tutsplus.com/articles/how-to-design-levels-with-the-super-mario-world-method--cms-25177)

### Narrative and Structure

- [Kishotenketsu — Wikipedia](https://en.wikipedia.org/wiki/Kish%C5%8Dtenketsu)
- [Kishotenketsu & Hakoniwa: How Nintendo Inspires My Designs — Chris Norman, Medium](https://openedsource.medium.com/kish%C5%8Dtenketsu-hakoniwa-dd5a568da169)
- [Kishotenketsu: The Nintendo Formula for Level Design — Kitsune Blog](http://kitsunethegame.blogspot.com/2016/03/kishotenketsu-nintendo-formula-for.html)
- [Structured Level Design and the Loss of Game Structure — Oakleaf Games](https://oakleafgames.wordpress.com/2015/03/18/structured-level-design-loss-game-structure/)

### Theme Park and Architecture

- [Theory of Theme Parks: Wayfinding — The Weenie](http://theoryofthemeparks.blogspot.com/2015/08/wayfinding-in-themed-design-weenie.html)
- [Disneyland — The Level Design Book](https://book.leveldesignbook.com/studies/irl/disneyland)
- [Level Design: Views and Vistas — Envato Tuts+](https://code.tutsplus.com/level-design-views-and-vistas--cms-25036a)

### Greyboxing and Workflow

- [How to Graybox/Blockout a 3D Video Game Level — Radiator Blog](https://www.blog.radiator.debacle.us/2017/09/how-to-graybox-blockout-3d-video-game.html)
- [3D Level Design Workflow Explained — Hadiosh](https://hadiosh.com/3d-level-design-workflow-explained-story-whiteboxing-worldbuilding/)
- [What is Greyboxing? — Jack Chats Game Design](https://jackw-gamedesign.tumblr.com/post/139960850160/what-is-greyboxing)
- [Quick Start Guide to Level Blockouts and Greyboxing in UE5 — The Indie Dev Professor](https://theindieprofessor.wordpress.com/2024/11/20/quick-start-guide-to-level-blockouts-and-greyboxing-in-ue5/)
- [Grayboxing — Practical Game Design (O'Reilly)](https://www.oreilly.com/library/view/practical-game-design/9781787121799/7a35ab2c-b96b-447c-9bec-135031af1122.xhtml)

### Additional Resources

- [Composition in Level Design — LEVEL-DESIGN.org](http://level-design.org/?page_id=2274)
- [Understanding Flow in Level Design — Mannan Soni, Medium](https://medium.com/@wolfzzyy/understanding-flow-in-level-design-d1dbbbb7a9b9)
- [World of Level Design — Tutorials and Resources](https://www.worldofleveldesign.com/categories/cat-level-design.php)
- [Mastering Level Design Fundamentals — Number Analytics](https://www.numberanalytics.com/blog/mastering-level-design-fundamentals)
- [Art of Game Level Design — EJAW](https://ejaw.net/secrets-of-great-game-level-design-tips-and-techniques-for-creating-engaging-levels/)
- [Game Level Design: Tips, Process, and Best Practices — 300Mind Studio](https://300mind.studio/blog/game-level-design-guide/)
- [Pacing and Progression in Game Design — Blood Moon Interactive](https://www.bloodmooninteractive.com/articles/pacing-and-progression.html)
- [Mastering Gating in Game Design — Number Analytics](https://www.numberanalytics.com/blog/ultimate-guide-gating-game-design)
- [The Lock and Key Design Pattern — How to Make an RPG](https://howtomakeanrpg.com/r/a/what-is-the-lock-and-key-design-pattern.html)
- [The Hidden Genius Behind Hollow Knight's Terrain Design — Ludonauta](https://ludonauta.itch.io/platformer-essentials/devlog/1084669/the-hidden-genius-behind-hollow-knights-terrain-design)
- [Instructive Level Design — TV Tropes](https://tvtropes.org/pmwiki/pmwiki.php/Main/InstructiveLevelDesign)
- [Level Design Workshop Section Three: Pacing (GDC China 2014)](https://media.gdcvault.com/gdcchina14/presentations/833762_JoelBurgess_MattScott_LeePerry_3_Pacing_EN.pdf)
- [Intensity Ramps — Chaotic Stupid](http://www.chaoticstupid.com/trinity-6-intensity-ramps/)

### GDC and Academic

- [Principles of Level Design — Tech Valley Game Space (PDF)](https://www.techvalleygamespace.org/wp-content/uploads/2021/04/Principles-of-Level-Design.pdf)
- [Level Design Workshop: Pacing (GDC China 2014, Joel Burgess / Matt Scott / Lee Perry)](https://media.gdcvault.com/gdcchina14/presentations/833762_JoelBurgess_MattScott_LeePerry_3_Pacing_EN.pdf)
