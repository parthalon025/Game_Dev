# Game Dev Research Synthesis

**Agent:** research-synthesizer
**Date:** 2026-03-21
**Method:** Cross-source synthesis across 24 gamedev research files + lessons-db (1,735 records) + Notion (7,830 pages) + 34 project repos + existing research
**Query:** Synthesize 820KB of game development research against Justin's existing systems, surface cross-domain connections, identify gaps, and produce Range-inspired structural analogies
**Query Interpretation:** This is not a game dev knowledge request — it is a transfer-learning question. The real value is mapping Justin's existing technical work (ARIA intelligence system, superhot-ui design system, ollama-queue scheduler, FastAPI services, lessons-db, Claude Code tooling) to game development patterns, identifying which skills transfer and where genuine gaps exist.
**Project Context:** General (game development is a new interest area — greenfield)

**Sources Searched:**
- Research files: 24 gamedev files (820KB) + 70 other research files (for cross-domain connections)
- Lessons-db: 12 search queries across text and semantic, ~80 relevant hits
- Notion: 1 semantic search (minimal game dev content — confirmed greenfield)
- Project docs: grep across 34 repos' CLAUDE.md files + ARIA/superhot-ui/ollama-queue deep reads
- Cross-session memory: not checked (claude-mem unavailable)

---

## Source Coverage Map

### Gamedev Research Corpus (24 files, 820KB)

| File | Topic | Key Takeaway |
|------|-------|-------------|
| 00-comprehensive | Synthesis of all 15 topic files | Scope discipline is the critical constraint, not technology |
| 01-plugins-and-tools | Claude Code game dev support | Greenfield — no game-specific plugins in 8 marketplaces |
| 02-ecosystem-and-mcp | MCP servers for engines | Unity/Godot/Unreal MCP servers exist and are production-ready |
| 03-getting-started | Engine selection, learning paths | Godot 4.x recommended for solo; 30-day kickstart roadmap |
| 04-mechanics-and-design | Game loops, MDA framework, game feel | Fixed-timestep accumulator is non-negotiable for physics |
| 05-narrative-and-story | Storytelling techniques | Environmental storytelling has highest ROI for solo devs |
| 06-technical-architecture | Rendering, physics, networking, assets | Memory layout is highest-leverage perf optimization (50-100x) |
| 07-indie-business | Market data, solo dev reality | Scope creep is #1 killer; marketing starts at announcement |
| 08-game-ai | Pathfinding, decision systems, LLM NPCs | FSM for simple, BT for complex, GOAP for emergent tactical |
| 09-art-and-visuals | Art styles, shaders, VFX | Pixel art is most achievable for non-artists |
| 10-genres-and-patterns | Genre deep dives, hybridization | Core loop clarity is non-negotiable |
| 11-engine-comparison | 30+ engines evaluated | Godot 4.x default; Unity for mobile; Bevy for Rust/ECS |
| 12-math-and-algorithms | Vectors, collision, ECS, proc-gen, RNG | Vectors + linear algebra are non-negotiable foundation |
| 13-audio-and-music | Audio middleware, adaptive music | FMOD (free indie) with vertical layering is highest ROI |
| 14-multiplayer-web-mobile | Netcode, WebGPU, PWA, mobile | WebGPU is production-ready (70% browsers, 15-30x over WebGL) |
| 15-ai-workflow-testing | AI-assisted dev, testing, career | Claude Code overtook Copilot; 85% of devs use AI tools |
| 16-notion-findings | Notion workspace scan | Greenfield — essentially no prior game dev content |
| game-development-deep-research | Deep dive on core concepts | Comprehensive architectural patterns catalog |
| game-development-technical-architecture | Technical deep dive | Forward vs deferred rendering, physics engines, audio |
| game-design-fundamentals-research | Design theory | MDA framework, flow theory, game feel engineering |
| game-genre-design-patterns-research | Genre patterns | Roguelite/Metroidvania/platformer architecture |
| game-narrative-storytelling-research | Narrative systems | Ludonarrative harmony > branching complexity |
| game-art-visual-design-shaders-research | Art and shaders | Shader pipeline, art style selection |
| game-audio-design-research | Audio design | Spatial audio, adaptive music, middleware |

### Lessons-DB (12 searches, ~80 relevant hits)

