# Game Design Documents, Pitch Documents, and Planning Artifacts

**Research ID:** gamedev-46
**Date:** 2026-03-21
**Domain:** Game Development — Pre-production Documentation
**Confidence:** High (synthesized from 30+ sources including industry practitioners, published GDDs, and active templates)

---

## BLUF

Game design documentation exists on a spectrum from one-page jam docs to 500+ page AAA bibles. The industry has shifted decisively away from monolithic waterfall GDDs toward living, modular documents maintained in tools like Notion or wikis. Nine distinct document types serve different purposes across the development lifecycle. This research provides actionable templates and section breakdowns for each, plus real examples from shipped games.

---

## Table of Contents

1. [Document Type Taxonomy](#1-document-type-taxonomy)
2. [Full GDD Template (25 Sections)](#2-full-gdd-template-25-sections)
3. [One-Page Game Jam Document](#3-one-page-game-jam-document)
4. [Concept Document](#4-concept-document)
5. [Design Pillars Document](#5-design-pillars-document)
6. [Pitch Document for Publishers](#6-pitch-document-for-publishers)
7. [Technical Design Document (TDD)](#7-technical-design-document-tdd)
8. [Scope Estimation Document](#8-scope-estimation-document)
9. [Living GDD Workflow](#9-living-gdd-workflow-notion--docs--wiki)
10. [Examples from Shipped Games](#10-examples-from-shipped-games)
11. [Sources](#11-sources)

---

## 1. Document Type Taxonomy

The game development lifecycle uses nine distinct document types (per Alexey Savchenko / KREONIT). Each serves a different audience and phase:

| # | Document Type | Phase | Primary Audience | Typical Length |
|---|---|---|---|---|
| 1 | **Concept Document** | Ideation | Stakeholders, publishers | 2–5 pages |
| 2 | **Game Design Document (GDD)** | Pre-production → Production | Entire team | 10–500+ pages |
| 3 | **Technical Design Document (TDD)** | Pre-production | Engineering | 15–50 pages |
| 4 | **Art Bible** | Pre-production → Production | Art team | 10–30 pages |
| 5 | **Story Bible** | Pre-production → Production | Narrative team | 20–100+ pages |
| 6 | **Level Design Document** | Production | Level designers | Per-level (5–15 pages each) |
| 7 | **Sound Design Document** | Pre-production → Production | Audio team | 10–20 pages |
| 8 | **Marketing & Business Plan** | Pre-production → Post-launch | Business, publishers | 10–30 pages |
| 9 | **Test Plan** | Production → QA | QA team | 10–30 pages |

**Additional planning artifacts** not in this taxonomy but commonly used:
- **One-Page GDD** — game jams and rapid prototypes
- **Design Pillars Document** — creative direction alignment
- **Pitch Deck** — publisher/investor presentations (10–15 slides)
- **Scope Estimation Document** — feasibility and timeline planning
- **Vertical Slice Spec** — production readiness proof

---

## 2. Full GDD Template (25 Sections)

Synthesized from Nuclino, Whimsy Games, KevuruGames, Observer Games, the Unity GDD template, and Codecks. This is a comprehensive template — not every project needs every section. Scale to your scope.

### 2.1 Title Page
- Game title and subtitle
- Studio name and logo
- Version number and date
- Document owner and contributors
- Confidentiality notice (if applicable)

### 2.2 Executive Summary / Elevator Pitch
- 2–3 sentence game concept
- Genre and sub-genre classification
- Target platforms (PC, console, mobile, VR)
- Target audience (demographics, psychographics, player archetypes)
- Estimated development timeline
- Unique selling proposition (USP)

### 2.3 Design Pillars
- 3–5 core principles that guide every design decision
- Each pillar: name, one-sentence definition, how it manifests in gameplay
- See [Section 5](#5-design-pillars-document) for deep dive

### 2.4 Game Overview
- High-level description of the player experience
- Setting and tone (serious, comedic, horror, whimsical)
- Camera perspective (first-person, third-person, isometric, top-down)
- Player count (single-player, co-op, multiplayer, MMO)
- Session length and play patterns
- Comparable titles (2–3 reference games with differentiation)

### 2.5 Core Gameplay Loop
- Visual diagram of the primary loop (what players do over and over)
- Example: Explore → Encounter → Fight/Negotiate → Loot → Upgrade → Explore
- Secondary loops (daily challenges, crafting cycles, social mechanics)
- Meta-loop / long-term progression arc

### 2.6 Mechanics
- **Primary mechanics** — the core verbs (jump, shoot, build, negotiate, etc.)
- **Secondary mechanics** — supporting systems (crafting, trading, stealth)
- **Controls mapping** — input scheme per platform
- **Physics and movement** — gravity, acceleration, collision behavior
- **Combat system** (if applicable) — damage model, hit detection, combos
- **Resource systems** — currencies, inventories, energy/stamina
- **Difficulty scaling** — how challenge adapts (manual selection, dynamic, adaptive)

### 2.7 Player Progression
- Experience / leveling system
- Skill trees or ability unlocks
- Equipment / gear progression
- Achievement / trophy system
- Unlockable content (cosmetics, modes, characters)
- Prestige / New Game+ mechanics (if applicable)

### 2.8 Story and Narrative
- **Synopsis** — 1-paragraph plot summary
- **Story structure** — act breakdown or narrative arc
- **Themes** — central ideas the narrative explores
- **Narrative delivery** — cutscenes, environmental storytelling, dialogue trees, found text
- **Branching / player choice** (if applicable) — decision points and consequences
- References to full Story Bible (separate document for complex narratives)

### 2.9 Characters
- **Player character(s)** — name, background, motivation, abilities, visual description
- **Major NPCs** — allies, mentors, antagonists with role and arc
- **Enemy types** — categories, behaviors, visual silhouette guidelines
- **Bosses** — unique mechanics, narrative significance
- Character relationship map (for ensemble casts)

### 2.10 World and Lore
- **Setting** — time period, geography, culture, technology level
- **History and backstory** — key events that shape the world
- **Factions and organizations** — allegiances, conflicts, player alignment options
- **Map / world structure** — regions, biomes, interconnections
- **Environmental rules** — day/night cycles, weather, seasons, hazards

### 2.11 Level Design
- **Level structure** — linear, open-world, hub-and-spoke, procedural
- **Level list** — each level with objectives, challenges, estimated play time
- **Difficulty curve** — how challenge ramps across the full experience
- **Layout sketches** — rough maps or flowcharts of key levels
- **Environmental storytelling notes** — per-level narrative elements
- **Pacing graph** — tension/action intensity over time
- References to full Level Design Documents (separate per-level docs for complex games)

### 2.12 Art Direction
- **Visual style** — realistic, stylized, pixel art, cel-shaded, hand-drawn
- **Color palette** — primary/secondary/accent colors with hex values
- **Mood boards / reference images** — visual targets from other media
- **Character art guidelines** — proportions, silhouette rules, costume philosophy
- **Environment art guidelines** — architectural style, vegetation, lighting mood
- **VFX guidelines** — particle effects, screen effects, juice/feel
- **Animation style** — snappy vs. realistic, anticipation/follow-through rules
- References to full Art Bible (separate document)

### 2.13 UI/UX Design
- **HUD elements** — health, minimap, ammo, quest tracker, etc.
- **Menu flow** — main menu → settings → gameplay → pause → game over
- **Wireframes** — rough layouts for key screens
- **Diegetic vs. non-diegetic UI** — what exists in the game world vs. overlay
- **Accessibility considerations** — colorblind modes, subtitle options, remapping
- **Onboarding / tutorial design** — how the player learns mechanics

### 2.14 Audio Design
- **Music direction** — genre, mood, adaptive/reactive music behavior
- **Sound effects** — categories (UI, environment, combat, movement)
- **Voice acting** — scope, casting notes, dialogue system requirements
- **Ambient audio** — environmental soundscapes per region/level
- **Audio cues** — player feedback sounds (damage, heal, collect, alert)
- References to full Sound Design Document (separate)

### 2.15 Multiplayer and Online (if applicable)
- **Mode types** — competitive, cooperative, asynchronous
- **Matchmaking** — skill-based, casual, ranked
- **Networking model** — peer-to-peer, client-server, dedicated servers
- **Anti-cheat** — approach and tools
- **Social features** — friends, clans/guilds, chat, leaderboards
- **Live service plan** — seasons, battle passes, events

### 2.16 Monetization Strategy
- **Business model** — premium, free-to-play, subscription, ad-supported
- **Pricing** — base price, editions, bundles
- **In-app purchases** (if applicable) — cosmetics, convenience, content
- **DLC/expansion plan** — post-launch paid content roadmap
- **Ethical guardrails** — no pay-to-win commitments, loot box disclosure

### 2.17 Technical Requirements
- **Game engine** — Unity, Unreal, Godot, custom, with version
- **Target platforms** — PC (min/recommended specs), console (generation), mobile (OS versions)
- **Performance targets** — resolution, framerate, load times
- **Middleware and plugins** — physics, networking, analytics, ads
- **Cloud/backend services** — player accounts, saves, matchmaking
- **Build pipeline** — CI/CD, asset pipeline, platform-specific builds
- References to full TDD (separate document, see [Section 7](#7-technical-design-document-tdd))

### 2.18 Development Roadmap
- **Phase breakdown** — pre-production, prototype, vertical slice, alpha, beta, gold, launch
- **Milestone definitions** — deliverables and acceptance criteria per phase
- **Sprint cadence** — sprint length, review process
- **Risk register** — top risks with mitigation strategies
- **Dependencies** — platform cert timelines, middleware licenses, partner deliveries

### 2.19 Team Structure
- **Roles and responsibilities** — who owns what
- **Team size** — current and planned by phase
- **External partners** — outsourcing (art, QA, localization, porting)
- **Communication tools** — Slack/Discord, project management (Jira/Codecks/Trello), docs platform

### 2.20 Marketing and Community
- **Branding** — logo, key art, tagline
- **Community strategy** — Discord, Reddit, social media cadence
- **Wishlist/follower targets** — milestones for Steam wishlists, social followers
- **Press/influencer plan** — key outlets, streamer outreach
- **Event strategy** — festivals (Steam Next Fest, PAX, gamescom), awards submissions
- **Launch window** — target date with market timing rationale

### 2.21 Localization
- **Supported languages** — at launch and post-launch
- **Localization scope** — text, audio, UI layout, cultural adaptation
- **Technical approach** — string tables, font support, right-to-left layouts

### 2.22 Accessibility
- **Motor accessibility** — remappable controls, assist modes, auto-aim
- **Visual accessibility** — colorblind modes, high contrast, scalable UI
- **Auditory accessibility** — subtitles, visual cues for audio, haptic feedback
- **Cognitive accessibility** — difficulty options, objective reminders, simplified modes
- Reference: Xbox Accessibility Guidelines (XAG), Game Accessibility Guidelines (gameaccessibilityguidelines.com)

### 2.23 Legal and Compliance
- **IP ownership** — original IP, licensed IP, third-party assets
- **Age ratings** — ESRB, PEGI, CERO target ratings
- **Platform holder requirements** — TRC/TCR compliance (Sony, Microsoft, Nintendo)
- **Privacy and data** — GDPR, COPPA, analytics consent
- **EULA and ToS** — end-user agreements

### 2.24 Post-Launch Plan
- **Day-one patch** — known issues and fixes
- **Content roadmap** — updates, DLC, seasons with dates
- **Live ops** — events, challenges, limited-time content
- **Community feedback loop** — how player input shapes updates
- **Sunsetting plan** (for live service) — end-of-life commitments

### 2.25 Appendices
- **Glossary** — game-specific terms and definitions
- **Reference materials** — links to Art Bible, Story Bible, TDD, LDDs, Sound Doc
- **Meeting notes and decision log** — key design decisions with rationale
- **Changelog** — document revision history

### Document Length Guidelines

| Project Scope | Typical GDD Length |
|---|---|
| Game jam (48–72 hours) | 1 page |
| Small indie (solo/2–3 devs) | 10–30 pages |
| Mid-size indie (5–15 devs) | 50–100 pages |
| AA studio | 100–300 pages |
| AAA studio | 300–500+ pages |

---

## 3. One-Page Game Jam Document

The one-page GDD is designed for game jams, rapid prototypes, and early concept validation. Multiple templates exist; here is a synthesized format based on Tim Ruswick's template, Lu Gossian's template, and the Renz.is approach.

### Template Structure

```
┌──────────────────────────────────────────────┐
│  GAME TITLE                                  │
│  Working Title / Codename                    │
├──────────────────────────────────────────────┤
│  IDENTITY & MANTRA                           │
│  One sentence that captures the game's soul. │
│  "A [genre] where [core hook]."              │
├──────────────────────────────────────────────┤
│  DESIGN PILLARS (3 max)                      │
│  1. ___________                              │
│  2. ___________                              │
│  3. ___________                              │
├──────────────────────────────────────────────┤
│  GENRE / PLATFORM / TARGET AUDIENCE          │
│  Genre:    ___________                       │
│  Platform: ___________                       │
│  Audience: ___________                       │
├──────────────────────────────────────────────┤
│  CORE LOOP                                   │
│  [Action] → [Feedback] → [Growth] → repeat  │
│  Sketch or 3-step description.               │
├──────────────────────────────────────────────┤
│  PRIMARY MECHANICS                           │
│  • Mechanic 1: ___________                   │
│  • Mechanic 2: ___________                   │
│  • Mechanic 3: ___________                   │
├──────────────────────────────────────────────┤
│  THEME / SETTING / STORY                     │
│  Brief setting and narrative hook.           │
│  Player motivation in one sentence.          │
├──────────────────────────────────────────────┤
│  ART STYLE                                   │
│  Visual direction in 1–2 sentences.          │
│  Key reference image or mood word.           │
├──────────────────────────────────────────────┤
│  MUSIC / AUDIO                               │
│  Mood and style in 1 sentence.               │
│  Reference track or genre.                   │
├──────────────────────────────────────────────┤
│  SCOPE / TIMELINE                            │
│  Duration: ___ hours/days                    │
│  Must-have features (3 max):                 │
│  Nice-to-have features (cut if behind):      │
│  Stretch goals (only if ahead):              │
├──────────────────────────────────────────────┤
│  WIN/LOSE CONDITIONS                         │
│  How does the player win? ___________        │
│  How does the player lose? ___________       │
│  What keeps them playing? ___________        │
└──────────────────────────────────────────────┘
```

### Why One-Pagers Work for Jams

- **Prevents scope creep** — forces ruthless prioritization on one sheet
- **Validates before building** — separates pre-production thinking from production impulse
- **Communicable** — any team member can read it in 2 minutes
- **Design pillar constraint** — everything on the page must connect to the 3 pillars

### Available Templates (Free)
- **Tim Ruswick / Game Dev Underground** — Google Docs one-pager, CC 4.0 license, also on GitHub (android272/Game-Design-Document-Template) as a README.md template
- **Lu Gossian** — printable PDF + editable .pub file, physical notebook version on Amazon
- **Simple GDD Template by Barrels** — itch.io, beginner-friendly
- **Renz.is** — one-page with emphasis on design pillars, free PDF download (CC 4.0)

---

## 4. Concept Document

The concept document is the first formal artifact in the pipeline — created before a full GDD. It communicates the game's vision at a high level for stakeholders, publishers, or internal greenlight decisions.

### Concept Document Template

| Section | Content |
|---|---|
| **Game Title** | Working title |
| **Logline** | One sentence: "A [genre] game where [player] does [core action] in [setting] to [goal]." |
| **Genre & Platform** | Primary genre, sub-genre, target platforms |
| **Target Audience** | Demographics, psychographics, comparable game audiences |
| **Core Concept** | 1–2 paragraphs describing the player experience |
| **Key Features** | 3–5 bullet points — the unique selling points |
| **Story Summary** | 1 paragraph — setting, protagonist, central conflict |
| **Visual Style** | 2–3 sentences + 3–5 reference images or mood board |
| **Market Positioning** | Comparable titles, market gap being filled |
| **Team & Timeline** | Team size, estimated dev time, key milestones |
| **Budget Estimate** | Rough cost range |

### Concept vs. GDD

The concept document answers "should we make this game?" The GDD answers "how do we make this game?" The concept document should be completable in a day. If it takes longer, you are writing a GDD.

---

## 5. Design Pillars Document

### What Design Pillars Are

Design pillars are 3–5 core principles that define the intended player experience. They serve as a decision-making framework: every feature, mechanic, and content decision should reinforce at least one pillar. If it doesn't, it's a candidate for cutting.

### How to Create Pillars

1. **Brainstorm emotions and activities** — list every feeling and action you want in the game
2. **Group into themes** — find natural clusters (3–5 categories)
3. **Name each pillar** — short, evocative labels (1–3 words)
4. **Define each pillar** — one sentence explaining how it manifests in gameplay
5. **Prioritize** — if two pillars conflict, which wins? Establish hierarchy
6. **Validate** — test every planned feature against pillars; cut or defer what doesn't fit

### Pillar Document Template

```
GAME TITLE — Design Pillars
Version: X.X | Date: YYYY-MM-DD

PILLAR 1: [Name]
Definition: [One sentence]
Manifests as: [2-3 concrete gameplay examples]
Anti-patterns: [What this pillar says NO to]

PILLAR 2: [Name]
...

PILLAR 3: [Name]
...

PILLAR HIERARCHY:
When pillars conflict, priority order is: Pillar X > Pillar Y > Pillar Z

DECISION TEST:
For any proposed feature, ask:
  1. Which pillar(s) does this serve?
  2. Does it conflict with any pillar?
  3. If it serves no pillar, why are we building it?
```

### Examples from Shipped Games

**The Last of Us (Naughty Dog)**
1. **Crafting** — resource scarcity drives survival tension
2. **Story** — narrative-driven, every encounter serves the character arc
3. **AI Partners** — Ellie as relationship-building companion, not escort mission burden
4. **Stealth** — combat is viable but stealth is the intended dominant strategy

**The Legend of Zelda: Breath of the Wild (Nintendo)**
1. **Exploration** — player-directed discovery with minimal waypoints
2. **Traversal** — movement itself is fun (climbing, gliding, shield surfing)
3. **Scavenging** — constant resource gathering creates engagement loops
4. **Options** — multiple valid solutions to every problem
5. **Combat** — enemy encounters as puzzle-combat hybrids

**God of War (2018, Santa Monica Studio)**
1. **Intense Combat** — weighty, visceral, skill-expressive melee
2. **Father/Son Story** — Kratos and Atreus relationship drives every beat
3. **Exploration** — environmental storytelling and optional discovery

**Hades (Supergiant Games)** — inferred from design
1. **One More Run** — roguelite loop creates compulsive replayability
2. **Narrative Progress** — story advances through failure, not despite it
3. **Build Variety** — boon combinations create emergent strategies
4. **Character** — every NPC relationship deepens across runs

### Common Mistakes

- **Too many pillars** — more than 5 means nothing is prioritized; 3 is ideal
- **Too vague** — "fun gameplay" is not a pillar; "resource scarcity drives meaningful choices" is
- **No hierarchy** — when pillars conflict (they will), unranked pillars cause team deadlocks
- **Pillars ignored in practice** — must be referenced in design reviews, not just written and shelved

---

## 6. Pitch Document for Publishers

### Document Types

Two formats exist for different contexts:

| Format | Use Case | Length | Medium |
|---|---|---|---|
| **Pitch Deck** | In-person/video meetings | 10–15 slides | Slides (Keynote/PowerPoint/Google) |
| **Pitch Document** | Email submissions, circulation | 15–20 slides | PDF with detail for standalone reading |

### Pitch Deck Slide Structure (12 Slides)

Based on Rami Ismail's LTPF template, Codecks guide, and Storydoc analysis.

**Slide 1 — Hero Image + Title**
- Striking key art or screenshot that captures the game's identity
- Game title and studio name
- Even with programmer art, invest in one polished hero image

**Slide 2 — Logline + Elevator Pitch**
- One sentence using comparison format: "Slay the Spire meets FTL in a cosmic horror setting"
- 2–3 sentence expanded pitch answering: What is it? Why is it fun? Why now?

**Slide 3 — Gameplay Pillars + Core Loop**
- 3–5 pillars with icons or screenshots
- Visual core loop diagram
- What makes the moment-to-moment play compelling

**Slide 4 — Gameplay Screenshots/Video**
- 3–4 polished screenshots showing actual gameplay (not concept art)
- Link to gameplay trailer or vertical slice video
- Many publishers won't engage without playable or video content

**Slide 5 — World, Story, and Progression**
- Setting and narrative hook (2–3 sentences)
- How progression keeps players engaged long-term
- Content scope: hours of gameplay, replayability factors

**Slide 6 — Art Direction + Visual Identity**
- Art style showcase with variety (characters, environments, UI)
- Mood board or style guide excerpt
- The deck itself should be styled in the game's aesthetic

**Slide 7 — Competitive Analysis**
- 3–5 comparable titles with sales data if available
- Positioning matrix: "We're like X but with Y"
- Market gap being filled

**Slide 8 — Target Audience + Demographics**
- Who plays this and why
- Platform and region targeting
- Community size indicators if available

**Slide 9 — Traction (if applicable)**
- Steam wishlists, social followers, demo downloads
- Festival selections, awards, press coverage
- If numbers are underwhelming, skip this slide entirely

**Slide 10 — Team**
- Key members with relevant shipped titles
- Studio history and past successes
- Keep bios professional and capability-focused

**Slide 11 — Development Timeline + Milestones**
- Current status: Prototype / Vertical Slice / Alpha / Beta
- Milestone roadmap to launch
- Target release window with platform launch order

**Slide 12 — Budget + Ask**
- Total budget with high-level breakdown (dev, marketing, QA, localization)
- What you need from the publisher: funding amount, services (QA, marketing, porting, localization)
- Price point and revenue projections (conservative/moderate/optimistic)

### Publisher vs. Investor Pitches

| Aspect | Publisher Pitch | Investor Pitch |
|---|---|---|
| **Frame** | Greenlight document — "publish this game" | Business case — "invest in this studio" |
| **Focus** | Game quality, market fit, production plan | Market opportunity, team, financial return |
| **Budget detail** | Total dev cost + requested services | Runway, burn rate, valuation, use of funds |
| **Ask** | Publishing deal terms | Equity investment amount |
| **Traction** | Wishlists, demo feedback, press | Revenue history, growth metrics, TAM |

### Presentation Best Practices

- **Two versions**: minimal-text for live presentation (your voice carries detail) and detailed standalone version for email distribution
- **10–15 slides, 10–15 minute pitch** — this is the consensus sweet spot
- **Lead with the game, not the team** — publishers care about the product first
- **Show, don't tell** — gameplay video beats description every time
- **Include a playable demo link** — many publishers require it
- **Customize per publisher** — add a "publisher fit" slide explaining why this game belongs in their catalog
- **Budget specificity** — state a number, not a range; publishers respect knowing you've done the math

### Available Templates
- **Rami Ismail (LTPF)** — Google Slides, free, 15–20 slides, balanced developer/publisher interests
- **Codecks** — detailed blog guide with template structure
- **Storydoc** — interactive web-based templates with analytics
- **VIP Graphics** — PowerPoint template ($), designed by pitch professionals
- **Raw Fury** — sample pitch deck + scouting analysis document
- **Gwen Foster** — part deck, part tutorial answering key publisher questions

---

## 7. Technical Design Document (TDD)

The TDD is the engineering counterpart to the GDD. Written by the technical director or lead programmer during pre-production, it translates design intent into implementation architecture.

### TDD vs. GDD

| Aspect | GDD | TDD |
|---|---|---|
| **Perspective** | User/player experience | Implementer/engineer |
| **Content** | What the game does | How the game works |
| **Audience** | Entire team | Engineering team |
| **Owner** | Game designer / creative director | Technical director / lead engineer |
| **Updates** | Throughout production | Pre-production + major milestones |

### TDD Template (14 Sections)

Based on dlorenzolaguno17's TDD guide and Siitoo's GitHub template.

**1. Overview**
- Project name, version, date
- Reference to GDD version
- TDD scope and purpose

**2. Technical Goals**
- Performance targets (FPS, resolution, load times, memory budget)
- Platform-specific goals
- Innovation targets (e.g., "complex AI pathfinding," "realistic fluid simulation")
- These define what the engineering team is expected to achieve

**3. Target Platforms and Requirements**
- Minimum and recommended hardware specs per platform
- Operating system versions
- Storage requirements
- Network requirements

**4. Technology Stack**
- Game engine (version, license type)
- Programming languages
- IDE and build tools
- Version control system and branching strategy
- CI/CD pipeline

**5. Software Architecture**
- High-level system diagram (UML or block diagram)
- Module breakdown with responsibilities
- Class hierarchy for core systems
- Design patterns employed (ECS, MVC, observer, state machine, etc.)
- Inter-system communication (event bus, message queue, direct calls)

**6. Core Systems**
- **Game loop** — update order, fixed vs. variable timestep, threading model
- **Rendering pipeline** — forward/deferred, LOD strategy, culling, post-processing
- **Physics** — engine choice, collision layers, rigidbody vs. kinematic, raycasting
- **Audio system** — middleware (FMOD, Wwise), channel management, spatial audio
- **Input system** — abstraction layer, remapping support, multi-device
- **Camera system** — modes, transitions, constraints
- **Save/load** — serialization format, cloud save integration, versioning
- **Networking** (if applicable) — protocol, tick rate, prediction/reconciliation

**7. AI Systems**
- Behavior trees / state machines / GOAP / utility AI
- Pathfinding (NavMesh, A*, flow fields)
- Perception system (sight, sound, memory)
- Difficulty scaling logic

**8. Data Architecture**
- Asset database structure
- Configuration files (format: JSON, YAML, ScriptableObjects, DataTables)
- Content pipeline (raw asset → game-ready asset)
- Procedural generation algorithms (if applicable)

**9. Code Style Guidelines**
- Naming conventions (PascalCase, camelCase, snake_case by language)
- File organization and folder structure
- Documentation requirements (inline comments, API docs)
- Code review standards

**10. External Libraries and Middleware**
- Each library: name, version, license, purpose, integration notes
- Dependency management approach (package manager, submodules, vendored)

**11. Branching and Version Control Policy**
- Branch naming conventions
- Merge/PR workflow
- Commit message format
- Release tagging strategy

**12. Performance Budgets**
- Frame time budgets per system (rendering: Xms, physics: Xms, AI: Xms)
- Memory budgets (texture pool, audio, mesh, scripts)
- Draw call / triangle / batch limits
- Disk I/O budgets (streaming, loading)
- Profiling tools and schedule

**13. Build and Deployment**
- Build configurations (debug, development, shipping)
- Platform-specific build steps
- Automated testing (unit tests, integration tests, smoke tests)
- Distribution (Steam, console stores, mobile stores)
- Patch/update delivery system

**14. Version Roadmap**
- Features per release milestone (prototype, alpha, beta, gold)
- Technical debt tracking approach
- Post-launch technical support plan

---

## 8. Scope Estimation Document

### Why Scope Documents Matter

Scope creep is the #1 killer of indie projects. A scope document forces honest assessment before production begins and provides a reference point when feature requests arrive mid-development.

### Scope Estimation Formula

From New to Narrative's estimation framework:

```
(Features x Content x (Unexplored Territory + 1)) / 100 = Development Years (solo dev)
```

**Components:**
- **Features** = count of distinct gameplay mechanics (jump, dash, crafting, dialogue, etc.)
- **Content** = count of discrete content items (levels, enemies, items, characters, quests)
- **Unexplored Territory** = count of features you've never shipped before (tutorials don't count as shipped)
- **+1 constant** = ensures a baseline even with zero new concepts
- **/100** = normalization to approximate solo-developer years

**Example — Super Mario Bros estimation:**
- 4 features × 48 content items × (1 unexplored + 1) = 384
- 384 / 100 = ~3.84 solo-developer years

**Adjustments for team size:**
- Divide result by effective team members (not headcount — account for communication overhead)
- For teams of 2–3, multiply team-adjusted estimate by 1.2 (coordination tax)
- For teams of 5+, multiply by 1.5

### The 50% Rule

From the Level Design Book: envision the smallest possible version of your project, then cut 50% of the scope. This gives approximately a 50% chance of actually finishing. Most developers (especially first-timers) underestimate by 2–4x.

### Scope Document Template

```
PROJECT SCOPE ASSESSMENT
Game: ___________
Date: ___________
Team Size: ___________

PRODUCT SCOPE (Player-Facing)
┌─────────────────────────────────────────┐
│ Features (gameplay mechanics)           │
│ List each with complexity rating (1-3): │
│ 1. ___________ [  ]                     │
│ 2. ___________ [  ]                     │
│ ...                                     │
│ Total Features: ___                     │
├─────────────────────────────────────────┤
│ Content (assets and levels)             │
│ Levels/maps:    ___                     │
│ Enemy types:    ___                     │
│ Item types:     ___                     │
│ Character count:___                     │
│ Quest/mission count: ___               │
│ Total Content Items: ___               │
├─────────────────────────────────────────┤
│ Unexplored Territory                    │
│ Features never shipped before: ___      │
│ New tools/engines: ___                  │
│ New platforms: ___                      │
│ Total Unexplored: ___                  │
└─────────────────────────────────────────┘

ESTIMATION
Formula result: ___ solo-dev years
Team adjustment: ___ team-years
Target timeline: ___ months
Feasibility: GREEN / YELLOW / RED

HIDDEN COSTS (add 20-40% to estimate)
□ Audio / music
□ Marketing / community
□ QA / playtesting
□ Business / legal
□ Localization
□ Platform cert
□ Post-launch support

SCOPE TIERS
Must-have (ship without these = no game):
1. ___________
2. ___________
3. ___________

Should-have (significantly better game):
1. ___________
2. ___________

Nice-to-have (if ahead of schedule):
1. ___________
2. ___________

Cut list (explicitly not in scope):
1. ___________
2. ___________

VERTICAL SLICE CHECKPOINT
"If it took ___ months to make ___% of the project,
the full project will take ___ months."
Recalculate at vertical slice milestone.

PIVOT TRIGGERS
□ More than 30 days behind milestone schedule
□ Core loop not fun after ___ playtests
□ Budget exhausted at ___% completion
□ Team member departure without replacement
```

### Reference Points — Shipped Indie Games

| Game | Team Size | Dev Time | Scope Notes |
|---|---|---|---|
| Celeste | ~5 | 2 years | Tight platformer, ~700 screens, robust assist mode |
| Spelunky | 2 | 2 years | Procedural levels, finite enemy/item set |
| Hollow Knight | 3 | 3 years | Large Metroidvania, scope expanded during Kickstarter |
| Stardew Valley | 1 | 4.5 years | Large content scope (farming, social, combat, fishing) |
| Undertale | 1 (+contributors) | 2.7 years | Short RPG, high narrative density |
| Cuphead | ~20 | 7 years | Hand-drawn animation drove extreme timeline |

---

## 9. Living GDD Workflow (Notion / Docs / Wiki)

### The Problem with Waterfall GDDs

Traditional 100+ page GDDs written entirely in pre-production suffer from three fatal flaws:

1. **Synchronization failure** — documents become outdated within weeks of active development
2. **False confidence** — detailed paper design doesn't guarantee fun gameplay
3. **Scale barriers** — no one reads a 200-page document; critical information gets buried

### The Modern Approach: Living Documents

A living GDD is a continuously updated, modular collection of design articles rather than a single monolithic document. Key principles:

- **Modular structure** — each system/feature is its own page or article, not a section in a giant doc
- **Version-controlled** — history of changes is visible and attributable
- **Searchable** — team members find answers without reading the whole thing
- **Integrated with tasks** — design specs link directly to implementation tasks
- **Collaborative** — comments, suggestions, and discussions happen inline

### Tool Comparison

| Tool | Strengths | Weaknesses | Best For |
|---|---|---|---|
| **Notion** | Databases, templates, linked pages, kanban, calendar views, 36+ modular GDD templates available | Can become slow with large databases, limited offline | Teams 2–20, modular GDD, integrated project management |
| **Google Docs** | Fast setup, real-time collaboration, familiar, free | No database views, poor for non-linear navigation, hard to maintain structure at scale | Solo devs, initial brainstorming, small teams, early-stage concepts |
| **Confluence / Wiki** | Hierarchical structure, search, templates, integrations | Enterprise-feeling, setup overhead | Larger teams (10+), studios with existing Atlassian stack |
| **GitBook** | Markdown-based, version-controlled, clean UI | Less collaborative editing, developer-oriented | Open-source projects, technical teams |
| **Nuclino** | Lightweight wiki, visual mind-map view, fast | Fewer features than Notion, smaller ecosystem | Small teams wanting simplicity |
| **HackMD / Obsidian** | Markdown, offline-first, extensible | Less collaborative, no built-in project management | Solo devs, local-first workflow |
| **Codecks (card-based)** | Design specs live alongside tasks, game-themed UI | Niche tool, learning curve | Teams wanting design-task integration |

### Recommended Notion GDD Workflow

Based on the Minimalist GDD template (Surreal Cosmic) and the 40+ page detailed template (Beni):

**Structure:**
```
📁 Game Project (Notion workspace)
├── 📄 Game Overview (pinned — always current)
│   ├── Logline
│   ├── Design Pillars
│   ├── Core Loop diagram
│   └── Current Status
├── 📁 Design
│   ├── 📄 Mechanics (one page per system)
│   ├── 📄 Progression
│   ├── 📄 Level Design
│   ├── 📄 UI/UX
│   └── 📄 Balancing
├── 📁 Narrative
│   ├── 📄 Story Overview
│   ├── 📄 Characters (database)
│   ├── 📄 Dialogue
│   └── 📄 Lore
├── 📁 Art & Audio
│   ├── 📄 Art Bible
│   ├── 📄 Sound Design
│   └── 📄 Reference Gallery
├── 📁 Technical
│   ├── 📄 TDD
│   ├── 📄 Architecture
│   └── 📄 Platform Notes
├── 📁 Production
│   ├── 📄 Roadmap
│   ├── 📄 Scope Document
│   ├── 📄 Sprint Board (kanban)
│   └── 📄 Risk Register
├── 📁 Business
│   ├── 📄 Pitch Deck
│   ├── 📄 Marketing Plan
│   └── 📄 Budget
└── 📁 Archive
    └── 📄 Deprecated designs (don't delete — reference)
```

**Workflow Rules:**
1. **Overview page stays current** — update weekly; this is what new team members read first
2. **One page per system** — no mega-documents; each mechanic or system gets its own page
3. **Link, don't duplicate** — reference other pages instead of copying content
4. **Tag status** — each design page marked: Draft / In Review / Approved / Implemented / Deprecated
5. **Decision log** — every significant design change logged with date, rationale, and who decided
6. **Playtest-driven updates** — after every playtest, update affected design pages with findings
7. **Archive, don't delete** — move outdated designs to Archive with a note explaining why it changed

### Google Docs Lightweight Alternative

For solo devs or very small teams who don't need Notion's complexity:

1. **Master GDD** — single Google Doc with table of contents and internal links
2. **Section headers as bookmarks** — enables direct linking from tasks/issues
3. **Suggestion mode** — collaborators propose changes without overwriting
4. **Version history** — built-in, named versions at milestones
5. **Companion spreadsheet** — content lists (enemies, items, levels) in Google Sheets with GDD cross-references
6. **Folder structure** — separate docs for Art Bible, TDD, Level Design if the master doc exceeds ~50 pages

---

## 10. Examples from Shipped Games

### Publicly Available Game Design Documents

The following GDDs, pitch documents, and design materials are publicly available, primarily archived at [gamedocs.org](https://gamedocs.org/documents/):

| Game | Document Type | Notable Features |
|---|---|---|
| **Diablo** (1994, Blizzard North / Condor) | Pitch document | Originally turn-based; hardcore permadeath; expansion pack business model at $4.95 each |
| **Grand Theft Auto** (1995, DMA Design) | Design document ("Race'n'Chase") | Early open-world systems thinking; freedom and player agency documented before the genre existed |
| **Doom** (1993, id Software) | "The Doom Bible" | Technical and design spec combined; defined the FPS genre's vocabulary |
| **Deus Ex** (2000, Ion Storm) | Design document | Systems-driven design; player choice architecture |
| **Prince of Persia** (1989, Jordan Mechner) | Technical information + Design Bible (split) | Detailed technical and creative separation; development journals also available |
| **Grim Fandango** (1998, LucasArts) | Design document | Common reference for story-driven game documentation |
| **BioShock** (2007, Irrational Games) | Partial design documents + pitch | Systems, story, and player choice integration |
| **Diablo** (pitch) | Pitch to publisher | Shows how a 1994 pitch doc was structured to sell a concept |
| **Metal Gear Solid 2** | Pitch document | Stealth-action pitch materials |
| **Guacamelee!** | Pitch document | Indie pitch to publisher example |
| **Planescape: Torment** | Pitch document | Narrative RPG pitch |
| **Dirty Bomb** (Splash Damage) | Game design document | Rare multiplayer GDD; details class roles, balance, competitive structure |
| **What Remains of Edith Finch** | Early concept documentation | Story-driven indie concept docs |
| **Narbacular Drop** (Portal predecessor) | Design documents | Student project that became Portal |
| **Rogue Legacy** | Design notes | Roguelite design iteration notes |
| **WipEout** | Game design document | Racing game GDD |
| **Saints Row Undercover** | GDD + walkthrough | Open-world GDD with level-by-level walkthrough |
| **Monaco** | Game design document | Co-op indie GDD |
| **StarFox 2** | Design documents + manual | Unreleased SNES title's complete documentation |
| **Fallout: Brotherhood of Steel 2** | GDD (canceled game) | Shared by Brian Freyermuth; shows full GDD for unreleased title |
| **ZACH-LIKE** | Design document | Puzzle game design docs from Zachtronics |
| **Wasteland 2** | Vision document | Post-Kickstarter vision alignment document |

### What to Learn from These Documents

1. **Diablo's pitch** demonstrates that shipped games often look nothing like their original design (turn-based → real-time). The document's value was in selling the vision and establishing core pillars (replayability, expandability, atmosphere), not in predicting the final implementation.

2. **GTA's "Race'n'Chase"** shows early systems thinking — documenting player freedom and emergent behavior before open-world design had vocabulary. The document organized thinking about systems that interact rather than scripted sequences.

3. **The Doom Bible** blends technical specification with design intent, showing that for technically groundbreaking games, the engineering and design are inseparable.

4. **Dirty Bomb's GDD** is one of the few publicly available multiplayer-focused documents, making it especially valuable for teams designing class-based or competitive multiplayer games.

5. **Most classic GDDs are waterfall-style** and should not be emulated wholesale. They were products of their era. Modern teams should study their *thinking* (how they structured decisions and communicated vision) while using modern living-document workflows for their own projects.

---

## 11. Sources

### Templates and Guides
- [Indie Game Academy — Free GDD Template & How-To Guide](https://indiegameacademy.com/free-game-design-document-template-how-to-guide/)
- [Nuclino — Game Design Document Template and Examples](https://www.nuclino.com/articles/game-design-document-template)
- [Whimsy Games — How to Write Game Design Document (with Examples)](https://whimsygames.co/blog/game-design-instructions-examples/)
- [KevuruGames — Master How to Make a Game Design Document](https://kevurugames.com/blog/how-to-write-a-game-design-document-gdd/)
- [Observer Games — The Ultimate GDD Template](https://www.observer.games/2025/10/24/the-ultimate-game-design-document-template-a-blueprint-for-building-better-games/)
- [Unity — GDD Template (PDF)](https://connect-prd-cdn.unity.com/20201215/83f3733d-3146-42de-8a69-f461d6662eb1/Game-Design-Document-Template.pdf)
- [GitBook — How to Write a Game Design Document](https://www.gitbook.com/blog/how-to-write-a-game-design-document)
- [MultiGameDev — How to Write a Good GDD](https://multigamedev.blogspot.com/2025/02/how-to-write-good-game-design-document.html)
- [Game Dev Beginner — How to Write a GDD](https://gamedevbeginner.com/how-to-write-a-game-design-document-with-examples/)

### One-Page Templates
- [Tim Ruswick / Game Dev Underground — One-Page GDD (Google Docs)](https://docs.google.com/document/d/1npEvqcMZSp0IX2hWw6Qq0WqJVfmVqS_YOGFWnnwfh-A/edit)
- [GitHub: android272/Game-Design-Document-Template](https://github.com/android272/Game-Design-Document-Template)
- [Lu Gossian — One-Page GDD Template](https://www.lugossian.com/gdd-1-page-template-download)
- [Barrels — Simple GDD Template (itch.io)](https://artsybarrels.itch.io/simple-gdd-template)
- [Renz.is — One-Page Game Design Document](https://www.renz.is/one-page-game-design-document/)

### Pitch Documents
- [Rami Ismail (LTPF) — Pitch Template](https://ltpf.ramiismail.com/pitch-template/)
- [Codecks — How to Pitch Your Game to Publishers](https://www.codecks.io/blog/game-pitch-deck/)
- [Storydoc — 18 Winning Game Pitch Deck Examples](https://www.storydoc.com/blog/game-pitch-deck-examples)
- [Viktori — Video Game Pitch Deck Template & Examples](https://viktori.co/game-pitch-deck-guide-and-template/)
- [GameDesignSkills — How to Pitch a Game to Publishers](https://gamedesignskills.com/game-development/game-pitch/)
- [GameDiscover.co — Video Game Pitch Decks](https://newsletter.gamediscover.co/p/video-game-pitch-decks-how-you-get)

### Technical Design Documents
- [dlorenzolaguno17 — The Technical Design Document](https://dlorenzolaguno17.github.io/TDD/)
- [GitHub: Siitoo/Technical-Design-Document](https://github.com/Siitoo/Technical-Design-Document)
- [FlyLib — TDD in Game Testing All in One](https://flylib.com/books/en/3.36.1.158/1/)
- [KREONIT — 9 Types of Game Design Documents](https://kreonit.com/idea-generation-and-game-design/9-essential-types-of-game-design-documents-insights-from-alexey-savchenko/)

### Design Pillars
- [GameDesignSkills — Game Design Pillars: What Are They](https://gamedesignskills.com/game-design/design-pillars/)
- [Gamasutra/Game Developer — Design Pillars: The Core of Your Game](https://www.gamedeveloper.com/design/design-pillars-the-core-of-your-game)
- [Charlie Cleveland — Game Pillars and Values](https://www.charliecleveland.com/game-pillars/)
- [Oriol de Dios — Game Design Pillars Guide](https://orioldedios.github.io/Game-Design-Pillars/)

### Scope Estimation
- [New to Narrative — Game Scope and How to Estimate It](https://newtonarrative.com/blog/game-scope-and-how-to-estimate-it/)
- [Level Design Book — Scope](https://book.leveldesignbook.com/process/preproduction/scope)
- [IndieGameDev — Managing the Scope of Your Video Game Project](https://indiegamedev.net/2020/01/13/managing-scope/)
- [sgarces — How I Run My Indie Studio: Scope](https://sgarces.com/?p=346)

### GDD Examples from Shipped Games
- [Codecks — Writing Modern Game Design Documents (+Examples)](https://www.codecks.io/blog/writing-modern-game-design-documents/)
- [GameDocs.org — Design Documents Archive](https://gamedocs.org/documents/)
- [Gamescrye — Game Design Documents](https://gamescrye.com/resources/game-design-documents/)
- [Game Developer — Original Diablo Pitch Document](https://www.gamedeveloper.com/business/here-s-a-look-at-the-original-design-pitch-document-for-i-diablo-i-)
- [GitHub: Roobyx/awesome-game-design](https://github.com/Roobyx/awesome-game-design)

### Notion Templates
- [Surreal Cosmic — Minimalist GDD (Notion)](https://surrealcosmic.com/projects/minimalistgdd/)
- [Beni — Game Design Document 40+ Page Detailed Guide (Notion)](https://www.notion.com/templates/game-design-document-detailed)
- [Carmen — GDD Step-by-Step Guide with Notion Template](https://medium.com/@aukixd/game-design-document-step-by-step-guide-with-free-notion-template-63a2e403df82)
- [pichy_kh — Game Design Document Template (Notion)](https://www.notion.com/templates/game-design-document)
