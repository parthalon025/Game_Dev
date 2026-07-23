# Game Dev Research: Getting Started Guide

**Agent:** gamedev-guides-search
**Date:** 2026-03-21
**Scope:** Beginner guides, learning paths, engine selection, tutorials, courses, communities

---

## Findings

### 1. Game Engines (Ranked by Beginner-Friendliness)

#### Tier 1: Best Starting Points

**Godot (Recommended First Engine)** -- Free, open-source (MIT)
- Language: GDScript (Python-like), C#, C++ via GDExtension
- Lightweight (~40MB download), fastest iteration speed, best-in-class 2D engine
- Godot 4.x has matured significantly for 3D as well
- GDScript is the easiest game scripting language to learn; scene/node architecture teaches good design patterns
- Zero royalties ever. Growing community and ecosystem
- Weakness: Smaller asset marketplace than Unity; fewer industry job postings (for now)
- Notable games: Dome Keeper, Brotato, Cassette Beasts
- Docs: https://docs.godotengine.org

**Unity** -- Free under $200K revenue (Unity Personal)
- Language: C#
- Largest ecosystem, massive Asset Store, most tutorials available online, best mobile/AR/VR support
- Cross-platform deployment (mobile, console, PC, VR/AR, web via WebGPU). Unity 6 is current
- Industry-standard -- learning Unity gives transferable job skills and strongest job market
- Weakness: Licensing/pricing controversies in recent years (runtime fee eliminated Jan 2025, replaced with revenue-based pricing); editor can feel bloated
- Notable games: Hollow Knight, Cuphead, Among Us, Celeste
- Docs: https://docs.unity3d.com

**GameMaker** -- Free for non-commercial
- Language: GML (C-like) + drag-and-drop visual system
- Laser-focused on 2D. Great balance of visual tools and coding depth
- Notable games: Undertale, Hyper Light Drifter, Hotline Miami
- Docs: https://manual.gamemaker.io

**Construct 3** -- Subscription (~$7/mo starter)
- Visual event sheets (no code required), JavaScript for advanced use
- Browser-based editor. Fastest path from zero to playable game
- Ideal for non-programmers or rapid prototyping. HTML5 output
- Docs: https://www.construct.net

#### Tier 2: Powerful but Steeper Curve

**Unreal Engine 5** -- Free until $1M revenue, then 5% royalty
- Language: C++, Blueprints (visual scripting)
- Best-in-class graphics (Nanite, Lumen). AAA-capable. MetaHuman for realistic characters
- Blueprint system allows complex mechanics without C++
- Industry standard for AAA and defense/simulation
- Weakness: Steep learning curve. Heavyweight (100GB+ install). Overkill for 2D or simple 3D. Solo devs often spend more time fighting the engine than building the game
- Docs: https://dev.epicgames.com/documentation

**Bevy** -- Free, open-source (MIT/Apache 2.0), Rust
- Modern ECS (Entity Component System) architecture. Excellent performance. WebAssembly support
- Most popular Rust game engine. Active development (v0.18 as of early 2026, 174 contributors)
- Weakness: Rust has steep learning curve. Bevy is still pre-1.0 -- breaking API changes every ~3 months, sparse documentation. Not recommended as a first engine
- Best for: Rust enthusiasts who want cutting-edge architecture and don't mind instability
- Docs: https://bevy.org/learn

#### Tier 3: Learning-Focused / Niche

**Phaser 3 / PixiJS** -- Free, open-source, JavaScript/TypeScript
- Browser-native, no install needed. Phaser has built-in physics, animation, extensive docs
- PixiJS is a lower-level 2D renderer for more control
- Best for: Web developers wanting to make 2D browser games
- Phaser: https://phaser.io | PixiJS: https://pixijs.com

**Pygame** -- Free, open-source, Python
- Extremely simple API, widely used in CS education
- Good for learning game concepts (game loops, rendering, collision detection) at a low level
- Weakness: No built-in editor, terrible deployment/packaging, not suitable for shipping real games
- Best for: CS students learning game programming concepts
- Docs: https://www.pygame.org/docs

**Love2D** -- Free, open-source, Lua
- Minimal framework (not a full engine). Code-first, no bloated editor. Lua is simple to learn
- Game jam favorite, tiny footprint. You build everything yourself
- Docs: https://love2d.org

**RPG Maker** -- ~$80 one-time (MZ)
- Ruby/JavaScript. Purpose-built for JRPGs and story-driven games
- Massive asset library. Non-programmers can build full games with eventing system
- Extremely genre-locked -- only good for RPGs

