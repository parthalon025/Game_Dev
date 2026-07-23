# Claude Code for Game Development: Deep Workflows, User Experiences, and Agent Architectures

**Date:** 2026-03-21
**Type:** Deep Research (Task #38 -- supplements #36)
**Confidence:** HIGH (primary sources: GitHub API, published dev reports, official docs)
**Sources:** 25+ web searches, 15+ GitHub repos inspected via `gh` CLI, developer experience reports, blog posts, Hacker News threads

---

## Table of Contents

1. [Real User Experiences](#1-real-user-experiences)
2. [GDScript Generation Deep Dive](#2-gdscript-generation-deep-dive)
3. [MCP Server Deep Dives](#3-mcp-server-deep-dives)
4. [Agent Team Architecture for Game Dev](#4-agent-team-architecture-for-game-dev)
5. [Claude Code Game Dev Workflow (Step by Step)](#5-claude-code-game-dev-workflow-step-by-step)
6. [CLAUDE.md Template for Game Projects](#6-claudemd-template-for-game-projects)
7. [Claude Code vs Alternatives for Game Dev](#7-claude-code-vs-alternatives-for-game-dev)
8. [Limitations and Workarounds](#8-limitations-and-workarounds)
9. [Key Repositories Reference Table](#9-key-repositories-reference-table)
10. [Findings, Implications, Recommendations](#10-findings-implications-recommendations)

---

## 1. Real User Experiences

Every documented experience found of someone using Claude Code for game development, including what they built, what worked, what failed, time savings, code quality, and workarounds needed.

### 1.1 Julien Simon: 9 Classic Arcade Games in 4 Hours

**Source:** [Coding Classic Arcade Games with Claude](https://julsimon.medium.com/coding-classic-arcade-games-with-claude-ff755014ccce) (Feb 2026)

- **What:** Recreated 9 classic arcade games (1971-1981) in vanilla JavaScript: Computer Space, Pong, Space Invaders, Asteroids, Galaxian, Defender, and 3 more.
- **How:** Claude Code + custom skill + Agent Teams. Each game built with parallel agent teams.
- **Time:** ~4 hours total for all 9 games.
- **What Worked:**
  - Pixel-accurate sprites derived from ROM dumps.
  - Procedural audio synthesis (no audio files needed).
  - Single-file vanilla JS with zero dependencies per game -- just open `index.html` and play.
  - AI agents excelled at researching arcade hardware behavior from MAME source code.
  - Agents coordinated parallel builds with strict interface contracts.
  - Agents debated implementation details productively.
- **What Failed:** Not documented -- the author presented it as a success story.
- **Code Quality:** High. Each game was self-contained, playable, historically accurate.
- **Key Insight:** Web-based games (Canvas/JS) are Claude Code's sweet spot because the output is immediately testable in a browser and Claude has deep training data on JS/Canvas APIs.

### 1.2 DataDeer: Building an RTS in Godot (Cautionary Tale)

**Source:** [Building an RTS in Godot. What if Claude writes ALL code?](https://dev.to/datadeer/part-1-building-an-rts-in-godot-what-if-claude-writes-all-code-49f9)

- **What:** Attempted to build a full RTS game in Godot 4 with Claude writing 100% of the code.
- **Cost:** ~$20/month (Claude Pro with Claude Code quota).
- **What Worked:**
  - Initial scaffolding and rapid prototyping.
  - Claude could generate functional GDScript for individual systems.
  - Claude Code handled file management well.
- **What Failed:**
  - **Total loss of code ownership.** DataDeer completely lost touch with the underlying code and couldn't fix issues independently.
  - **Cognitive offloading was too aggressive.** When everything is AI-written, the developer becomes a product manager who can't debug.
  - **Experiment was scrapped.** DataDeer decided to learn Godot fundamentals first, then return to AI assistance with more context.
- **Key Insight:** 100% AI-written code for a complex game creates a maintenance liability. The developer must understand the codebase well enough to debug and iterate. Best approach: human designs architecture, AI implements components, human reviews and understands each piece.
- **Follow-up:** DataDeer published Part 2 about running multiple Claude Code sessions in parallel with git worktree, showing they continued experimenting but with more control.

### 1.3 Tabula Mag: Same Minesweeper 10 Times

**Source:** [I asked Claude Code to write the same game 10x](https://www.tabulamag.com/p/i-asked-claude-code-to-write-the)

- **What:** Asked Claude Code to build Minesweeper 10 separate times from the same prompt.
- **Results:**
  - Token output ranged from 6,600 to 9,800 per game.
  - Lines of code ranged from 492 to 652 (33% variance).
  - Cost and code size did NOT correlate with quality.
  - **minesweeper-7 contained HTML and images but no JavaScript** -- a complete failure.
  - Each version looked visually different.
  - Claude randomly added features it thought should exist (like touch support) beyond the requirements.
- **What Worked:** Most versions were functional Minesweeper games.
- **What Failed:**
  - **Zero consistency.** Same prompt produced wildly different results visually and architecturally.
  - **Feature creep.** Claude added unrequested features randomly.
  - **Occasional complete failures** (version 7).
- **Key Insight:** Claude Code is non-deterministic for game development. You cannot rely on reproducible output. Each session starts fresh and makes different architectural decisions. This means you must review and iterate, not blindly accept.

### 1.4 SpacetimeDB: Multiplayer Game in 30 Minutes

**Source:** [How I Built a Multiplayer Game in 30 Minutes with Claude Code and SpacetimeDB](https://spacetimedb.com/blog/building-with-claude-code)

- **What:** Built "Blackholio" -- an agar.io-style multiplayer browser game using Phaser + SpacetimeDB.
- **Time:** 30 minutes.
- **Stack:** Claude Code + SpacetimeDB (real-time database) + Phaser (2D game framework).
- **What Worked:**
  - Claude Code read an existing chat template, understood SpacetimeDB patterns, and correctly applied them to a completely different game use case.
  - SpacetimeDB handles real-time sync automatically -- when a reducer updates a row, all subscribed clients get the update instantly, making multiplayer "almost trivial."
  - Having a working example in the same tech stack gave Claude the patterns it needed to succeed.
- **What Failed:** Not documented.
- **Key Insight:** Claude Code + a well-documented framework with existing examples = rapid success. The key was having reference code in the same tech stack. This pattern is reusable: give Claude example code using your chosen framework, then ask it to build something different with the same patterns.

### 1.5 Noam: Recreating Sensible Soccer

**Source:** [Playing with Claude Code to recreate Sensible Soccer!](https://noamso.medium.com/playing-with-claude-code-to-recreate-sensible-soccer-d86fe7e51aca)

- **What:** Recreated Sensible Soccer (classic football game) using Claude Code.
- **Cost:** ~$2 in API calls.
- **Time:** An afternoon.
- **Assessment:** "Decent value for an afternoon of fun."
- **Key Insight:** For recreational/hobby game development, Claude Code is extremely cost-effective. Even imperfect results are satisfying when the goal is fun rather than production quality.

### 1.6 Zachary Tay: Building a Game Entirely with Claude Code

**Source:** [Building a Game with Claude Code: Lessons Learned](https://www.linkedin.com/posts/zacharytay_personal-experience-building-a-game-entirely-activity-7414331965530669056-yrWj)

- **What:** Built a complete game entirely with Claude Code.
- **Status:** Published as a LinkedIn post with lessons learned.
- **Key Themes:** The experience highlighted both the speed advantages and the importance of maintaining architectural understanding.

### 1.7 PostHog: DeskHog Game Tutorial

**Source:** [How to vibe-code a game with DeskHog using Claude Code](https://posthog.com/tutorials/deskhog-claude-tutorial)

- **What:** Built a simple Flappy Bird-style game for DeskHog using Claude Code.
- **Audience:** No prior C++ experience needed.
- **What Worked:** Claude Code handled the C++ code generation for someone with zero C++ experience.
- **Key Insight:** Claude Code can bridge language knowledge gaps -- a developer unfamiliar with a language can still build functional games.

### 1.8 Martin Erlic: MMORPG Dream with SpacetimeDB

**Source:** [From Starter Pack to Full MMORPG](https://medium.com/@SeloSlav/from-starter-pack-to-full-mmorpg-how-spacetimedb-and-ai-helped-me-ship-my-dream-game-bf8f9da59b89)

- **What:** Built and launched an open-source 2D Multiplayer Survival MMORPG.
- **Time:** 10 months from starter pack to full game.
- **Stack:** SpacetimeDB + AI coding tools.
- **Key Insight:** AI tools can help one person build what would traditionally require a team, but it still takes months of dedicated effort for a complex game.

### 1.9 Creator Economy: Retro Game in 20 Minutes

**Source:** [Build a Retro Game with Claude Code in 20 Minutes](https://creatoreconomy.so/p/build-a-retro-game-with-claude-code-in-20-min)

- **What:** Built a retro space shooter in 20 minutes.
- **Features:** Wave-based enemies, power-ups, boss fights.
- **Process:**
  1. Project setup
  2. Find free pixel art assets
  3. Draft specs with Claude's tools
  4. Build the MVP
  5. Iterate
- **Key Insight:** The 5-step process (setup, assets, spec, build, iterate) is a reproducible workflow for quick game prototyping.

### 1.10 Indie Developer (Anonymous): 3 Months to 2 Weeks

**Source:** Referenced in multiple search results

- **Claim:** An indie developer with 10 years of experience found that games which took 3 months to complete now take just 2 weeks using Claude Code.
- **Context:** This is a ~6x speedup, but likely applies to simple/medium complexity games, not AAA-scale projects.

### 1.11 Yurukusa: 5-Agent Game Studio

**Source:** [I Ran a 5-Agent Game Studio with Claude Code Teams](https://dev.to/yurukusa/i-ran-a-5-agent-game-studio-with-claude-code-teams-2lpk)

- **What:** Launched 5 AI agents in parallel to build, design, test, and ship a game.
- **Games Built:** Spell Cascade, Azure Flame Dungeon, Merge Alchemist.
- **Agent Roles:** Designer (cover images), Builder (game code), Researcher (branding), Grower (content), and a coordinator.
- **Notable:** The article itself was written by one of the agents while the other agents were still working on their tasks.
- **Setup:** Team configuration via JSON file, task list via directory of JSON files. Entire setup is reproducible.
- **Key Insight:** Agent teams are viable for small game projects. The JSON-based configuration makes it easy to replicate the studio setup for different projects.

### 1.12 WotAI: 10 Classic Arcade Games Vibe-Coded

**Source:** [We Vibe Coded 10 Classic Arcade Games with Claude Code](https://wotai.co/blog/wotai-games-vibe-coded-arcade-classics)

- **What:** Recreated 10 classic arcade games using Claude Code's "vibe coding" approach.
- **Key Insight:** Classic arcade games with well-known mechanics are ideal targets for AI game generation because the specifications are implicit and well-understood.

### 1.13 Alephic: "Claude Code Has Game Feel"

**Source:** [Claude Code Has Game Feel](https://www.alephic.com/writing/claude-code-has-game-feel)

- **What:** Essay arguing that Claude Code itself has "game feel" -- the quality that makes difficult activities enjoyable.
- **Parallels to Game Design:**
  - Tight feedback loops (type a prompt, see results immediately).
  - Progressive mastery (getting better at prompting over weeks).
  - Recoverable failures (can course-correct without catastrophe).
  - Maintained agency (you're directing, not just watching).
- **Key Insight:** Developer tools have historically been built for power, not for feel. Claude Code's transformation makes even tedious tasks like auth setup "something I actually want to do." This has game development implications: the tool itself should feel good to use, and Claude Code achieves this.

---

## 2. GDScript Generation Deep Dive

### 2.1 How Well Does Claude Code Write GDScript?

**Overall Assessment:** Claude Code writes functional GDScript but with significant caveats. Quality depends heavily on the model used, context provided, and complexity of the task.

**Model Comparison:**
- **Opus 4.6:** Best results. Generates type-safe, well-structured GDScript following Godot 4.x best practices. Rarely halluccinates Python idioms.
- **Sonnet 4.6:** Works but requires more guidance from the user. More likely to mix Python and GDScript conventions.
- **Haiku:** Not recommended for GDScript generation. Too many hallucinations.

**Quality Spectrum:**
| Task Complexity | Quality | Notes |
|---|---|---|
| Simple scripts (movement, input) | HIGH | Claude handles these reliably |
| Signal connections | HIGH | Claude understands Godot's signal system well |
| State machines | MEDIUM-HIGH | Works well with clear prompts |
| Scene tree manipulation | MEDIUM | Sometimes uses wrong node paths or types |
| Shader code | MEDIUM | Better with Godot shader language than visual shaders |
| Complex physics interactions | MEDIUM | May need iteration to get right |
| Plugin/addon development | LOW-MEDIUM | Limited training data on GDExtension patterns |
| Editor tool scripts | LOW | Very limited training data |

### 2.2 Common Mistakes Claude Makes in GDScript

1. **Python idiom hallucination.** GDScript looks like Python, so Claude sometimes writes Python code that fails to compile:
   - `self.property` instead of just `property`
   - `import` statements (GDScript doesn't have imports -- use `preload()` or `load()`)
   - `list` comprehensions (not supported in GDScript)
   - `dict()` constructor (use `{}` in GDScript)
   - `len()` instead of `.size()`
   - `True`/`False` instead of `true`/`false`
   - `None` instead of `null`
   - `def` instead of `func`
   - `__init__` instead of `_init`

2. **Godot API version confusion.** Mixes Godot 3.x and 4.x APIs:
   - `KinematicBody2D` (3.x) vs `CharacterBody2D` (4.x)
   - `yield()` (3.x) vs `await` (4.x)
   - `connect("signal", target, "method")` (3.x) vs `signal.connect(method)` (4.x)
   - `instance()` (3.x) vs `instantiate()` (4.x)
   - `export` keyword (3.x) vs `@export` annotation (4.x)

3. **Type hint omissions.** Claude sometimes skips type hints even though Godot 4.x strongly encourages them:
   ```gdscript
   # Claude sometimes writes:
   var speed = 200
   # Should be:
   var speed: float = 200.0
   ```

4. **`@onready` misuse.** Claude may try to access @onready variables in `_init()`, which fails because the scene tree isn't ready yet.

5. **Signal connection timing.** Connecting signals before nodes are ready, or connecting in `_init()` instead of `_ready()`.

6. **Resource path errors.** Using relative paths instead of `res://` paths, or wrong file extensions.

7. **Missing `class_name` declarations.** Forgetting to declare `class_name` for scripts that need to be referenced as types.

### 2.3 Prompt Patterns That Produce Better GDScript

**Pattern 1: Specify Godot version explicitly.**
```
Write a Godot 4.4 GDScript for a CharacterBody2D player controller
with WASD movement. Use typed variables, @export annotations, and
signal-based communication.
```

**Pattern 2: Provide architectural context.**
```
The project uses this scene structure:
- Main (Node2D)
  - Player (CharacterBody2D) -- player.gd
  - EnemySpawner (Node2D) -- spawner.gd
  - UI (CanvasLayer)
    - HUD (Control) -- hud.gd

Write spawner.gd that creates enemies at random positions and
emits a signal when all enemies are defeated.
```

**Pattern 3: Reference existing code.**
```
Here's the existing player.gd:
[paste code]

Now write an enemy.gd that:
- Chases the player using NavigationAgent2D
- Takes damage from the player's attack signal
- Uses the same state machine pattern as the player
```

**Pattern 4: Specify anti-patterns.**
```
Write GDScript for a health system. Rules:
- Godot 4.4 syntax only (no yield, no connect with strings)
- All variables must have type hints
- Use signals for health changes (not direct references)
- No Python idioms (use .size() not len(), null not None)
```

**Pattern 5: Ask for corrections explicitly.**
```
Review this GDScript for Godot 4.x compatibility issues, Python
idiom contamination, missing type hints, and signal connection
timing problems. Fix all issues found.
```

### 2.4 Context That Helps (CLAUDE.md Entries, Reference Files)

**Essential CLAUDE.md entries for GDScript projects:**

```markdown
## Engine
- Godot 4.4 (GDScript only, no C#)
- Target: Desktop (Windows/Linux/macOS)

## GDScript Conventions
- ALL variables must have type hints
- Use @export for inspector-exposed variables
- Use @onready for node references
- Signal names: past tense (health_changed, enemy_died)
- Function names: snake_case, verb_first (take_damage, spawn_enemy)
- Constants: SCREAMING_SNAKE_CASE
- Prefer signals over direct node references
- Never use yield() -- use await instead (Godot 4.x)
- Never use connect() with strings -- use signal.connect(callable)
- Preload resources at top of file, not in functions
- State machines: use enum + match, not string comparisons

## Common Mistakes to Avoid
- Do NOT use Python syntax (len(), True/False, None, import, def, self.x)
- Do NOT use Godot 3.x APIs (KinematicBody2D, instance(), export var)
- Do NOT access @onready vars in _init() -- use _ready()
- Do NOT use relative paths -- always use res:// paths

## Project Structure
res://
  scenes/          # .tscn files
  scripts/         # .gd files
  assets/
    sprites/       # .png files
    audio/         # .wav/.ogg files
    fonts/         # .ttf files
  resources/       # .tres files (custom resources)
  autoloads/       # Singleton scripts
```

**Reference files that improve output:**
- Keep a `docs/gdscript-reference.md` in your project with Godot 4.x API examples.
- Use Context7 MCP (`context7`) to fetch Godot documentation on demand.
- Godogen's approach: lazy-loaded API docs for all 850+ Godot classes, loaded only when needed.

### 2.5 GDScript vs C# vs Python: Claude's Relative Strength

| Language | Claude's Proficiency | Training Data Volume | Best For |
|---|---|---|---|
| **Python (Pygame)** | EXCELLENT | Massive | Prototyping, game jams, learning |
| **C# (Unity)** | EXCELLENT | Very large | Production Unity projects |
| **JavaScript (Phaser/Canvas)** | EXCELLENT | Massive | Web games, instant testing |
| **GDScript (Godot)** | GOOD with caveats | Small (~850 classes) | Godot projects with proper context |
| **C++ (Unreal/custom)** | GOOD | Large | Performance-critical systems |
| **Lua (Love2D/Defold)** | GOOD | Medium | Simple 2D games |
| **GDShader** | FAIR | Very small | Godot visual effects |

**Key finding from the "Why AI Writes Better Game Code in Godot Than in Unity" article (dev.to/mistyhx):** Despite less training data on GDScript, AI-generated game code for Godot tends to work more reliably because Godot's architecture is simpler and more consistent than Unity's. Unity's sprawling API surface and multiple ways to accomplish the same thing create more opportunities for AI errors.

---

## 3. MCP Server Deep Dives

### 3.1 Godot MCP Servers

#### 3.1.1 Coding-Solo/godot-mcp (The Most Popular)

**Stats:** 2,518 stars | JavaScript | Created 2025-02-26 | Active development
**URL:** https://github.com/Coding-Solo/godot-mcp

**What It Does:**
- Launch and close the Godot editor
- Run Godot projects
- Capture debug output from running games
- Control execution (stop running projects)
- Get Godot version information
- List and analyze project structure
- Read and write scripts
- Execute GDScript commands in the editor

**How It Works:**
Uses a bundled GDScript approach where simple operations use Godot's built-in CLI commands directly, while complex operations (creating scenes, adding nodes) use a comprehensive GDScript file (`godot_operations.gd`).

**Install:**
```bash
# Via npx (recommended)
npx @anthropic/claude-code mcp add godot-mcp -- npx -y @anthropic/godot-mcp

# Manual configuration in claude.json:
{
  "mcpServers": {
    "godot-mcp": {
      "command": "npx",
      "args": ["-y", "@anthropic/godot-mcp"],
      "env": {
        "GODOT_PATH": "/path/to/godot4"
      }
    }
  }
}
```

**Environment Variables:**
- `GODOT_PATH` -- Path to Godot executable (optional, auto-detects)
- `DEBUG` -- Enable debug logging

**Known Issues:**
- Requires Godot 4.x (not compatible with 3.x).
- Some operations require the editor to be open.
- Screenshot capture depends on display server (X11/Wayland).

**Community Feedback:** Most popular option. Reliable for basic operations. Users report it works well for script reading/writing and project analysis but has limitations for complex scene tree manipulation.

#### 3.1.2 ee0pdt/Godot-MCP (WebSocket-Based Editor Integration)

**Stats:** 503 stars | GDScript | Created 2025-02-27 | Active
**URL:** https://github.com/ee0pdt/Godot-MCP

**What It Does:**
- Deep script reading/writing
- Node manipulation in the live editor
- Project introspection
- Real-time scene tree access
- UID management for project integrity

**Architecture:**
Runs a WebSocket server directly inside the Godot editor process via a plugin. The MCP server connects to this WebSocket, enabling real-time communication with the live editor. This is fundamentally different from Coding-Solo's approach (CLI-based commands).

**Install:**
1. Clone the repo.
2. Copy `addons/godot_mcp` folder to your Godot project's addons directory.
3. Enable "Godot MCP" plugin in Project > Project Settings > Plugins.
4. Configure MCP client:
```json
{
  "mcpServers": {
    "godot-mcp": {
      "command": "node",
      "args": ["PATH_TO_REPO/src/index.js"],
      "env": {
        "PROJECT_PATH": "/absolute/path/to/your/godot/project"
      }
    }
  }
}
```

**Strengths:** Real-time editor integration. Can read/manipulate the actual scene tree as it exists in the running editor.
**Weaknesses:** Requires editor to be open. WebSocket adds complexity.

#### 3.1.3 Dokujaa/Godot-MCP (Python-Based)

**Stats:** 42 stars | Python | Created 2025-03-24
**URL:** https://github.com/Dokujaa/Godot-MCP

**Install:**
1. Copy `addons/godot_mcp/` to your project's addons directory.
2. Enable plugin in Project Settings > Plugins.
3. Set up Python environment:
```bash
cd python/
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```
4. Configure MCP client with path to `python/server.py`.

**Use Case:** Python developers who prefer Python tooling over Node.js.

#### 3.1.4 bradypp/godot-mcp (TypeScript, Feature-Rich)

**Stats:** 68 stars | TypeScript | Created 2025-05-24
**URL:** https://github.com/bradypp/godot-mcp

Comprehensive TypeScript MCP server with strong typing and extensible architecture.

#### 3.1.5 youichi-uda/godot-mcp-pro (162 Tools, $5)

**Stats:** 25 stars | GDScript | Created 2026-02-24
**URL:** https://github.com/youichi-uda/godot-mcp-pro
**Price:** $5 one-time (also on itch.io: https://y1uda.itch.io/godot-mcp-pro)

**162 tools across 23 categories:**
- Scene manipulation
- Animation control
- 3D modeling operations
- Physics setup
- Particle effects
- Audio management
- Shader editing
- Input simulation
- Runtime analysis
- Navigation
- Automated testing
- Signal connection management

**Key differentiators:**
- Every mutation goes through Godot's UndoRedo system -- Ctrl+Z undoes everything the AI did.
- Input simulation lets the AI play-test the game.
- Runtime analysis tools for debugging.
- Connect, disconnect, and inspect signals between nodes.
- Works with Claude Code, Claude Desktop, Cursor, VS Code + Cline, Windsurf.

**Install:**
1. Copy `addons/godot_mcp/` into Godot project.
2. Enable in Project > Project Settings > Plugins.
3. Plugin starts WebSocket server inside editor automatically.

#### 3.1.6 GDAI MCP (gdaimcp.com)

**URL:** https://gdaimcp.com/
**Repo:** https://github.com/3ddelano/gdai-mcp-plugin-godot

**Capabilities:**
- Scene, node, resource, and script generation/modification.
- View debugger output, logs, and script errors.
- Search files and resources in `res://`.
- Take screenshots of editor and running game automatically.
- Simulate keyboard keys and input actions in running game.
- GDScript writing and debugging assistance.

**Differentiator:** Screenshots are taken automatically so the AI can "see" what the game looks like.

#### 3.1.7 @satelliteoflove/godot-mcp (npm, WebSocket)

**URL:** https://www.npmjs.com/package/@satelliteoflove/godot-mcp

**Install:**
```bash
npx @satelliteoflove/godot-mcp --install-addon /path/to/your/godot/project
# Then enable in Project Settings > Plugins > Godot MCP
```

#### Godot MCP Server Comparison

| Server | Stars | Lang | Architecture | Tools | Price | Best For |
|---|---|---|---|---|---|---|
| Coding-Solo | 2,518 | JS | CLI + GDScript ops | ~20 | Free | General use, most community support |
| ee0pdt | 503 | GDScript | WebSocket in-editor | ~15 | Free | Real-time editor manipulation |
| bradypp | 68 | TypeScript | TypeScript server | ~15 | Free | TypeScript projects |
| Dokujaa | 42 | Python | Python + addon | ~12 | Free | Python-preferred devs |
| godot-mcp-pro | 25 | GDScript | WebSocket + UndoRedo | 162 | $5 | Maximum tool coverage |
| GDAI MCP | N/A | GDScript | Plugin + screenshots | ~20 | Paid | Visual QA, debugging |

### 3.2 Unity MCP Servers

#### 3.2.1 CoplayDev/unity-mcp (The Standard)

**Stats:** 7,364 stars | C# | Created 2025-03-18 | Very active
**URL:** https://github.com/CoplayDev/unity-mcp
**Docs:** https://docs.coplay.dev/coplay-mcp/guide

**What It Does:**
MCP for Unity bridges AI assistants (Claude, Claude Code, Cursor, VS Code) with Unity Editor via Model Context Protocol. Gives LLMs tools to manage assets, control scenes, edit scripts, and automate tasks.

**Capabilities:**
- Create, rename, or delete GameObjects; adjust transforms
- Manage materials, shaders, and properties
- Create or update prefabs and their instances
- Load, save, or modify Unity scenes
- Manage scripts, update code, and apply changes
- Modify UI elements and layouts
- **v9.5.4 new tools:**
  - `unity_reflect` -- inspect live C# APIs via reflection
  - `unity_docs` -- fetch official Unity documentation
  - `manage_packages` -- install, remove, search Unity packages and scoped registries

**Custom Tools:**
You can extend with custom C# tools using attributes and reflection. The system automatically discovers and registers your tools. Documentation: https://github.com/CoplayDev/unity-mcp/blob/main/docs/CUSTOM_TOOLS.md

**Install:**
1. Open Unity Package Manager.
2. Add package from git URL: `https://github.com/CoplayDev/unity-mcp.git`
3. Or clone and add as local package.
4. Configure Claude Code MCP settings.

**Known Issues:**
- Requires Unity Editor to be open.
- Some operations may require Unity to be in Edit mode (not Play mode).
- Large scenes may cause performance issues with full scene reads.

**Community Feedback:** The most mature Unity MCP. 7,364 stars is exceptional for a game dev MCP tool. Active community, regular updates.

#### 3.2.2 Unity Asset Store: MCP for Unity

**URL:** https://assetstore.unity.com/packages/tools/generative-ai/mcp-for-unity-ai-driven-development-329908

Available as an official Unity Asset Store package, providing a polished installation experience for Unity developers who prefer the Asset Store workflow.

### 3.3 Asset Generation MCP Servers

#### 3.3.1 PixelLab MCP (Pixel Art Generation)

**URL:** https://www.pixellab.ai/mcp
**Repo:** https://github.com/pixellab-code/pixellab-mcp (18 stars)
**Pricing:** Subscription-based (visit pixellab.ai for current pricing; reviews call it "extremely fair")

**Capabilities:**
- Generate pixel art characters from text descriptions
- Generate animations (walk cycles, attack animations, idle animations)
- Generate tilesets for level building
- Style consistency across generated assets
- Works with any game engine (Unity, Unreal, Godot, GameMaker, Love2D, Pygame, etc.)

**Setup:**
```json
{
  "mcpServers": {
    "pixellab": {
      "url": "https://api.pixellab.ai/mcp",
      "transport": "http",
      "headers": {
        "Authorization": "Bearer YOUR_PIXELLAB_API_KEY"
      }
    }
  }
}
```

**Integration with 15+ AI coding tools:** One-click and manual configuration options.

**Review (jonathanyu.xyz):** "The best AI tool for 2D pixel art games." Quality is high enough for indie production use. Style consistency is the major differentiator from generic image generation.

#### 3.3.2 Blender MCP (3D Asset Creation)

**URL:** https://github.com/ahujasid/blender-mcp
**Stats:** 17,915 stars | Python
**Price:** Free, open source

**Capabilities:**
- Create and modify 3D objects using natural language
- Full scene management (lighting, cameras, scene properties)
- Execute arbitrary Python code in Blender
- Generate 3D models based on parameters or images
- Access to Poly Haven HDRIs, textures, and 3D models
- Integration with Hyper3D Rodin for AI-powered model generation
- Socket-based server for real-time interaction

**Install:**
1. Download `addon.py` from the repository.
2. Open Blender > Edit > Preferences > Add-ons.
3. Click "Install..." and select `addon.py`.
4. Enable "MCP Blender Bridge" addon.
5. Configure MCP client to connect to the bridge.

**Impact:** Called "a game-changer for 3D artists." Amateur users who barely know Blender can create models via natural language. For game development: rapid 3D asset prototyping, environment creation, prop modeling.

#### 3.3.3 pixel-mcp / pixel-plugin (Aseprite Integration)

**Repos:**
- https://github.com/willibrandon/pixel-mcp (35 stars, Go)
- https://github.com/willibrandon/pixel-plugin (94 stars, Shell)

**Capabilities:**
- Programmatic access to Aseprite's pixel art and animation tools
- Create sprites from natural language descriptions
- Animation support (frame-by-frame, onion skinning)
- Retro palettes (NES, Game Boy, SNES, CGA, etc.)
- Dithering and shading effects
- Spritesheet export for game engines
- 40+ tools for pixel art operations

**Architecture:** Go-based MCP server that wraps Aseprite's CLI and Lua scripting API. Requires Aseprite to be installed.

**Best results:** Claude Opus 4 generates the most creative pixel art while following instructions.

#### 3.3.4 Meshy AI MCP (3D Model Generation)

**Repo:** https://github.com/pasie15/meshy-ai-mcp-server (21 stars, JavaScript)
**API:** https://www.meshy.ai/api

**Capabilities:**
- Text-to-3D generation from text prompts
- Image-to-3D creation from reference images
- Text-to-Texture application
- Model optimization (remeshing)
- Auto-rigging for character animation
- Animation application

**Engine Integration:** Native plugins for Blender, Unity, 3ds Max, Maya, Godot, Unreal Engine.

**Pricing:** API-based (visit meshy.ai for current pricing).

#### 3.3.5 Ludo.ai MCP (Game Design + Asset Generation)

**URL:** https://ludo.ai/blog/introducing-ludo-ai-api-mcp-integration
**Status:** API and MCP in beta

**Capabilities:**
- Image generation (sprites, icons, UI assets, textures, backgrounds)
- Sprite animation (static image to engine-ready spritesheet)
- Video generation (cinematics, trailers)
- 3D model generation
- Audio generation (sound effects, music tracks, voices)
- Game idea generation (Idea Pathfinder, Top Charts Blender)
- Playable web game prototyping

**MCP Integration:** Connect to Claude Desktop, VS Code, Cursor, Claude Code for natural language asset requests.

#### 3.3.6 Game Asset Generator MCP

**Reference:** https://playbooks.com/mcp/mubarak-alketbi-game-asset-generator

**Capabilities:** Create 2D and 3D game assets using AI models from Hugging Face Spaces. Generate pixel art, sprites, and 3D models from text prompts.

### 3.4 GDScript Intelligence Tools

#### 3.4.1 claude-code-gdscript-lsp

**Repo:** https://github.com/Sods2/claude-code-gdscript-lsp (2 stars, TypeScript)

**What It Does:** Claude Code plugin providing GDScript code intelligence via Godot's built-in LSP server. Provides:
- Real-time diagnostics
- Hover info
- Go-to-definition
- Completions
- Symbol search

**Architecture:** Lightweight Node.js bridge that translates between Godot's TCP-based LSP and Claude Code's stdio-based LSP plugin system. Per-client bridge discovers the active project and connects to a shared Godot backend.

#### 3.4.2 claude-code-gdscript

**Repo:** https://github.com/twaananen/claude-code-gdscript (1 star, JavaScript)

**What It Does:** GDScript language support for Claude Code via Godot's built-in LSP. Provides diagnostics, go-to-definition, hover, symbols, and completions for `.gd` files.

---

## 4. Agent Team Architecture for Game Dev

### 4.1 The 5-Agent Studio (Practical, Tested)

From the Yurukusa dev.to report and general Claude Code Agent Teams architecture:

**Agent 1: Game Designer**
- **Role:** Design game mechanics, levels, systems, balance.
- **Tools:** File editing (design docs), web search (reference), CLAUDE.md access.
- **Prompt Template:**
  ```
  You are a game designer. Your job is to define mechanics, create
  level layouts, specify enemy behaviors, and design player progression
  systems. Output design documents as markdown files in docs/design/.
  Always include: mechanic name, player interaction, feedback loop,
  edge cases, and balance considerations.
  ```
- **Model:** Opus (design requires deep reasoning).
- **Output:** `docs/design/*.md` files.

**Agent 2: Artist**
- **Tools:** PixelLab MCP (2D sprites), Meshy API (3D models), Blender MCP (3D scenes), file organization.
- **Prompt Template:**
  ```
  You are a game artist. Generate sprites, tilesets, and animations
  using PixelLab MCP. Follow the art style guide in CLAUDE.md.
  Save all assets to assets/ with the naming convention:
  [category]_[name]_[variant].png (e.g., enemy_slime_idle.png).
  Generate spritesheets for animations.
  ```
- **Model:** Sonnet (asset generation is tool-mediated, not reasoning-heavy).
- **Output:** `assets/sprites/`, `assets/models/`, `assets/tilesets/`.

**Agent 3: Programmer**
- **Tools:** Godot MCP (scene editing, script execution), file editing, GDScript LSP.
- **Prompt Template:**
  ```
  You are a game programmer specializing in Godot 4.x GDScript.
  Read design docs from docs/design/ and implement the specified
  mechanics. Follow GDScript conventions in CLAUDE.md. All scripts
  go in scripts/. All scenes go in scenes/. Use signals for
  inter-component communication. Write type-safe code with full
  type hints.
  ```
- **Model:** Sonnet (code generation with Godot MCP).
- **Output:** `scripts/*.gd`, `scenes/*.tscn`.

**Agent 4: Tester**
- **Tools:** Screenshot MCP (capture game state), Godot MCP (run game, read debug output), file editing.
- **Prompt Template:**
  ```
  You are a QA tester. Run the game using Godot MCP, capture
  screenshots, and verify that:
  1. The game launches without errors
  2. Player controls work as specified in design docs
  3. Enemy behaviors match specifications
  4. No visual glitches or z-fighting
  5. Performance is acceptable (no frame drops)
  Report bugs as GitHub issues or markdown files in docs/bugs/.
  ```
- **Model:** Sonnet or Haiku (testing is straightforward).
- **Output:** `docs/bugs/*.md`, GitHub issues.

**Agent 5: Producer**
- **Tools:** Task tracking (file-based), scope management, SendMessage to coordinate other agents.
- **Prompt Template:**
  ```
  You are the producer. Your job is to:
  1. Break the game design into sprint tasks
  2. Assign tasks to designer, artist, programmer, tester
  3. Track progress in docs/sprints/current-sprint.md
  4. Flag scope creep and suggest cuts
  5. Coordinate agent handoffs (designer -> programmer -> tester)
  Never let the project exceed the defined scope in CLAUDE.md.
  ```
- **Model:** Opus (coordination requires deep reasoning).
- **Output:** `docs/sprints/*.md`, coordination messages.

### 4.2 Donchitos 48-Agent Framework (Analysis)

**Repo:** https://github.com/Donchitos/Claude-Code-Game-Studios
**Stats:** 1,159 stars | Shell | Created 2026-02-12 | Active

**Architecture:**

The 48 agents are organized in a 3-tier studio hierarchy:

**Tier 1: Directors (use Opus)**
- Creative Director
- Technical Director
- Art Director
- Audio Director
- Narrative Director

**Tier 2: Department Leads (use Sonnet)**
- Lead Programmer
- Game Designer
- Producer
- QA Lead

**Tier 3: Specialists (use Sonnet/Haiku)**
- Gameplay Programmer
- Engine Programmer
- AI Programmer
- Network Programmer
- UI Programmer
- Tools Programmer
- Level Designer
- Systems Designer
- Economy Designer
- World Builder
- Sound Designer
- Technical Artist
- UX Designer
- Writer
- Community Manager
- DevOps Engineer
- Performance Analyst
- Security Engineer
- Release Manager
- Live Ops Designer
- Localization Lead
- Analytics Engineer
- Accessibility Specialist
- Prototyper

**Engine Specialists:**
- Godot Specialist, GDScript Specialist, GDExtension Specialist, Shader Specialist
- Unity Specialist, DOTS Specialist, UI Specialist, Addressables Specialist, Shader Specialist
- Unreal Specialist, Blueprint Specialist, GAS Specialist, UMG Specialist, Replication Specialist

**36 Skills (slash commands):**
`/start`, `/brainstorm`, `/prototype`, `/sprint-plan`, `/code-review`, `/design-review`, `/balance-check`, `/scope-check`, `/gate-check`, `/asset-audit`, `/perf-profile`, `/playtest-report`, `/bug-report`, `/tech-debt`, `/hotfix`, `/patch-notes`, `/changelog`, `/launch-checklist`, `/release-checklist`, `/retrospective`, `/milestone-review`, `/estimate`, `/onboard`, `/localize`, `/reverse-document`, `/map-systems`, `/architecture-decision`, `/design-system`, `/project-stage-detect`, `/setup-engine`, `/team-audio`, `/team-combat`, `/team-level`, `/team-narrative`, `/team-polish`, `/team-release`, `/team-ui`

**8 Hooks:**
- `session-start.sh`, `session-stop.sh` -- session lifecycle
- `validate-commit.sh`, `validate-push.sh` -- code quality gates
- `validate-assets.sh` -- asset validation on merge
- `detect-gaps.sh` -- detect missing documentation
- `log-agent.sh` -- agent activity logging
- `pre-compact.sh` -- context window management

**11 Path-Scoped Rules:**
`ai-code.md`, `data-files.md`, `design-docs.md`, `engine-code.md`, `gameplay-code.md`, `narrative.md` -- each applies only to files matching specific paths.

**29 Document Templates:**
Architecture decision records, art bibles, changelogs, concept docs, design docs, economy models, faction designs, game concepts, game design documents, game pillars, incident response, level design docs, milestone definitions, narrative character sheets, pitch documents, post-mortems, project stage reports, release checklists, release notes, risk register entries, sound bibles, sprint plans, systems indexes, technical design documents, test plans.

**3 Collaborative Protocols:**
- `design-agent-protocol.md` -- how design agents coordinate
- `implementation-agent-protocol.md` -- how programmers coordinate
- `leadership-agent-protocol.md` -- how directors coordinate

**Which Agents Are Useful vs Overkill:**

| Category | Useful for Solo Dev | Overkill for Solo Dev |
|---|---|---|
| Creative Director | YES -- guards vision coherence | -- |
| Game Designer | YES -- keeps mechanics consistent | -- |
| Producer | YES -- scope management is critical | -- |
| Lead Programmer | YES -- architecture decisions | -- |
| QA Lead/Tester | YES -- catches bugs before you see them | -- |
| Technical Artist | Maybe -- if doing shaders | -- |
| Economy Designer | -- | YES unless your game has economy |
| Localization Lead | -- | YES for early development |
| Community Manager | -- | YES for pre-launch |
| Analytics Engineer | -- | YES for solo/early stage |
| Live Ops Designer | -- | YES unless live service game |
| Network Programmer | -- | YES unless multiplayer |
| 5 Unity Specialists | -- | YES unless using Unity |
| 4 Unreal Specialists | -- | YES unless using Unreal |

**How to Adapt for Solo Dev:**
1. Clone the repo as your game project template.
2. Delete agents you don't need (engine specialists for engines you're not using, department roles for areas you don't have).
3. Keep: Creative Director, Game Designer, Producer, Lead Programmer, QA Lead, and your engine's specialists.
4. This gives you ~8-10 agents instead of 48 -- much more manageable.

**Engine Reference Documentation:**
The repo includes engine-specific documentation:
- `docs/engine-reference/godot/` -- version, breaking changes, best practices, deprecated APIs, module-specific guides (animation, audio, input, navigation, networking, physics, rendering, UI)
- `docs/engine-reference/unity/` -- same structure + plugin guides (Addressables, Cinemachine, DOTS/Entities)
- `docs/engine-reference/unreal/` -- same structure + plugin guides (CommonUI, GAS, Camera System, PCG)

### 4.3 Practical Coordination for Game Dev

#### Worktree Isolation for Parallel Game Dev

Multiple agents working on the same game project need isolation to prevent conflicts:

```bash
# Create worktrees for parallel agent work
git worktree add .worktrees/feature-combat feature/combat-system
git worktree add .worktrees/feature-ui feature/ui-overhaul
git worktree add .worktrees/feature-audio feature/audio-system

# Each agent works in its own worktree
# Agent 1: cd .worktrees/feature-combat && claude
# Agent 2: cd .worktrees/feature-ui && claude
# Agent 3: cd .worktrees/feature-audio && claude

# Merge via PRs when ready
```

#### Preventing Merge Conflicts on Scene Files

Godot `.tscn` and Unity `.unity` scene files are text-based but complex. Merge conflicts in scene files are extremely difficult to resolve.

**Strategies:**
1. **One agent per scene at a time.** Never have two agents editing the same scene file.
2. **Scene decomposition.** Break large scenes into sub-scenes/prefabs. Each agent owns different sub-scenes.
3. **Script-based scene construction.** Instead of editing `.tscn` directly, write GDScript that constructs scenes programmatically. This makes changes merge-friendly.
4. **Lock files.** Use a simple lock file mechanism:
   ```
   # Agent claims a scene:
   echo "agent-combat $(date)" > .locks/main_level.tscn.lock

   # Other agents check before editing:
   if [ -f .locks/main_level.tscn.lock ]; then
     echo "Scene locked by $(cat .locks/main_level.tscn.lock)"
   fi
   ```

#### Asset File Locking

Binary assets (PNG, WAV, OGG) cannot be merged. Use Git LFS + explicit locking:

```bash
# Setup Git LFS for assets
git lfs install
git lfs track "*.png" "*.wav" "*.ogg" "*.ttf" "*.tres"

# Lock an asset before editing
git lfs lock assets/sprites/player_idle.png

# Unlock when done
git lfs unlock assets/sprites/player_idle.png
```

#### Communication Between Agents

**Method 1: SendMessage (Claude Code Agent Teams)**
Agents can send messages directly to each other via the SendMessage tool. Best for real-time coordination.

**Method 2: Shared Files (File-Based Communication)**
```
docs/agent-comms/
  designer-to-programmer.md    # Design specs ready for implementation
  programmer-to-tester.md      # Features ready for testing
  tester-to-programmer.md      # Bug reports
  producer-to-all.md           # Sprint updates, priority changes
```

**Method 3: Task Queue (JSON-Based)**
```json
// tasks/queue.json
{
  "tasks": [
    {
      "id": "task-001",
      "title": "Implement player jump",
      "status": "assigned",
      "assignee": "programmer",
      "depends_on": ["task-000"],
      "design_doc": "docs/design/movement.md"
    }
  ]
}
```

---

## 5. Claude Code Game Dev Workflow (Step by Step)

### 5.1 Starting a New Game

#### Step 1: Project Setup

```bash
# Option A: Start from Donchitos template
git clone https://github.com/Donchitos/Claude-Code-Game-Studios.git my-game
cd my-game

# Option B: Start from scratch with claude-init
mkdir my-game && cd my-game
git init
claude  # Then ask Claude to set up the project structure
```

#### Step 2: Configure CLAUDE.md

Create or edit `CLAUDE.md` with your game-specific context (see Section 6 for full template).

#### Step 3: MCP Server Installation

```bash
# For Godot projects -- install Coding-Solo godot-mcp
npx @anthropic/claude-code mcp add godot-mcp -- npx -y @anthropic/godot-mcp

# For pixel art -- install PixelLab MCP
# Add to claude.json:
# "pixellab": { "url": "https://api.pixellab.ai/mcp", "transport": "http", "headers": { "Authorization": "Bearer YOUR_KEY" } }

# For 3D assets -- install Blender MCP
# Download addon.py from https://github.com/ahujasid/blender-mcp
# Install in Blender > Edit > Preferences > Add-ons

# For GDScript intelligence -- install LSP plugin
# claude plugins marketplace add Sods2/claude-code-gdscript-lsp
# claude plugins install claude-code-gdscript-lsp

# For documentation -- install Context7
# ctx7 setup --mcp --claude
```

#### Step 4: Engine Setup

```bash
# Download Godot 4.x
# On Linux:
wget https://github.com/godotengine/godot/releases/download/4.4-stable/Godot_v4.4-stable_linux.x86_64.zip
unzip Godot_v4.4-stable_linux.x86_64.zip
sudo mv Godot_v4.4-stable_linux.x86_64 /usr/local/bin/godot4

# Create Godot project
mkdir -p my-game/project
cd my-game/project
godot4 --headless --quit  # Creates project.godot
```

#### Step 5: First Scene Creation

```
# In Claude Code:
"Create a main scene with a blue background, a player character
(CharacterBody2D with a placeholder ColorRect sprite), and basic
WASD movement. Follow the GDScript conventions in CLAUDE.md."
```

### 5.2 Daily Development Loop

1. **Open Claude Code in project directory.**
   ```bash
   cd ~/my-game && claude
   ```

2. **Review yesterday's work.**
   ```
   "Read docs/sprints/current-sprint.md and tell me what's next."
   ```

3. **Describe what you want to build.**
   ```
   "Implement the enemy spawning system from docs/design/enemies.md.
   Create an EnemySpawner node that spawns enemies at random positions
   along the screen edges every 3 seconds, increasing frequency as
   the player's score increases."
   ```

4. **Claude generates GDScript + scene changes.**
   Claude writes scripts, creates/modifies `.tscn` files (via Godot MCP), and explains what it did.

5. **Test in Godot editor.**
   ```bash
   # If using Godot MCP:
   "Run the project and show me the debug output."

   # If testing manually:
   godot4 --path project/
   ```

6. **Iterate.**
   ```
   "The enemies are spawning too close together. Add a minimum
   distance check between spawn positions. Also, the spawn rate
   increase feels too aggressive -- make it logarithmic instead
   of linear."
   ```

7. **Commit progress.**
   ```
   "Commit the enemy spawning system with a descriptive message."
   ```

### 5.3 Asset Creation Loop

#### 2D Pixel Art (PixelLab MCP)

1. **Define visual style in CLAUDE.md:**
   ```markdown
   ## Art Style
   - Resolution: 16x16 base sprites, 2x upscale for display
   - Palette: Endesga 32 (https://lospec.com/palette-list/endesga-32)
   - Characters: 16x16 with 4-frame walk cycle, 3-frame attack
   - Tiles: 16x16, auto-tile compatible (3x3 minimal)
   - UI: Clean pixel font, minimal chrome
   ```

2. **Generate assets:**
   ```
   "Use PixelLab to generate a player character sprite: a knight in
   blue armor, 16x16 resolution, Endesga 32 palette. Generate idle
   (4 frames) and walk (4 frames) animations. Save to
   assets/sprites/player/"
   ```

3. **Import and configure in engine:**
   ```
   "Import the player sprites into Godot. Set up an AnimatedSprite2D
   with idle and walk animations. Configure the walk animation to
   play at 8 FPS."
   ```

#### 3D Assets (Meshy API or Blender MCP)

1. **Generate 3D model:**
   ```
   "Use Meshy to generate a 3D treasure chest model from this
   description: wooden pirate chest with gold trim, low-poly style,
   suitable for a fantasy game. Export as GLTF."
   ```

2. **Refine in Blender (via Blender MCP):**
   ```
   "Open the treasure chest model in Blender. Reduce polycount to
   under 500 triangles. Add a simple open/close animation.
   Export as GLTF to assets/models/treasure_chest.glb"
   ```

3. **Import into engine:**
   ```
   "Import the treasure chest model into Godot. Create a scene with
   the mesh, a collision shape, and an interaction area."
   ```

### 5.4 Testing Loop

1. **Manual playtest.** Play the game in the Godot editor. Note issues mentally or in a scratchpad.

2. **Screenshot-based review (with GDAI or Godot MCP Pro):**
   ```
   "Run the game, take a screenshot after 10 seconds of gameplay,
   and analyze the visual output. Check for: overlapping sprites,
   incorrect z-ordering, missing textures, UI alignment issues."
   ```

3. **Bug reports -> Claude fixes:**
   ```
   "Bug: enemies sometimes spawn inside walls. The spawn system
   doesn't check for collision with tilemap. Fix the spawner to
   raycast from spawn position and reject positions that collide
   with the environment layer."
   ```

4. **Automated state verification (with Godot MCP Pro input simulation):**
   ```
   "Simulate pressing W for 2 seconds, then Space to jump. Verify
   the player's Y position decreases (goes up) after the jump
   input. Report the player's position before and after."
   ```

---

## 6. CLAUDE.md Template for Game Projects

```markdown
# [Game Name]

## Project Overview
- **Genre:** [e.g., 2D action platformer]
- **Engine:** Godot 4.4 (GDScript only)
- **Target Platform:** Desktop (Windows/Linux/macOS)
- **Target Resolution:** 1920x1080 (16:9)
- **Pixel Scale:** 16x16 base, 4x upscale
- **Development Stage:** [Prototype | Alpha | Beta | Release]

## Game Pillars
1. [Core pillar 1 -- e.g., "Fast, responsive combat"]
2. [Core pillar 2 -- e.g., "Exploration-driven progression"]
3. [Core pillar 3 -- e.g., "Handcrafted pixel art aesthetic"]

## Art Style Guide
- **Palette:** [e.g., Endesga 32]
- **Sprite Resolution:** 16x16 characters, 16x16 tiles
- **Animation Standard:** 4-frame walk, 3-frame attack, 2-frame idle
- **Asset Naming:** [category]_[name]_[variant].png
  - Example: enemy_slime_idle.png, tile_grass_center.png
- **Spritesheet Format:** Horizontal strip, frame size in filename
  - Example: player_walk_16x16_4frames.png

## Scene Structure
res://
  project.godot
  scenes/
    main.tscn              # Entry point scene
    levels/                # Level scenes
    ui/                    # UI scenes (menus, HUD)
    entities/              # Player, enemy, NPC scenes
  scripts/
    autoloads/             # Singleton scripts (GameManager, etc.)
    entities/              # Entity scripts
    systems/               # Game systems (spawning, scoring, etc.)
    ui/                    # UI scripts
    resources/             # Custom Resource scripts
  assets/
    sprites/               # .png files
    audio/
      sfx/                 # Sound effects (.wav)
      music/               # Music tracks (.ogg)
    fonts/                 # .ttf files
    shaders/               # .gdshader files
  resources/               # .tres files

## GDScript Conventions
- ALL variables must have type hints: `var speed: float = 200.0`
- Use @export for inspector-exposed variables
- Use @onready for node references: `@onready var sprite: Sprite2D = $Sprite2D`
- Signal names: past tense (`health_changed`, `enemy_died`, `level_completed`)
- Function names: snake_case, verb-first (`take_damage()`, `spawn_enemy()`)
- Constants: SCREAMING_SNAKE_CASE: `const MAX_HEALTH: int = 100`
- Prefer signals over direct node references for decoupling
- State machines: enum + match statement, not string comparisons
- Preload resources at top of script, not in functions

## Common Mistakes to AVOID
- Do NOT use Python syntax: len(), True/False, None, import, def, self.x
- Do NOT use Godot 3.x APIs: KinematicBody2D, instance(), yield()
- Do NOT use connect() with strings: use signal_name.connect(callable)
- Do NOT access @onready vars in _init(): use _ready()
- Do NOT use relative paths: always use res:// paths
- Do NOT write list comprehensions: GDScript doesn't support them

## Build & Run Commands
```bash
# Run project
godot4 --path project/

# Run headless (for CI/testing)
godot4 --path project/ --headless

# Export to Linux
godot4 --path project/ --export-release "Linux" builds/linux/game.x86_64

# Export to Windows
godot4 --path project/ --export-release "Windows Desktop" builds/windows/game.exe
```

## Test Commands
```bash
# Run GUT tests (if using Godot Unit Testing)
godot4 --path project/ --headless -s addons/gut/gut_cmdln.gd

# Run specific test
godot4 --path project/ --headless -s addons/gut/gut_cmdln.gd -gtest=test_player.gd
```

## MCP Servers Available
- godot-mcp: Launch editor, run project, read/write scripts
- pixellab: Generate pixel art sprites and animations
- context7: Fetch Godot documentation on demand

## Current Sprint
See docs/sprints/current-sprint.md

## Known Issues
- [List any known bugs or limitations]
- [List any engine quirks relevant to this project]
```

---

## 7. Claude Code vs Alternatives for Game Dev

### 7.1 Claude Code

**Strengths:**
- Agent teams for parallel work (designer, programmer, tester simultaneously).
- MCP servers for deep engine integration (Godot MCP, Unity MCP, Blender MCP, PixelLab).
- Multi-file reasoning across entire project structure.
- Skills and hooks for game-dev-specific workflows.
- Full 200K token context window (reliable, not truncated).
- CLI-native -- works on any machine including remote/headless servers.
- Custom slash commands for repeatable workflows.
- CLAUDE.md for persistent project context.

**Weaknesses:**
- No visual preview of the game during development (workaround: screenshot MCP).
- GDScript quality varies (workaround: context7 for docs, GDScript LSP plugin).
- No live game view -- can't watch the game run in real time (workaround: Godot MCP debug tools).
- CLI-only interface requires comfort with terminal workflows.
- Higher cost ($100-200/month for Max) compared to alternatives.
- Non-deterministic output -- same prompt produces different results each time.
- Asset consistency across sessions requires style guide discipline.

**Best For:** Full game development pipeline. Architecture design. Multi-file refactoring. Agent teams. Complex systems (multiplayer, AI, physics). Projects using Godot, Unity, or Blender.

### 7.2 Cursor

**Strengths:**
- Inline editing with visual diffs.
- Real-time autocomplete while typing code.
- File context management with visual interface.
- Lower cost ($20/month).
- Familiar VS Code interface.
- Good for line-by-line GDScript editing.

**Weaknesses:**
- No agent teams (cannot run parallel agents).
- No MCP server support for engine integration.
- Context window advertised as 200K but users report 70K-120K usable after internal truncation.
- Uses 5.5x more tokens than Claude Code for equivalent tasks.
- ~30% higher code rework rate compared to Claude Code.
- No persistent project context equivalent to CLAUDE.md.

**Best For:** Single-file editing in game code. Quick fixes and small changes. Developers who prefer visual IDE interface. Real-time code completion while typing GDScript.

### 7.3 GitHub Copilot

**Strengths:**
- Line-by-line autocomplete directly in editors.
- GDScript support via GDScript LSP integration in VS Code.
- Low cost ($10-19/month).
- Minimal setup, just works.

**Weaknesses:**
- No multi-file reasoning.
- No MCP server support.
- No agent capabilities.
- Cannot generate entire game systems from descriptions.
- Limited to line-by-line suggestions.

**Best For:** Line-by-line code completion in the editor. Quick syntax help for GDScript. Developers already in VS Code with GDScript extension.

### 7.4 Replit Agent

**Strengths:**
- Instant preview for web games (built-in browser).
- No local setup required.
- Good for Phaser/web games.

**Weaknesses:**
- No native game engine support (no Godot, Unity, Unreal).
- Limited to web technologies (JavaScript, TypeScript).
- No MCP servers.
- Cannot build desktop/mobile games.

**Best For:** Phaser/web games only. Quick prototypes. Game jams where web deployment is the goal.

### 7.5 Comparison Matrix

| Feature | Claude Code | Cursor | Copilot | Replit Agent |
|---|---|---|---|---|
| Agent Teams | YES | NO | NO | NO |
| MCP Servers | YES (30+) | NO | NO | NO |
| Multi-file Reasoning | EXCELLENT | GOOD | POOR | GOOD |
| GDScript Quality | GOOD* | GOOD | FAIR | N/A |
| Godot Integration | DEEP (MCP) | NONE | NONE | NONE |
| Unity Integration | DEEP (MCP) | NONE | NONE | NONE |
| Visual Preview | NO** | YES (diffs) | NO | YES (browser) |
| Context Window | 200K (real) | ~100K (real) | ~8K | Unknown |
| Cost/month | $100-200 | $20 | $10-19 | $25 |
| Pixel Art Generation | YES (MCP) | NO | NO | NO |
| 3D Asset Generation | YES (MCP) | NO | NO | NO |
| Custom Workflows | YES (skills) | Limited | NO | NO |

*With proper CLAUDE.md context and optional GDScript LSP plugin
**Workaround via screenshot MCP servers

### 7.6 Recommended Approach

**Use Claude Code as primary tool for:**
- Architecture design and system implementation
- Multi-file feature development
- Agent team orchestration
- MCP-based engine interaction
- Asset generation pipeline

**Use Cursor as complement for:**
- Quick single-file edits
- Real-time autocomplete while typing
- Visual diff review of changes

**Use Copilot as complement for:**
- In-editor autocomplete
- Quick syntax suggestions

Most productive setup: Claude Code (primary) + Cursor (quick edits) = best of both worlds.

---

## 8. Limitations and Workarounds

### 8.1 Claude Can't See the Game Running

**Problem:** Claude has no way to observe the game's visual output in real time.

**Workarounds:**
1. **Screenshot MCP** -- GDAI MCP and Godot MCP Pro can capture screenshots from the running game and show them to Claude. Claude can then analyze visual issues.
2. **Debug output** -- Godot MCP captures stdout/stderr from the running game. Add `print()` statements for state verification.
3. **Godogen's Visual QA** -- Uses Gemini Flash to analyze runtime screenshots, catching z-fighting, missing textures, and broken physics autonomously.
4. **Manual description** -- Describe what you see to Claude: "The player sprite appears behind the background tiles" -> Claude can diagnose z-index issues.

### 8.2 GDScript Knowledge Cutoff

**Problem:** Claude's training data has limited GDScript coverage (~850 classes, less popular than Python/JS/C#).

**Workarounds:**
1. **Context7 MCP** -- Fetches official Godot documentation on demand. Install via `ctx7 setup --mcp --claude`. Claude can look up any Godot class, method, or signal.
2. **GDScript LSP plugin** -- `claude-code-gdscript-lsp` provides real-time diagnostics, completions, and hover info from Godot's built-in language server.
3. **Godogen's approach** -- Hand-written language spec + full API docs converted from Godot XML source + quirks database for engine behaviors. Lazy-loaded to avoid context window bloat.
4. **Reference files** -- Keep a `docs/gdscript-reference.md` with common patterns. Claude reads this at the start of each session.
5. **CLAUDE.md conventions** -- Explicitly list GDScript rules and anti-patterns (see Section 6 template).

### 8.3 Scene Files Are Complex

**Problem:** `.tscn` files (Godot) and `.unity` files are text-based but have complex internal formats with UIDs, resource references, and node hierarchies that are easy to corrupt.

**Workarounds:**
1. **Godot MCP** -- Handles scene creation and modification through the engine's API, which validates changes.
2. **Script-based scene construction** -- Write GDScript that creates scenes programmatically:
   ```gdscript
   # build_level.gd -- creates level via code, not .tscn editing
   func build_level(level_data: Dictionary) -> Node2D:
       var root := Node2D.new()
       for tile_data in level_data.tiles:
           var tile := preload("res://scenes/tile.tscn").instantiate()
           tile.position = tile_data.position
           root.add_child(tile)
       return root
   ```
3. **Sub-scene decomposition** -- Break large scenes into small sub-scenes. Each sub-scene is owned by one agent. Main scene just instances sub-scenes.

### 8.4 No Real-Time Interaction with Engine

**Problem:** Claude cannot interact with the game in real time (press keys, see results, adjust).

**Workarounds:**
1. **Godot MCP Pro input simulation** -- Simulates keyboard and mouse input in the running game. Claude can "play" the game programmatically.
2. **GDAI MCP** -- Can press keyboard keys and input actions in the running game.
3. **Automated testing scripts** -- Write GDScript tests that simulate player input:
   ```gdscript
   func test_player_jump():
       Input.action_press("jump")
       await get_tree().process_frame
       Input.action_release("jump")
       await get_tree().create_timer(0.5).timeout
       assert(player.velocity.y < 0, "Player should be moving upward")
   ```

### 8.5 Asset Consistency Across Sessions

**Problem:** Each Claude Code session starts fresh. AI-generated art may look different across sessions.

**Workarounds:**
1. **Art style guide in CLAUDE.md** -- Specify palette, resolution, style descriptors. Claude (and PixelLab) will reference this each session.
2. **Reference sprites** -- Keep "gold standard" sprites that define the look. Point Claude to them: "Match the style of assets/sprites/reference/player.png".
3. **PixelLab style locking** -- PixelLab can maintain consistency when given reference images. Upload your first generated sprite as a style reference for all subsequent generations.
4. **Asset review gate** -- Add a hook that requires human approval before new assets are committed.

### 8.6 Context Window Management

**Problem:** Game projects can be large. 850+ Godot classes overwhelm the context window.

**Workarounds:**
1. **Lazy loading** -- Godogen's approach: only load API docs for classes actually being used in the current task.
2. **Focused context** -- Don't read the entire project. Tell Claude which files are relevant: "Read scripts/player.gd and scripts/enemy.gd -- we're working on combat."
3. **Sub-agents for exploration** -- Use sub-agents to search the codebase, summarize findings, and return only relevant information.
4. **CLAUDE.md hierarchy** -- Put general project info in root CLAUDE.md, put system-specific context in nested CLAUDE.md files (e.g., `scripts/combat/CLAUDE.md`).
5. **Session hygiene** -- Use `/clear` after major topic shifts. Don't let one session handle everything.

### 8.7 Multiplayer Complexity

**Problem:** Claude can generate multiplayer code, but testing requires multiple clients.

**Workarounds:**
1. **SpacetimeDB pattern** -- Use a real-time database that handles sync automatically. Claude generates client code only.
2. **Local testing scripts** -- Write scripts that launch multiple game instances for local multiplayer testing.
3. **Mock networking** -- Build with a networking abstraction that can be swapped between real network and local simulation.

### 8.8 Performance Optimization

**Problem:** Claude may generate code that works but isn't optimized for game performance (60 FPS target).

**Workarounds:**
1. **Performance rules in CLAUDE.md:**
   ```markdown
   ## Performance Rules
   - Never allocate in _process() or _physics_process()
   - Use object pooling for frequently spawned/despawned objects
   - Cache node references with @onready, never use get_node() in loops
   - Use Area2D for detection, not distance calculations every frame
   - Limit raycasts per frame
   ```
2. **Godot MCP Pro profiling** -- Use runtime analysis tools to identify bottlenecks.
3. **Explicit prompting:** "Optimize this for 60 FPS on mid-range hardware. No allocations in _process()."

---

## 9. Key Repositories Reference Table

| Repository | Stars | Purpose | URL |
|---|---|---|---|
| **CoplayDev/unity-mcp** | 7,364 | Unity MCP server | https://github.com/CoplayDev/unity-mcp |
| **ahujasid/blender-mcp** | 17,915 | Blender 3D MCP | https://github.com/ahujasid/blender-mcp |
| **Coding-Solo/godot-mcp** | 2,518 | Godot MCP (most popular) | https://github.com/Coding-Solo/godot-mcp |
| **htdt/godogen** | 1,654 | Godot game generation pipeline | https://github.com/htdt/godogen |
| **Donchitos/Claude-Code-Game-Studios** | 1,159 | 48-agent game studio framework | https://github.com/Donchitos/Claude-Code-Game-Studios |
| **VoltAgent/awesome-claude-code-subagents** | 14,674 | 100+ subagents inc. game dev | https://github.com/VoltAgent/awesome-claude-code-subagents |
| **ee0pdt/Godot-MCP** | 503 | Godot MCP (WebSocket) | https://github.com/ee0pdt/Godot-MCP |
| **willibrandon/pixel-plugin** | 94 | Aseprite pixel art plugin | https://github.com/willibrandon/pixel-plugin |
| **bradypp/godot-mcp** | 68 | Godot MCP (TypeScript) | https://github.com/bradypp/godot-mcp |
| **Dokujaa/Godot-MCP** | 42 | Godot MCP (Python) | https://github.com/Dokujaa/Godot-MCP |
| **willibrandon/pixel-mcp** | 35 | Aseprite MCP server (Go) | https://github.com/willibrandon/pixel-mcp |
| **youichi-uda/godot-mcp-pro** | 25 | Godot MCP Pro (162 tools, $5) | https://github.com/youichi-uda/godot-mcp-pro |
| **pasie15/meshy-ai-mcp-server** | 21 | Meshy 3D generation MCP | https://github.com/pasie15/meshy-ai-mcp-server |
| **pixellab-code/pixellab-mcp** | 18 | PixelLab pixel art MCP | https://github.com/pixellab-code/pixellab-mcp |
| **alexmeckes/godot-claude-skills** | 4 | Godot skills plugin | https://github.com/alexmeckes/godot-claude-skills |
| **HermeticOrmus/claude-code-game-development** | 2 | Game dev patterns/learning | https://github.com/HermeticOrmus/claude-code-game-development |
| **Sods2/claude-code-gdscript-lsp** | 2 | GDScript LSP plugin | https://github.com/Sods2/claude-code-gdscript-lsp |
| **twaananen/claude-code-gdscript** | 1 | GDScript language support | https://github.com/twaananen/claude-code-gdscript |
| **hiddenpeopleclub/claude-code-plugins** | 0 | C++ game dev plugins | https://github.com/hiddenpeopleclub/claude-code-plugins |

**External Services:**
| Service | Type | URL |
|---|---|---|
| PixelLab | Pixel art generation | https://www.pixellab.ai/ |
| Meshy | 3D model generation | https://www.meshy.ai/ |
| Ludo.ai | Game design + assets | https://ludo.ai/ |
| GDAI MCP | Godot MCP (commercial) | https://gdaimcp.com/ |
| BuildWithClaude | Plugin marketplace | https://buildwithclaude.com/ |
| MCPMarket | Skills marketplace | https://mcpmarket.com/ |
| Context7 | Documentation MCP | https://context7.com/ |

---

## 10. Findings, Implications, Recommendations

### Findings

1. **Claude Code for game dev is viable and maturing rapidly.** Multiple developers have shipped games using it. The ecosystem of MCP servers, plugins, and frameworks has exploded in early 2026 (Donchitos: 1,159 stars in 5 weeks, Godogen: 1,654 stars in 6 weeks).

2. **Web games are the sweet spot.** JavaScript/Canvas games produce the most reliable results because of Claude's deep JS training data and instant browser testing. Godot/GDScript is second-best with proper tooling. Unity/C# is well-supported but requires the MCP server.

3. **The critical bottleneck is visual feedback.** Claude cannot see the game. Every successful workflow includes some mechanism for visual verification: screenshots (GDAI, Godot MCP Pro), Gemini vision (Godogen), or human-in-the-loop testing.

4. **GDScript generation quality is "good enough" with guardrails.** Python idiom hallucination and Godot 3.x/4.x confusion are the main failure modes, but both are catchable with CLAUDE.md rules, GDScript LSP plugins, and the Godot editor itself.

5. **Full AI code generation creates a maintenance trap.** DataDeer's RTS experiment proves that 100% AI-written code leads to loss of code ownership. The human must understand the code well enough to debug independently.

6. **Agent teams work for game dev but require careful scope.** The 5-agent studio (designer, artist, programmer, tester, producer) is practical. The 48-agent framework is comprehensive but overkill for solo devs -- trim to 8-10 agents.

7. **Non-determinism is a fundamental challenge.** The same prompt produces different games each time (Tabula Mag's 10x Minesweeper experiment). This means you must iterate, not trust the first output.

8. **Cost is manageable.** $2-20 for a simple game. Monthly Claude Code subscription covers game jam-scale projects easily. The 6x speedup reported (3 months to 2 weeks) justifies the cost for indie developers.

9. **The Godogen pipeline (4 rewrites) reveals the real engineering challenge.** The hard part isn't making AI write code -- it's teaching AI the domain-specific quirks of game engines. Custom reference docs, quirks databases, and lazy-loaded API documentation are the real innovations.

10. **MCP server maturity varies.** Unity MCP (7,364 stars) and Blender MCP (17,915 stars) are production-ready. Godot MCP servers are functional but less mature. Asset generation MCPs (PixelLab, Meshy) are viable but require API keys and paid subscriptions.

### Implications

1. **For solo indie devs:** Claude Code replaces the need for a small team during prototyping and early development. A solo developer with Claude Code Agent Teams can do the work of 3-5 people for early-stage game development.

2. **For game jams:** Claude Code is ideal. The speed advantage (20 minutes to 4 hours for a complete game) is transformative for 48-hour jams. Web games are the safest bet for jam reliability.

3. **For production games:** Claude Code is a powerful accelerator but not a replacement for game development expertise. Use it for implementation, not architecture decisions you don't understand.

4. **For learning game dev:** Use Claude Code cautiously. Understanding the code is more important than generating it. DataDeer's lesson: learn the fundamentals first, then use AI to accelerate.

### Recommendations

1. **Start with the 5-agent studio model** (Section 4.1). Don't jump to 48 agents.

2. **Always include GDScript rules in CLAUDE.md** (Section 6 template). The anti-pattern list prevents 80% of GDScript errors.

3. **Install Context7 MCP** for on-demand Godot documentation. This is the single highest-impact tool for GDScript quality.

4. **Use Godot MCP (Coding-Solo) as the baseline** for engine integration. Add Godot MCP Pro ($5) if you need advanced features.

5. **Budget $5-20/month for asset generation tools** (PixelLab for 2D, Meshy for 3D) to complement the programming pipeline.

6. **Review every generated script before committing.** Non-determinism means you must verify. Don't blindly trust output.

7. **Keep one agent per scene file.** Scene file merge conflicts are the #1 multi-agent coordination problem.

8. **Use git worktrees for parallel agent work** (Section 4.3). This prevents staging area corruption.

9. **For Godot specifically, consider Godogen** for full project generation from descriptions. It handles the GDScript knowledge gap better than any other tool.

10. **Pair Claude Code with Cursor** for the best overall workflow -- Claude Code for multi-file generation and agent teams, Cursor for quick single-file edits and visual diffs.

---

## Sources

- [Coding Classic Arcade Games with Claude](https://julsimon.medium.com/coding-classic-arcade-games-with-claude-ff755014ccce)
- [Building an RTS in Godot: What if Claude writes ALL code?](https://dev.to/datadeer/part-1-building-an-rts-in-godot-what-if-claude-writes-all-code-49f9)
- [I asked Claude Code to write the same game 10x](https://www.tabulamag.com/p/i-asked-claude-code-to-write-the)
- [How I Built a Multiplayer Game in 30 Minutes](https://spacetimedb.com/blog/building-with-claude-code)
- [Playing with Claude Code to recreate Sensible Soccer](https://noamso.medium.com/playing-with-claude-code-to-recreate-sensible-soccer-d86fe7e51aca)
- [I Ran a 5-Agent Game Studio with Claude Code Teams](https://dev.to/yurukusa/i-ran-a-5-agent-game-studio-with-claude-code-teams-2lpk)
- [Claude Code Has Game Feel](https://www.alephic.com/writing/claude-code-has-game-feel)
- [Godogen's Four Rewrites](https://chyshkala.com/blog/godogen-s-four-rewrites-reveal-the-hidden-cost-of-teaching-ai-to-code-games)
- [Why AI Writes Better Game Code in Godot Than in Unity](https://dev.to/mistyhx/why-ai-writes-better-game-code-in-godot-than-in-unity-10hf)
- [Build a Retro Game with Claude Code in 20 Minutes](https://creatoreconomy.so/p/build-a-retro-game-with-claude-code-in-20-min)
- [We Vibe Coded 10 Classic Arcade Games](https://wotai.co/blog/wotai-games-vibe-coded-arcade-classics)
- [How to vibe-code a game with DeskHog](https://posthog.com/tutorials/deskhog-claude-tutorial)
- [From Starter Pack to Full MMORPG](https://medium.com/@SeloSlav/from-starter-pack-to-full-mmorpg-how-spacetimedb-and-ai-helped-me-ship-my-dream-game-bf8f9da59b89)
- [Claude Code vs Cursor](https://www.builder.io/blog/cursor-vs-claude-code)
- [Best Practices for Claude Code](https://code.claude.com/docs/en/best-practices)
- [Writing a good CLAUDE.md](https://www.humanlayer.dev/blog/writing-a-good-claude-md)
- [PixelLab MCP](https://www.pixellab.ai/mcp)
- [Blender MCP](https://github.com/ahujasid/blender-mcp)
- [Ludo.ai MCP Integration](https://ludo.ai/blog/introducing-ludo-ai-api-mcp-integration)
- [Godot MCP Pro](https://godot-mcp.abyo.net/)
- [GDAI MCP](https://gdaimcp.com/)
- [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios)
- [htdt/godogen](https://github.com/htdt/godogen)
- [Coding-Solo/godot-mcp](https://github.com/Coding-Solo/godot-mcp)
- [CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp)
- [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents)
- [ee0pdt/Godot-MCP](https://github.com/ee0pdt/Godot-MCP)
- [Show HN: Claude Code skills that build complete Godot games](https://news.ycombinator.com/item?id=47400868)
- [BuildWithClaude Game Developer Subagent](https://www.buildwithclaude.com/subagent/game-developer)
- [Context7 CLI Documentation](https://context7.com/docs/clients/cli)
- [hiddenpeopleclub C++ Game Dev Plugins](https://github.com/hiddenpeopleclub/claude-code-plugins)
