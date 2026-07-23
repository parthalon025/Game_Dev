# Game Accessibility Implementation: Deep Dive

**Date:** 2026-03-21
**Series:** gamedev-57
**Scope:** Motor, visual, hearing, cognitive accessibility; Xbox Accessibility Guidelines; Celeste Assist Mode; TLOU2 gold standard; testing methodology; market expansion
**Research Method:** 12 web searches + 8 deep page fetches across industry guidelines, academic sources, developer postmortems, and advocacy organizations

---

## Table of Contents

1. [The Accessibility Landscape](#1-the-accessibility-landscape)
2. [Motor Accessibility](#2-motor-accessibility)
3. [Visual Accessibility](#3-visual-accessibility)
4. [Hearing Accessibility](#4-hearing-accessibility)
5. [Cognitive Accessibility](#5-cognitive-accessibility)
6. [Xbox Accessibility Guidelines (XAGs) — Implementation Guide](#6-xbox-accessibility-guidelines-xags--implementation-guide)
7. [Celeste Assist Mode — Deep Dive](#7-celeste-assist-mode--deep-dive)
8. [The Last of Us Part II — Gold Standard Analysis](#8-the-last-of-us-part-ii--gold-standard-analysis)
9. [Testing with Disabled Players](#9-testing-with-disabled-players)
10. [Accessibility as Market Expansion](#10-accessibility-as-market-expansion)
11. [Legal and Regulatory Landscape](#11-legal-and-regulatory-landscape)
12. [Game Accessibility Guidelines Framework](#12-game-accessibility-guidelines-framework)
13. [Accessible Player Experiences (APX) Design Patterns](#13-accessible-player-experiences-apx-design-patterns)
14. [Implementation Priorities for Indie Developers](#14-implementation-priorities-for-indie-developers)
15. [Key Organizations and Resources](#15-key-organizations-and-resources)
16. [Sources](#16-sources)

---

## 1. The Accessibility Landscape

### Scale of the Problem

An estimated 1.3 billion people worldwide — roughly 16% of the global population — live with some form of disability (WHO, 2023). Within the gaming population specifically:

- **20-30% of all gamers** have some form of disability
- **~45% of people with disabilities** play video games
- With nearly **3 billion gamers worldwide** projected by 2029, the accessible gaming market represents hundreds of millions of potential players
- Disability is a spectrum — temporary injuries, aging-related decline, and situational limitations (bright sunlight, noisy environments, holding a baby) mean accessibility features benefit far more people than the disability statistics suggest

### The Four Pillars of Game Accessibility

Game accessibility is organized around four primary categories of player need, each corresponding to different types of disability and different technical solutions:

| Pillar | Disabilities Addressed | Core Challenge |
|--------|----------------------|----------------|
| **Motor** | Muscular dystrophy, cerebral palsy, limb differences, RSI, paralysis | Physical interaction with input devices |
| **Visual** | Blindness, low vision, color blindness, photosensitivity | Perceiving visual information on screen |
| **Hearing** | Deafness, hard of hearing, auditory processing disorders | Perceiving audio information |
| **Cognitive** | Dyslexia, ADHD, autism, intellectual disabilities, memory impairment | Processing, understanding, and retaining game information |

A fifth category — **speech** — applies primarily to multiplayer communication features.

### Historical Milestones

- **2004:** IGDA Game Accessibility SIG formed
- **2010:** CVAA signed into law (US)
- **2012:** Game Accessibility Guidelines website launched (gameaccessibilityguidelines.com)
- **2013:** AbleGamers publishes Includification guide
- **2018:** Xbox Adaptive Controller released; Celeste ships with Assist Mode
- **2019:** CVAA game exemption expires — communication features must be accessible
- **2020:** The Last of Us Part II ships with 60+ accessibility features, redefining the industry standard
- **2023:** Sony Access Controller released for PS5; Xbox publishes XAG v3.2
- **2024:** Microsoft announces Proteus Controller ($299 modular kit)
- **2025:** European Accessibility Act (EAA) compliance deadline (June 28); GPSR enforcement begins

---

## 2. Motor Accessibility

Motor accessibility addresses barriers for players who have difficulty with standard controller or keyboard/mouse input. This is often the most technically demanding accessibility category because it directly affects the core interaction loop.

### 2.1 Control Remapping

**What it is:** Allowing players to reassign any game action to any controller button, key, or input.

**Implementation requirements:**
- Full remapping of ALL controls, not just combat or movement
- Support for swapping stick functions (left/right)
- Support for controller orientation changes (left-handed, upside-down)
- Per-scheme profiles (save multiple configurations)
- No hardcoded inputs that bypass remapping
- UI navigation must also be remappable

**Best practice example — TLOU2:**
- Every command remappable to any controller input, including touchpad swipes and controller shake
- Pre-built schemes: Default, Right Hand Only, Left Hand Only, plus 3 custom slots
- Controller orientation options: Default, Left, Right, Upside Down

**Common mistakes:**
- Remapping gameplay controls but not menu navigation
- Requiring a specific button for "confirm" in menus regardless of remap settings
- Not allowing the same button to map to multiple context-sensitive actions
- Forgetting to update button prompts to match remapped controls

### 2.2 One-Handed Play

**What it is:** Enabling the game to be played with only one hand (left or right).

**Implementation approaches:**
- Pre-built one-handed control schemes (left-hand and right-hand variants)
- Consolidate essential inputs to one side of the controller
- Use toggle modes instead of simultaneous button presses
- Implement auto-run, auto-aim, or other assistance to reduce input demands
- Support specialized one-handed controllers (Evil Controllers, Ben Heck designs)

**Technical considerations:**
- Camera control is the hardest problem — consider auto-camera, lock-on targeting, or gyro aim as alternatives to the right stick
- Reduce or eliminate simultaneous input requirements (e.g., aim + shoot + move)
- Provide macros or input chaining to execute multi-step actions with single inputs

### 2.3 Switch Scanning

**What it is:** Enabling gameplay through one or more binary switches (press/release only), often used by players with severe motor disabilities.

**How switch scanning works:**
1. A highlight cursor cycles through on-screen options automatically
2. The player presses their switch to select the currently highlighted option
3. The scan speed is adjustable to match the player's reaction time

**Implementation in games:**
- Support for 1-switch and 2-switch scanning modes
- Adjustable scan speed (dwell time)
- Post-acceptance delay (0.5s cooldown between inputs to prevent accidental double-activation)
- Compatible with USB switch interfaces (which emulate keyboard/gamepad inputs)
- Menu systems must support sequential navigation, not just pointer-based

**Integration with adaptive hardware:**
- Xbox Adaptive Controller: 19 3.5mm jacks for external switches, buttons, joysticks, and mounts
- Sony Access Controller: Modular button layout, expandable switch inputs
- Microsoft Proteus Controller: $299 modular gamepad kit for customized layouts
- Third-party interfaces: Quadstick (mouth-operated), Tecla Shield (environmental control integration), Tobii eye trackers

### 2.4 Adaptive Controllers — Hardware Ecosystem

**Xbox Adaptive Controller (XAC):**
- Released 2018, $99.99
- Large programmable A and B buttons on the flat surface
- 19 x 3.5mm jacks for external switches, buttons, mounts, and joysticks
- USB HID input for connecting additional devices
- Compatible with Xbox Series X/S, Windows PC, and selected mobile devices
- Designed in partnership with AbleGamers, SpecialEffect, Cerebral Palsy Foundation, and others

**Sony Access Controller (PS5):**
- Released 2023, $89.99
- Circular design with swappable button caps (various shapes and sizes)
- Expandable with a second Access Controller to split left/right hand functions
- 3.5mm switch inputs for external devices
- Orientation-agnostic (works in any rotation)
- Controller profile storage on the device itself

**Microsoft Proteus Controller:**
- Announced 2024/2025, $299
- Modular gamepad kit — snap-on components for customized layouts
- Designed for players who need different physical arrangements
- Broader compatibility across Xbox ecosystem

**Alternative input technologies:**
- **Eye tracking** (Tobii): Gaze-based cursor control, dwell-click selection, head tracking for camera control
- **Voice control** (Dragon NaturallySpeaking, Xbox Voice): Voice commands mapped to game actions
- **Sip-and-puff controllers**: Pneumatic switches activated by breath — often combined with head tracking
- **Foot pedals and chin controllers**: Alternative limb-based inputs
- **Mouth-operated joysticks** (QuadStick): Lip, sip, puff inputs for full gamepad emulation

### 2.5 Motor Accessibility Checklist (Implementation Priority)

| Priority | Feature | Effort |
|----------|---------|--------|
| **Basic** | Full control remapping | Medium |
| **Basic** | Toggle vs. hold options for all sustained inputs | Low |
| **Basic** | Sensitivity/dead zone adjustments for sticks | Low |
| **Basic** | Haptic feedback toggle/slider | Low |
| **Intermediate** | One-handed control schemes | Medium |
| **Intermediate** | Eliminate button mashing / QTEs (or provide alternatives) | Medium |
| **Intermediate** | No simultaneous multi-button requirements | Medium |
| **Intermediate** | Macro/combo system | Medium |
| **Advanced** | Switch scanning support | High |
| **Advanced** | Eye tracking / alternative input compatibility | High |
| **Advanced** | Post-acceptance delay (0.5s between inputs) | Low |

---

## 3. Visual Accessibility

Visual accessibility spans a wide spectrum from total blindness to color vision deficiencies, each requiring different technical solutions.

### 3.1 Colorblind Modes

**Prevalence:** ~8% of males and ~0.5% of females have some form of color vision deficiency. The three types:

| Type | Affected Colors | Prevalence |
|------|----------------|------------|
| **Deuteranopia** | Red-green (green receptor) | ~6% of males |
| **Protanopia** | Red-green (red receptor) | ~2% of males |
| **Tritanopia** | Blue-yellow | ~0.01% of all people |

**Implementation approaches:**

1. **Color palette filters** — Post-processing shader that shifts the entire game's color space. Simple to implement but can look washed out or unnatural. Games like Fortnite and Overwatch use this approach.

2. **Dual-coding** — Never rely on color alone to convey information. Always pair color with shape, pattern, text, or position. This is the gold standard approach because it works for ALL types of color blindness simultaneously and doesn't require separate filter modes.

3. **Customizable UI colors** — Let players pick their own colors for HUD elements, crosshairs, team indicators, and markers. TLOU2 offers HUD Color choices (White, Yellow, Blue, Red, Green) plus three colorblind filter modes.

4. **High-contrast outlines** — Add distinct outlines or highlights to important game elements regardless of their fill color.

**Common mistakes:**
- Using red/green as the primary distinguishing colors (most common colorblindness)
- Applying colorblind filter to UI only, not to game world elements
- Not providing a preview of each colorblind mode so players can choose
- Making colorblind mode affect screenshot/recording output (let players toggle this)

### 3.2 High Contrast Modes

**What it is:** A rendering mode that dramatically increases the visual distinction between important game elements and the background.

**TLOU2's High Contrast Display** — the industry reference:
- Mutes environment colors to near-grayscale
- Applies distinct, bold contrast colors to: allies (blue), enemies (red), items (yellow), and interactive objects (white)
- Three intensity settings
- Togglable on/off during gameplay

**Implementation approach:**
- Separate render pass or post-process shader that desaturates the background
- Overlay colored outlines or fills on tagged game objects
- Critical: Tag every interactive object in the scene with its category (ally, enemy, item, interactable)
- Performance consideration: This is essentially a custom render pass — budget GPU time accordingly

### 3.3 Text Sizing and Readability

**The problem:** Small text is the single most common accessibility complaint in games, affecting not just visually impaired players but anyone playing on a TV from across the room.

**Minimum standards:**
- **Default font size:** 28px at 1080p (equivalent to ~0.9% of screen height) for body text
- **Minimum readable:** 22px at 1080p — never go below this
- **UI text:** Should scale to at least 200% of default
- **Contrast ratio:** 4.5:1 minimum between text foreground and background (WCAG AA standard)

**Implementation requirements:**
- Scalable text size with at least 3 options (small, medium, large) — a continuous slider is better
- Background/shadow behind text for contrast regardless of in-game environment
- Sans-serif fonts by default (serif fonts reduce legibility at small sizes)
- Optional dyslexia-friendly font (OpenDyslexic or similar)
- No critical information conveyed solely through small, timed text popups

**Real-world failures (AFB Low Vision Survey, 2025):**
- Deep Rock Galactic: UI scaling maxes at 150% — insufficient for many low-vision users
- Slay the Spire: "Larger Text" setting provides negligible improvement
- Minecraft: GUI Scale hidden in Video Settings, defaults to reducing rather than increasing size

### 3.4 Screen Readers and Text-to-Speech

**The challenge:** Making a visual medium accessible to blind players is among the hardest accessibility problems in games.

**Implementation tiers:**

**Tier 1 — Menu/UI narration (minimum):**
- Read all menu items, button labels, tooltips, and notifications aloud
- Navigate menus with directional input + audio feedback
- Announce the currently focused element and its state (selected, disabled, slider value)
- TLOU2 supports 20+ languages for TTS

**Tier 2 — Game state narration:**
- Announce game events: damage taken, item pickup, objective updates
- Describe environment contextually (indoors/outdoors, nearby hazards)
- TLOU2's Enhanced Listen Mode: press buttons to scan for items (Circle) and enemies (Square) with audio pings that change pitch based on target height and distance

**Tier 3 — Full screen reader compatibility:**
- Integrate with OS-level screen readers (NVDA, JAWS on PC; VoiceOver on Apple)
- Expose UI elements via accessibility APIs (MSAA, UIA on Windows; NSAccessibility on macOS)
- Community examples: "Say the Spire" mod adds full screen reader support to Slay the Spire

**Design breakthrough — enabling by default:**
- Helldivers II provides immediate screen reader audio upon loading — users turn it OFF rather than ON
- This reversal eliminates the bootstrap problem: how does a blind player navigate to the accessibility menu to enable the screen reader?

### 3.5 Screen Magnification

**What it is:** Allowing players to zoom in on any area of the screen.

**TLOU2's implementation:**
- Uses the touchpad to position a zoom window
- Three zoom levels (Low, Medium, High)
- Available at any time during gameplay

**Best practices:**
- Don't restrict magnification to menus — allow it during gameplay
- Provide both a zoom-to-cursor mode and a moveable zoom window
- Maintain a minimum of 2x magnification at the highest setting
- Consider pausing gameplay while magnified (optional toggle)

### 3.6 Visual Accessibility Checklist

| Priority | Feature | Effort |
|----------|---------|--------|
| **Basic** | High contrast text/UI (4.5:1 ratio) | Low |
| **Basic** | Adjustable text size (3+ options) | Low |
| **Basic** | Never convey info by color alone | Design discipline |
| **Basic** | Colorblind filter modes (3 types) | Medium |
| **Intermediate** | High contrast display mode | High |
| **Intermediate** | Cursor/crosshair color options | Low |
| **Intermediate** | Screen magnification | Medium |
| **Intermediate** | Screen reader for menus | High |
| **Advanced** | Full screen reader + TTS | Very High |
| **Advanced** | Audio-only navigation (sonar, GPS) | Very High |
| **Advanced** | Enhanced Listen Mode equivalent | Very High |

---

## 4. Hearing Accessibility

### 4.1 Subtitles

**The baseline:** Subtitles should be available for ALL spoken dialogue, not just cutscenes.

**Subtitle categories (implement all three):**

1. **Story dialogue** — Main character conversations and cutscene speech
2. **Combat/gameplay dialogue** — Enemy callouts, ally warnings, NPC barks during gameplay (TLOU2 was among the first to subtitle combat dialogue)
3. **Background/ambient dialogue** — Environmental storytelling, radio chatter, overheard conversations

**Customization requirements:**
- **Size:** At least 3 options (small, medium, large); scalable slider preferred
- **Background:** Off, semi-transparent, solid dark background
- **Color:** White default, but offer alternatives (yellow is high-visibility standard)
- **Speaker identification:** Name labels with optional color coding per speaker
- **Direction indicators:** Arrow or marker showing where off-screen speakers are located
- **Position:** Subtitle placement on screen (top, center, bottom)

**TLOU2 subtitle system (reference implementation):**
- Story Dialogue + Combat Dialogue toggle (separate controls)
- Three sizes (Small, Medium, Large)
- Background options (Off, Default, Darkened)
- Speaker names with color coding
- Directional arrows for off-screen speakers

### 4.2 Visual Cues for Audio

**The challenge:** Games use sound to convey critical gameplay information — footsteps of approaching enemies, directional audio for off-screen threats, environmental audio for puzzle solving. Deaf players lose all of this.

**Implementation approaches:**

**Awareness indicators (TLOU2 model):**
- Visual rings or arrows around the player character showing threat direction
- Color-coded by threat level (yellow = suspicious, red = detected)
- Modes: Off, Stealth only, Always on
- Customizable size and color

**Directional damage indicators:**
- On-screen markers showing the direction of incoming damage
- Standard in most FPS/TPS games but should be more prominent for hearing-impaired modes

**Audio visualization:**
- Visual representation of significant sounds (footsteps, gunshots, environmental hazards)
- Cadence of Hyrule: Enemies pulse visually with the music beat, replacing audio rhythm cues with visual ones
- Fortnite: Visual sound effects mode shows icons for nearby sounds with directional arrows

**Haptic feedback:**
- Controller vibration patterns mapped to audio events
- TLOU2: Combat vibration cues and guitar vibration cues replace audio feedback
- DualSense haptics enable much richer feedback than simple rumble

### 4.3 Caption Standards

**Subtitles vs. captions — the distinction matters:**
- **Subtitles:** Transcription of spoken dialogue only
- **Closed captions:** Dialogue PLUS environmental sounds, music descriptions, and audio effects ([gunshot], [footsteps approaching], [tense music])

**Best practices from industry and film standards:**
- Caption significant background sounds: [door creaks open], [alarm blaring], [footsteps on gravel]
- Use speaker labels for all speakers, not just the main character
- Indicate music mood: [tense orchestral music], [upbeat chiptune], [silence]
- Allow independent toggling of: main dialogue, background dialogue, environmental sounds, music descriptions
- Time captions to audio — don't display too early or leave on screen too long
- Maximum two lines on screen at once
- Reading speed appropriate for target audience age

**The standardization gap:**
Research (ACM W4A 2024 study on caption preferences) highlights that there is no consistent caption standard across the game industry, unlike film/TV which follows established guidelines (DCMP, BBC). This inconsistency forces players to re-learn caption conventions for every game. The industry needs standardization similar to what DCMP provides for film.

### 4.4 Hearing Accessibility Checklist

| Priority | Feature | Effort |
|----------|---------|--------|
| **Basic** | Subtitles for all important speech | Medium |
| **Basic** | No essential info conveyed by sound alone | Design discipline |
| **Basic** | Independent volume controls (music, SFX, dialogue) | Low |
| **Intermediate** | Subtitle customization (size, background, speaker names) | Medium |
| **Intermediate** | Visual indicators for significant background sounds | Medium |
| **Intermediate** | Stereo/mono audio toggle | Low |
| **Intermediate** | Visual indication of current speaker | Low |
| **Advanced** | Full closed captions with environmental sounds | High |
| **Advanced** | Directional awareness indicators | High |
| **Advanced** | Sign language support (rare, very high cost) | Very High |

---

## 5. Cognitive Accessibility

Cognitive accessibility is the most underserved category and potentially the widest-reaching. It encompasses a huge range of conditions: dyslexia, ADHD, autism spectrum, intellectual disabilities, memory impairment, anxiety disorders, and acquired brain injuries.

### 5.1 Difficulty Options

**Beyond "Easy/Normal/Hard":**
The modern approach treats difficulty as a multi-dimensional set of sliders rather than a single linear scale.

**TLOU2's granular difficulty system:**
Five base levels (Very Light, Light, Moderate, Hard, Survivor) with independent customization of:
- **Player:** Damage taken, checkpoint frequency
- **Enemies:** Accuracy, aggression, combo complexity, movement speed
- **Allies:** Aggressiveness, how often allies kill enemies
- **Stealth:** Enemy perception range, grace periods, grab conditions
- **Resources:** Ammo/supply quantity, weapon durability, crafting yields

**Why this matters for cognitive accessibility:**
- A player with ADHD might want fast-paced combat (high enemy aggression) but frequent checkpoints (forgiving failure)
- A player with anxiety might want low enemy aggression but standard resource scarcity
- A player with processing speed differences might need slower enemy reactions but full damage

**Implementation approach:**
- Separate difficulty into 3-5 independent dimensions
- Provide named presets for common combinations
- Allow real-time adjustment (no restart required)
- Don't lock content behind difficulty levels
- Don't shame players for choosing easier settings

### 5.2 Clear Objectives and Navigation

**The problem:** Many games communicate objectives through dialogue, environmental storytelling, or implicit design — all of which can be barriers for players with cognitive disabilities.

**Solutions:**

**Objective tracking:**
- Always-visible objective summary in HUD or pause menu
- If objectives are given "in character," summarize them in plain language elsewhere
- Quest journals with clear task descriptions, not just lore entries
- Progress indicators (3/5 items collected, 2 of 4 switches activated)

**Navigation assistance:**
- Breadcrumb trails, waypoint markers, or compass indicators
- TLOU2's Navigation Assistance: pressing L3 faces the camera toward the next story objective
- Minimap with objective markers
- Option to toggle navigation aids on/off (some players find them immersion-breaking)

**Contextual help:**
- In-game hint systems that activate after detecting the player is stuck (time-based or death-count-based)
- Replayable tutorials accessible from the pause menu
- Control reminders visible during gameplay

### 5.3 Reduced Complexity and Sensory Management

**Visual complexity reduction:**
- Toggle to hide non-essential UI elements (decorative HUD, environmental particles)
- Option to disable screen shake, motion blur, depth of field
- Simple/minimalist graphic mode for players with sensory processing differences
- Photosensitivity: Eliminate or toggle off flickering lights, flashing effects, and rapid color changes

**Audio management:**
- Independent volume controls (music, SFX, dialogue, ambient)
- Option to reduce or eliminate sudden loud sounds
- Consistent audio levels (no dramatic volume spikes)

**Interaction simplification:**
- Avoid requiring complex multi-step inputs when simpler alternatives exist
- Provide auto-save and frequent checkpoints
- Allow pausing during all gameplay segments (including cutscenes)
- Eliminate or make optional timed decisions

### 5.4 Language and Communication

**Text readability:**
- Use simple, clear language — avoid jargon
- Short sentences, active voice
- Sans-serif fonts, adequate size
- Dyslexia-friendly font option (OpenDyslexic)
- Adequate line spacing and paragraph breaks

**Reinforcement across channels:**
- Pair text with icons/symbols
- Pair audio instructions with visual indicators
- Use consistent iconography throughout the game
- Highlight important words or key terms

### 5.5 Cognitive Accessibility Checklist

| Priority | Feature | Effort |
|----------|---------|--------|
| **Basic** | Clear, simple language throughout | Design discipline |
| **Basic** | Disable flashing/flickering effects | Low |
| **Basic** | Interactive tutorials | Medium |
| **Basic** | Multiple difficulty levels | Medium |
| **Intermediate** | Persistent objective display | Low |
| **Intermediate** | Navigation waypoints/breadcrumbs | Medium |
| **Intermediate** | Practice modes without failure penalties | Medium |
| **Intermediate** | Contextual in-game tips | Medium |
| **Intermediate** | Independent volume controls | Low |
| **Advanced** | Granular multi-axis difficulty | High |
| **Advanced** | Content sensitivity filters (blood/gore toggle) | Medium |
| **Advanced** | Real-time difficulty adjustment | High |

---

## 6. Xbox Accessibility Guidelines (XAGs) — Implementation Guide

### 6.1 Overview

The Xbox Accessibility Guidelines (XAGs) version 3.2 (published June 2023) are the most comprehensive, freely available accessibility standard for game development. Developed by Microsoft in partnership with industry experts and the Gaming & Disability Community, they serve as:

- **For designers:** A catalyst for generating accessibility ideas
- **For developers:** Guardrails during implementation
- **For QA teams:** A checklist for validating accessibility

**Critical distinction:** The XAGs are best practices, not certification requirements. They don't validate compliance or legal conformity. They ensure the player experience is enjoyable and playable for everyone.

### 6.2 Complete XAG List

The XAGs cover 23 guideline areas organized by topic:

| XAG # | Topic | Primary Impact |
|--------|-------|---------------|
| 101 | Text display | Vision |
| 102 | Contrast | Vision |
| 103 | Additional channels for visual and audio cues | Vision, Hearing |
| 104 | Subtitles and captions | Hearing |
| 105 | Audio customization | Hearing |
| 106 | Screen narration | Vision |
| 107 | Input | Motor |
| 108 | Game difficulty options | Cognitive, Motor |
| 109 | Object clarity | Vision |
| 110 | Haptic feedback | Hearing, Motor |
| 111 | Audio description | Vision |
| 112 | UI navigation | Motor, Vision |
| 113 | UI focus handling | Motor, Vision |
| 114 | UI context | Cognitive |
| 115 | Error messages and destructive actions | Cognitive |
| 116 | Time limits | Motor, Cognitive |
| 117 | Visual distractions | Cognitive, Vision |
| 118 | Photosensitivity | Vision, Cognitive |
| 119 | Speech-to-Text / Text-to-Speech chat | Hearing, Speech |
| 120 | Communication experiences | Hearing, Speech |
| 121 | Accessible feature documentation | All |
| 122 | Accessible customer support | All |
| 123 | Advanced best practices | All |

### 6.3 XAG Component Structure

Each XAG contains:

1. **Goal** — Desired impact on players
2. **Overview** — Introduction to the barriers players with disabilities face
3. **Scoping questions** — Helps developers identify which game elements are affected
4. **Background and foundational information** — For teams new to accessibility
5. **Key areas to target** — Specific game elements that must not be overlooked
6. **Implementation guidelines** — Prescriptive minimum standards
7. **Example content** — Screenshots and video showing proper implementation
8. **Potential player impact** — Which disability types benefit
9. **Resources and tools** — External references for deeper learning

### 6.4 Key XAG Implementation Details

**XAG 101 — Text Display:**
- Minimum 28px at 1080p for body text
- Provide text size options
- Use sans-serif fonts
- Background behind text for readability

**XAG 104 — Subtitles and Captions:**
- Subtitles for all speech (story + gameplay)
- Speaker identification
- Customizable size and background
- Enable before any audio plays

**XAG 107 — Input:**
- Full remapping of all controls
- No required simultaneous inputs
- Support for hold/toggle alternatives
- Sensitivity and dead zone adjustments

**XAG 108 — Difficulty:**
- Multiple difficulty levels
- Adjustable during gameplay
- No content locked behind difficulty
- Granular subcategories preferred

**XAG 118 — Photosensitivity:**
- No flashing above 3 Hz
- Respect OS-level reduced motion settings
- Warning before photosensitive content
- Toggle for all screen flash effects

### 6.5 Microsoft Gaming Accessibility Testing Service (MGATS)

Beyond the guidelines, Microsoft offers MGATS — an optional testing service:

- Developers submit pre-release or launched Xbox/PC titles
- Accessibility subject matter experts AND players with disabilities test the game
- Results include reproduction steps, screenshots, and remediation guidance
- Tests against all XAG criteria
- Confidential and secure process
- Available to all developers regardless of publisher relationship

### 6.6 Gaming and Disability Player Experience Guide (GADPEG)

Supplemental to the XAGs, GADPEG provides developers a holistic understanding of barriers that players with specific disability types experience. While XAGs focus on features, GADPEG focuses on player experience — what it actually feels like to play a game with a particular disability.

---

## 7. Celeste Assist Mode — Deep Dive

### 7.1 Design Philosophy

Celeste (2018, Matt Makes Games) is a critically acclaimed precision platformer whose core identity is built around challenge and difficulty. The game tells the story of Madeline climbing Celeste Mountain — a metaphor for overcoming personal struggles with anxiety and depression. The difficulty is thematically integral.

This created a tension: how do you make a game about overcoming difficulty accessible without undermining the thematic core?

**The team's answer:** Preserve the intended experience as the default, but provide tools for players who need them. The key insight is that "accessibility" and "difficulty" are not the same thing — a player with a motor disability may face a higher difficulty barrier than an able-bodied player on the same setting. Assist Mode levels the playing field rather than removing the challenge.

Developer quote: "Many people will still have just as much if not more of a challenge using assists when compared to many players on the default difficulty. Accessibility is about presenting additional options to remove barriers of access and empower disabled people to actually get that intended experience, it isn't about taking that experience away."

### 7.2 Assist Mode Features (Complete)

Accessible from the save slot menu at any time:

**Game Speed (50% to 100% in 10% increments):**
- Reduces the speed of all game systems simultaneously
- Gives players more time to react to obstacles and time inputs
- Physics quirk: Game maintains 60 FPS internally, so some physics behaviors change at lower speeds
- At 50%, effectively doubles the player's reaction time window

**Infinite Stamina:**
- Removes the stamina meter for wall-climbing
- Normally, Madeline can only cling to walls for a limited time before falling
- With infinite stamina, wall traversal becomes purely about input, not timing
- Eliminates one of the game's primary difficulty mechanisms

**Air Dashes (3 options):**
- **Default:** Level-dependent (1 dash normally, some levels grant 2)
- **2 Dashes:** Always have 2 air dashes regardless of level
- **Infinite:** Unlimited dashes, constrained to one per 15 frames (prevents spam)
- With infinite dashes, Madeline's hair remains permanently pink except during actual dashes
- Infinite dashes fundamentally changes the movement puzzle, allowing players to reach any point in a room

**Dash Assist (added in a later update):**
- Game freezes when the player holds the dash button
- Player can adjust their directional input while frozen
- Releasing the button executes the dash in the chosen direction
- Turns split-second direction decisions into deliberate choices
- Particularly valuable for players with fine motor control limitations

**Invincibility:**
- Madeline is immune to all hazards (spikes, pits, environmental damage)
- Falling into pits causes bouncing; jumping increases bounce height
- Moving blocks become intangible when touching Madeline
- One exception: The falling Heart Door in the Farewell chapter can still kill (a known bug/edge case)
- Allows players to experience the narrative and exploration without execution demands

**Chapter Skip (Assist Skip):**
- Enables skipping entire chapters from the chapter selection screen
- Only available in Assist Mode (not in Variant Mode)
- Cannot be disabled once enabled
- The nuclear option — allows players to experience the story even if gameplay is entirely inaccessible

### 7.3 The Warning Message Controversy

**Original message (v1.0-1.2):**
The original message stated that Celeste was "designed to be a challenging but accessible game, with difficulty being **essential** to the experience." This was criticized by accessibility advocates for implying that using Assist Mode meant you weren't having the "real" experience — unintentional gatekeeping.

**Revised message (v1.3.0.0):**
Following community feedback, the word "essential" was changed to "intended." The revised message reads: "Assist Mode allows you to modify the game's rules to fit your specific needs...we hope that you can still find that experience with Assist Mode."

This change — a single word — was significant because it shifted the framing from "difficulty is core and you're deviating from it" to "difficulty is the design intent, but your experience with Assist Mode is equally valid."

### 7.4 Implementation Effort

Critically, the developer team noted that implementing Assist Mode took **only a couple of days of work.** The features were mostly modifications to existing game variables:

- Game speed: Already a variable in the game loop
- Stamina: Toggle a boolean
- Dash count: Change an integer
- Invincibility: Disable collision responses
- Chapter skip: UI-only feature

**Lesson for developers:** Basic assist-mode features are not expensive to implement. The cost is primarily in deciding what to expose, not in building the systems.

### 7.5 Criticism and Limitations

While praised as a landmark in accessibility philosophy, Celeste's Assist Mode has legitimate limitations:

- **No motor accessibility for inputs:** The game doesn't offer control remapping or alternative input methods. A player who cannot press buttons quickly still cannot play even with Assist Mode.
- **Level design remains inaccessible:** Josh Bycer (Gamasutra/Game Developer) argues that the level architecture itself creates barriers that Assist Mode doesn't address. Rooms are spatially complex in ways that confuse players with cognitive disabilities.
- **Binary approach:** Most features are on/off rather than granular sliders. There's no "reduce spike damage by 50%" — only full invincibility.
- **No visual accessibility:** No colorblind modes, high contrast modes, text sizing, or screen reader support.

**Takeaway:** Celeste's Assist Mode is an excellent model for *difficulty accessibility* but not for *comprehensive accessibility*. It shows that even minimal investment can dramatically expand who can play your game — but it's not a substitute for addressing motor, visual, hearing, and cognitive barriers.

---

## 8. The Last of Us Part II — Gold Standard Analysis

### 8.1 Why TLOU2 Is the Industry Benchmark

The Last of Us Part II (2020, Naughty Dog) shipped with **more than 60 accessibility settings** spanning every accessibility category. It was the first AAA game that could be completed entirely by a blind player. It didn't just add options — it fundamentally reconceived how a major action game relates to player ability.

**Key consultants:** Morgan Baker (deaf accessibility), James Rath (blind accessibility), Ian Hamilton (general accessibility), among others.

### 8.2 Complete Feature Inventory

#### Vision Accessibility (Groundbreaking)

**High Contrast Display:**
- Three settings that mute environment colors and add distinct contrast coloring
- Categories: allies (blue), enemies (red), items (yellow), interactive objects (white)
- Effectively renders the game as a visual signal system for blind/low-vision players

**Text-to-Speech:**
- Comprehensive narration of all menus and on-screen text
- Supports 20+ languages
- Automatic enablement if console-level TTS is active

**Screen Magnifier:**
- Zoom in on any screen area via touchpad
- Three levels: Low, Medium, High
- Available during gameplay, not just menus

**Navigation for Blind Players:**
- **Navigation Assistance:** L3 faces camera toward story progression, marking the path
- **Enhanced Listen Mode:** Scan for items (Circle) and enemies (Square)
- Audio pings change pitch based on target height and distance
- Scan Range: 10m-30m adjustable
- Scan Time: 1s-5s adjustable

**Traversal Assistance:**
- Auto-jump at ledges
- Auto-climb ledges
- Auto-squeeze through gaps
- Ledge Guard: Prevents fatal falls

**Skip Puzzle Option:**
- Any puzzle can be bypassed from the pause menu
- Eliminates spatial reasoning barriers entirely

**HUD Customization:**
- HUD Color: White, Yellow, Blue, Red, Green
- HUD Colorblind Mode: Protanopia, Deuteranopia, Tritanopia
- HUD Background: Light, Darkened
- HUD Flashing toggle
- Persistent Center Dot reticle
- HUD Scale: Large option
- Translation Prompts for in-world text (Off, On, Auto)

#### Hearing Accessibility

**Awareness Indicators:**
- Visual markers showing threat direction and state
- Modes: Off, Stealth only, Always on
- Customizable size and color

**Subtitle System:**
- Story Dialogue vs. Story + Combat Dialogue (separate toggles)
- Size: Small, Medium, Large
- Background: Off, Default, Darkened
- Speaker names with color coding
- Directional arrows for off-screen speakers

**Additional Cues:**
- Pick-Up Notifications (visual display)
- Dodge Prompts (Sometimes, Frequent)
- Combat Vibration Cues
- Guitar Vibration Cues

#### Motor Accessibility

**Control Remapping:**
- Every command remappable to any input (including touchpad swipes and controller shake)
- Pre-built schemes: Default, Right Hand Only, Left Hand Only, 3 Custom
- Controller Orientation: Default, Left, Right, Upside Down
- Left/Right Stick swap

**Hold-to-Toggle Conversions (exhaustive):**
- Repeated button presses: Tap or Hold
- Melee Combos: Tap or Hold
- Aiming: Hold or Toggle
- Listen Mode: Hold or Toggle
- Sprinting: Hold or Toggle
- Crafting: Hold or Toggle
- Backpack Weapon Swap: Hold or Toggle
- Bow Firing: Hold or Taps
- Hold Breath: Hold or Toggle

**Assistance Features:**
- Camera Assist (On, Off, Horizontal only, Vertical only)
- Lock-On Aim (Off, On, Auto-Target with strength slider 1-10)
- Arc-Throw Lock-on with strength slider
- Auto Weapon Swap
- Auto Pick-Up
- Infinite Breath (swimming)

#### Combat Accessibility (Master Toggle)

When Combat Accessibility is enabled:
- Hostages Don't Escape
- Allies Don't Get Grabbed
- Enemies Don't Flank
- Reduced Enemy Perception
- Reduced Enemy Accuracy
- Enhanced Dodge effectiveness
- Invisible While Prone (Off, Limited, Unlimited)
- Weapon Sway toggle
- Slow Motion (Off, While Aiming, Toggle)

#### Audio Cue Systems

**Traversal Audio Cues:**
Distinct sounds for: jumpable gaps, climbable ledges, squeeze-throughs, crouch areas, pickups, breakable glass, movement control changes, Ledge Guard activation

**Combat Audio Cues:**
Distinct sounds for: grab/strike prompts, incoming melee attacks, arrow impacts, aiming at enemies, landing shots

**Audio Volumes:**
- Effects (0-100)
- Dialogue (0-100)
- Music (0-100)
- Cinematics (0-100)
- Accessibility Audio Cues (0-100)
- Text-to-Speech (0-100)
- Audio Cue Glossary — reference list of all custom sounds and their meanings

#### Motion Sickness Prevention

- Camera Shake intensity slider (1-10)
- Motion Blur intensity slider (1-10)
- Camera Distance adjustment (-5 to +5)
- Field of View adjustment (-5 to +5)
- Dolly Zoom Effect toggle
- Full Screen Effects toggle

#### Accessibility Presets

Three one-click presets that configure all recommended settings for:
- **Vision preset:** Enables TTS, high contrast, navigation assistance, enhanced listen mode, traversal assistance, audio cues, skip puzzles
- **Hearing preset:** Enables awareness indicators, subtitles with speaker names, combat dialogue, vibration cues, dodge prompts
- **Motor preset:** Enables lock-on aim, camera assist, auto pick-up, hold-to-toggle conversions, combat accessibility features

### 8.3 What Made TLOU2 Different

1. **Accessibility was planned from pre-production**, not bolted on after development
2. **Dedicated accessibility team** with external consultants from the disability community
3. **Preset system** eliminates the overwhelming "60 settings" problem — one click gets you 80% of the way
4. **Every feature interconnects** — navigation assistance + enhanced listen mode + audio cues + traversal assistance together create a coherent blind-play experience, not a collection of isolated toggles
5. **No compromise on core game quality** — the game won Game of the Year alongside being the most accessible game ever made

### 8.4 Lessons for Other Developers

- **Start with presets:** Even if you can't match 60 features, providing 3 one-click presets (vision/hearing/motor) that configure a reasonable default is transformative
- **Audio cue design requires dedicated effort:** TLOU2's audio cue glossary suggests significant sound design investment — each cue must be distinctive, learnable, and not annoying over 25+ hours
- **Blind-playable is possible for action games:** If TLOU2 can do it with stealth combat and environmental traversal, most games can provide some level of blind accessibility
- **Hold-to-toggle is cheap:** Converting every "hold" input to an optional toggle is low-effort, high-impact

---

## 9. Testing with Disabled Players

### 9.1 Why Testing Matters

Automated accessibility testing catches perhaps 30% of accessibility issues. The remaining 70% require human evaluation — specifically, evaluation by people who actually use the features. A sighted developer testing a screen reader experience will miss critical usability issues that a blind player identifies immediately.

### 9.2 Testing Services and Programs

**Microsoft Gaming Accessibility Testing Service (MGATS):**
- Available to all Xbox and PC game developers
- Games tested by accessibility SMEs + players with disabilities
- Results include: reproduction steps, screenshots, remediation guidance
- Tests against all XAG criteria
- Confidential process
- Free to developers (Microsoft-subsidized)

**Keywords Studios Accessibility Quality Assurance (AQA):**
- Professional QA service with accessibility specialization
- Pre-built test plans with specific test cases covering all accessibility areas
- Usually 1-2 QA testers per targeted platform + accessibility lead oversight
- Works alongside disability consultants
- Available as a contracted service

**AbleGamers Player Panels:**
- Connects studios with hundreds of players with disabilities
- For game design input AND playtesting
- Partnered with top publishers, AAA studios, and indie developers
- Players provide authentic feedback on accessibility implementations

**Xbox Accessibility Insider League (XAIL):**
- Special group within Xbox Insiders Program
- Over 100,000 members interested in accessibility
- Developers can push game builds to XAIL for community testing
- Large-scale feedback on accessibility features

**SpecialEffect DevKit:**
- Free resource for game developers
- Focused on physical/motor accessibility
- Provides testing tools and guidance
- Based in the UK, works internationally

**Player Research (Advancing Accessibility):**
- Professional user research firm
- Conducts playtests and research projects with players who have accessibility needs
- Scientific methodology (controlled studies, structured feedback)
- Available as a consulting engagement

**PlaytestCloud Accessibility Playtests:**
- Platform for remote accessibility playtesting
- Recruits diverse testers including players with disabilities
- Video recordings of test sessions for analysis

### 9.3 Testing Methodology Best Practices

**When to test:**
- **Pre-production:** Validate accessibility approach with disability community (concept testing)
- **Prototype:** Test basic accessibility features early — retrofitting is 3-10x more expensive
- **Alpha:** Comprehensive accessibility audit against XAGs or Game Accessibility Guidelines
- **Beta:** Playtesting with disabled players for real-world usability
- **Pre-release:** Final pass with MGATS or professional AQA
- **Post-launch:** Ongoing community feedback and iteration

**Who to include:**
- Players with motor disabilities (range: RSI to quadriplegia)
- Players who are blind or have low vision
- Players who are Deaf or hard of hearing
- Players with cognitive disabilities (ADHD, dyslexia, autism)
- Players who use assistive technology (switch users, eye-tracking users, screen reader users)
- Non-disabled players (to verify features don't negatively impact default experience)

**How to structure sessions:**
1. **Free play observation:** Let the player attempt to play without guidance — observe what breaks
2. **Task-based testing:** Ask the player to complete specific game actions and note barriers
3. **Settings exploration:** Have the player configure accessibility settings and evaluate discoverability
4. **Comparative testing:** Test the same scenario with accessibility features on vs. off
5. **Exit interview:** Structured feedback on pain points, suggestions, and overall experience

**What to document:**
- Barrier type (motor, visual, hearing, cognitive)
- Severity (blocking, major, minor, cosmetic)
- Reproduction steps
- Player's assistive technology setup
- Player's self-described disability and typical gaming setup
- Screenshots/video of the barrier

### 9.4 Building an Internal Accessibility Testing Program

For studios without budget for external services:

1. **Recruit from community:** Post in disability gaming communities (AbleGamers, DAGER System, Can I Play That?, r/disabledgamers)
2. **Compensate testers:** Disabled playtesters are providing expert consultation — pay them fairly
3. **Train QA team:** Have at least one QA tester complete AbleGamers' Certified APX course
4. **Create an accessibility test plan:** Use the XAGs as a checklist framework
5. **Simulate conditions:** Have QA testers play with one hand, with display in grayscale, with audio muted — this catches obvious issues (but is NOT a substitute for testing with actual disabled players)

---

## 10. Accessibility as Market Expansion

### 10.1 The Business Case

**The numbers:**
- Global gaming market: ~$188 billion (2024), projected to reach $205 billion by 2026
- Gamers worldwide: ~3 billion by 2029
- 20-30% of gamers have a disability — that's **400-600 million people** in the current gaming population
- 45% of people with disabilities play video games — the other 55% are potential converts if accessibility barriers are removed
- 1.3 billion people worldwide have a disability (WHO) — the largest underserved market in gaming

**The accessibility spending multiplier:**
Disabled gamers don't just buy games — they buy hardware, peripherals, subscriptions, and DLC. A player who previously couldn't play games but can now access them through an accessible title often becomes a highly engaged, long-term customer.

### 10.2 Success Stories

**The Last of Us Part II (2020):**
- Over 10 million copies sold
- Game of the Year at The Game Awards
- Accessibility was a major PR narrative — generated significant positive press coverage
- Directly attributable new players from the disability community who had never been able to play a Naughty Dog game

**Celeste (2018):**
- Over 1 million copies sold within a year (remarkable for an indie platformer)
- Assist Mode expanded the audience beyond the "hardcore platformer" niche
- Frequently cited as the example of how difficulty accessibility doesn't hurt sales

**Fortnite:**
- Visual sound effects mode, colorblind settings, and auto-run options
- One of the most popular games globally — accessibility features serve the 350+ million registered players

**Diablo IV (2024):**
- Over 50 accessibility features including text assistance, control remapping, vision assistance, colorblind filters, and both built-in + third-party screen reader support
- Massive commercial success

### 10.3 The Curb-Cut Effect

The "curb cut effect" — named after sidewalk curb cuts designed for wheelchair users that benefit everyone (parents with strollers, delivery workers, cyclists, travelers with luggage) — applies directly to game accessibility:

- **Subtitles:** Used by 80%+ of players, most of whom aren't deaf — people play in noisy environments, at low volume, or in a language they're still learning
- **Remappable controls:** Used by competitive players optimizing their layout, not just disabled players
- **Adjustable difficulty:** Used by time-constrained adults, not just cognitively impaired players
- **Text sizing:** Used by anyone playing on a TV from a couch, not just visually impaired players
- **Toggle vs. hold:** Reduces RSI risk for ALL players during long sessions

**Every accessibility feature benefits a far larger audience than just disabled players.** This is the strongest business case: you're not building features for 20% of your audience — you're building features that 80%+ will use.

### 10.4 Brand and Reputation Value

- Accessible games receive dedicated coverage from outlets like Can I Play That?, DAGER System, and mainstream gaming press
- Awards recognition: The Game Awards added an Innovation in Accessibility category in 2020
- Community goodwill: The disability gaming community is vocal, loyal, and influential on social media
- Regulatory preparation: Building accessibility now positions studios ahead of inevitably tightening legal requirements (EAA, GPSR, potential future CVAA expansion)

### 10.5 Cost-Benefit Analysis

**Low-cost, high-impact features (implement first):**
- Subtitles with customization: ~1-2 developer-weeks
- Control remapping: ~1-3 developer-weeks (if input system supports it)
- Text sizing options: ~1 developer-week
- Colorblind modes: ~1 developer-week (post-process shader)
- Hold/toggle alternatives: ~1 developer-day per input
- Multiple difficulty levels: Design cost, minimal engineering

**Medium-cost, high-impact features:**
- High contrast mode: ~2-4 developer-weeks
- Screen reader for menus: ~2-4 developer-weeks
- Comprehensive audio cues: ~4-8 developer-weeks (primarily sound design)
- Switch scanning support: ~2-4 developer-weeks

**High-cost, transformative features:**
- Full blind-playable (TLOU2 level): ~3-6 developer-months
- Complete audio description track: ~2-3 developer-months
- Sign language support: ~6+ developer-months + ongoing localization costs

---

## 11. Legal and Regulatory Landscape

### 11.1 CVAA (United States)

**21st Century Communications and Video Accessibility Act (2010):**
- Requires accessibility for "advanced communications services" (ACS) in video games
- ACS includes: two-way VOIP, text communication (email, IM, chat), video conferencing, and browsers
- Game communication exemption expired December 31, 2018

**What it requires:**
- If your game has voice chat, it must also have text chat
- If your game has text chat, it must be usable with screen readers
- Communication features must support assistive technology
- Accessibility must be "achievable" — not an undue burden

**What it does NOT require:**
- Accessibility of gameplay itself
- Subtitles for in-game dialogue (unless it's player-to-player communication)
- Motor or cognitive accessibility features
- Any specific accessibility standard for single-player content

**Penalties:**
- Up to $100,000 per violation
- Up to $100,000 per day for continuing violations
- Maximum $1,000,000 for any single act or failure to act

**FCC filing requirement:**
- Developers must file accessibility information with the FCC
- Record-keeping requirements for accessibility efforts

### 11.2 European Accessibility Act (EAA)

**Compliance deadline: June 28, 2025**

**Scope (narrower than expected for games):**
- Applies to games through two service categories:
  1. **Electronic Communication Services:** If your game has voice/video/text chat with "meaningful utility" (not minor/ancillary)
  2. **E-commerce Services:** In-game purchases or game sales through websites/mobile apps (NOT console storefronts)
- Does NOT require accessibility of gameplay itself (similar to CVAA)

**Technical standard:** EN 301 549 (equivalent to WCAG 2.1 + additional requirements):
- Screen reader/menu narration support
- Captions and audio descriptions for video/audio
- Keyboard accessibility
- Color contrast (4.5:1 minimum)
- Text scaling up to 200%
- Proper heading hierarchy and link descriptions

**Exemption:** Micro-enterprises (under 10 employees AND less than EUR 2M turnover/balance sheet)

**Documentation requirements:**
- Document how accessibility is achieved
- Provide accessibility information in Terms & Conditions
- Maintain records for service duration
- Report compliance to authorities on request

### 11.3 General Product Safety Regulation (GPSR)

**Applies to all products on EU market after December 13, 2024**

**Key requirements for games:**

**Photosensitive Epilepsy (PSE):**
- Compliance presumed if following ISO 9241-391:2016 (seizure risk reduction)
- Addresses flashing frequency thresholds
- Safety must be achieved "primarily through design and features" — warnings alone are insufficient
- This effectively makes seizure triggers illegal in EU markets beyond certain thresholds

**Mental Health:**
- GPSR explicitly lists mental health as a safety concern, particularly for children
- Online-connected products receive additional scrutiny

**Mandatory compliance elements:**
1. Internal safety contact with public-facing details
2. EU-based "responsible person" (required for non-EU developers)
3. Documented risk assessment
4. Technical documentation and declaration of conformity
5. Product identification (serial numbers or unique IDs)
6. Incident reporting via EU SafetyGate portal
7. Accessible channel for consumer safety complaints

**No small-company exemption** (unlike EAA)

**Free tool:** EA's IRIS library is free/open-source for seizure risk testing

### 11.4 Compliance Matrix for Developers

| Requirement | CVAA (US) | EAA (EU) | GPSR (EU) |
|-------------|-----------|----------|-----------|
| Voice chat text alternative | Required | Required | N/A |
| Screen reader for chat/menus | Required (if chat exists) | Required (if chat/e-commerce exists) | N/A |
| Gameplay accessibility | Not required | Not required | Not required |
| Photosensitivity protection | Not required | Not required | Required |
| Safety risk assessment | Not required | Not required | Required |
| Text scaling | Not required | Required (for web/app commerce) | N/A |
| Color contrast | Not required | Required (4.5:1 for web/app) | N/A |
| Deadline | Active since Jan 2019 | June 28, 2025 | Dec 13, 2024 |
| Small company exempt? | No | Micro-enterprises only | No |

---

## 12. Game Accessibility Guidelines Framework

The [Game Accessibility Guidelines](https://gameaccessibilityguidelines.com/) (maintained by an industry collaboration) organize recommendations into three tiers across six categories.

### 12.1 Tier Definitions

| Tier | Criteria | Description |
|------|----------|-------------|
| **Basic** | High reach, high impact, low cost | Easy to implement, wide-reaching, apply to almost all game mechanics |
| **Intermediate** | Moderate reach/impact/cost | Require some planning and effort but still good general design |
| **Advanced** | Lower reach, high impact for those affected, higher cost | Complex adaptations for profound impairments and specific mechanics |

### 12.2 Category Breakdown (Key Guidelines)

**Motor — Basic:**
- Adjustable game speed
- Haptics toggle/slider
- Adjustable control sensitivity
- Full control remapping
- Simplified control schemes

**Motor — Intermediate:**
- Macro system
- Resizable/rearrangeable interfaces
- Hold-to-toggle alternatives
- Eliminate button mashing/QTEs
- No simultaneous multi-input requirements
- Multiple input device support

**Motor — Advanced:**
- Assistive technology compatibility (switches, eye tracking)
- 0.5s post-acceptance delay between inputs
- Eliminate timing-essential gameplay (or provide skip)

**Cognitive — Basic:**
- No flickering images or repetitive patterns
- Player-controlled text progression
- Interactive tutorials
- Simple, clear language
- Quick game start (no deep menu navigation)
- Readable default font size

**Cognitive — Intermediate:**
- Highlighted important words
- Practice modes without penalties
- Always-accessible control reminders
- Persistent current objective display
- Contextual in-game help/tips
- Independent volume controls

**Visual — Basic:**
- High contrast text/UI (4.5:1 ratio)
- Readable default font size
- No essential info by color alone
- Large, well-spaced interactive elements

**Visual — Advanced:**
- Audio description track
- Binaural audio simulation
- Full screen reader support (including installers)
- Voiced GPS navigation
- Pingable sonar-style audio map
- Adjustable font size

**Hearing — Basic:**
- Clear, legible subtitles
- No essential info by sound alone
- Independent volume controls
- Subtitles for all important speech

**Hearing — Intermediate:**
- Stereo/mono toggle
- Customizable subtitle presentation
- Visual speaker identification
- Captions for significant background sounds
- Text chat alongside voice for multiplayer

### 12.3 Implementation Strategy

The guidelines recommend reviewing them **before any work starts** — at game design document stage. Many guidelines can be met through simple design decisions at that stage. The later in development they're addressed, the more expensive retrofitting becomes.

**Priority approach:** Start with Basic tier across all categories. This reaches the most people with the least effort. Then expand to Intermediate based on your game's specific mechanics.

---

## 13. Accessible Player Experiences (APX) Design Patterns

### 13.1 Overview

Developed by the AbleGamers Charity, APX is a data-driven set of design patterns based on input from hundreds of players with disabilities. Unlike the XAGs (which are prescriptive standards) or the Game Accessibility Guidelines (which are a reference checklist), APX provides **design patterns** — reusable solutions to common accessibility problems.

### 13.2 Access Patterns (11 Patterns)

These address input, communication, and display accessibility:

| Pattern | Description |
|---------|-------------|
| **Flexible Controllers** | Support for multiple input devices and configurations |
| **Same Controls But Different** | Same actions, alternative input methods |
| **Improved Precision** | Assist features for accuracy-dependent inputs |
| **Flexible Text Entry** | Multiple methods for text input (keyboard, voice, predictive) |
| **Second Channel** | Provide info through multiple sensory channels |
| **Clear Channels** | Clean, uncluttered information presentation |
| **Distinguish This From That** | Clear visual/audio distinction between game elements |
| **Flexible Displays** | Customizable visual presentation |
| **Clear Text** | Readable, scalable text |
| **Personal Interface** | Customizable UI layout and elements |
| **Leave It There** | Persistent information display |

### 13.3 Challenge Patterns (10 Patterns)

These modify gameplay difficulty and pacing:

| Pattern | Description |
|---------|-------------|
| **Moderation In All Things** | Balanced difficulty with adjustable parameters |
| **Undo Redo** | Forgiving mistake recovery |
| **Play Alongside** | Cooperative play with different ability levels |
| **House Rules** | Player-defined rule modifications |
| **Helping Hand** | AI assistance and automation options |
| **Slow It Down** | Time manipulation and speed control |
| **Bypass** | Skip past inaccessible content |
| **Training Ground** | Low-stakes practice environments |
| **Total Recall** | Persistent reminders and information access |
| **Save Early, Save Often** | Frequent, flexible save systems |

### 13.4 APX Training and Certification

AbleGamers offers **Certified Accessible Player Experiences** courses:
- Custom classes available for studios
- Bronze, Silver, and Gold subscription tiers providing discounted services
- Player Panels for direct testing with disabled players
- Professional consultation for accessibility implementation
- Client roster includes Sony, Blizzard Entertainment, Warner Brothers

---

## 14. Implementation Priorities for Indie Developers

### 14.1 The 80/20 Rule for Accessibility

Not every game needs 60+ accessibility features. Here's a prioritized list that provides maximum impact with minimum investment:

**Day One Must-Haves (Basic tier — 1-2 weeks total):**
1. Full control remapping
2. Subtitles with size options for all dialogue
3. No essential info conveyed by color alone
4. Adjustable text size
5. Independent volume controls (music, SFX, dialogue)
6. Multiple difficulty levels
7. Toggle for screen flash/shake effects
8. Hold-to-toggle for all sustained inputs

**Week Two Additions (Intermediate tier):**
9. Colorblind mode (3 types)
10. Subtitle customization (background, speaker names)
11. Navigation waypoints/objective markers
12. Game speed adjustment option
13. High contrast mode (even a simple version)
14. Contextual in-game help/hints

**If Budget Allows (Advanced tier):**
15. Screen reader for menus (TTS)
16. One-handed control schemes
17. Granular difficulty sliders
18. Audio cues for visual events
19. Skip options for non-core content

### 14.2 Engine-Specific Resources

**Unity:**
- Unity Accessibility Plugin (open source)
- UI Toolkit has built-in accessibility API support
- Unity's accessibility documentation and samples

**Unreal Engine:**
- CommonUI system supports keyboard/gamepad navigation
- Slate accessibility framework for screen readers
- UE5's Enhanced Input system supports complex remapping

**Godot:**
- Built-in input remapping system
- RichTextLabel supports BBCode for text formatting
- Theme system allows UI scaling
- Community addons for accessibility features

### 14.3 Cost Estimation Template

| Feature | Designer Hours | Engineer Hours | QA Hours | Total (rough) |
|---------|---------------|---------------|----------|---------------|
| Control remapping | 4 | 16-40 | 8 | 28-52 |
| Subtitles (basic) | 8 | 16 | 8 | 32 |
| Subtitle customization | 4 | 16 | 8 | 28 |
| Colorblind filter | 2 | 8-16 | 4 | 14-22 |
| Text size options | 2 | 8-16 | 4 | 14-22 |
| Difficulty options | 16 | 8-24 | 16 | 40-56 |
| High contrast mode | 8 | 24-40 | 8 | 40-56 |
| Screen reader (menus) | 8 | 40-80 | 16 | 64-104 |
| Hold-to-toggle | 2 | 4-8 per input | 4 | 10-14 |
| Game speed slider | 2 | 4-8 | 4 | 10-14 |

---

## 15. Key Organizations and Resources

### 15.1 Advocacy and Consulting Organizations

| Organization | Focus | Key Offering |
|-------------|-------|-------------|
| [AbleGamers](https://ablegamers.org/) | All accessibility | APX patterns, Player Panels, training, equipment grants |
| [SpecialEffect](https://www.specialeffect.org.uk/) | Motor accessibility | DevKit resource, custom controller setups, UK-based |
| [Can I Play That?](https://caniplaythat.com/) | Reviews & advocacy | Accessibility reviews of released games by category |
| [DAGER System](https://dagersystem.com/) | Reviews | Disability Accessibility Grade for games |
| [IGDA Game Accessibility SIG](https://igda-gasig.org/) | Industry standards | Developer resources, CVAA/EAA guidance |
| [Game Accessibility Nexus](https://www.gameaccessibilitynexus.com/) | Community hub | News, interviews, guideline updates |
| [Player Research](https://www.playerresearch.com/) | UX research | Professional accessibility playtesting |

### 15.2 Standards and Guidelines

| Resource | Publisher | URL |
|----------|----------|-----|
| Xbox Accessibility Guidelines (XAGs) v3.2 | Microsoft | [learn.microsoft.com/gaming/accessibility/guidelines](https://learn.microsoft.com/en-us/gaming/accessibility/guidelines) |
| Game Accessibility Guidelines | Industry collaboration | [gameaccessibilityguidelines.com](https://gameaccessibilityguidelines.com/) |
| Accessible Player Experiences (APX) | AbleGamers | [accessible.games](https://accessible.games/) |
| EN 301 549 (European ICT standard) | ETSI | [etsi.org](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/) |
| WCAG 2.1 | W3C | [w3.org/WAI/WCAG21](https://www.w3.org/WAI/WCAG21/quickref/) |
| Gaming & Disability Player Experience Guide | Microsoft | [learn.microsoft.com](https://learn.microsoft.com/en-us/gaming/accessibility/gadpeg) |

### 15.3 Testing Services

| Service | Provider | Cost |
|---------|----------|------|
| MGATS | Microsoft | Free (for Xbox/PC titles) |
| AQA | Keywords Studios | Contracted |
| Player Panels | AbleGamers | Subscription tiers |
| XAIL | Microsoft/Xbox Insiders | Free (community program) |
| Accessibility Playtests | PlaytestCloud | Per-session |

### 15.4 Hardware References

| Device | Price | Platform | Key Feature |
|--------|-------|----------|-------------|
| Xbox Adaptive Controller | $99.99 | Xbox, PC, Mobile | 19 external switch jacks |
| Sony Access Controller | $89.99 | PS5 | Modular swappable buttons |
| Microsoft Proteus Controller | $299 | Xbox | Fully modular gamepad kit |
| Tobii Eye Tracker 5 | ~$229 | PC | Gaze and head tracking |
| QuadStick | ~$500+ | Multi-platform | Mouth-operated full gamepad |

### 15.5 Tools and Libraries

| Tool | Purpose | Cost |
|------|---------|------|
| EA IRIS | Photosensitivity/seizure risk analysis | Free/open-source |
| Colour Contrast Analyser | Check text contrast ratios | Free |
| Color Oracle | Simulate colorblind vision | Free |
| "Say the Spire" (mod) | Screen reader for Slay the Spire | Free (community) |
| Accessibility Insights | Microsoft testing tool suite | Free |

---

## 16. Sources

### Motor Accessibility
- [Adaptive Gaming Equipment — AbleGamers](https://ablegamers.org/adaptive-gaming-equipment/)
- [25 Adaptive Gaming Controllers for Disabled People — LifeZest](https://lifezest.co/adaptive-gaming-controllers/)
- [Accessible Games for All: Inclusive Designs in 2026 — TalkyTechNews](https://www.talkytechnews.com/accessible-games-for-all-inclusive-designs-in-2026/)
- [Accessible Gaming in 2025: Breaking Barriers — disABLEd guy](https://www.disabledguy.ca/2025/04/accessible-gaming-in-2025-breaking.html)
- [Interface Design for Disabled Gamers in 2025 — Ronnie Designs](https://ronnie-designs.com/inclusive-game-design/)
- [Xbox Adaptive Controller — Microsoft Garage](https://www.microsoft.com/en-us/garage/wall-of-fame/xbox-adaptive-controller/)
- [Accessible Gaming — Evil Controllers](https://www.evilcontrollers.com/accessible-gaming)

### Visual Accessibility
- [Video Game Accessibility: Examples & Best Practices — Accessibly](https://accessiblyapp.com/blog/video-game-accessibility/)
- [A Survey of Low Vision Accessibility in Video Games — AFB AccessWorld (Spring 2025)](https://afb.org/aw/spring2025/low-vision-game-survey)
- [Color Blindness Accessibility in Video Games — Filament Games](https://www.filamentgames.com/blog/color-blindness-accessibility-in-video-games/)
- [How to Make Game Colors Accessible — IndieKlem](https://indieklem.substack.com/p/how-to-make-colors-games-accessible)
- [Provide High Contrast Between Text/UI and Background — Game Accessibility Guidelines](https://gameaccessibilityguidelines.com/provide-high-contrast-between-text-ui-and-background/)

### Hearing Accessibility
- [Deaf Accessibility in Video Games — Morgan L. Baker](https://leahybaker.com/deaf_access/)
- [Deaf Accessibility in Video Games — Game Developer (Gamasutra)](https://www.gamedeveloper.com/audio/deaf-accessibility-in-video-games)
- [Xbox Accessibility Guideline 104 — Microsoft Learn](https://learn.microsoft.com/en-us/gaming/accessibility/xbox-accessibility-guidelines/104)
- [Captions Preferences and Inclusivity of Deaf and Hard-of-Hearing Players — ACM W4A 2024](https://dl.acm.org/doi/10.1145/3677846.3677858)
- [Integrating Captions in Video Games — Way With Words](https://waywithwords.net/resource/integrating-captions-in-video-games/)
- [What Video Game Developers Should Know About Deaf Accessibility — Accessibility.com](https://www.accessibility.com/blog/what-video-game-developers-should-know-about-deaf-accessibility)

### Cognitive Accessibility
- [How to Create Video Games with Cognitive Accessibility Features: Literature Review — Springer (2025)](https://link.springer.com/article/10.1007/s10209-025-01231-5)
- [Basic Accessibility Options for Cognitive Accessibility — Can I Play That?](https://caniplaythat.com/2019/09/12/basic-accessibility-options-for-cognitive-accessibility/)
- [Playing on Hard Mode: Accessibility, Difficulty and Joy — ACM CHI 2024](https://dl.acm.org/doi/fullHtml/10.1145/3613904.3642804)
- [Video Games and Disability — A Risk and Benefit Analysis — PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10943698/)
- [Game Accessibility — Wikipedia](https://en.wikipedia.org/wiki/Game_accessibility)

### Xbox Accessibility Guidelines
- [Xbox Accessibility Guidelines — Microsoft Learn](https://learn.microsoft.com/en-us/gaming/accessibility/guidelines)
- [XAG Version History — Microsoft Learn](https://learn.microsoft.com/en-us/gaming/accessibility/xag-version-history)
- [The Future of Game Accessibility on Xbox — Xbox Wire](https://news.xbox.com/en-us/2021/02/16/xbox-accessibility-guidelines-and-testing/)
- [Updated Xbox Accessibility Guidelines: A Dialogue with Brannon Zahand — Game Accessibility Nexus](https://www.gameaccessibilitynexus.com/blog/2021/02/27/updated-xbox-accessibility-guidelines-a-dialogue-with-brannon-zahand/)
- [Developer Accessibility Resources — Microsoft Learn](https://learn.microsoft.com/en-us/gaming/accessibility/developer-resources)

### Celeste Assist Mode
- [Dissecting Design — The (In)Accessible Nature of Celeste — Game Developer](https://www.gamedeveloper.com/design/dissecting-design----the-in-accessible-nature-of-celeste)
- [The Small But Important Change Celeste Made to Its Celebrated Assist Mode — VICE](https://www.vice.com/en/article/celeste-assist-mode-change-and-accessibility/)
- [Celeste and the Case for Accessibility Options in Games — Goomba Stomp](https://goombastomp.com/celeste-accessibility-options/)
- [Celeste Assist Mode — Game Accessibility Guidelines](https://gameaccessibilityguidelines.com/celeste-assist-mode/)
- [Assist Mode — Celeste Wiki](https://celeste.ink/wiki/Assist_Mode)
- [Celeste and The Failed Promise of Accessibility — John Silver (Medium)](https://medium.com/@johnsilverguy/celeste-and-the-failed-promise-of-accessibility-5460f9cb9e85)

### The Last of Us Part II
- [Accessibility Options for TLOU2 — PlayStation](https://www.playstation.com/en-us/games/the-last-of-us-part-ii/accessibility/)
- [TLOU2 Accessibility Features Detailed — PlayStation Blog](https://blog.playstation.com/2020/06/09/the-last-of-us-part-ii-accessibility-features-detailed/)
- [TLOU2 Accessibility Features — Naughty Dog](https://www.naughtydog.com/blog/the_last_of_us_part_ii_accessibility_features_detailed)
- [Accessibility Consultation: TLOU2 — Morgan L. Baker](https://leahybaker.com/tlou2_access/)
- [TLOU2 Motor Accessibility Options — GameAccess by SpecialEffect](https://gameaccess.info/the-last-of-us-part-ii-motor-accessibility-options/)
- [TLOU2 Remastered Accessibility Review — BrandonCole.Net](https://www.brandoncole.net/?p=574)

### Testing with Disabled Players
- [Microsoft Gaming Accessibility Testing Service (MGATS) — Microsoft Learn](https://learn.microsoft.com/en-us/gaming/accessibility/mgats)
- [What is Accessibility Quality Assurance (AQA)? — Keywords Studios](https://www.keywordsstudios.com/en/about-us/news-events/news/what-is-accessibility-quality-assurance-aqa/)
- [Accessibility Testing in Video Games — TestDevLab](https://www.testdevlab.com/blog/accessibility-testing-in-video-games)
- [Advancing Accessibility — Player Research](https://www.playerresearch.com/what-we-do/advancing-accessibility/)
- [Include People with Impairments in Play-Testing — Game Accessibility Guidelines](https://gameaccessibilityguidelines.com/include-some-people-with-impairments-amongst-play-testing-participants/)
- [AbleGamers Player Panel Program](https://ablegamers.org/player-panels/)

### Market Expansion and Business Case
- [How the Gaming Industry Is Adapting — AbleGamers](https://ablegamers.org/how-the-gaming-industry-is-adapting/)
- [Consumer Trends in Accessible Games Platforms Market 2025-2033 — Data Insights Market](https://www.datainsightsmarket.com/reports/accessible-games-platforms-1421076)
- [The State of Accessibility in Gaming — Accessibility.com](https://www.accessibility.com/blog/the-state-of-accessibility-in-gaming-in-2021)

### Legal and Regulatory
- [About CVAA — IGDA Game Accessibility SIG](https://igda-gasig.org/what-and-why/about-cvaa/)
- [Demystifying EAA & GPSR — IGDA Game Accessibility SIG](https://igda-gasig.org/what-and-why/demystifying-eaa-gpsr/)
- [Demystifying CVAA — Game Developer](https://www.gamedeveloper.com/business/demystifying-cvaa)
- [What is the CVAA — AbleGamers](https://ablegamers.org/cvaa/)
- [CVAA & Video Game Communications Accessibility — 3Play Media](https://www.3playmedia.com/blog/the-cvaa-video-game-accessibility/)

### Guidelines and Frameworks
- [Game Accessibility Guidelines — Full List](https://gameaccessibilityguidelines.com/full-list/)
- [Game Accessibility Guidelines — Basic](https://gameaccessibilityguidelines.com/basic/)
- [Accessible Player Experiences (APX) — AbleGamers](https://accessible.games/)
- [AbleGamers Professional Development](https://ablegamers.org/professional-development-2/)
- [IGDA GASIG Developer Resources](https://igda-gasig.org/how/for-developers-researchers/)
- [Game Accessibility Resources Roundup — DigitalA11Y](https://www.digitala11y.com/game-accessibility-resources-roundup/)