#### Engine Selection Decision Tree

| Your situation | Choose |
|---|---|
| Complete beginner, want to learn | **Godot** |
| Non-programmer, want results fast | **Construct 3** or **RPG Maker** |
| Want industry job skills | **Unity** (most jobs) or **Unreal** (AAA) |
| 2D pixel art indie game | **Godot** or **GameMaker** |
| 3D with high-end graphics | **Unreal Engine 5** |
| Already know JavaScript | **Phaser** |
| Already know Python (learning only) | **Pygame** |
| Already know Rust, want ECS | **Bevy** |
| Already know C#, want ecosystem | **Unity** |
| Maximize AI assistance | **Godot** or **Phaser** -- Claude handles GDScript and JS well |

#### Engine-Free Renaissance (2025-2026 Trend)

A growing movement of indie devs building games without engines, using raw frameworks and libraries. Works best for solo/duo teams building 2D games with <500 entities. Popularized by Noel Berry's 2025 essay "Making Video Games in 2025." Maximum control but requires building your own editor tools, physics, rendering pipeline.

---

### 2. Learning Path (Recommended Order)

#### Phase 0: Foundations (Weeks 1-2)
1. **Pick your engine** (Godot recommended)
2. **Learn basic programming** if needed -- variables, loops, conditionals, functions, arrays
3. **Follow the official getting-started tutorial** end-to-end
4. **Version control** -- learn Git basics now, not later

#### Phase 1: Core Game Loop (Weeks 2-4)
1. **Game loop** -- update/render cycle, delta time, fixed vs. variable timestep
2. **Rendering basics** -- sprites, tilemaps, cameras, viewports
3. **Input handling** -- keyboard, mouse, gamepad; input mapping/abstraction
4. **Basic movement** -- player character with velocity, acceleration
5. **Build: Pong** -- complete, playable, with score tracking

#### Phase 2: Game Mechanics (Weeks 4-8)
1. **Collision detection** -- AABB, raycasting, collision layers/masks
2. **Physics** -- gravity, friction, rigid bodies vs. kinematic bodies
3. **State machines** -- player states (idle, running, jumping, attacking)
4. **Animation** -- sprite sheets, tweening
5. **Tilemaps and level design** -- build environments
6. **Build: Platformer or Breakout** -- complete with multiple levels

#### Phase 3: Systems (Weeks 8-14)
1. **UI systems** -- menus, HUD, health bars, inventory screens
2. **Audio** -- sound effects, background music, spatial audio basics
3. **Particle effects** -- explosions, dust, weather
4. **Scene management** -- loading/transitioning between levels
5. **Save/load** -- serialization, persistence
6. **Build: A small complete game** with title screen, gameplay, win/lose conditions, sound

#### Phase 4: Game Design & Polish (Weeks 14-20)
1. **Game design fundamentals** -- MDA framework (mechanics, dynamics, aesthetics)
2. **Level design** -- pacing, difficulty curves, player guidance
3. **Juice** -- screen shake, particles, hit pause, sound design
4. **Playtesting** -- get others to play, watch them struggle, iterate
5. **Performance** -- profiling, optimization basics
6. **Build & distribute** -- export to target platforms, Steam/itch.io setup

#### Phase 5: Advanced (Month 5+)
1. **AI** -- pathfinding (A*), behavior trees, state machines for NPCs
2. **Networking** (if multiplayer) -- client-server architecture, latency compensation
3. **Shaders** -- visual effects, post-processing
4. **Procedural generation** -- levels, terrain, items
5. **Build: Your first "real" project** -- still scoped small (3-6 month timeline max)

#### Key Principles
- **Finish games.** A finished Pong clone demonstrates more skill than an incomplete RPG
- **Consistency beats intensity.** 1-2 hours daily > marathon weekend sessions
- **Learn by building, not by watching.** Tutorials are a starting point, not the destination
- **Your first 5 games should take < 1 week each.** Scope ruthlessly
- Do NOT try to learn everything before making a game. Make a game, hit a wall, learn the specific thing you need, repeat

---

### 3. Solo Developer Considerations

#### Scope Management (The #1 Killer of Solo Projects)

