# Game UI/UX Design and Level Design — Comprehensive Research

**Date:** 2026-03-21
**Domain:** Game Development — Series Entry #23
**Confidence:** High (multi-source synthesis, primary documentation reviewed)
**Cynefin:** Complicated (established patterns, requires expertise to apply well)

---

## Table of Contents

1. [Game UI Design](#game-ui-design)
   - [The Four UI Types](#the-four-ui-types)
   - [HUD Design](#hud-design)
   - [Menu Design](#menu-design)
   - [Game Typography](#game-typography)
   - [Color Theory for Games](#color-theory-for-games)
   - [Accessibility in Game UI](#accessibility-in-game-ui)
2. [Level Design](#level-design)
   - [Core Principles](#core-principles)
   - [Pacing and Flow](#pacing-and-flow)
   - [Level Design by Genre](#level-design-by-genre)
   - [Level Design Tools](#level-design-tools)
   - [Level Design Process](#level-design-process)
3. [Godot UI System](#godot-ui-system)
   - [Control Node Hierarchy](#control-node-hierarchy)
   - [Layout System](#layout-system)
   - [Theme System](#theme-system)
   - [Focus and Navigation](#focus-and-navigation)
   - [Input Handling](#input-handling)
4. [Sources](#sources)

---

## Game UI Design

### The Four UI Types

Game UI is categorized into four fundamental types based on two axes: whether the element exists in the game world (diegesis) and whether the element exists in the story narrative (narrative).

#### 1. Diegetic UI

**Definition:** UI elements that exist within the game world and are visible to both the player and the character. The character can see, interact with, and acknowledge these elements.

**Canonical Example — Dead Space:**
- **Health spine:** Isaac Clarke's RIG suit displays health as a segmented bar running down his spine. The character wears it; enemies can see it; it's a physical object in the world.
- **Stasis meter:** Displayed as a semicircular gauge on the RIG suit's back.
- **Ammo counter:** Projected as a hologram from the weapon itself — not a floating HUD number, but a literal in-world projection.
- **Inventory/Map/Menu:** All projected as holograms from Isaac's suit. The game never pauses — enemies can attack while you browse inventory. This is because the menu exists *in the game world*, not in an abstract UI layer.

**Other Examples:**
- **Fallout (Pip-Boy):** Wearable computer on the character's arm. The player looks at the device in-world.
- **Metro 2033 (Watch):** Wristwatch showing time and radiation levels. The player physically raises their wrist to check it.

**Design Principles for Diegetic UI:**
- **Consistency:** Must match the game's lore, technology level, and visual style
- **Functionality:** Information must still be *clear* despite being embedded in the world
- **Integration:** Should feel like a natural environmental extension, not a HUD element glued to a 3D object
- **Feedback:** Must provide immediate, understandable responses to player interaction
- **Key insight:** "A well-designed diegetic interface is invisible. It enhances the player's experience without drawing attention to itself."

**Tradeoffs:**
Dead Space's diegetic approach succeeded because it served the horror genre — never breaking immersion means never breaking tension. The Callisto Protocol (2022) attempted similar diegetic UI but failed in key areas: readability suffered in fast combat, and the health indicator lacked the clarity of Dead Space's segmented spine bar. Lesson: diegetic UI must prioritize *legibility under stress*.

#### 2. Non-Diegetic UI (Traditional HUD)

**Definition:** UI elements overlaid on the screen that exist outside the game world. The character cannot see or acknowledge them. This is the most common UI type.

**Examples:**
- Health bars in the corner of the screen
- Ammo counters as floating numbers
- Minimaps
- Crosshairs
- Score displays
- Traditional RPG stat panels

**When to use:** When information density is high, when the game is fast-paced and players need instant readability, or when the genre convention supports it (fighting games, RTS, MOBAs).

#### 3. Spatial UI

**Definition:** UI elements that exist in the game's 3D/2D space but are *not* acknowledged by characters. They break the fourth wall by existing in-world but only for the player's benefit.

**Examples:**
- Floating health bars above enemies' heads
- Waypoint markers floating in 3D space
- Name tags above NPCs
- Interaction prompts ("Press E to open")
- Item rarity glow effects
- Path trails (like Fable's golden breadcrumb trail)

**Design consideration:** Spatial UI can feel immersion-breaking if overused. Best when used selectively for critical gameplay information that would be ambiguous without it.

#### 4. Meta UI

**Definition:** UI elements that affect the player's screen/perception but are not visible to the character and don't exist as objects in the game world. They represent the player's *experience* of the game state.

**Examples:**
- Screen blood splatter when damaged (the character doesn't see red on their face)
- Screen shake on impacts
- Color desaturation when low on health
- Motion blur during speed boosts
- Vignette darkening at screen edges during stealth
- Screen cracking effects in racing games
- Frost on screen edges in cold environments

**Design consideration:** Meta UI is powerful for *feel* — it communicates state through sensation rather than information display. Best combined with other UI types rather than used alone.

### HUD Design

#### Information Hierarchy

Organize HUD elements by criticality:

| Priority | Category | Examples | Visibility |
|----------|----------|----------|------------|
| **Critical** | Survival stats | Health, ammo, shields, stamina | Always visible |
| **Important** | Navigation/context | Minimap, objective markers, compass | Visible by default, can toggle |
| **Secondary** | Status effects | Buffs, debuffs, cooldown timers | Visible when relevant |
| **Contextual** | Interaction | "Press X to interact", loot prompts | Appear on proximity/context |
| **Optional** | Information | FPS counter, coordinates, damage numbers | Player-toggled |

#### Progressive Disclosure in HUD Design

The strongest HUD design principle: **show only what the player needs right now.**

- Display health/ammo at all times during combat
- Hide or minimize HUD during exploration or cutscenes
- Show interaction prompts only when the player is near an interactive object
- Display cooldown timers only for abilities that are cooling down
- Reveal minimap details progressively (fog of war)

#### Adaptive HUD Patterns

Modern games increasingly use adaptive HUDs that respond to game state:

- **Auto-hide when safe:** HUD elements fade out when the player is in a safe area, out of combat, or not taking damage. They reappear on combat entry or damage.
- **Contextual expansion:** The HUD expands when relevant — e.g., the ammo counter becomes more prominent when ammo is low.
- **Skill-based adaptation:** Beginners see simplified layouts; advanced players get more complex stat tracking. This mirrors adaptive difficulty but applied to UI density.
- **Customizable HUD:** Let players toggle, resize, reposition, and adjust opacity of individual HUD elements.

#### Minimalist vs. Maximalist Approaches

**Minimalist (e.g., Journey, Inside, Limbo):**
- No visible HUD at all — game state communicated through world design, animation, and meta UI
- Works for: atmospheric/narrative games, puzzle games, games with simple mechanics
- Risk: players may miss critical information

**Maximalist (e.g., World of Warcraft, EVE Online, Destiny 2):**
- Dense information display with multiple panels, bars, cooldowns, buffs, party status
- Works for: MMOs, strategy games, competitive games where information is advantage
- Risk: overwhelming new players, screen clutter

**Balanced (most action games):**
- Core stats visible, contextual information on demand
- This is the default for most indie games — enough info to play, not so much it overwhelms

### Menu Design

#### Main Menu

The first screen the player sees. Must accomplish:

1. **Start/Continue game** — most prominent action
2. **Settings/Options** — audio, video, controls, accessibility
3. **Credits** — legally and ethically required
4. **Quit/Exit** — always accessible

**Design patterns:**
- **Atmospheric main menu:** Background is a scene from the game (animated or static). Sets mood before gameplay begins. Examples: Halo's ring vista, Skyrim's mountain peaks, Hollow Knight's rain scene.
- **Interactive main menu:** Player can walk around or interact with objects that serve as menu options. Example: Little Nightmares, where the menu is a room the character inhabits.
- **Minimalist main menu:** Title, a few options, clean typography. Works for games that want to get players into gameplay fast.
- **Progressive main menu:** Menu changes based on game progress (new backgrounds, new music, new options unlocking). Celeste changes its mountain scene as you complete chapters.

#### Pause Menu

Must be **instant** and **reliable**. Players pause for urgent real-world reasons.

Requirements:
- Resume (most prominent)
- Settings access (without returning to main menu)
- Save (if applicable)
- Quit to main menu
- Quit to desktop (PC only — console certification may require specific flows)

Design notes:
- Dim or blur the game behind the pause menu — confirms the game is paused
- Show current game state (chapter, location, play time) for orientation
- In multiplayer: pause may not stop the game — make this clear visually

#### Settings Menus

Organized by category:

**Audio:**
- Master volume
- Music volume
- SFX volume
- Voice/dialogue volume (separate from SFX — accessibility requirement)
- Subtitle toggle and options

**Video/Display:**
- Resolution, window mode (fullscreen/windowed/borderless)
- VSync, frame rate cap
- Brightness/gamma
- Quality presets (low/medium/high/ultra)

**Controls:**
- Key/button remapping
- Sensitivity sliders (look, aim)
- Invert Y-axis toggle
- Controller vibration toggle and intensity
- Dead zone adjustment
- Dynamic button prompts (show correct icons for current input device)

**Accessibility** (see dedicated section below)

**Gameplay:**
- Difficulty selection
- HUD customization
- Language selection
- Colorblind mode (should also be in Accessibility)

#### Inventory and Equipment Screens

**Grid-based inventory** (Resident Evil 4, Diablo): Items occupy tiles on a grid. Forces spatial management decisions. Visual and tactile — players "see" their inventory.

**List-based inventory** (most RPGs): Scrollable list with icons. Faster to navigate with keyboard/controller. Better for large item counts.

**Paper doll equipment** (Dark Souls, Skyrim): Character silhouette with equipment slots. Drag/click items to equip. Provides visual feedback of current loadout.

**Wheel/radial menu** (Zelda: Breath of the Wild, GTA): Quick-access wheel for consumables or weapons. Optimized for controller. Time-slowdown during selection is common.

#### Save/Load Interfaces

- Show **screenshot thumbnails** with each save — visual recognition is faster than reading text
- Display **timestamp, play time, chapter/location** metadata
- Support both **autosave** (background, periodic) and **manual save** (player-initiated)
- **Confirm destructive actions** — "Overwrite this save?" with clear yes/no
- Loading screens: use **progress indicators**, **gameplay tips**, or **lore snippets** to reduce perceived wait time

#### Menu Navigation Across Input Methods

Menus must work seamlessly across:
- **Keyboard:** Arrow keys or WASD for navigation, Enter/Escape for confirm/back
- **Mouse:** Click targets must be large enough, hover states for feedback
- **Controller:** D-pad navigation, A/B for confirm/back, bumpers for tab switching
- **Touch:** Large tap targets (minimum 44x44pt per Apple HIG), swipe for scrolling

**Dynamic input icons:** Detect the active input device and swap button prompt icons in real time. If the player touches a controller, show Xbox/PlayStation icons. If they press a key, switch to keyboard glyphs. Never show "Press A" when the player is using keyboard.

### Game Typography

#### Bitmap and Pixel Fonts for Retro Games

Pixel fonts render each character on a fixed pixel grid, creating the sharp, blocky aesthetic of 8-bit and 16-bit era games. They are essential for retro-styled games and remain popular in indie development.

**Popular pixel fonts:**
| Font | Size | Style | License | Source |
|------|------|-------|---------|--------|
| **m5x7** | 5x7px | Minimal, elegant | Free | Daniel Linssen (itch.io) |
| **m3x6** | 3x6px | Ultra-compact | Free | Daniel Linssen (itch.io) |
| **m6x11** | 6x11px | Larger variant | Free | Daniel Linssen (itch.io) |
| **Press Start 2P** | 8x8px | Namco arcade style | OFL | Google Fonts |
| **Pixel Operator** | Various | Proportional + mono | Free | Jayvee Enaguas |
| **Monogram** | 5x7px | Elegant monospace | Free | datagoblin (itch.io) |

**When to use pixel fonts:**
- Retro-styled games targeting a nostalgic aesthetic
- Games with low-resolution rendering (pixel art style)
- UI elements that need to align perfectly with pixel-art game assets
- When file size matters (bitmap fonts are tiny)

**Anti-aliasing warning:** Pixel fonts must be rendered at integer multiples of their native size (1x, 2x, 3x...). Non-integer scaling introduces blurring that destroys readability. In Godot, set texture filtering to "Nearest" for pixel fonts.

#### Variable and Modern Fonts

For games with higher-resolution rendering or modern aesthetics:

- **Sans-serif** families (Roboto, Inter, Noto Sans) for clean UI text
- **Serif** families for fantasy/historical themes
- **Monospace** for terminal/hacker aesthetics, damage numbers, or code-themed games
- **Custom display fonts** for titles and headers — unique identity

**Font rendering considerations:**
- SDF (Signed Distance Field) fonts render crisply at any size and scale — ideal for games with dynamic text sizing. Godot supports SDF font rendering natively.
- MSDF (Multi-channel SDF) provides even sharper rendering at small sizes.

#### Readability Guidelines

- **Minimum font size:** 28px at 1080p for body text (equivalent to ~14pt at a typical TV viewing distance of 6-10 feet). Xbox Accessibility Guidelines recommend this minimum.
- **Line length:** 45-75 characters per line for readability.
- **Line spacing:** 120-150% of font size.
- **Contrast ratio:** WCAG AA requires 4.5:1 for normal text, 3:1 for large text. Games should aim higher because of environmental visual noise.
- **Background handling:** Text over dynamic backgrounds needs a semi-transparent backing panel or outline/shadow to maintain readability.

#### Localization Considerations

- **CJK characters (Chinese, Japanese, Korean):** Require significantly more horizontal space. UI layouts must accommodate text expansion of 30-100% over English.
- **RTL scripts (Arabic, Hebrew):** Entire UI layout may need to mirror. Menu navigation direction reverses.
- **Diacritics and accents:** Ensure vertical space accommodates characters like Å, Ö, ñ, ç.
- **String length:** German and Russian text is typically 30-40% longer than English. Design UI to handle text overflow gracefully (truncation with tooltip, or auto-sizing).

### Color Theory for Games

#### Color Schemes

| Scheme | Definition | Game Use | Example |
|--------|-----------|----------|---------|
| **Complementary** | Opposite colors on the wheel (red-green, blue-orange) | High contrast, dramatic tension | Portal (blue/orange portals) |
| **Analogous** | Adjacent colors (green, teal, blue) | Harmonious, natural environments | Journey (warm desert palette) |
| **Triadic** | Three evenly spaced colors | Vibrant, balanced | Splatoon (bright tri-color teams) |
| **Monochromatic** | Single hue, varying saturation/value | Mood-focused, atmospheric | Limbo (greyscale), Inside |
| **Split-complementary** | Base + two adjacent to its complement | Less tension than complementary, still vibrant | Celeste (blue protagonist, warm/cool level contrast) |

#### Color as Communication

Color is one of the fastest channels for conveying game state — faster than text, faster than icons, faster than animation.

**Universal conventions (use these — players expect them):**
- **Red** = danger, damage, enemy, health loss, low resources, stop
- **Green** = health, healing, safe, go, positive status, nature
- **Blue** = mana, energy, water, cold, shields, ally indicators
- **Yellow/Gold** = coins, treasure, collectibles, caution, important items
- **White** = neutral, purity, common rarity, snow/ice
- **Purple** = magic, rare items, corruption, arcane
- **Orange** = fire, warmth, legendary rarity, urgency

**Item rarity color ladders** (a near-universal convention originating from Diablo/WoW):
1. White/Grey — Common
2. Green — Uncommon
3. Blue — Rare
4. Purple — Epic
5. Orange/Gold — Legendary

#### Cultural Color Meanings

Be aware when localizing:
- **Red:** Western = danger/passion. Chinese = luck/prosperity/celebration. Japan = life/vitality.
- **White:** Western = purity/peace. East Asian cultures = death/mourning.
- **Yellow:** Western = caution/happiness. Some Asian cultures = royalty/sacred.
- **Green:** Western = nature/go. Some Middle Eastern cultures = sacred (Islam).

#### Color for Mood and Atmosphere

| Mood | Palette Strategy | Examples |
|------|-----------------|----------|
| **Horror** | Dark, desaturated, high contrast for jump scares. Greens and sickly yellows for unease. | Resident Evil, Silent Hill |
| **Joy/Whimsy** | Bright, saturated, warm colors. High value range. | Mario, Kirby, A Short Hike |
| **Mystery** | Cool blues, purples, deep shadows. Low-key lighting. | Outer Wilds, What Remains of Edith Finch |
| **Action/Intensity** | High contrast, reds and oranges, motion-suggesting palettes | Doom, Hades |
| **Melancholy** | Muted, cool tones. Low saturation. Greys with subtle color. | Gris, Rain World |
| **Sci-fi** | Neon accents on dark backgrounds. Cyan, magenta, electric blue. | Cyberpunk 2077, Hyper Light Drifter |

#### Visual Hierarchy Through Color

Use color contrast to direct player attention:

1. **Highest contrast** = most important (interactable objects, enemies, hazards)
2. **Medium contrast** = secondary (NPCs, collectibles, UI elements)
3. **Lowest contrast** = background/environment (readable but not attention-stealing)

**Value (lightness/darkness) is more important than hue** for hierarchy. A bright object on a dark background draws the eye regardless of color. This is why colorblind-safe design works when you design with value contrast first.

**Mirror's Edge** is the textbook example: the entire game world is clean white, and traversable/interactive objects are painted bright red. The color contrast instantly communicates "go here" without any HUD overlay.

### Accessibility in Game UI

#### Xbox Accessibility Guidelines (XAGs) — Key UI-Related Guidelines

The XAGs are the industry standard, developed with the Gaming & Disability Community. Version 3.2 (June 2023). Key UI-related guidelines:

| XAG # | Topic | Summary |
|-------|-------|---------|
| 101 | Text display | Minimum text size, font readability, text scaling options |
| 102 | Contrast | Minimum contrast ratios for text and UI elements |
| 103 | Additional channels | Don't convey info by color/sound alone — provide redundant channels |
| 107 | Input | Support remappable controls, multiple input methods |
| 112 | UI navigation | Logical, consistent navigation order across all menus and gameplay |
| 113 | UI focus handling | Clear focus indicators for keyboard/controller navigation |
| 114 | UI context | Screen narration, element labeling for screen readers |
| 116 | Time limits | Don't force time-critical UI decisions (or provide extensions) |
| 120 | Screen narration | Full screen reader support for menus, installers, setup flows |
| 121 | Subtitles & captions | Customizable subtitles (size, background, speaker colors) |

**From the XAGs — critical implementation points:**
- From initial launch, all pathways to accessibility settings must be fully accessible
- UI navigation order must be logical and consistent across the full game
- All aspects of the game must be navigable by multiple inputs (mouse, eye gaze, voice, keyboard, controller)

#### Game Accessibility Guidelines (gameaccessibilityguidelines.com)

Community-maintained reference organized in three tiers: Basic (easy to implement, wide reach), Intermediate (requires planning), Advanced (complex adaptations).

**Vision — UI Critical:**
- Provide high contrast between text/UI and background (Basic)
- Information not conveyed by color alone (Basic)
- Readable default font sizes (Basic)
- Adjustable contrast options (Intermediate)
- Screen reader support for menus and installers (Advanced)
- Adjustable font sizes (Advanced)

**Motor — UI Critical:**
- Remappable/reconfigurable controls (Basic)
- Large, well-spaced interactive elements (Basic)
- Resizable and rearrangeable interfaces (Intermediate)
- Alternatives to button-holding requirements (Intermediate)
- Simple control schemes for assistive tech (Advanced)

**Cognitive — UI Critical:**
- Use simple, clear language (Basic)
- Player-paced text progression (Basic)
- Interactive tutorials (Basic)
- Readable default font sizes (Basic)
- Important word highlighting (Intermediate)
- Separate volume controls for effects, speech, music (Intermediate)
- Contextual help and guidance (Intermediate)

**Hearing — UI Critical:**
- Provide subtitles for all important speech (Basic)
- Present subtitles in a clear, easy-to-read way (Basic)
- No information conveyed by sound alone (Basic)
- Customizable subtitle/caption presentation (Intermediate)
- Visual speaker identification in subtitles (Intermediate)

#### Colorblind Design

Three types of color vision deficiency to design for:

| Type | Prevalence | Affects | Design Response |
|------|-----------|---------|-----------------|
| **Protanopia** | ~1% males | Red perception | Don't rely on red/green distinction |
| **Deuteranopia** | ~6% males | Green perception | Same — most common form |
| **Tritanopia** | ~0.01% | Blue perception | Rare but worth supporting |

**Implementation approaches:**
1. **Symbol + color:** Use shapes/icons alongside color (e.g., colored *and* shaped team markers)
2. **Pattern + color:** Add patterns or textures to color-differentiated elements
3. **Colorblind mode:** Offer palette swaps that shift problematic hues (Fortnite, Overwatch)
4. **Value-first design:** If your design works in greyscale, it works for colorblind players. Design with value contrast first, then add hue.

#### Subtitle Best Practices

- Default **ON** — subtitles should be enabled by default
- **Size options:** minimum 3 sizes (small, medium, large), ideally a slider
- **Background opacity:** adjustable (transparent, semi-transparent, opaque)
- **Speaker identification:** color-coded names before dialogue
- **Caption support:** describe important non-speech audio ("[door creaks]", "[explosion in distance]")
- **Positioning:** bottom-center default, but allow repositioning
- **Timing:** subtitles should appear *slightly before* the audio begins

#### Dynamic Button Prompts

Detect the active input device and display the correct icons:
- Xbox controller → Xbox button icons (A, B, X, Y)
- PlayStation controller → PlayStation icons (Cross, Circle, Square, Triangle)
- Nintendo controller → Nintendo icons
- Keyboard → key names ("E", "Space", "Shift")

Switch dynamically — if a player using controller presses a key, switch to keyboard icons immediately.

---

## Level Design

### Core Principles

#### Teaching Through Level Design — The Super Mario Bros. World 1-1 Method

The gold standard for teaching mechanics without text tutorials. Key design decisions:

1. **Safe introduction:** Mario starts with empty space to the right. No enemies, no pits. The player naturally presses right and discovers movement.
2. **First enemy in context:** The first Goomba appears walking toward Mario on flat ground. The player must *do something*. Jumping is the only available action. They discover jumping by necessity.
3. **First power-up as reward:** After jumping on the Goomba, question blocks are positioned above. Hitting one reveals a Mushroom that moves *toward* the player. They touch it and grow. Power-ups are taught through inevitable collision.
4. **First pit with run-up:** The first gap is narrow with a long flat run-up, making it clearable with a basic jump. It teaches pits *exist* without making them punishing.
5. **Reinforcement:** The same pattern repeats with *variation* — more Goombas, wider pits, elevated platforms. Each repetition adds one new element.

**The principle:** Introduce → Practice in safety → Test with stakes → Vary.

This maps to the **Teach-Test-Twist** framework:
- **Teach:** Introduce the mechanic in a low-risk environment
- **Test:** Player practices with prompting/recognition
- **Twist:** Player must recall and apply creatively with less guidance

#### Landmarks and Wayfinding

Players navigate through visual landmarks — unique, memorable structures that serve as orientation points.

**Design techniques:**
- **Visible objectives:** Show the destination early (a tower on the horizon, a light source in a cave)
- **Sight lines:** Frame important paths/destinations through architectural gaps, windows, or elevation changes
- **Breadcrumbing:** Place collectibles or environmental details along the intended path
- **Color/light coding:** Use distinct lighting or color to mark paths, zones, or points of interest
- **Architecture as arrow:** Use geometry that naturally points toward the intended path — converging walls, sloped terrain, directional patterns
- **Contrast:** Important paths are brighter/more saturated than dead ends

#### Gating and Progression

Methods of controlling player access to areas:

| Gate Type | How It Works | Example |
|-----------|-------------|---------|
| **Ability gate** | Requires a specific upgrade/power | Metroid: Morph Ball passages |
| **Key gate** | Requires a found key/item | Zelda: locked doors |
| **Skill gate** | Requires player skill improvement | Celeste: precision platforming |
| **Knowledge gate** | Requires information discovered elsewhere | Outer Wilds: knowing where to go |
| **Narrative gate** | Requires completing a story beat | Most linear games |
| **Resource gate** | Requires accumulating currency/materials | Crafting-based games |

#### Critical Path vs. Exploration Space

Every level has a **critical path** — the minimum route from start to goal. Around this path, designers place **exploration space** — optional areas with rewards.

**Balance rule:** ~60-70% of content should be on or near the critical path. ~30-40% should be optional exploration. Players who only follow the critical path should have a complete experience. Players who explore should feel *rewarded*, not *required*.

### Pacing and Flow

#### Pacing: Tension-Release Cycles

Pacing controls the rhythm of player experience. The core model is **alternating intensity**:

```
Intensity
  ▲
  │    ╱╲      ╱╲      ╱╲  ╱╲
  │   ╱  ╲    ╱  ╲    ╱  ╲╱  ╲
  │  ╱    ╲  ╱    ╲  ╱        ╲
  │ ╱      ╲╱      ╲╱          ╲
  │╱
  └──────────────────────────────► Time
    Intro  Combat  Explore  Boss  Denouement
```

**Key pacing principles:**
- **Troughs are as important as peaks.** Rest periods reset the player's stress baseline, making the next peak feel more intense by contrast.
- **Repetition equals boredom.** It's the *contrasts* between experiences that create satisfaction.
- **Avoid extended single-note intensity.** Even the most exciting combat becomes tedious after 10 minutes without variation.
- **Build toward climax.** Overall intensity should trend upward across the full game, with peaks getting higher over time.
- **Post-climax resolution.** After the final boss, provide a lower-intensity denouement (story resolution, exploration of aftermath). Don't end on the peak — give the player space to process.

**Examples from great pacing design:**
- **Dark Souls:** Final boss has substantial health but straightforward patterns — the intensity comes from the stakes, not the mechanics. Resolution follows.
- **Portal:** Concluding puzzles use foreshadowed, simpler solutions — the player feels clever, not overwhelmed.
- **Half-Life 2:** Final level gives the player an overpowered weapon during the villain's dialogue — a power fantasy as resolution.

#### Gameplay Beats

A **beat** is "a small self-contained chunk of a level — a single area, event, activity, or element." Think of beats as musical measures.

**Beat design techniques (borrowed from music):**
- **Pulse:** Establish recurring patterns (e.g., the same exit door style in every room)
- **Accent/Stress:** Emphasize certain moments through increased difficulty or visual spectacle
- **Rest:** Weaker beats for contrast sensitivity (safe rooms, dialogue, exploration)
- **Motif:** Repeating beat sequences (combat → puzzle → reward)
- **Syncopation:** Unexpected deviations that subvert player expectations (false exits, mid-fight interruptions, surprise enemy spawns in "safe" areas)

#### Set Pieces

Set pieces are "especially elaborate beats with a unique concept or memorable activity."

**Characteristics:**
- **Expensive:** Require unique assets, animations, scripting
- **Unskippable:** Integral to the core experience
- **Heavily scripted:** Must deliver a reliable, predictable experience
- Typically feature boss fights, multi-phase puzzles, chase sequences, or scripted spectacles

**Placement:** Set pieces are pacing peaks. Place them at act boundaries, chapter climaxes, or as rewards for overcoming a challenging section. Never place two set pieces back-to-back — the player needs a trough to recover.

#### Flow: Designing Player Movement

Flow is how it feels to move through a level. It's about movement, not mechanics.

**Key flow factors:**
- **Speed:** How quickly can the player traverse paths?
- **Direction changes:** Are routes smooth and continuous, or sharp with abrupt turns?
- **Desire lines:** What path does the player *naturally want* to take? Design around this.
- **Verticality:** Vertical movement (stairs, ramps, elevators, platforms) adds visual interest but must be purposeful.
- **Critical path clarity:** Mark the main route through visual cues — lighting, architecture, enemy placement.

**Flow design rule:** "Bad" flow (sharp turns, inefficient routes) is useful when you *want* to slow the player down — for exploration, tension, or challenge. The best flow serves the intended experience.

#### Intensity Graphs

A practical design tool: plot time on X-axis, intensity (0-10) on Y-axis. Map planned beats to create a visual pacing curve.

**Categories to track:**
- Combat intensity
- Exploration openness
- Puzzle complexity
- Narrative density
- Emotional weight

Review the graph for: long flat sections (boring), sustained peaks (exhausting), missing troughs (no recovery), abrupt drops (jarring).

### Level Design by Genre

#### Platformer Level Design

**Obstacle composition:** Layer obstacles progressively. Each level should introduce one new element and combine it with previously taught elements.

**Difficulty ramp pattern:**
1. Introduce mechanic alone (safe space)
2. Combine with one known element
3. Combine with two known elements
4. Test under time pressure or with added risk
5. Twist — subvert expectation using the same mechanic

**Checkpoints:** Place after every significant challenge cluster. Err on the side of too many checkpoints — the frustration of replay is higher than the cost of a checkpoint.

**Speedrunning support:** Design optional fast routes that skilled players can discover. Reward mastery with shortcuts, not just completion. Leave gaps in geometry that can be exploited with precise movement without feeling like bugs.

#### Metroidvania Level Design

**Interconnected world structure:** The entire game is one large, interconnected map with distinct zones. Key structural elements:

1. **Central hub (Crossroads pattern):** One area connects to all major zones. The player passes through it repeatedly, gaining familiarity. Hollow Knight's Crossroads, Metroid's Brinstar.

2. **Zone identity:** Each area must have a distinct visual theme, enemy set, and mechanical focus. The player should know which zone they're in within seconds.

3. **Ability-gated paths:** Visible but inaccessible passages that the player *remembers* and returns to with new abilities. This creates the "a-ha, I can get there now!" moment that defines the genre.

4. **Loop structures:** Paths that circle back to familiar areas via shortcuts. After a long exploration push, the player discovers a one-way shortcut back to a known location. Relief + mental map expansion.

5. **Shortcut reveals:** Unlockable one-way doors, elevators, breakable walls that create permanent fast-travel between areas. Place these *after* the player has done the long route — reward exploration with convenience.

6. **Vertical integration:** Use height — stacked areas, vertical shafts, concealed platforms. Metroidvanias thrive on verticality.

**Design process (from Hollow Knight developers):**
1. Plan zones with a central hub, then sketch connections
2. Outline "a planned linear-ish progression through each area"
3. Deliberately soften the critical path to encourage non-linear exploration
4. Build rooms as "black tile" blockouts (basic geometry, no art)
5. Playtest navigation and pacing on blockouts
6. Apply art and polish

#### Roguelike Procedural Level Generation

**Core algorithms:**

| Algorithm | Output | Strengths | Weaknesses |
|-----------|--------|-----------|------------|
| **BSP (Binary Space Partition)** | Rectangular rooms connected by corridors | Clean, predictable layouts | Can feel grid-like, repetitive |
| **Cellular Automata** | Organic cave-like shapes | Natural, smooth terrain | Hard to guarantee connectivity |
| **Drunkard's Walk** | Winding, connected paths | Guarantees start-to-end path, unique shapes | Can create sprawling, unfocused layouts |
| **Room Template + Connector** | Pre-designed rooms stitched together | Handcrafted feel, curated content | Limited by template count, seams visible |
| **Tunneling** | Corridors carved between placed rooms | Simple, reliable connectivity | Corridors can feel generic |
| **Wave Function Collapse** | Tile-based constraint satisfaction | Generates coherent, complex patterns | Complex to implement, slow for large maps |

**Spelunky's chunk-based approach** (the gold standard for feeling handcrafted):
- Levels generated on a 4x4 grid of room templates
- Each cell selects from pre-designed rooms based on required connections (top, bottom, left, right)
- A guaranteed path from entrance to exit is carved first, then rooms are filled
- Results feel handcrafted because every room *was* handcrafted — only the arrangement is random

**Validation and quality control:**
- Run automated tests on generated maps: exit reachability, room size consistency, path connectivity
- Reject and regenerate failed maps before placing game content
- Test against: dead-end frequency, open area distribution, chokepoint spacing
- Use visualization tools to analyze generated layouts (path routing, seclusion analysis, connectivity graphs)

**Encounter pacing in procedural levels:**
- **Shop/rest rooms:** Place at regular intervals (every 3-5 combat rooms)
- **Boss placement:** End of floor/zone, after guaranteed preparation opportunities
- **Difficulty scaling:** Deeper floors = harder enemies, but also better rewards
- **Resource seeding:** Ensure minimum healing/ammo drops are guaranteed per section

#### RPG Level Design

**Town layout:**
- Towns are the safe hub — rest, buy equipment, receive quests, level up
- Place key NPCs (shopkeeper, quest giver, save point) near the entrance
- Group related services (all shops in a market district, all quest givers near a tavern)
- Use architecture to guide the player to important buildings (larger structures, signs, lighting)

**Dungeon design:**
- Good dungeons include: loops, multiple paths, multiple entrances, asymmetric layouts, secret areas, shortcuts
- **"Jaquaying" the dungeon** (from Jennell Jaquays): create non-linear, multi-path dungeon layouts with loops, elevation changes, and multiple entrances/exits
- Give players *information* at branching points — sounds, visual cues, a faint breeze — so choices feel meaningful, not random
- Design for **attrition** — the challenge is resource management (HP, mana, items) over the full dungeon, not individual encounters
- Create **shortcuts back** — after a deep push, reward the player with a one-way shortcut to the entrance/safe area

**Overworld pacing:**
- Space points of interest at regular intervals — the player should encounter something interesting every 30-60 seconds of travel
- Use terrain variation to prevent "empty field syndrome"
- Place environmental storytelling between formal quest locations

#### Puzzle Level Design

**Progressive complexity:** Each level teaches one concept. Later levels combine concepts.

**The "Aha!" Moment:**
Rules and limitations act as catalysts, sparking curiosity and leading to the rewarding "aha!" moment of revelation. This is the core reward loop of puzzle games.

**Design pattern for puzzle progression:**
1. **Introduce the rule** — one puzzle element, one solution, no distractions
2. **Expand the rule** — same element, more complex arrangement, single solution
3. **Combine rules** — introduce a second element, require both
4. **Subvert expectations** — use the rule in an unexpected way, force creative thinking
5. **Master test** — combine multiple rules in a challenging arrangement

**Portal as exemplar:** The tutorial extends over nearly all test chambers. Players enter the final stage having learned every core skill over a couple hours of play — and the learning never felt like a tutorial because each chamber was a satisfying puzzle in itself.

**Playtesting puzzles:** Both novice and expert playtesters are essential. Novices reveal where teaching fails. Experts find alternate solutions that bypass intended learning — both types of feedback improve the design.

### Level Design Tools

#### LDtk (Level Designer Toolkit)

**Overview:** Modern, open-source 2D level editor from Sébastien Bénard (director of Dead Cells). MIT licensed, built in Haxe. Free. Platforms: Windows, macOS, Linux.

**Key features:**
- **Auto-tiling rules:** Define visual rules in a visual editor — LDtk automatically skins your collision layout. This is LDtk's killer feature and the primary reason to choose it over Tiled.
- **World layouts:** "Grid-vania" (rooms on a grid), "Linear" (rooms in sequence), "Free" (arbitrary placement). Drag-and-drop level reorganization.
- **Entity system:** Define custom entities with typed properties (hit points, patrol paths, inventory items, dialogue triggers). Entities are placed visually in levels.
- **Layer types:** Tile layers, auto-tile layers, int grid layers, entity layers. Stack multiple tiles per cell (e.g., paint a wall, then add crack details on top).
- **Aseprite integration:** Load .aseprite files directly — no PNG export step. Live-reload when the source file changes.
- **Multi-world:** Organize multiple worlds/biomes in a single project.
- **Export:** JSON format (well-documented), optional Tiled TMX export. "Super Simple Export" mode outputs PNGs per level + minimal JSON for entity data.
- **Crash recovery:** Automatic backups with unsaved change recovery.

**Engine integrations:**
- Godot (via community importers)
- Unity
- MonoGame
- GameMaker Studio
- Haxe (native)
- Bevy Engine
- Playdate

**Workflow:**
1. Import tileset images (or Aseprite files)
2. Define auto-tiling rules in the visual rule editor
3. Paint collision/int-grid layers
4. Auto-tiling renders visual tiles automatically
5. Place entities (player spawn, enemies, items, triggers)
6. Define entity properties in the visual property editor
7. Export JSON, import into game engine
8. Engine-side code reads JSON and instantiates tiles + entities

#### Tiled Map Editor

**Overview:** General-purpose tile map editor. Free, open-source. The longer-established tool (predates LDtk by many years). Built in C++/Qt.

**Key features:**
- **TMX format:** XML-based tilemap format with broad engine support
- **Multiple map types:** Orthogonal, isometric, hexagonal
- **Object layers:** Place objects (triggers, spawn points) alongside tile data
- **Terrain system:** Terrain-based painting (similar to auto-tiling but older implementation)
- **Plugin architecture:** Extensible with plugins
- **Custom properties:** Attach key-value metadata to any tile, object, or layer

**Tiled vs. LDtk comparison:**

| Feature | LDtk | Tiled |
|---------|------|-------|
| Auto-tiling | Visual rule editor, superior | Basic terrain system |
| UI/UX | Modern, streamlined | Functional but older |
| World management | Built-in multi-world, Grid-vania | Limited (one map per file) |
| Entity system | Rich typed entities | Object layers with custom properties |
| Format | JSON | TMX (XML) or JSON |
| Isometric/Hex | Platformer/top-down focus | Full isometric + hexagonal support |
| Maturity | Newer, actively developed | Very mature, huge community |
| Engine support | Growing | Extensive (virtually every engine) |

**Recommendation:** LDtk for platformers and top-down games where auto-tiling matters. Tiled for isometric/hexagonal games, or when engine-specific importers only support TMX.

#### In-Engine Editors

**Godot TileMap:**
- Built-in tile painting with Godot's TileMap node
- Terrain system for auto-tiling
- Integrated with physics layers, navigation, and occlusion
- No separate tool needed — design levels directly in the game engine
- Limitation: Less ergonomic than dedicated editors for large maps

**When to use external tools vs. in-engine:**
- **External (LDtk/Tiled):** When you want a dedicated level design workflow, when non-programmers need to design levels, when you want to iterate on level layout without launching the game engine
- **In-engine:** When levels need tight integration with engine-specific features (physics, navigation), when the team is small and tool overhead isn't justified, when levels are simple enough that a dedicated tool adds no value

#### Procedural Generation as a "Level Design Tool"

Procedural generation doesn't replace handcrafted design — it's another tool in the kit.

**Hybrid approach (recommended for roguelikes):**
1. Hand-design room templates (10-50 templates per zone)
2. Use procedural algorithms to select, arrange, and connect templates
3. Apply procedural decoration/variation within placed templates
4. Validate output against quality metrics
5. Reject and regenerate failures

This gives the best of both worlds: handcrafted quality within rooms, procedural variety in arrangement.

### Level Design Process

#### 1. Paper Sketch / Whiteboard

**Purpose:** Explore ideas quickly without tool overhead.

- Sketch rough room layouts, zone connections, flow paths
- Mark critical path, optional areas, ability gates
- Note pacing beats (where combat happens, where puzzles are, where rest areas go)
- Use REXPaint or graph paper for more structured drafts
- At this stage, don't worry about visual fidelity — focus on topology and flow

**Deliverables:** Hand-drawn maps, flow diagrams, pacing beat sheets.

#### 2. Graybox / Blockout

**Purpose:** Translate paper sketches into playable geometry with no art.

- Build rough collision geometry using placeholder blocks/shapes
- Correct scale — room sizes, jump distances, corridor widths must feel right
- Place player spawn, exits, enemy spawns, item locations as placeholder markers
- Test basic navigation: can the player get from A to B? Is the jump clearable?

**Tools:** In-engine primitive shapes, LDtk with placeholder tiles, or simple tile painting.

**Rule:** If the blockout isn't fun to navigate, no amount of art will fix it.

#### 3. Playtest the Blockout

**Purpose:** Validate spatial design before investing in art.

- Have others play the blockout level (or play it yourself after a break)
- Observe: Where do they get lost? Where do they get stuck? Where do they get bored?
- Measure: How long does traversal take? Are there dead spots with no activity?
- Iterate: Adjust room sizes, enemy placement, path clarity based on observations

**This is the highest-leverage step.** Fixing a blockout is cheap. Fixing a fully-art-passed level is expensive. Spend time here.

#### 4. Art Pass

**Purpose:** Replace gray blocks with real tiles, textures, and art assets.

- Apply tileset art to collision geometry
- Add decorative tiles (background details, foreground elements)
- Place animated elements (waterfalls, torches, swaying plants)
- Ensure art supports wayfinding (important paths are visually distinct from dead ends)
- Maintain collision accuracy — art should match collision geometry exactly

#### 5. Polish

**Purpose:** Add atmosphere and juice.

- Lighting (directional lights, point lights, ambient light, color temperature)
- Particle effects (dust, rain, fog, sparks, falling leaves)
- Ambient sounds (wind, water, machinery, creature calls)
- Music triggers (change tracks on zone entry, intensify during combat)
- Screen effects (color grading, depth of field for backgrounds)
- Camera behavior (zoom changes, tracking adjustments for key areas)

#### 6. Final Playtest

**Purpose:** Validate the complete experience.

- Full playthrough with art, audio, and effects in place
- Test on target hardware — frame rate, loading times
- Accessibility pass — test with colorblind filters, verify text readability, test with controller-only navigation
- Bug sweep — collision gaps, stuck spots, unreachable areas
- Gather feedback on pacing, difficulty, satisfaction

---

## Godot UI System

### Control Node Hierarchy

All UI in Godot is built on the `Control` class, which is the base for every GUI node. The hierarchy:

```
Control (base class)
├── Container (layout management)
│   ├── BoxContainer
│   │   ├── HBoxContainer (horizontal layout)
│   │   └── VBoxContainer (vertical layout)
│   ├── GridContainer (grid layout)
│   ├── MarginContainer (padding around content)
│   ├── PanelContainer (draws background rectangle)
│   ├── ScrollContainer (scrollable area)
│   ├── TabContainer (tabbed panels)
│   ├── SplitContainer
│   │   ├── HSplitContainer (horizontal split with drag handle)
│   │   └── VSplitContainer (vertical split with drag handle)
│   ├── FlowContainer
│   │   ├── HFlowContainer (wrapping horizontal flow)
│   │   └── VFlowContainer (wrapping vertical flow)
│   ├── CenterContainer (centers single child)
│   ├── AspectRatioContainer (maintains aspect ratio)
│   └── SubViewportContainer (renders SubViewport)
├── Label (text display)
├── RichTextLabel (formatted text with BBCode)
├── Button
│   ├── CheckButton (toggle switch)
│   ├── CheckBox (checkbox)
│   ├── MenuButton (dropdown menu trigger)
│   └── OptionButton (dropdown selector)
├── TextureRect (image display)
├── TextEdit (multi-line text input)
├── LineEdit (single-line text input)
├── ProgressBar
├── HSlider / VSlider (range input)
├── SpinBox (numeric input)
├── ColorPickerButton
├── Tree (hierarchical list)
├── ItemList (selectable list)
├── TabBar (tab headers without content)
├── TextureButton (image-based button)
├── NinePatchRect (stretchable image)
├── ColorRect (solid color rectangle)
├── Panel (stylable background)
├── PopupMenu (context menu)
├── FileDialog
├── AcceptDialog / ConfirmationDialog
└── VideoStreamPlayer
```

### Layout System

Godot provides four layout modes for Control nodes:

#### 1. Position Mode (Manual)
Set position and size directly in pixels. Simple but doesn't adapt to window resizing.

#### 2. Anchors Mode (Relative)
Anchors define how a control positions itself *relative to its parent*, using values from 0.0 to 1.0 for each side (left, top, right, bottom).

**Anchor presets:**
- `PRESET_TOP_LEFT` — fixed to top-left corner
- `PRESET_CENTER` — centered in parent
- `PRESET_FULL_RECT` — stretches to fill parent
- `PRESET_BOTTOM_WIDE` — docked to bottom, full width (good for toolbars)

Each anchor point has a corresponding **offset** (in pixels) for fine-tuning.

#### 3. Container Mode (Automatic)
When a Control is a child of a Container, the container manages its child's position and size. The child's manual position settings are ignored.

**Size flags** control how children behave within containers:

| Flag | Effect |
|------|--------|
| `SIZE_FILL` | Fill available space in the container |
| `SIZE_EXPAND` | Request extra space beyond minimum |
| `SIZE_SHRINK_CENTER` | Shrink to minimum size, center in available space |
| `SIZE_SHRINK_END` | Shrink to minimum size, align to end |

**Container selection guide:**

| Container | Use When |
|-----------|----------|
| `HBoxContainer` | Arranging items in a horizontal row (toolbar buttons, stat bars) |
| `VBoxContainer` | Arranging items in a vertical column (menu options, settings list) |
| `GridContainer` | Grid layout (inventory grid, settings with labels + controls) |
| `MarginContainer` | Adding padding around content |
| `PanelContainer` | Adding a styled background behind content |
| `ScrollContainer` | Content exceeds visible area (long lists, large inventories) |
| `CenterContainer` | Centering a single child (title text, loading spinner) |
| `TabContainer` | Tabbed sections (settings categories) |

#### 4. Responsive Layouts

For games targeting multiple resolutions, combine anchors with containers:

- Use anchors for screen-edge elements (HUD corners, bottom bar)
- Use containers for content that needs to reflow (menu lists, inventory grids)
- Set `custom_minimum_size` on elements that should never shrink below a threshold
- Use `AspectRatioContainer` for elements that must maintain proportions (character portraits, item icons)

### Theme System

Godot's theme system centralizes UI appearance management, functioning like a CSS-inspired design system.

#### Theme Property Types

| Type | What It Controls | Example |
|------|-----------------|---------|
| `COLOR` | Text colors, tint colors | `font_color`, `font_hover_color` |
| `CONSTANT` | Margins, spacing, sizes | `margin_left`, `separation` |
| `FONT` | Typeface | `font` property on Label, Button |
| `FONT_SIZE` | Point size | `font_size` |
| `ICON` | Button icons, UI decorations | `checked` icon on CheckBox |
| `STYLEBOX` | Backgrounds, borders, panels | `normal`, `hover`, `pressed` styles on Button |

#### Theme Cascade (Priority Order)

Themes flow from top to bottom of the scene tree, with overrides taking precedence:

1. **Node-specific overrides** (highest priority) — set via Inspector or GDScript on individual controls
2. **Node's own theme** — Theme resource assigned to this specific node
3. **Parent's theme** — Inherited from the nearest ancestor with a Theme
4. **Project default theme** — Set in Project Settings
5. **Godot editor default theme** (lowest priority) — Built-in fallback

This cascade means you can set a global theme for the entire game, then override specific elements on individual nodes or subtrees without duplicating the entire theme.

#### Creating a Theme

```gdscript
# In GDScript — creating and applying a theme
var theme = Theme.new()

# Set a color for all Buttons
theme.set_color("font_color", "Button", Color.WHITE)
theme.set_color("font_hover_color", "Button", Color.YELLOW)

# Set a StyleBox for Button normal state
var style = StyleBoxFlat.new()
style.bg_color = Color(0.2, 0.2, 0.3, 0.9)
style.corner_radius_top_left = 4
style.corner_radius_top_right = 4
style.corner_radius_bottom_left = 4
style.corner_radius_bottom_right = 4
theme.set_stylebox("normal", "Button", style)

# Apply to a Control — all children inherit
$UI.theme = theme
```

#### Theme Best Practices

- Create one master Theme resource for the entire game
- Assign it to the root UI node — all children inherit
- Use node-specific overrides sparingly, only for elements that intentionally differ
- Export theme to a `.tres` file for reuse across scenes
- When `NOTIFICATION_THEME_CHANGED` fires, controls automatically update their visuals

### Focus and Navigation

Focus determines which Control receives keyboard/controller input. Essential for gamepad support.

#### Focus Modes

| Mode | Behavior |
|------|----------|
| `FOCUS_NONE` | Cannot receive focus (labels, decorative elements) |
| `FOCUS_CLICK` | Receives focus when clicked, but not via Tab/arrow keys |
| `FOCUS_ALL` | Full focus support — click, Tab, arrow keys |

#### Navigation Setup

**Automatic:** Containers handle focus order automatically. Children are focused in order (top-to-bottom for VBox, left-to-right for HBox).

**Manual:** Set `focus_neighbor_top`, `focus_neighbor_bottom`, `focus_neighbor_left`, `focus_neighbor_right` to define custom navigation paths between controls.

**In GDScript:**
```gdscript
# Grab focus programmatically
$StartButton.grab_focus()

# Check if a control has focus
if $StartButton.has_focus():
    pass

# React to focus changes
func _on_start_button_focus_entered():
    # Highlight, play sound, animate
    $StartButton.modulate = Color.YELLOW
```

#### Focus Best Practices for Games

- **Always set an initial focus** when opening a menu — don't leave focus unset (the player presses buttons and nothing happens)
- **Visible focus indicator:** Style the `focus` StyleBox in your theme to be clearly visible (colored border, glow, scale change)
- **Wrap navigation:** Set the last item's `focus_neighbor_bottom` to the first item, and vice versa, to create a loop
- **Sound feedback:** Play a click/blip sound on focus change for tactile feedback
- **Remember last focus:** When returning to a menu, restore focus to the last selected item

### Input Handling

#### Mouse Filter Modes

| Mode | Behavior |
|------|----------|
| `MOUSE_FILTER_STOP` | Receives mouse events and stops propagation |
| `MOUSE_FILTER_PASS` | Receives events but passes them to controls below |
| `MOUSE_FILTER_IGNORE` | Ignores all mouse events (click-through) |

**Practical use:** Set background panels to `MOUSE_FILTER_IGNORE` so clicks pass through to interactive elements behind them. Set `MOUSE_FILTER_STOP` on buttons and interactive controls.

#### Input Event Propagation

1. Viewport determines target control (mouse hit test or keyboard focus)
2. Target control receives the event via `_gui_input()`
3. If `accept_event()` is called, propagation stops
4. If not accepted, the event bubbles to the parent control
5. If still unhandled, it enters the scene tree's `_unhandled_input()` pipeline

#### Drag and Drop

Godot provides built-in drag-and-drop for inventory systems, card games, and similar UI patterns:

```gdscript
# On the draggable control:
func _get_drag_data(position):
    # Return data to transfer (item reference, index, etc.)
    var preview = TextureRect.new()
    preview.texture = item_icon
    set_drag_preview(preview)
    return {"item": item_data}

# On the drop target:
func _can_drop_data(position, data):
    return data.has("item")  # Validate drop is allowed

func _drop_data(position, data):
    receive_item(data["item"])  # Handle the drop
```

#### Accessibility Integration

Godot's Control system integrates with screen readers through the accessibility API:
- Controls receive `NOTIFICATION_ACCESSIBILITY_UPDATE` when accessibility information needs refresh
- DisplayServer coordinates element creation and property updates for screen readers
- Labels and buttons automatically expose their text to the accessibility tree

---

## Practical Workflows

### Game UI Implementation Workflow

1. **Define information hierarchy** — list every piece of info the player needs, categorize by priority
2. **Choose UI types** — for each element, decide: diegetic, non-diegetic, spatial, or meta?
3. **Sketch layouts** — paper mockups of HUD, menus, inventory screens
4. **Build theme** — create a Godot Theme resource with consistent colors, fonts, styles
5. **Implement with containers** — build UI scenes using container nodes for automatic layout
6. **Add focus navigation** — set up keyboard/controller navigation for all menus
7. **Add input detection** — dynamic button prompts that switch with input device
8. **Accessibility pass** — test with colorblind filters, screen readers, minimum font sizes
9. **Playtest** — observe real users navigating menus and reading HUD elements
10. **Iterate** — adjust based on feedback, especially readability and navigation friction

### Level Design Workflow

1. **Define the level's purpose** — what does this level teach, test, or deliver narratively?
2. **Define pacing beats** — sketch an intensity graph with planned peaks and troughs
3. **Paper sketch topology** — rooms, connections, critical path, optional areas
4. **Graybox in LDtk or engine** — build collision geometry with placeholder tiles
5. **Place gameplay elements** — enemies, items, checkpoints, triggers as entities
6. **Playtest the graybox** — validate flow, pacing, difficulty, navigation clarity
7. **Iterate graybox** — fix problems found in playtesting (this is cheap and high-leverage)
8. **Art pass** — replace placeholders with final tiles and decorations
9. **Polish pass** — lighting, particles, audio, camera behavior
10. **Final playtest** — full experience validation on target hardware

---

## Sources

### Game UI Design
- [Game UI Design: Complete Interface Guide 2025](https://generalistprogrammer.com/tutorials/game-ui-design-complete-interface-guide-2025)
- [UX and UI in Game Design: Exploring HUD, Inventory, and Menus — Bruna Delfino](https://medium.com/@brdelfino.work/ux-and-ui-in-game-design-exploring-hud-inventory-and-menus-5d8c189deb65)
- [Game UI: Design Principles, Best Practices, and Examples — Justinmind](https://www.justinmind.com/ui-design/game)
- [Game UI Database](https://www.gameuidatabase.com/)
- [Game Menus as UX Masterpieces — Krishnamohan Yagneswaran](https://krishnamohanyag.medium.com/game-menus-as-ux-masterpieces-lessons-for-designers-5c328050cfc7)
- [Creating an Intuitive In-Game Menu — IndieKlem](https://indieklem.com/9-creating-an-intuitive-in-game-menu/)
- [Game UI/UX Design: Best Practices — Wayline](https://www.wayline.io/blog/game-ui-ux-design-best-practices-and-examples)

### Diegetic UI and Dead Space
- [Designing Effective Diegetic UI: Dead Space vs. Callisto Protocol — Jaiwanth](https://medium.com/@jaiwanthshan/designing-effective-diegetic-ui-lessons-learned-from-dead-spaces-success-and-the-callisto-dbf803639dd6)
- [Beyond the HUD: The Power of Diegetic Interfaces — Wayline](https://www.wayline.io/blog/diegetic-interfaces-game-design)
- [Markers I: A Deep Dive Into Dead Space's UI — Giant Bomb](https://www.giantbomb.com/profile/gamer_152/blog/markers-i-a-deep-dive-into-dead-spaces-ui/249377/)
- [Markers III: Diegetic UI Since Dead Space — Giant Bomb](https://www.giantbomb.com/profile/gamer_152/blog/markers-iii-diegetic-ui-since-dead-space/249763/)
- [The Diegetic Dilemma — IndieKlem](https://indieklem.substack.com/p/19-the-diegetic-dilemma-benefits)
- [Game UI Discoveries: What Players Want — Game Developer](https://www.gamedeveloper.com/design/game-ui-discoveries-what-players-want)

### Accessibility
- [Xbox Accessibility Guidelines — Microsoft Learn](https://learn.microsoft.com/en-us/gaming/accessibility/guidelines)
- [Game Accessibility Guidelines](https://gameaccessibilityguidelines.com/)
- [XAG 101: Text Display](https://learn.microsoft.com/en-us/gaming/accessibility/xbox-accessibility-guidelines/101)
- [XAG 112: UI Navigation](https://learn.microsoft.com/en-us/gaming/accessibility/xbox-accessibility-guidelines/112)
- [XAG 120: Screen Narration](https://learn.microsoft.com/en-us/gaming/accessibility/xbox-accessibility-guidelines/120)
- [XAG 121: Subtitles and Captions](https://learn.microsoft.com/en-us/gaming/accessibility/xbox-accessibility-guidelines/121)

### Typography
- [m5x7 Font — Daniel Linssen](https://managore.itch.io/m5x7)
- [Top Game Assets Tagged Fonts and Pixel Art — itch.io](https://itch.io/game-assets/tag-fonts/tag-pixel-art)
- [Cava's Pixel Resources — Video Game Pixel Fonts](https://www.caveras.net/)
- [Retro Pixel 8-Bit Style Fonts — Bashooka](https://bashooka.com/freebie/retro-pixel-8-bit-style-fonts/)

### Color Theory
- [Color in Games: An In-Depth Look — Game Developer](https://www.gamedeveloper.com/design/color-in-games-an-in-depth-look-at-one-of-game-design-s-most-useful-tools)
- [Color in Video Games: How to Choose a Palette — Game Developer](https://www.gamedeveloper.com/design/color-in-video-games-how-to-choose-a-palette)
- [Introduction to Color Theory for Games — Shahriar Shahrabi](https://shahriyarshahrabi.medium.com/introduction-to-color-theory-for-games-art-and-tech-67bd4c8607d7)
- [The Psychology of Colors in Games — Polydin](https://polydin.com/psychology-of-colors-in-games/)
- [Color Theory for Game Art Design — Pav Creations](https://pavcreations.com/color-theory-for-game-art-design-the-basics/)
- [Color Theory in Video Game Design: Setting the Mood — MoldStud](https://moldstud.com/articles/p-the-importance-of-color-theory-in-video-game-design-setting-the-mood-and-atmosphere)

### Level Design
- [Pacing — The Level Design Book](https://book.leveldesignbook.com/process/preproduction/pacing)
- [Flow — The Level Design Book](https://book.leveldesignbook.com/process/layout/flow)
- [Art of Game Level Design: Tips and Techniques 2025 — EJAW](https://ejaw.net/secrets-of-great-game-level-design-tips-and-techniques-for-creating-engaging-levels/)
- [Game Level Design: Complete Environment Creation Guide 2025](https://generalistprogrammer.com/tutorials/game-level-design-complete-environment-creation-guide-2025)
- [Level Design Principles Every Game Designer Should Know — Harshith Kumar](https://medium.com/@dm3_38053/level-design-principles-every-game-designer-should-know-23f8ac5d54a0)
- [Level Design Basics: A Beginner's Guide for 2025 — Meshy](https://www.meshy.ai/blog/level-design)

### Platformer and Teaching Design
- [Super Mario Bros. 3 Level Design Lessons — Game Developer](https://www.gamedeveloper.com/design/super-mario-bros-3-level-design-lessons-part-1)
- [Learning from Super Mario: Mechanics and Level Design — Black Shell Media](https://blackshellmedia.com/2016/07/learning-great-super-mario-part-1-mechanics-level-design/)
- [Making Difficulty Curves in Games — Dave Tech](http://www.davetech.co.uk/difficultycurves)
- [Difficulty in Game Design: Flow, Motivations and Learning Curves — Ricardo Valério](https://ricardo-valerio.medium.com/make-it-difficult-not-punishing-7198334573b8)

### Metroidvania Design
- [How to Design a Great Metroidvania Map — PC Gamer](https://www.pcgamer.com/how-to-design-a-great-metroidvania-map/)
- [How to Create Your Own Metroidvania — Dreamnoid](https://dreamnoid.com/articles/how-to-create-your-own-metroidvania)
- [Building Procedural Metroidvania Level Design — Game Developer](https://www.gamedeveloper.com/design/building-the-level-design-of-a-procedurally-generated-metroidvania-a-hybrid-approach-)
- [Metroidvania Metroid-like World Design — Nikles](https://nikles.it/2016/game-design/metroidvania-metroid-like-world-design/)
- [How to Design Great Metroidvania Levels — ClassX](https://classx.org/how-to-design-great-metroidvania-levels-game-design/)

### Roguelike Procedural Generation
- [Roguelike Level Design: Procedural Layouts — Cogmind / Grid Sage Games](https://www.gridsagegames.com/blog/2019/03/roguelike-level-design-addendum-procedural-layouts/)
- [Procedural Level Generation in The Dungeoning — Game Developer](https://www.gamedeveloper.com/design/procedural-level-generation-in-the-dungeoning)
- [Procedural Generation in Games: Complete Guide](https://generalistprogrammer.com/procedural-generation-games)
- [Dungeon Generation — Procedural Content Generation Wiki](http://pcg.wikidot.com/pcg-algorithm:dungeon-generation)
- [PCG Book: Constructive Generation Methods for Dungeons — Antonios Liapis](https://antoniosliapis.com/articles/pcgbook_dungeons.php)
- [Roguelike Dev Resources — GitHub](https://github.com/marukrap/RoguelikeDevResources)

### Puzzle Design
- [Puzzle Game Design: Principles, Levels, Template — Game Design Skills](https://gamedesignskills.com/game-design/puzzle/)
- [How to Design Puzzle Games — Alexia Mandeville](https://medium.com/design-bootcamp/how-to-design-puzzle-games-319aef443c44)
- [Level Progression and Pacing in Puzzle Games — Michael DeLally](https://medium.com/@mdelally/level-progression-and-pacing-in-puzzle-games-eb9e6a97e571)
- [Puzzle Level Idea Strategies — cwpat](https://cwpat.me/misc/puzzle-level-idea-strategies/)

### RPG and Dungeon Design
- [What Makes a Good RPG Dungeon? — Felipe Pepe](https://felipepepe.medium.com/what-makes-a-good-rpg-dungeon-505180c69d00)
- [Dungeon Design: Process and Keys — All Dead Generations](https://alldeadgenerations.blogspot.com/2022/12/dungeon-design-process-and-keys.html)
- [A Simpler Checklist for Engaging Dungeon Maps — Sly Flourish](https://slyflourish.com/simpler_jaquay_style_maps.html)

### Level Design Tools
- [LDtk — Official Site](https://ldtk.io/)
- [LDtk — GitHub](https://github.com/deepnight/ldtk)
- [LDtk — itch.io](https://deepnight.itch.io/ldtk)
- [LDtk Hands-On Tutorial — GameFromScratch](https://gamefromscratch.com/ldtk-2d-world-builder-hands-on-tutorial/)

### Godot UI System
- [Control & UI System — DeepWiki (godotengine/godot)](https://deepwiki.com/godotengine/godot/4.4-control-and-ui-system)
- [Design Interfaces with Control Nodes — Godot Docs](https://docs.godotengine.org/en/3.0/getting_started/step_by_step/ui_introduction_to_the_ui_system.html)
- [Introduction to GUI Skinning — Godot Docs](https://docs.godotengine.org/en/stable/tutorials/ui/gui_skinning.html)
- [Using Containers — Godot Docs](https://docs.godotengine.org/en/stable/tutorials/ui/gui_containers.html)
- [Unified UI Design with the Theme System — UhiyamaLab](https://uhiyama-lab.com/en/notes/godot/theme-system-unified-ui/)
- [Control Node Fundamentals and Layout Containers — UhiyamaLab](https://uhiyama-lab.com/en/notes/godot/control-layout-containers/)
- [Overview of Godot UI Containers — GDQuest](https://school.gdquest.com/courses/learn_2d_gamedev_godot_4/start_a_dialogue/all_the_containers)
