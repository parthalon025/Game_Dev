# Game Dev Research: AI Workflows, Testing & Career

**Agent:** ai-testing-career-research
**Date:** 2026-03-21
**Scope:** AI-assisted dev, testing/QA, GDD, economy design, analytics, modding, career paths, postmortems

---

## Findings

### 1. AI-Assisted Game Development

#### Claude Code & Copilot in Game Dev

Claude Code went from zero market share in May 2025 to the #1 AI coding tool by early 2026, overtaking GitHub Copilot in under a year. It reached $1B annualized run-rate revenue by November 2025. The key differentiator: Claude Code autonomously executes multi-step coding workflows (implementing features, debugging, refactoring, deploying) rather than offering line-by-line suggestions like Copilot.

85% of developers now use AI coding tools. Y Combinator's Winter 2025 batch reported 25% of companies had codebases that were 95%+ AI-generated.

**Sources:** [Fgfactory](https://fgfactory.com/best-ai-tools-for-game-development), [10x.pub](https://tianpan.co/forum/t/85-of-devs-now-use-ai-coding-tools-but-claude-code-overtook-copilot-in-less-than-a-year-what-shifted/2402), [Orbilontech](https://orbilontech.com/claude-code-1b-revenue-ai-coding-revolution-2026/)

#### LLM Workflow for Game Development

LLM-assisted game development follows a specific workflow: developers describe game concepts in natural language ("I want a 2D roguelike with procedural dungeons, turn-based combat, and pixel art style"), and the LLM generates game logic, assets, and mechanics. This dialogue phase typically takes 3-5 minutes but saves hours of manual prototyping.

**Real-world metrics:**
- 2D Platformer: 8 minutes from prompt to playable prototype, 3 days total (vs 3-4 weeks traditionally)
- 3D Open World: 5 minutes for initial world generation, 2 weeks total (vs 2-3 months)

**Key challenge:** LLM-based games are non-deterministic. Instead of writing deterministic functions, developers wrap models with validation and guardrails to coerce unpredictable outputs into structured formats.

**Best practice:** Combine specialized game models for core generation with general-purpose LLMs for dialogue, narrative, and customization.

**Sources:** [CodeMag](https://www.codemag.com/Article/2411061/Can-an-LLM-Make-a-Video-Game), [Seeles.ai](https://www.seeles.ai/resources/blogs/llm-gaming-how-we-use-ai-for-game-development), [Towards Data Science](https://towardsdatascience.com/how-i-built-an-llm-based-game-from-scratch-86ac55ec7a10/), [ai-game-devtools repo](https://github.com/Yuan-ManX/ai-game-devtools)

#### AI Asset Generation Tools

| Tool | Capability |
|------|-----------|
| Scenario | Premier AI art gen for games -- consistent characters, tileable textures, sprite sheets |
| Ludo.ai | Sprites, icons, UI, textures, backgrounds, sound effects, music, character voices |
| 3D AI Studio | 3D models, textures, procedural landscapes |
| Recraft | Sprites, worlds, textures in seconds |
| Promethean AI | Creative assistant -- suggests assets, places objects, learns artistic decisions |
| Meshy AI | Game-ready 3D models from text -- textures, UV mapping, proper topology |

AI-generated game music has made significant strides by 2025 -- platforms generate original compositions from emotional parameters, genre specs, or reference tracks. Most tools integrate with Unity and Unreal Engine.

**Impact:** Democratized access to high-quality assets for indie developers and small studios lacking specialized artists.

**Sources:** [Shadhin Lab](https://shadhinlab.com/ai-tools-for-game-development/), [Recraft](https://www.recraft.ai/generate/game-assets), [Scenario](https://www.scenario.com/), [Wayline](https://www.wayline.io/blog/ai-custom-game-assets-2d-sprites-pixel-art-sound-effects)

#### AI NPC Behavior & LLM-Powered Characters

LLMs enable NPCs to communicate in natural language, make decisions based on environmental cues, and evolve behavior over time. This replaces static dialogue trees with dynamic, context-aware responses that adapt to player behavior.

**Notable 2025 developments:**
- Dead Meat at CES 2025: real-time local dialogue generation on GeForce RTX 50 Series GPU (previously cloud-based)
- PUBG Ally (NVIDIA ACE): Mistral-Nemo-Minitron-8B model enables AI teammates with game-specific lingo and real-time strategy
- Platforms: Gigax (LLM NPCs at scale), Inworld AI, Convai, Charisma

**Sources:** [arxiv](https://arxiv.org/html/2504.13928v1), [Hugging Face NPC-Playground](https://huggingface.co/blog/npc-gigax-cubzh), [NVIDIA ACE](https://www.nvidia.com/en-us/geforce/news/nvidia-ace-autonomous-ai-companions-pubg-naraka-bladepoint/), [DaydreamSoft](https://daydreamsoft.com/blog/generative-npc-behavior-using-llms-transforming-ai-characters-into-adaptive-intelligent-entities)

#### AI Level Design & Procedural Content Generation

50%+ of game dev companies use generative AI (GDC 2025 report). 51% of professional developers use AI tools daily for procedural content generation.

AI can process high-level design constraints and use reinforcement learning to generate balanced, aesthetically pleasing maps with logical resource distribution. The adaptive element modifies dungeon layouts, enemy placement, or resource scarcity in real-time based on player performance data.

**Tools:** Unity Sentis, Ubisoft La Forge research, text/image-to-level generators.

**Sources:** [ThinkGamerZ](https://www.thinkgamerz.com/procedural-content-generation-genai-ai-level-design/), [TechRxiv](https://www.techrxiv.org/users/811384/articles/1279901-generative-ai-in-procedural-content-generation-for-computer-games-key-contributions-and-trends)

#### AI Playtesting Agents

| Company | Approach |
|---------|----------|
| Regression Games | Bot Sequences combining scripted code, recorded playback, computer vision, and exploratory bots (Unity) |
| nunu.ai | AI agents that play games by looking at rendered frames and pressing keyboard/mouse -- catches bugs other solutions miss |
| modl.ai | Integrationless solution -- no SDKs or code hooks needed |
| EA | Reinforcement learning agents simulate FIFA player strategies |
| CD Projekt Red | AI regression testing for Cyberpunk 2077 |
| Ubisoft | AI test agents for open-world traversal |
| Epic Games | Nightly AI vision tests on Fortnite skins |
| MiHoYo | AI bots test multiplayer zones |

**Major announcement:** Square Enix plans to automate 70% of QA and debugging using generative AI by 2027.

**Sources:** [Regression Games](https://www.regression.gg/), [nunu.ai](https://nunu.ai/), [modl.ai](https://modl.ai/), [DigitalDefynd](https://digitaldefynd.com/IQ/ai-in-video-game-testing/)

---

### 2. Game Testing & QA

#### QA vs Playtesting

QA follows structured test plans, documents specific reproduction steps, and validates fixes through repeated verification cycles. Playtesting focuses on subjective player experience. Both are necessary but serve different purposes.

**2025 research insight (Purdue University):** The frequency and context of bugs impact player satisfaction far more than the type of bug. Minor glitches can create memorable moments, but repeated disruptions or progression-blocking bugs cause frustration.

#### Core Testing Methodologies

- **Functional testing:** Verifies every game system against design specs (mechanics, UI, progression, save/load, audio)
- **Performance testing:** Frame rates, load times, memory usage monitoring
- **Security testing:** Critical for multiplayer -- checks exploits, cheats, data breaches
- **Exploratory testing:** Creative exploration to reveal unexpected bugs
- **Soak testing:** Extended runs to find memory leaks and long-term performance issues
- **Shift-left testing:** Incorporating QA early in development to catch issues before they escalate

**Methodology:** Agile with continuous feedback loops. Regression testing after every fix.

**Sources:** [Generalist Programmer](https://generalistprogrammer.com/game-testing-qa), [QAwerk](https://qawerk.com/blog/types-of-game-testing-techniques/), [Antidote](https://antidote.gg/qa-vs-playtesting/)

#### Automated Game Testing Tools

- **GameDriver:** Designed for Unity and Unreal Engine -- PC, console, mobile. Standalone test creation without source code access
- **TestRail:** Test case management, monitoring, and organization
- **TestComplete:** Desktop, web, mobile game testing with CI/CD and record-and-playback
- **Appium:** Mobile game testing across iOS and Android

**Market:** Game testing outsourcing hit $2.5B in 2025 (15% CAGR). QA services market projected to reach $15B by 2033.

**Sources:** [QAwerk](https://qawerk.com/blog/game-testing-automation-tools/), [GameDriver](https://www.gamedriver.io/), [TestingXperts](https://www.testingxperts.com/blog/future-of-game-testing)

#### Visual Regression Testing

Compares screenshots before and after code changes using pixel comparison, DOM analysis, or AI algorithms.

**Tools:**
- **Applitools:** AI-powered visual testing, integrates with modern test frameworks
- **Percy:** Pixel-by-pixel comparison with Visual AI Engine that filters animation noise
- **Playwright:** Built-in screenshot comparison using pixelmatch library
- **BackstopJS:** Open-source, headless browser automation for multi-viewport testing
- **Jest Image Snapshot:** Visual regression for Jest-based projects

**Sources:** [Applitools](https://applitools.com/blog/visual-regression-testing/), [Playwright docs](https://playwright.dev/docs/test-snapshots), [Cypress docs](https://docs.cypress.io/app/tooling/visual-testing)

#### Console Certification (TRC/TCR/Lotcheck)

| Platform | Standard | Covers |
|----------|----------|--------|
| Sony (PlayStation) | TRC (Technical Requirements Checklist) | Technical behavior, UI, trophies, memory |
| Microsoft (Xbox) | TCR (Technical Certification Requirements) | Quick Resume, store compliance, networking |
| Nintendo (Switch) | Lotcheck | Joy-Con behavior, text handling, eShop integration |

Documents are under NDA -- requires licensed developer status. Console holders employ a "three strikes" policy: three minor TRC failures or one major failure halts testing.

**Key distinction:** Functional testing asks "Does the game work as designed?" Compliance testing asks "Does the game work as the platform holder demands?"

**Sources:** [Ixie Gaming](https://www.ixiegaming.com/blog/console-compliance-testing/), [Kudos QA](https://www.kudosqa.com/services/certification-submission-testing), [Catness Games](https://catnessgames.com/wikigame/technical-certification-requirements/)

#### Accessibility Testing

**Standards:** WCAG 2.1 Level AA (influences ADA legal interpretations) and Game Accessibility Guidelines (GAG) with three levels (basic/intermediate/advanced) covering motor, visual, hearing, speech, and cognitive disabilities.

**Controller remapping** is one of the most requested and highest-value accessibility features. Every action should be assignable to any button, key, or axis. In-game remapping is preferred over platform system menus.

**Testing approach:** Automated tools cannot determine if remapped controls feel intuitive or audio cues are effective for blind players. Human-centric testing with disabled players (e.g., AbleGamers Player Panels) is mandatory.

**Sources:** [TestDevLab](https://www.testdevlab.com/blog/video-game-accessibility-testing), [Xbox Accessibility Guidelines](https://learn.microsoft.com/en-us/gaming/accessibility/guidelines), [GAG](https://gameaccessibilityguidelines.com/allow-controls-to-be-remapped-reconfigured/)

#### A/B Testing & LiveOps

Four phases: Planning, Implementation, Analysis, Iteration.

**Common test areas:** bundle pricing, in-game currency packages, ad frequency, event configurations, reward schedules.

**Advanced technique:** "Deteriorating" A/B tests give one group deliberately inferior options to validate hypotheses without creating new content.

**2025 trend:** AI-assisted testing methods changing multiplayer and LiveOps QA. Gold standard remains control/target groups with clear success metrics and statistical significance.

**Sources:** [The LiveOps Standard](https://theliveopsstandard.com/ab-tests-and-experiments-in-games/), [devtodev](https://www.devtodev.com/education/articles/en/351/a-b-testing-in-liveops), [arxiv](https://arxiv.org/html/2504.13840v1)

---

### 3. Game Design Documents (GDD)

Rigid, multi-page GDDs have no place in modern game development. GDDs have evolved into living documents that change as development progresses.

**Best practices:**
- Keep documentation lightweight
- Write collaboratively (not solo unless you are a solo dev)
- Make the GDD the central hub for discovery, discussion, and problem-solving
- Update daily -- a GDD is only useful when current
- Use tools with version history (Notion templates, GitBook, collaborative wikis)

**Essential sections:** Typically 19 structured sections covering concept, gameplay mechanics, story/narrative, characters, environments, UI, audio, and marketing.

**Available templates:**
- Notion GDD templates (good for solo and team use)
- Industry-standard formats (based on Riot/Supercell patterns) designed for 60-90 minute initial fill-in
- itch.io downloadable templates

**For game jams:** One-page design docs. Focus on core mechanic, target feeling, and scope constraints.

**Sources:** [Nuclino](https://www.nuclino.com/articles/game-design-document-template), [Whimsy Games](https://whimsygames.co/blog/game-design-instructions-examples/), [GitBook](https://www.gitbook.com/blog/how-to-write-a-game-design-document), [Indie Game Academy](https://indiegameacademy.com/free-game-design-document-template-how-to-guide/)

---

### 4. Game Economy Design

#### Sink-and-Faucet Model

- **Faucet (source):** Means by which players receive currency/resources, created from nothing and injected into the economy
- **Sink (drain):** Destroys currency/resources permanently, combating inflation

**Common sink mechanisms:** Tax fees on upgrades/repairs, gambling with negative expected value, betting between players, crafting as item + currency sink.

**Balancing strategies:**
- Continuously grow new users so older players can sell to newer players
- Continuously introduce harder, more resource-intensive end-game content
- Feedback control systems: Alter Aeon tracks total in-game money and dynamically adjusts drop rates and shop prices, taxes 2% on money over 1M, keeping currency fluctuations under 10% over 2 years

**Sources:** [1kxnetwork](https://medium.com/1kxnetwork/sinks-faucets-lessons-on-designing-effective-virtual-game-economies-c8daf6b88d05), [CrustLab](https://crustlab.com/blog/understanding-game-economy-design/), [Lost Garden (Value Chains)](https://lostgarden.com/2021/12/12/value-chains/), [Game Developer](https://www.gamedeveloper.com/design/book-excerpt-game-economy-design-metagame-monetization-and-live-operations)

#### Monetization Ethics

**Regulatory developments (2025):**
- Belgian court referred Apple loot box case to CJEU -- ruling could set binding EU-wide standard
- US FTC distributed $126M+ in refunds to Fortnite players (part of $245M settlement for deceptive purchase designs)

**Ethical concerns:** Gacha/loot box systems exploit psychological tricks (limited-time banners, dopamine loops, FOMO). Strong connection between gacha spending and gambling behaviors, especially among young players.

**Ethical framework:** Transparency in drop rates, spending caps, fair pity systems, clear monetization disclosures.

**Sources:** [Loot box (Wikipedia)](https://en.wikipedia.org/wiki/Loot_box), [Uppsala University (formal analysis)](https://uu.diva-portal.org/smash/get/diva2:1970701/FULLTEXT01.pdf), [Modes of Play](https://www.modesofplay.com/from-gacha-to-ethical-crossroads/), [Richmond JOLT](https://jolt.richmond.edu/files/2025/03/Chen-Final.pdf)

---

### 5. Game Analytics

#### Key Metrics

| Metric | Description | Benchmark |
|--------|-------------|-----------|
| DAU/MAU | Daily/Monthly Active Users | Varies by genre |
| D1/D7/D30 Retention | % of players returning after 1/7/30 days | 10-15% D7, 5-8% D30 (mobile) |
| ARPU | Average Revenue Per User | Varies |
| Session Length | Time per play session | Varies |
| Churn Rate | % of players who stop playing | Lower is better |

#### Analytics Platforms (2025)

GameAnalytics, Mixpanel, Unity Analytics, Firebase, ThinkingEngine, Amplitude, Mitzu.

**Advanced capabilities:** AI algorithms analyze historical player data to predict future behavior patterns. Modern platforms automatically identify significant patterns and anomalies. Cohort analysis, churn prediction, and engagement depth analysis form the retention framework used by leading studios.

**Sources:** [Playgama](https://playgama.com/blog/general/unlocking-success-with-game-analytics-and-metrics/), [Generalist Programmer](https://generalistprogrammer.com/tutorials/game-analytics-complete-data-tracking-guide-2025), [GameAnalytics Benchmarks](https://www.gameanalytics.com/reports/2025-mobile-gaming-benchmarks)

---

### 6. Game Modding & Community Content

#### Major Platforms

- **Nexus Mods:** 47M+ members, 539K+ mod files, 128K+ mod authors
- **CurseForge:** World's largest mod repository (Minecraft, WoW, Sims 4)
- **mod.io:** Cross-platform mod support
- **Steam Workshop:** Integrated mod distribution

#### Key Tools

- **Bethesda Creation Kit:** Official tool for Skyrim/Fallout modding
- **Valve Source SDK (Hammer Editor):** For Half-Life 2, Counter-Strike, Portal
- **Blender:** General-purpose 3D modeling
- **CreativeMode:** Minecraft modding via plain English commands (no code required)
- **Blockbench:** Minecraft model/animation/texture design
- **Tripo AI:** Full 3D pipeline (modeling, texturing, retopology, rigging) -- 50% faster

#### Emerging Opportunity

GGMods launched January 2026, offering salaries for game modders -- creating a career path for mod creators with financial stability, transparency, and community-driven support.

**Sources:** [Tripo3D](https://www.tripo3d.ai/content/en/use-case/the-best-create-game-mods), [Nexus Mods](https://www.nexusmods.com/), [mod.io](https://mod.io/), [GamingHQ (GGMods)](https://gaminghq.eu/2025/12/28/ggmods-launches-2026-with-salaries-for-game-modders/)

---

### 7. Career Paths & Learning Roadmap

#### Market & Salary

- Global gaming market: projected to surpass $550B in 2026
- US game market: $57.91B, expected to reach $90.79B by 2029
- Software developer employment: projected 15% growth 2024-2034
- Median total compensation: $97K (US, Nov 2025)
- Senior engineers/tech leads: $130K-$160K+ with bonuses

#### Specializations

- **Game Programmer:** Gameplay logic, graphics, AI behavior, networking, optimization -- strongest salary potential
- **Game Designer:** Rules, systems, structure, mechanic balancing, level progression
- **Game Artist/Audio Designer:** Characters, environments, sound effects, immersive audio
- **QA/Testing:** Entry point for many, increasingly technical with automation

#### Recommended Learning Path

1. **Foundation (Months 1-3):** Learn one engine (Unity/C# or Unreal/C++). Take foundational courses (Kitchen Chaos, Lowlander 2D for Unity)
2. **Portfolio building (Month 4+):** Start with simple, complete games. A finished Pong clone demonstrates more professional skills than an incomplete RPG
3. **Consistency:** 1-2 hours daily beats marathon weekend sessions
4. **Game jams:** Participate after basics are solid
5. **Emerging skills:** AI, machine learning, cloud gaming, and data analytics rising fast

**Avoid:** Vague advice like "just practice more" or "learn programming for 5 years first."

**Sources:** [Whole Tomato](https://www.wholetomato.com/blog/how-to-get-a-job-as-a-game-developer-in-2025-part-1-skills-tools-job-tips/), [roadmap.sh](https://roadmap.sh/game-developer), [Meowsay Games](https://medium.com/@meowsaygames/the-complete-game-development-roadmap-for-2025-from-zero-to-your-first-game-e89eb2a88ab2), [Game Dev Report](https://gamedevreport.beehiiv.com/p/roadmaps-for-game-dev-success-in-2026-beginner-intermediate-marketing)

---

### 8. Postmortems & Industry State

#### Key Lessons from Indie Postmortems

- **Genre passion trap:** Enjoying playing a genre does not mean you will enjoy developing in it
- **Design focus:** The point of game design is to elicit a response from the player. Focusing design choices on a "feeling" helps tremendously
- **Marketing reality:** Marketing only does so much. If the game is mediocre, no amount of marketing or luck can save it
- **Engine selection matters:** Larger-scope 2.5D games can become unwieldy, especially without official asset stores

**Sources:** [Game Developer (Last Humble Bee)](https://www.gamedeveloper.com/business/the-last-humble-bee-postmortem-staying-sane-in-solo-development), [Game Developer (Bass Monkey)](https://www.gamedeveloper.com/game-platforms/bass-monkey-postmortem-from-zero-experience-to-solo-game-dev-in-18-months-without-quitting-your-day-job-), [Glowing Eye Games](https://www.glowingeyegames.com/great-post-mortems-for-indie-developers/)

#### Industry Crisis (2025)

- **One-third** of US game industry workers were laid off over the past two years
- 11% of developers laid off in the past year; Narrative roles hit hardest (19%)
- Reasons: restructuring (22%), declining revenues (18%), market shifts (15%)
- 58% express job security concerns
- 82% of US-based developers support unionization
- Burnout compounding: fewer people doing the same workload creates "layoff fatigue" and apathy

**Sources:** [GDC 2025 State of the Industry](https://gdconf.com/article/gdc-2025-state-of-the-game-industry-devs-weigh-in-on-layoffs-ai-and-more/), [Variety](https://variety.com/2026/gaming/news/one-third-video-game-workers-laid-off-2025-1236644512/), [gaminglayoffs.com](https://gaminglayoffs.com/)

---

### 9. Game Preservation

- Xbox preservation team preparing retro title re-releases for 2026 with modernized features (Auto HDR, FPS Boost)
- GOG Preservation Program (launched 2025): bringing older PC games to modern platforms
- Sony: preservation team saved 1,000+ builds (including alpha/beta) accessible on PS5
- AI-assisted upscaling and restoration tools reduce preservation costs
- Critical concern: 20% of all optical media produced before 2000 shows signs of critical data decay

**Sources:** [NotebookCheck](https://www.notebookcheck.net/Xbox-s-25th-anniversary-Retro-Xbox-games-returning-in-2026-with-entirely-new-ways-to-play.1249892.0.html), [Retromash](https://retromash.com/2025/02/14/the-need-for-video-game-preservation-and-safeguarding-digital-heritage/)

---

## Key Takeaways

1. **AI coding tools are production-ready for game dev.** Claude Code and Copilot reduce prototyping from weeks to days. LLM-assisted workflows produce playable prototypes in minutes, but require guardrails for non-deterministic outputs.

2. **AI is transforming every layer of game development.** Asset generation (Scenario, Ludo.ai, Meshy), NPC behavior (NVIDIA ACE, Gigax), level design (PCG with reinforcement learning), and QA (automated playtesting agents from nunu.ai, modl.ai, Regression Games). Square Enix targets 70% QA automation by 2027.

3. **Testing is a multi-layered discipline, not just "play the game."** Functional, performance, security, exploratory, soak, accessibility, visual regression, A/B, and console certification testing each serve distinct purposes. Shift-left testing (QA early in development) is now standard practice.

4. **The industry is in crisis but opportunity exists.** One-third of workers laid off in two years, but the market is growing to $550B+. AI skills, automation expertise, and cross-discipline capability (dev + design + data) are the differentiators. Remote-friendly work is expanding.

5. **Ship small, ship complete.** Indie postmortems consistently show that a finished simple game demonstrates more skill than an unfinished ambitious one. Living GDDs over waterfall specs. Feeling-driven design over feature-driven design.

---

## AI Game Dev Workflow

A practical workflow for integrating Claude/LLMs into game development, synthesized from the research:

### Phase 1: Concept & Design (Claude as co-designer)

1. **Brainstorm with Claude.** Describe the core feeling/experience, not just mechanics. "I want a game that makes the player feel like a paranoid detective in a noir city" produces better output than "I want a detective game."
2. **Generate one-page GDD.** Use Claude to draft: core mechanic, target platform, art style, scope constraints, target audience, success metric.
3. **Economy sketch.** If the game has resources, define faucets and sinks upfront. Claude can model sink/faucet balance math.
4. **Search for prior art.** Use web search to find existing implementations, steal proven patterns, surface known failure modes.

### Phase 2: Prototype (Claude as primary coder)

1. **Describe the game to Claude in natural language.** Start with the core loop. "Build a Godot 4.3 scene with a player character that can move with WASD, jump with space, and has a health bar."
2. **Iterate in small increments.** One system at a time: movement, then collision, then enemies, then scoring. Each prompt should be a single-system addition.
3. **Use AI asset generation in parallel.** Scenario for sprites/textures, Ludo.ai for sound effects, Recraft for tilesets. Placeholder quality is fine -- the goal is playable prototype.
4. **Playable in 1-3 days.** If it takes longer, scope is too large.

### Phase 3: Production (Claude as pair programmer + QA)

1. **Code review with Claude.** Paste game systems and ask for bug detection, performance issues, and architecture improvements.
2. **Write test harnesses.** Claude generates unit tests for game logic (damage calculations, inventory management, save/load). Do NOT unit test rendering or physics -- use visual regression testing for that.
3. **Automated playtesting.** If using Unity, integrate Regression Games Bot Sequences. Otherwise, build simple replay bots that exercise core gameplay loops.
4. **Performance budgets.** Define frame time targets (16.6ms for 60fps). Profile early and often.

### Phase 4: Polish & Ship (Claude as editor + QA)

1. **Accessibility audit.** Use Game Accessibility Guidelines checklist. Implement remappable controls, colorblind modes, subtitle options.
2. **Console certification prep.** If targeting consoles, review TRC/TCR/Lotcheck requirements early (not at the end).
3. **A/B test key decisions.** Difficulty curves, reward schedules, tutorial length. Use analytics (GameAnalytics or similar) from day one.
4. **Postmortem.** Document what went right and wrong while it is fresh. Store as durable artifact.

### Anti-Patterns to Avoid

- **"AI will write my whole game"** -- AI accelerates but does not replace design thinking. The developer still owns creative direction and quality bar.
- **Trusting AI output without testing** -- LLMs produce plausible but often subtly wrong code. Every AI-generated system needs human review and testing.
- **Skipping the GDD** -- Even with AI speed, directionless development produces directionless games. 10 minutes on a one-page GDD saves days of rework.
- **Generating assets without style consistency** -- AI tools produce varied outputs. Establish a style guide and use consistent prompts/seeds to maintain visual coherence.