- **First game:** 1-2 weeks. Pong, Breakout, a simple platformer. Finish it
- **Second game:** 2-4 weeks. Add one new system (inventory, dialogue, procedural levels)
- **"Real" game:** 6-12 months max for a solo dev. Anything longer risks burnout and scope creep
- **Define the core loop first.** What is the single most engaging mechanic? Build outward from there
- **MVP mindset.** Get a playable version of the core mechanic fast. Test if it's fun before adding anything else
- **Feature creep is the enemy.** Every new feature idea goes on a "maybe later" list, not into the current build
- **Time-box development.** Set a hard deadline (e.g., "ship in 8 weeks no matter what")
- **Strategy that works:** Some successful solos alternate between quick games (2-week projects) and one larger game, shipping 6 games in 12 months with 1 bigger title
- Steam sees ~12,000 new games per year. Differentiation matters, but shipping matters more

#### Art Pipelines for Non-Artists

| Approach | Tools | Trade-offs |
|---|---|---|
| Pixel art (learn it) | Aseprite ($20), LibreSprite (free), Piskel (free, browser) | Lowest barrier; distinctive style |
| AI-generated assets | Meshy (3D from text), Leonardo.ai (textures, 150 free daily tokens), Midjourney/DALL-E (concepts) | Fast iteration; can save 70-80% modeling time; consistency is hard |
| Free asset packs | Kenney.nl (CC0), OpenGameArt, itch.io asset packs | Fastest path; games may look generic |
| 3D modeling | Blender (free, industry standard) | Steep learning curve |
| Commission artists | Fiverr, ArtStation, DeviantArt | Costs money but gets custom quality |

Consistency beats quality -- pick a constraint (pixel art at fixed resolution, low-poly 3D, flat vector) and stick with it.

#### Audio

- **FMOD Studio** -- industry-standard audio middleware, free for small projects
- **AI music:** SOUNDRAW (bar-level editing), Beatoven.ai (scene-based mood, free tier 15 min/month), Suno, Udio
- **SFX generators:** BFXR / SFXR / jsfxr (retro sound effects, free)
- **Audio editor:** Audacity (free), LMMS (free DAW)
- **Sound libraries:** Freesound.org (CC-licensed), Kevin MacLeod / incompetech.com (royalty-free), Sonniss GDC bundles (free annually)

#### Level Design Tools

- **Tiled** -- open-source map editor, orthogonal/isometric/hex layouts, exports to most engines
- **LDtk** -- by the Dead Cells director, streamlined 2D level editor with rule-based tile layering and JSON export

#### Version Control

- Git + GitHub (standard), but for large binary assets (textures, models, audio):
  - Git LFS (Large File Storage)
  - Plastic SCM (now Unity Version Control) -- handles large binaries better than Git

#### Marketing (Start Before You Launch)

- Begin marketing **12-18 months before launch**, not when the game is "ready"
- Set up Steam Coming Soon page when genre and art style are finalized
- Target: **7,000-10,000 wishlists minimum** for a viable commercial launch; 50,000+ for strong performance
- Post devlogs every 4-6 weeks (GIFs, short video clips, screenshots)
- Genre-fit creators (15K subs, your exact genre) outperform large generalist YouTubers (500K subs)
- Build a Discord community early for feedback and engagement
- "Golden Window" for 2026 releases: **April-June** (less competition than Q1 and Q4)
- Platforms: Steam, itch.io, Epic Games Store, mobile app stores
- Game festivals: Steam Next Fest, PAX, indie showcases

---

### 4. AI-Assisted Game Development (2025-2026)

#### Code Generation & Debugging
- Claude and other LLMs generate boilerplate, debug complex systems, explain engine APIs, rapidly prototype mechanics
- An indie dev with 10 years experience reported games that previously took 3 months now take ~2 weeks with Claude Code
- Claude Code subagents exist specifically for game development workflows (buildwithclaude.com/subagent/game-developer)
- Unity's built-in AI Assistant provides contextual code suggestions
- Over 60% of game developers now use AI in some form; 70% of Unity developers report faster production

#### Procedural Content Generation
- AI-driven algorithms generate levels, terrain, loot tables, quest structures dynamically
- LLMs can design and iterate on procedural generation rules faster than manual tuning
- Hybrid workflow: designers set rules, AI proposes content variations

#### NPC Dialogue & Narrative
- NPCs can hold dynamic conversations using NLP rather than pre-scripted dialogue trees
- Systems emerging where NPCs remember player choices across sessions, evolve relationships
- Current limitation: latency and cost for real-time LLM calls in shipped games; most use pre-generated or cached dialogue