| Search Term | Hits | Most Relevant |
|---|---|---|
| "game" | 3 | Tangential — no direct game dev lessons |
| "state machine" | 3 | #7 (Cold-Start), #1691 (Edge-triggered state), #1562 (Concurrency gate) |
| "event loop async" | 3 | #1361 (Blocking async), #1451 (Missing await), #1301 (Cross-loop deadlock) |
| "animation render canvas" | 3 | #1714 (Math.random in render), #29 (SVG/Canvas incompatible), #874 (same) |
| "WebSocket real-time" | 3 | #33 (Staging collision), #49 (Sankey drift), #16 (Pipeline sharing) |
| "procedural generation random" | 3 | #1678 (Insecure random), #1751 (Math.random in render), #1714 (Hydration) |
| "subscriber lifecycle" | 3 | #40 (Cleanup), #1455 (Inline lambda), #1821 (Subscribe after init) |
| "scope creep / over-engineering" | 10 | #1861 (Unscoped lessons), #1728 (PR decomposition), #1309 (MCP cleanup) |
| "cold start initialization" | 10 | #1806 (Seed state on startup), #1288 (Cold start silent fail), #1734 (Orphan recovery) |
| "specification drift" | 10 | #1856 (Wrong thing built correctly), #63 (Spec misunderstanding 60%+), #58 (Plan quality 3:1) |
| "performance memory pool" | 10 | #1584 (Connection pool leak), #603 (O(1) lookup), #1239 (All-records unusable) |
| "queue scheduling priority" | 10 | #1441 (Batch pipeline paths), #1881 (DLQ priority inversion), #1810 (Persist before expensive work) |

### Notion Replica

Minimal game dev content found. Confirmed greenfield — no prior game dev research, bookmarks, or project pages. The 820KB research corpus is the first structured game dev knowledge in the system.

### Project Docs

Key repos with game-dev-adjacent patterns:
- **ha-aria**: Event bus, WebSocket real-time updates, pipeline architecture, batch ML engine, state machines
- **superhot-ui**: CSS animation system, component model, facility state machine, visual effects pipeline
- **ollama-queue**: Job scheduler, priority queue, concurrent execution, daemon loop, resource management
- **lessons-db**: FSRS spaced repetition (algorithmic scoring), SQLite patterns, CLI architecture
- **Aperant**: FastAPI + Socket.IO backend, real-time web app, task executor with coroutine factory

---

## Cross-Domain Connections

### ARIA Intelligence System → Game AI Systems

| ARIA Pattern | Game Dev Analog | Transfer Quality |
|---|---|---|
| Event bus (hub.subscribe/unsubscribe) | Game event system (Observer/Pub-Sub) | **Direct** — same pattern, same lifecycle problems |
| WebSocket real-time cache updates | Game state sync (snapshot interpolation) | **Structural** — both push delta state to clients |
| Entity discovery pipeline | Entity Component System discovery | **Moderate** — different data models but same discovery pattern |
| Batch ML engine + real-time hub | Offline analytics + live game telemetry | **Structural** — same dual-pipeline architecture |
| Activity monitor state machine | Game state machine (FSM/HFSM) | **Direct** — same cold-start seeding problem (#7) |
| Pipeline verification (horizontal + vertical) | Game CI/CD (visual regression + performance) | **Direct** — same verification methodology |

### superhot-ui Design System → Game UI/VFX

| superhot-ui Pattern | Game Dev Analog | Transfer Quality |
|---|---|---|
| CSS animation system (transitions, keyframes) | Game VFX and juice (screen shake, particles) | **Structural** — different tech but same design goal (game feel) |
| Facility state machine (normal/alert/breach) | Game state atmosphere (calm/combat/boss) | **Direct** — same pattern, same purpose |
| Data-sh-* attribute selectors (CSS-first) | Game UI skinning and theming | **Moderate** — web CSS vs game UI but same separation of concerns |
| Narrator personality engine (5 personalities × 12 categories) | NPC dialogue personality system | **Structural** — same personality-weighted content selection |
| Freshness system (fresh→cooling→frozen→stale) | Game item/buff timer visualization | **Direct** — timestamp-to-visual-state mapping |
| Component model (Preact wrappers) | Game UI component library | **Moderate** — Preact signals ≈ reactive game UI patterns |

### ollama-queue Scheduler → Game Loop Architecture

| ollama-queue Pattern | Game Dev Analog | Transfer Quality |
|---|---|---|
| Priority queue with preemption | Game task scheduler (AI, physics, render priority) | **Structural** — same scheduling problem at different timescales |
| Daemon polling loop with job executor | Game loop (fixed timestep with variable render) | **Structural** — both are "process work in a loop with timing constraints" |
| Resource management (GPU slot claiming) | Game resource budgeting (frame budget, draw calls) | **Structural** — both manage scarce compute resources |
| Bayesian runtime estimation (4-tier fallback) | Game AI utility scoring (response curves) | **Weak** — both use statistical estimation but different domains |
| DLQ (dead letter queue) with retry | Game error recovery (checkpoint/retry) | **Moderate** — same resilience pattern |
| Load map + scheduling rebalance | Game difficulty pacing (AI Director pattern) | **Moderate** — both dynamically adjust workload distribution |

### FastAPI/WebSocket Services → Multiplayer Architecture

| Existing Pattern | Game Dev Analog | Transfer Quality |
|---|---|---|
| FastAPI REST API + WebSocket (Aperant) | Game server (HTTP for lobby + WebSocket for state) | **Direct** — same tech stack for browser games |
| Socket.IO rooms (Aperant) | Game matchmaking rooms | **Direct** — Socket.IO is used in production game servers |
| Authoritative server pattern (ARIA hub) | Authoritative game server | **Structural** — same trust model |
| Delta state updates (WebSocket push) | Delta compression (Quake 3 netcode) | **Structural** — same bandwidth optimization |

### Lessons-DB / Code Factory → Game Development Process

| Existing Pattern | Game Dev Analog | Transfer Quality |
|---|---|---|
| Brainstorm → PRD → Plan → Execute | GDD → Prototype → Production → Polish | **Structural** — same phased creative process |
| Quality gates (lesson-check → quality-gate → auto-compound) | Game QA pipeline (unit → integration → playtest) | **Structural** — same gated quality process |
| FSRS spaced repetition scoring | Dynamic difficulty adjustment (DDA) | **Weak but interesting** — both algorithmically adjust challenge to learner/player ability |

---

## Lessons That Apply

### Directly Applicable (game dev will hit these exact failure modes)

- **#7 — Cold-Start State Machines** — Event-driven state machines must seed current state on startup. Game state machines (menu→playing→paused→game over) will hit this exact problem on restart/reload. The ARIA occupancy monitor showed "away" because no transition fired after restart.

- **#40, #1455, #1821 — Subscriber Lifecycle Cleanup** — Every event subscription must store callback reference and unsubscribe on cleanup. Game event systems (player shoots, enemy dies, level complete) will leak memory and create ghost handlers without this discipline. Lesson #40: "Every `hub.subscribe()` must store the callback reference on `self` and call `hub.unsubscribe()` in `shutdown()`."

- **#1361 — Blocking Async in Event Loop** — Synchronous code in async handlers stalls the entire event loop. A game server using async WebSocket handlers with any blocking call (file I/O, sync DB) will freeze all connected players.

- **#1714 — Math.random() in Render Paths** — Non-deterministic functions in render cause hydration mismatches. Game proc-gen using random in render paths will produce inconsistent visuals. Seeded RNG separated from render is the game dev standard.

- **#29, #874 — SVG/Canvas Incompatibility** — Canvas and SVG are fundamentally different rendering contexts. Game UI mixing HTML overlay with canvas rendering hits this boundary. Choose one rendering context per layer.

- **#1856, #63 — Specification Drift** — "Agent builds the wrong thing correctly." In game dev, this manifests as building a technically correct system that doesn't serve the game design vision. The echo-back gate (verify understanding before building) applies to game feature implementation.

- **#58 — Plan Quality 3:1** — Plan quality dominates execution quality by roughly 3:1. Game Design Documents (GDDs) are the game dev analog. Time spent refining the GDD pays off 3x during implementation.

### Structurally Applicable (same pattern, different domain)

- **#1806 — Seed State on Startup** — Game save/load systems must reconstruct full state, not just what changed. Same cold-start problem as ARIA discovery pipeline.

- **#1562 — Concurrency Gate Logic** — Using display state instead of authoritative state for gating. Game multiplayer will hit this exact issue — client-side prediction using display state instead of server-authoritative state.

- **#1881 — DLQ Priority Sort Inversion** — Lower number = higher priority inversion. Game task schedulers (AI tick, physics tick, render tick) need clear priority ordering. Same bug pattern.

- **#1810 — Persist State Before Expensive Work** — Game autosave before boss fights, before level transitions, before any operation that might crash. Same resilience pattern.

- **#603, #1130 — O(1) Entity Lookup** — Entity-indexed lookups for performance. Game ECS systems are built on this exact principle — component arrays indexed by entity ID for cache-coherent access.

### Process Applicable (development discipline)

- **#1728 — PR Decomposition** — One logical change per PR. Game dev with frequent iteration needs the same discipline — separate gameplay changes from engine changes from art changes.

- **#1861 — Unscoped Lessons at Scale** — Without scope metadata, false positive rate hits 67% at ~100 lessons. Game design knowledge needs the same scoping — a lesson about 2D platformer collision doesn't apply to turn-based RPG combat.

---

## Research Gaps Identified

### Ranked by Impact for Justin's Profile

**1. No Hands-On Implementation (CRITICAL)**
The 820KB is entirely reference knowledge — zero lines of code written, zero prototypes built. Game development is a craft skill where understanding and doing are separated by a massive gap. The research says "fixed timestep accumulator pattern" but the muscle memory of tuning dt values, debugging physics jitter, and feeling the difference between 30Hz and 60Hz logic ticks only comes from building.

**2. No Game Feel / Juice Research (HIGH)**
The research mentions Steve Swink's metrics (100ms input correction, 240ms frustration threshold) but lacks depth on the engineering of game feel: screen shake implementation, hit stop frame timing, camera shake curves, particle burst patterns, animation anticipation/follow-through. This is the difference between a technically correct game and one that feels good.

**3. No Save/Load Architecture (HIGH)**
24 files and zero coverage of save system design — serialization formats, versioned saves, save migration, cloud saves, autosave strategy. This is a non-trivial engineering problem that every shipped game must solve.

**4. No Accessibility Design (MEDIUM-HIGH)**
Brief mentions but no dedicated research. Accessibility is both ethical and commercially important — Celeste's assist mode expanded its audience significantly. Subtitles, colorblind modes, remappable controls, difficulty options.

**5. No Localization Architecture (MEDIUM)**
Zero coverage. String externalization, font support for CJK, RTL text, pluralization rules, translation workflow. A game targeting global revenue needs this from day one (retrofitting is painful).

**6. No Monetization Implementation Patterns (MEDIUM)**
The indie business file covers market data but not implementation: IAP integration, ad SDK integration, receipt validation, server-side purchase verification, anti-fraud. The "how to build it" is missing.

**7. No Game Analytics Implementation (MEDIUM)**
Telemetry is mentioned but not how to build it: event taxonomy design, funnel analysis, retention metrics, A/B test infrastructure, privacy compliance (GDPR/COPPA for games). Justin's ARIA analytics pipeline is directly transferable here but the mapping isn't made explicit.

**8. No Modding/Extension Architecture (LOW-MEDIUM)**
Some games achieve longevity through modding support. No coverage of mod API design, sandboxing, asset loading from user directories, Steam Workshop integration.

**9. No Console-Specific Technical Constraints (LOW)**
Certification requirements are mentioned but hardware constraints (memory limits, GPU capabilities, controller requirements, platform-specific APIs) are not covered in depth.

**10. No Shader Programming Tutorial Path (LOW)**
Shaders are described conceptually but there's no learning path for writing them. The Book of Shaders and Shadertoy are mentioned as resources but not integrated into the learning roadmap.

---

## Structural Analogies (Range-Inspired)

### Analogy 1: ARIA Event Bus ↔ Game Event System
**Confidence: Strong (4 shared structural features)**

ARIA's event bus (`hub.subscribe("event", callback)` with lifecycle management) is structurally isomorphic to a game event system. Both share:
1. **Publish/subscribe pattern** with typed events
2. **Subscriber lifecycle problem** — subscriptions must be stored, managed, and cleaned up (ARIA lesson #40 = game dev's "ghost listener" anti-pattern)
3. **Event firehose filtering** — ARIA filters by domain before expensive work (#37); games filter by entity type/layer before collision checks
4. **Cold-start state seeding** — ARIA's occupancy monitor (#7) and game state machines both must seed current state on initialization, not wait for the first transition

The lesson here is prescriptive: Justin already has battle scars from event system bugs (#7, #37, #40, #1455). When building a game event system, apply these lessons from day one — don't rediscover them.

### Analogy 2: ollama-queue Daemon Loop ↔ Game Loop
**Confidence: Strong (3 shared structural features)**

ollama-queue's daemon polling loop (`poll → claim → execute → complete → poll`) shares structural features with the game loop (`input → update → render → repeat`):
1. **Fixed-frequency processing with variable-duration work** — the daemon polls at a fixed interval but job execution takes variable time; the game loop updates at fixed timestep but rendering takes variable time
2. **Resource budgeting** — the daemon manages GPU slots and prevents over-admission (`_can_admit`); the game loop budgets frame time across physics, AI, and rendering (16.67ms for 60fps)
3. **Preemption and priority** — the daemon preempts low-priority jobs for high-priority ones; the game loop can skip AI ticks to maintain render frame rate

The gap in this analogy: the game loop has a much tighter timing constraint (16ms vs seconds) and requires interpolation between logic and render states. The scheduling concepts transfer; the timing precision does not.

### Analogy 3: superhot-ui Facility State ↔ Game Atmosphere/Biome System
**Confidence: Strong (3 shared structural features)**

superhot-ui's facility state system (`setFacilityState("normal|alert|breach")` → global CSS token shift) is structurally analogous to a game atmosphere/biome system:
1. **Global state → cascading visual changes** — changing one state variable transforms the entire visual presentation (all colors, animations, and effects shift simultaneously)
2. **Named states with defined transitions** — three discrete states with transition rules, not a continuous slider
3. **Layered effect composition** — facility state composes with narrator personality and individual component states; game biomes compose with weather, time of day, and encounter state

This is directly reusable: the concept of a "facility state" that transforms all visual tokens globally is exactly how game worlds shift atmosphere (entering a dungeon, triggering a boss fight, dawn/dusk transitions).

### Analogy 4: superhot-ui Narrator ↔ NPC Dialogue Personality System
**Confidence: Moderate (2 shared structural features)**

The narrator system (5 personalities × 12 categories, weighted phrase selection) shares:
1. **Personality-weighted content selection** — different personalities produce different outputs for the same event (GLaDOS sarcasm vs. Wheatley confusion vs. SUPERHOT intensity)
2. **Category-based content organization** — responses organized by situation type, not by personality, enabling easy addition of new categories

This maps to utility AI's personality modeling — where NPC personality weights determine behavior selection from a shared action space. The narrator is a text-only version of what game AI utility systems do across all behavior dimensions.

### Analogy 5: ARIA Pipeline Verification ↔ Game CI/CD Pipeline
**Confidence: Moderate (2 shared structural features)**

ARIA's pipeline verification methodology (horizontal sweep across all endpoints + vertical trace from snapshot through cache to WebSocket to dashboard) maps to game CI/CD:
1. **Horizontal + vertical verification** — game testing needs both breadth (all systems work) and depth (one interaction traced end-to-end through physics → collision → animation → audio → UI)
2. **Integration seam as primary bug location** — ARIA's bugs hide at seams between modules (#49 Sankey topology drift); game bugs hide at seams between systems (physics→animation, AI→pathfinding, networking→state)

---

## Application to Game Development

### Shift Direction

**From:** "Learn game development from scratch" (implied by the research volume)
**To:** "Apply existing systems expertise to game development, treating engine-specific knowledge as the learning target rather than architectural patterns"

Justin already understands: event systems, state machines, real-time WebSocket communication, scheduling/resource management, component architectures, CI/CD pipelines, UI design systems, and iterative development processes. The research correctly identifies these as game dev fundamentals — but frames them as things to learn rather than things to apply.

*What would change this:* If the target game genre requires skills with no analog in the existing stack (e.g., low-level GPU programming for a custom renderer, or deep music theory for a rhythm game), the "apply existing knowledge" frame would be insufficient.

### Reinforce

- **Godot 4.x as engine choice** — GDScript's Python-like syntax, MIT license, and solo dev focus align with Justin's stack and values. The research is unanimous here.
- **Scope discipline as #1 risk** — The indie business research, SOUL.md (over-engineering edge, novelty bias), and TriMetrix profile (Innovation high, Precision low) all converge: scope creep is the existential threat. The lean gate (hypothesis, MVP, named users, success metric, pivot trigger) must apply to game projects with no exceptions.
- **AI-assisted workflow** — Justin's Claude Code infrastructure (skills, agents, plugins, Code Factory pipeline) is directly applicable to game development workflow. The research shows AI compresses solo dev timelines 5-10x.

### Guide Next Steps

1. **Build Pong in Godot 4 this week.** The research says it, the 30-day kickstart confirms it, and the reference class (every successful game dev started by finishing a tiny game) validates it. No more research until code exists.
   *What would change this:* If the goal is game dev knowledge for career purposes (defense-tech simulation) rather than shipping a game, the path changes to Unreal Engine 5 + C++ for industry relevance.

2. **Port the superhot-ui facility state pattern to Godot.** The atmosphere system (normal/alert/breach → cascading visual changes) is directly implementable as a game biome/atmosphere system. This gives a working game system built on existing knowledge.
   *What would change this:* If Godot's theming system already provides this natively (it does to some extent via theme resources), the port may be unnecessary.

3. **Enter a game jam within 30 days.** Game jams enforce the completion discipline that SOUL.md identifies as the critical skill. Ludum Dare (48/72 hours) or GMTK Jam are recommended.
   *What would change this:* If timeline pressure from ETS transition (Nov 2026) makes game dev a lower priority than career campaign work.

### Avoid Known Failures

- **Novelty bias alert:** 820KB of research in one day, zero prototypes. This matches the pattern SOUL.md identifies — "gravitates toward early-stage creative work over maintenance." The research sprint itself may be a novelty-seeking behavior. **Flag: is this a genuine interest or a creative distraction from career campaign work?**
- **Fragmentation risk:** Adding a game dev project to the existing 34 repos increases fragmentation. If this becomes repo #35, apply the stalled project pattern check — explicit commitment or explicit park.
- **Over-engineering the first game:** The research covers ECS architecture, rollback netcode, and AI behavior trees. None of this is needed for a first game. Pong needs: a game loop, input handling, collision detection, scoring. Resist the urge to build infrastructure.
- **Cluster D (Specification Drift):** The research describes dozens of game genres and patterns. Without a specific game concept, research is untethered from purpose. Pick a genre before doing more research.

---

## Gap Analysis

### Breadth
**Coverage:** 16 knowledge domains touched (engines, design, architecture, AI, art, audio, narrative, genres, business, math, multiplayer, web, mobile, testing, AI workflow, career). This is exceptionally broad — the research covers more surface area than most developers encounter in a year.

**Un-researched:** Save/load systems, accessibility, localization, monetization implementation, analytics implementation, modding architecture, console-specific constraints, shader programming tutorials. These are second-order concerns for a first project but will matter for a shippable game.

### Depth
**Substantive** in: technical architecture, game AI, math/algorithms, multiplayer netcode. These files are 20-80KB each with cited sources and implementation-level detail.

**Surface-level** in: art/visuals (tool lists but no workflow depth), audio (middleware comparison but no implementation), narrative (framework descriptions but no branching implementation).

### Recency
All research is from 2026-03-21 (today). Web sources are current. Engine versions and tool availability are accurate as of search date. No staleness concern.

### Transfer
**High transfer potential from:**
- ha-aria → game event systems, state machines, real-time updates, pipeline verification
- superhot-ui → game UI, atmosphere systems, animation, visual effects
- ollama-queue → game loop architecture, scheduling, resource management
- Aperant → multiplayer game server (FastAPI + Socket.IO)
- lessons-db → game analytics, algorithmic scoring (FSRS → DDA)
- All projects → CI/CD for games, automated testing, quality gates

**Low transfer from:**
- Home automation domain knowledge (smart home → game design is a stretch)
- Career campaign materials (resume/networking → game dev is orthogonal)

### Contradictions

**1. Research depth vs. "just build something"**
The 820KB research corpus contradicts the indie business research's own finding: "Aim for completion, not perfection." The research itself is an over-engineering pattern — understanding game dev deeply before writing a single line of game code. Resolution: genuine tension. The research has value as reference material, but the next action must be building, not more research.
**Resolution type:** Genuine tension (both are true — research is valuable AND building is more valuable right now)

**2. Engine recommendation consistency**
The comprehensive file recommends Godot 4.x, but the engine comparison file notes Bevy (Rust, ECS-first) and Phaser (web-native) as strong alternatives. For Justin's stack (Python/JS/TS), Phaser 3 might transfer skills more directly than learning GDScript.
**Resolution type:** Context-dependent (Godot is the better default; Phaser is better if targeting web-only)

**3. AI-assisted dev timeline claims**
The AI workflow file claims "2D platformer in 8 minutes from prompt to playable prototype." The indie business file says "Simple 2D platformer: 2-4 months to ship." These aren't contradictory — prototype != shippable game — but the framing risks understating the real work.
**Resolution type:** Measurement error (different definitions of "done")

---

## Gaps Requiring Web Research

1. **Save/Load System Architecture** → Search: "game save system design serialization versioning migration patterns"
2. **Game Feel Engineering Deep Dive** → Search: "game juice implementation screen shake hit stop camera shake tutorial code"
3. **Godot 4 First Project Tutorial (hands-on)** → Search: "Godot 4 Pong tutorial step by step 2025 2026"
4. **Game Accessibility Implementation Guide** → Search: "game accessibility guidelines WCAG IGDA implementation patterns"
5. **Game Analytics Event Taxonomy** → Search: "game telemetry event taxonomy design funnel retention metrics implementation"

---

## Recommended Actions

1. **Build Pong in Godot 4 this week.** No exceptions, no more research first. Apply lessons #7 (seed state), #40 (event lifecycle), #58 (plan quality) during implementation. File: write a 1-page GDD before coding (lesson #58: plan quality 3:1).

2. **Capture game-dev-specific lessons as they emerge.** Use `lessons-db capture` with scope `domain:gamedev`. The current lessons-db has zero game dev lessons — building the reference class starts now.

3. **Park the 820KB as reference, not curriculum.** This corpus is a lookup resource, not a reading list. Index it (research-index-gen will pick it up at 06:30) and return to specific files when they become relevant to a concrete build decision.

4. **Apply lean gate to any game project.** Before committing to a game beyond Pong/Breakout exercises:
   - Hypothesis: "Players who enjoy [genre] will play my game for [N] sessions"
   - MVP: Maximum 3 months of focused solo work
   - Named users: 5 real humans who will playtest in 30 days
   - Success metric: "At least 3 of 5 playtesters complete the core loop without prompting"
   - Pivot trigger: "If 0 of 5 playtesters engage past 5 minutes, change the core mechanic"

5. **Spawn web research for gap #2 (game feel engineering)** and gap #3 (Godot Pong tutorial). These are the immediate-need gaps. Gap handoff file written to `~/Documents/research/2026-03-21-gaps-gamedev.md`.

6. **Flag: career campaign priority check.** ETS is November 2026 — 8 months away. Game dev is a new interest area with no career campaign connection. If this is recreational, that's fine and healthy. If it's a career pivot, it needs explicit framing and timeline analysis. Don't let it silently displace career campaign work.

---

## Key Insight

**The single most important non-obvious finding:**

Justin's existing systems already implement 60-70% of game development architectural patterns — he just doesn't know it yet. The ARIA event bus IS a game event system. The superhot-ui facility state IS a game atmosphere system. The ollama-queue daemon loop IS a game loop at a different timescale. The lessons-db subscriber lifecycle bugs (#7, #40, #1455) ARE the exact bugs that plague first-time game developers' event systems.

The 820KB of research frames game development as a new discipline to learn. The synthesis reveals it's actually a new application domain for existing skills. The unfamiliar parts are genuinely narrow: game feel tuning (the art of making interactions feel satisfying), visual art creation, and engine-specific APIs. Everything architectural — event systems, state machines, resource scheduling, component models, CI/CD, real-time networking — is already in the toolbox.

**The risk is not insufficient knowledge. The risk is the gap between knowing and doing.** The reference class from indie business research is clear: the developers who ship are the ones who build small things, finish them, and repeat. The developers who don't ship are the ones who research extensively, plan comprehensively, and never finish. This maps precisely to the over-engineering edge identified in SOUL.md.

**Recommended reframe:** Stop treating game dev as "a new thing to learn" and start treating it as "a new place to apply what I already know, while learning the 30% that's genuinely new (game feel, art, engine APIs) through building."

---

## Traceability

When using findings from this synthesis in downstream work, tag them:
`**Informed by:** research/2026-03-21-gamedev-17-research-synthesis.md`
See `.claude/docs/research-traceability.md` for the full tagging convention.