#### Asset Generation
- 2D art: Leonardo.ai, Midjourney, Stable Diffusion (with ControlNet for consistency)
- 3D models: Meshy (text-to-3D), Tripo3D
- Textures: AI-generated seamless tileable textures matching specific art styles
- Visual novel releases on Steam up ~40% between 2024-2025, many using AI assets

#### Practical AI Workflow for Solo Devs
1. **Design phase:** Brainstorm mechanics, critique design docs, generate quest/narrative structures
2. **Implementation:** Claude Code writes game logic, UI, systems from natural language description
3. **Art pipeline:** AI-generate concept art and placeholder assets. Commission or create final art
4. **Dialogue/narrative:** LLMs for NPC dialogue drafts, branching narrative trees, lore
5. **Testing:** Describe bugs to Claude, have it analyze and fix code
6. **Documentation:** Auto-generate player docs, tutorials, store descriptions

#### Notable Project
[claude-one-button-game-creation](https://github.com/abagames/claude-one-button-game-creation) -- generates complete playable one-button action games entirely through Claude conversation. Shows current ceiling for AI-only game creation.

#### Caution Points
- AI-generated code still needs review -- understand what it produces
- AI art has legal gray areas for commercial use depending on jurisdiction
- LLM-powered NPCs in shipped games require API costs and latency management
- Don't use AI as a substitute for learning fundamentals -- you need to understand game architecture to direct AI effectively

---

### 5. Resources

#### YouTube Channels

| Channel | Focus | Best For |
|---|---|---|
| **Brackeys** | Unity tutorials, beginner series | Complete beginners (Unity) |
| **GDQuest** | Godot tutorials, open-source advocacy | Learning Godot properly |
| **HeartBeast** | Godot + GameMaker, Action RPG series | 2D game dev in Godot |
| **Sebastian Lague** | Procedural generation, algorithms | Visual learners, understanding systems deeply |
| **Game Maker's Toolkit (GMTK)** | Game design analysis | Understanding *why* games work |
| **Code Monkey** | Unity + C#, step-by-step | Unity intermediate skills |
| **Blackthornprod** | Unity, art + design focus | Visual polish and juice |
| **GameFromScratch** | Engine reviews, tool comparisons | Evaluating new tools/engines |
| **Jonas Tyroller** | Indie dev journey, marketing | Solo dev business reality |
| **Miziziziz** | Solo dev advice, Godot | Practical indie dev tips |

#### Courses

| Platform | Course | Notes |
|---|---|---|
| **Coursera** | Game Design & Dev with Unity (Michigan State) | Academic foundation, free to audit |
| **Udemy / GameDev.tv** | Complete Unity, Unreal, Godot courses | Wait for sales ($10-15), comprehensive |
| **CS50's Intro to Game Development** (Harvard/edX) | Covers Love2D, Unity, fundamentals | Free |
| **Unity Learn** | Official Unity tutorials | Free, engine-specific |
| **Godot Docs** | Official step-by-step tutorial | Free, excellent quality |
| **Class Central** | Curated top 8 game dev courses for 2026 | Aggregates best free/paid options |
| **Bevy Quick Start Guide** | Official Bevy tutorial | https://bevy.org/learn/quick-start/introduction/ |

#### Books

| Title | Author | Focus |
|---|---|---|
| **Game Programming Patterns** | Robert Nystrom | Essential design patterns for games. Free online at gameprogrammingpatterns.com |
| **Game Engine Architecture** | Jason Gregory | Deep dive into how engines work (EA/Naughty Dog techniques) |
| **The Art of Game Design: A Book of Lenses** | Jesse Schell | Game design thinking, updated with VR/AR |
| **Game Design Workshop** | Tracy Fullerton | Prototyping and iterative design |
| **Level Up! The Guide to Great Video Game Design** | Scott Rogers | Practical game design |
| **A Philosophy of Software Design** | John Ousterhout | Not game-specific but critical for managing complexity |

#### Communities

| Community | Platform | Focus |
|---|---|---|
| **r/gamedev** | Reddit | 2M+ members, broad game dev discussion |
| **r/IndieDev** / **r/indiegaming** | Reddit | Indie-focused, devlogs, feedback |
| **r/godot** | Reddit | Godot-specific help and showcases |
| **r/unity3d** | Reddit | Unity-specific |
| **Godot Discord** | Discord | Official, very active |
| **Game Dev League** | Discord | Game jams, workshops, live coding, team formation |
| **itch.io forums** | Web | Game jam discussion, feedback, distribution |
| **TIGSource** | Web | Long-running indie dev forum |
| **IGDA** | Web | International Game Developers Association |

#### Game Jams (The Best Way to Learn Fast)

Game jams force you to scope small and ship. Single best learning accelerator.

| Jam | Frequency | Duration | Notes |
|---|---|---|---|
| **Ludum Dare** | 2x/year | 48-72 hours | The classic, massive participation (https://ldjam.com) |
| **Global Game Jam** | Annual (Jan) | 48 hours | In-person sites worldwide (https://globalgamejam.org) |
| **GMTK Game Jam** | Annual (summer) | 48 hours | Largest online jam |
| **itch.io jams** | Continuous | Varies | Hundreds running at any time (https://itch.io/jams) |
| **GitHub Game Off** | Annual (Nov) | 1 month | GitHub-hosted |
| **NaNoRenO** | Annual (March) | 1 month | Visual novel focused |
| **7DRL** | Annual | 7 days | Roguelike focused |

#### Free Asset Resources

- **Kenney.nl** -- Thousands of free 2D/3D game assets (CC0)
- **OpenGameArt.org** -- Community-contributed art, music, sound
- **itch.io Asset Packs** -- Free and paid asset bundles
- **Freesound.org** -- CC-licensed sound effects
- **Mixamo** -- Free character animations (Adobe)
- **Poly Haven** -- Free HDRIs, textures, 3D models

---

## Key Takeaways

1. **Godot is the recommended starting engine** -- free, lightweight, Python-like scripting, zero royalties, and growing fast. Unity is the alternative if you want industry job skills or mobile deployment
2. **Scope management is the #1 killer** -- first game should take 1-2 weeks (Pong/Breakout), not months. Finish small games before attempting anything ambitious. Time-box ruthlessly
3. **AI is compressing solo dev timelines by 5-10x** -- Claude Code handles GDScript, C#, and JS well for game logic generation; AI tools cover art, music, and narrative. But you still need to understand fundamentals to direct the AI effectively
4. **Game jams are the single best learning accelerator** -- they force finishing, teach scope discipline, and connect you with the community. Enter one within your first 30 days
5. **Marketing starts 12-18 months before launch** -- Steam wishlist accumulation is the strongest predictor of launch success. Build in public from day one

## Recommended Learning Path

**Confidence: High** -- synthesized from 30+ current sources, multiple roadmaps, and developer postmortems

1. **Week 1:** Install Godot. Follow the official 2D getting-started tutorial end-to-end. Set up Git
2. **Weeks 2-3:** Build Pong from scratch. Learn game loop, input handling, basic collision. Ship it on itch.io
3. **Weeks 3-4:** Build Breakout or a simple platformer. Add state machines, tilemaps, a score system
4. **Weeks 5-8:** Add UI (menus, HUD), audio (SFX + music), save/load. Build a small complete game with title screen and win/lose conditions
5. **Week 6 (parallel):** Enter your first game jam (itch.io jams run continuously). 48-72 hours, ship whatever you have
6. **Weeks 9-14:** Study Game Programming Patterns (free online). Learn physics, animation, particles, scene management. Build your third complete game
7. **Months 4-6:** Your first "real" project -- still scoped to 3-6 months max. Apply MDA framework, playtest with others, polish with juice. Set up Steam Coming Soon page early
8. **Ongoing:** Watch GMTK and Sebastian Lague for design/algorithm depth. Join r/gamedev and Godot Discord. Keep shipping small games between larger projects
9. **When ready for AI-assisted workflow:** Use Claude Code for game logic, AI art tools for placeholders, LLMs for narrative/dialogue drafts. Maintain understanding of what the AI produces

---

## Sources

- [How to Get Into Game Development in 2025 - Meshy](https://www.meshy.ai/blog/how-to-get-into-game-development)
- [How to Start Making Games in 2026 - Programming Insider](https://programminginsider.com/how-to-start-making-games/)
- [Roadmaps for Game Dev SUCCESS in 2026 - Game Dev Report](https://gamedevreport.beehiiv.com/p/roadmaps-for-game-dev-success-in-2026-beginner-intermediate-marketing)
- [Best Game Engine for Beginners 2026 - ACC](https://www.accesscreative.ac.uk/blog/what-is-the-best-game-engine-for-beginners-2026/)
- [Best Game Engines in 2026 - GIANTY](https://www.gianty.com/best-game-engines-for-beginners-in-2026/)
- [Best Game Engine to Start With in 2026 - DEV Community](https://dev.to/moibra/best-game-engine-to-start-with-in-2026-3hne)
- [Godot vs Unity vs Unreal: Which Engine Wins in 2026 - VSquad](https://vsquad.art/blog/godot-vs-unity-vs-unreal-which-engine-really-wins)
- [Game Engine Showdown 2025: Unity vs Godot vs Unreal - itch.io](https://itch.io/blog/1067028/game-engine-showdown-2025-unity-vs-godot-vs-unreal-which-should-you-choose)
- [Complete Game Development Roadmap 2025 - Meowsay Games](https://medium.com/@meowsaygames/the-complete-game-development-roadmap-for-2025-from-zero-to-your-first-game-e89eb2a88ab2)
- [Game Developer Roadmap - roadmap.sh](https://roadmap.sh/game-developer)
- [Study Path for Game Programmer - GitHub](https://github.com/miloyip/game-programmer)
- [Bass Monkey Postmortem: Zero to Solo Dev in 18 Months](https://www.gamedeveloper.com/game-platforms/bass-monkey-postmortem-from-zero-experience-to-solo-game-dev-in-18-months-without-quitting-your-day-job-)
- [Solo Dev Lessons Learned the Hard Way](https://medium.com/@romain.mouillard.fr/solo-game-dev-lessons-learned-the-hard-way-0720138000bd)
- [Solo Dev Success Strategies - Wayline](https://www.wayline.io/blog/solo-dev-success-practical-strategies-indie-game-developers)
- [Indie Game Dev Toolkit 2025 - Game Genius Lab](https://www.gamegeniuslab.com/the-indie-game-developers-toolkit-must-have-tools-to-power-your-next-game/)
- [Tools for Game Development 2026 - Gamespublisher](https://gamespublisher.com/tools-for-game-development-every-indie-dev-needs-in-2025/)
- [Bevy in 2025: Rust's Game Engine - Medium](https://medium.com/solo-devs/bevy-in-2025-rusts-game-engine-taking-over-indie-dev-caec2ae50c09)
- [Rust Game Engines in 2026: Bevy vs Macroquad vs ggez vs Fyrox](https://aarambhdevhub.medium.com/rust-game-engines-in-2026-bevy-vs-macroquad-vs-ggez-vs-fyrox-which-one-should-you-actually-use-9bf93669e83f)
- [First Steps in Game Dev with Rust and Bevy - JetBrains](https://blog.jetbrains.com/rust/2025/02/04/first-steps-in-game-development-with-rust-and-bevy/)
- [Use Claude with Unity for Faster Game Development - Arsturn](https://www.arsturn.com/blog/how-to-use-claude-with-unity-for-faster-game-development)
- [Claude One-Button Game Creation - GitHub](https://github.com/abagames/claude-one-button-game-creation)
- [Game Developer Subagent - BuildWithClaude](https://www.buildwithclaude.com/subagent/game-developer)
- [LLM-Driven NPCs: Cross-Platform Dialogue System - arXiv](https://arxiv.org/html/2504.13928v1)
- [Large Language Models and Games: Survey and Roadmap - arXiv](https://arxiv.org/html/2402.18659v4)
- [AI in Game Development 2025 - Cosmic Meta](https://cosmicmeta.io/2025/02/13/ai-in-game-development-procedural-generation-and-storytelling-in-2025/)
- [Game Programming Patterns - Free Online](https://gameprogrammingpatterns.com/)
- [Best Game Development Books 2026 - Game Industry Career Guide](https://www.gameindustrycareerguide.com/the-very-best-game-programming-books/)
- [10 Best YouTube Channels for Game Dev 2026](https://www.placementpreparation.io/blog/best-youtube-channels-to-learn-game-development/)
- [8 Best Game Development Courses for 2026 - Class Central](https://www.classcentral.com/report/best-game-development-courses/)
- [Game Dev Without An Engine: The 2025/2026 Renaissance - SitePoint](https://www.sitepoint.com/game-dev-without-an-engine-the-2025-2026-renaissance/)
- [Indie Game Marketing Guide 2026 - Datahumble](https://datahumble.com/blog/indie-game-marketing-guide)
- [How to Market Your Game in 2026 - GAMES.GG](https://games.gg/news/how-to-market-your-game-2026/)
- [How to Market Games on Steam in 2025 - Cloutboost](https://www.cloutboost.com/blog/how-to-market-games-on-steam-in-2025-5-things-every-developer-should-know)
- [Making It Work as a Solo Game Developer - Gamedeveloper.com](https://www.gamedeveloper.com/business/making-it-work-as-a-solo-game-developer)
