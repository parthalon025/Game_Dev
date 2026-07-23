# Claude Code for Game Development: Comprehensive Setup & Ecosystem Research

**Date:** 2026-03-21
**Type:** Deep Research (Task #36)
**Confidence:** HIGH (primary sources verified via GitHub API)
**Sources:** 20 web searches, 30+ GitHub repos inspected via `gh` CLI, 5 article fetches

---

## Table of Contents

1. [GitHub Repos: Claude Code + Game Dev](#github-repos-claude-code--game-dev)
2. [Plugins & Skills](#plugins--skills)
3. [MCP Servers (Installation Ready)](#mcp-servers-installation-ready)
4. [CLAUDE.md Template for Game Projects](#claudemd-template-for-game-projects)
5. [GDScript Generation Quality](#gdscript-generation-quality)
6. [Workflow Examples](#workflow-examples)
7. [Agent Team Designs](#agent-team-designs)
8. [Game Jams with Claude Code](#game-jams-with-claude-code)
9. [Claude Code vs Cursor vs Copilot for Game Dev](#claude-code-vs-cursor-vs-copilot-for-game-dev)
10. [Practical Setup Guide](#practical-setup-guide)

---

## GitHub Repos: Claude Code + Game Dev

### Meta-Frameworks (Engine-Agnostic)

#### Donchitos/Claude-Code-Game-Studios
- **URL:** https://github.com/Donchitos/Claude-Code-Game-Studios
- **Stars:** 1,152
- **Created:** 2026-02-12 | **Updated:** 2026-03-22
- **What:** Turn Claude Code into a full game dev studio. 48 AI agents, 37 workflow skills, 8 hooks, 11 path-scoped rules, 29 document templates. Agents organized into 3 tiers: Directors (Opus), Department Leads (Sonnet), Specialists (Sonnet/Haiku). Includes engine-specific agent sets for Godot 4, Unity, and Unreal Engine 5.
- **Install:**
  ```bash
  git clone https://github.com/Donchitos/Claude-Code-Game-Studios.git my-game
  cd my-game && claude
  # Then run /start
  ```
- **Quality:** HIGH. Most comprehensive game dev framework for Claude Code. Active development, MIT license. Studio hierarchy mirrors real game studios. Has `/brainstorm`, `/sprint-plan`, `/code-review`, `/design-review`, `/balance-check`, team orchestration commands (`/team-combat`, `/team-narrative`, `/team-ui`, `/team-release`).
- **Fit:** Full-stack game project management. Clone as template for new game projects.

#### HermeticOrmus/claude-code-game-development
- **URL:** https://github.com/HermeticOrmus/claude-code-game-development
- **Stars:** 2
- **Created:** 2025-11-16 | **Updated:** 2026-03-09
- **What:** Comprehensive learning resource for game development with Claude Code. 10+ example games, 50k+ words documentation, 100+ tested prompts for game dev tasks. Covers Phaser, Babylon.js, Three.js, PixiJS. Focused on web/JS game development (not native engines).
- **Quality:** LOW (2 stars, educational focus). Good for web game patterns but not for Godot/Unity/Unreal workflows.

#### OpusGameLabs/game-creator
- **URL:** https://github.com/OpusGameLabs/game-creator
- **Stars:** 15
- **What:** Opinionated Claude Plugin to make 2D (Phaser) and 3D (ThreeJS) games.
- **Quality:** MEDIUM. Niche -- web games only.

#### hiddenpeopleclub/claude-code-plugins
- **URL:** https://github.com/hiddenpeopleclub/claude-code-plugins
- **Stars:** 0
- **What:** Claude Code plugins for C++ video game development.
- **Quality:** LOW. Very early, no community adoption.

### Godot-Specific

#### htdt/godogen
- **URL:** https://github.com/htdt/godogen
- **Stars:** 1,652
- **Created:** 2026-02-06 | **Updated:** 2026-03-22
- **What:** Claude Code skills that build complete Godot 4 projects from a game description. Full AI pipeline: designs architecture, generates art (Gemini), writes all code, captures screenshots from running engine, fixes visual issues via Gemini Flash vision QA. Custom-built GDScript reference with lazy-loaded API docs for all 850+ Godot classes.
- **Prerequisites:** Godot 4 on PATH, Claude Code, `GOOGLE_API_KEY` (Gemini), `TRIPO3D_API_KEY` (3D only), Python 3.
- **Install:**
  ```bash
  git clone https://github.com/htdt/godogen.git
  cd godogen
  ./publish.sh ~/my-game        # creates project with skills installed
  cd ~/my-game && claude         # /godogen skill handles everything
  ```
- **Quality:** HIGH. Most starred Godot-specific project. Opus 4.6 delivers best results; Sonnet 4.6 works but needs more guidance. Tested on Ubuntu/Debian. macOS untested (screenshot capture depends on X11/xvfb).
- **Key insight:** LLMs barely know GDScript (~850 classes, Python-like syntax causes hallucinations). Godogen solves this with hand-written language spec + full API docs converted from Godot XML source + quirks database.

#### twaananen/claude-code-gdscript
- **URL:** https://github.com/twaananen/claude-code-gdscript
- **Stars:** 1
- **Created:** 2026-03-04 | **Updated:** 2026-03-16
- **What:** GDScript language support for Claude Code via Godot's built-in LSP server. Provides diagnostics, go-to-definition, hover, symbols, and completions for `.gd` files. Per-project bridge that discovers active project and connects to shared Godot backend.
- **Install:**
  ```bash
  # Add marketplace
  /plugin marketplace add twaananen/claude-code-gdscript
  # Install with scope
  claude plugin install gdscript@claude-code-gdscript --scope project
  ```
- **Quality:** MEDIUM. Solves the real problem of GDScript LSP integration. Very new, low adoption. Requires Godot 4.3+ and `godot` on PATH.

#### Randroids-Dojo/Godot-Claude-Skills
- **URL:** https://github.com/Randroids-Dojo/Godot-Claude-Skills
- **Stars:** 14
- **Created:** 2025-12-03 | **Updated:** 2026-03-08
- **What:** DEPRECATED -- skill now lives in the Randroids-Dojo marketplace. Claude Code skill for Godot including GdUnit4 testing, PlayGodot game automation (like Playwright for games), web/desktop exports, CI/CD pipelines, Vercel deployment.
- **Install (from marketplace):**
  ```bash
  /plugin marketplace add Randroids-Dojo/Godot-Claude-Skills
  /plugin install godot
  ```
- **Quality:** MEDIUM. Good testing integration (GdUnit4 + PlayGodot). PlayGodot requires a custom Godot fork which limits adoption.
- **Notable:** PlayGodot is "like Playwright but for games" -- Python-based game automation framework using Godot's native debugger protocol.

#### Claudot (ryanrinkel.online)
- **URL:** https://claudot.ryanrinkel.online/
- **What:** Godot 4 editor plugin that gives Claude Code a live window into your project. Dockable Claude panel inside Godot. MCP-based: reads/modifies scene tree in real time, creates nodes, sets properties, captures screenshots, runs GUT tests autonomously.
- **Quality:** BETA. Promising integration approach (Claude panel inside Godot itself).

### Unity-Specific

#### CoplayDev/unity-mcp
- **URL:** https://github.com/CoplayDev/unity-mcp
- **Stars:** 7,363
- **Created:** 2025-03-18 | **Updated:** 2026-03-22
- **What:** THE leading Unity MCP bridge. 38+ tools for scene management, scripting, materials, ProBuilder mesh editing, Cinemachine, animation, graphics/post-processing, package management, camera control, UI. Supports Claude Code, Cursor, VS Code Copilot, Windsurf, Gemini CLI. Available on Unity Asset Store and OpenUPM.
- **Quality:** VERY HIGH. Most starred Unity-AI project. Active development (v9.5.4 beta). Used by Coplay (commercial sponsor). Supports Unity 2021.3+.

#### CoderGamester/mcp-unity
- **URL:** https://github.com/CoderGamester/mcp-unity
- **Stars:** 1,437
- **Created:** 2025-03-13 | **Updated:** 2026-03-21
- **What:** MCP for Unity Editor. 30+ tools: scene management, GameObject manipulation, materials, prefabs, batch execution. TypeScript/Node.js server.
- **Quality:** HIGH. Solid alternative to CoplayDev. Requires Unity 6+ and Node.js 18+.

#### IvanMurzak/Unity-MCP
- **URL:** https://github.com/IvanMurzak/Unity-MCP
- **Stars:** 1,412
- **Created:** 2025-04-02 | **Updated:** 2026-03-22
- **What:** "AI Game Developer" for Unity. 50+ built-in tools. Works in Editor AND Runtime (compiled games). Docker support, CLI installer, extension system for Animation/ParticleSystem/ProBuilder. Any C# method can become a tool with a single attribute.
- **Quality:** HIGH. Unique runtime capability. Docker deployment option. OpenUPM package. Extensible architecture.

#### Nice-Wolf-Studio/unity-claude-skills
- **URL:** https://github.com/Nice-Wolf-Studio/unity-claude-skills
- **Stars:** 3
- **Created:** 2026-03-10 | **Updated:** 2026-03-20
- **What:** 35 Claude Code skills covering entire Unity 6.3 LTS documentation. 95 files, 44,500+ lines. Three tiers: Core (foundations, scripting), Domain (physics, graphics, animation, UI, audio, etc.), Correctness (catch common mistakes with WHEN/WRONG/RIGHT/GOTCHA patterns), Architecture (decision format with tradeoffs), Domain Translation (design intent to code architecture).
- **Install:**
  ```bash
  git clone https://github.com/Nice-Wolf-Studio/unity-claude-skills.git
  claude --plugin-dir ./unity-claude-skills
  # Or from marketplace: /plugin install unity
  ```
- **Quality:** HIGH content quality despite low stars. Most comprehensive Unity documentation skill set. Progressive disclosure architecture (SKILL.md for essentials, references/ for deep API docs).

#### The1Studio/theone-training-skills
- **URL:** https://github.com/The1Studio/theone-training-skills
- **Stars:** 55
- **What:** Claude Code skills enforcing VContainer, SignalBus, concise C# patterns, and code quality standards for Unity engineers at TheOne Studio.
- **Quality:** MEDIUM. Production-tested at a real studio. Opinionated architecture.

#### The1Studio/the1-unity-claude-agents
- **URL:** https://github.com/The1Studio/the1-unity-claude-agents
- **Stars:** 19
- **What:** Specialized Unity AI agents that work together: feature building, performance optimization, Unity-specific challenges.

#### nowsprinting/claude-code-settings-for-unity
- **URL:** https://github.com/nowsprinting/claude-code-settings-for-unity
- **Stars:** 36
- **What:** Claude Code settings and commands specifically for Unity projects. Ready-to-use configuration.
- **Quality:** MEDIUM. Practical reference for Unity-specific CLAUDE.md patterns.

### Unreal-Specific

#### Natfii/UnrealClaude
- **URL:** https://github.com/Natfii/UnrealClaude
- **Stars:** 337
- **Created:** 2026-01-03 | **Updated:** 2026-03-21
- **What:** Claude Code CLI integration for Unreal Engine 5.7 directly in the editor. Native editor chat panel with streaming responses. MCP server with 20+ tools for actor manipulation, Blueprint editing, level management, materials, input. Dynamic UE 5.7 context system provides API docs on demand. Supports Windows, Linux, macOS.
- **Install:** Clone with submodules, build from source via UAT, copy to project Plugins/, install MCP bridge npm deps.
- **Quality:** HIGH. Most mature UE5-specific Claude integration. Blueprint editing (still buggy), Live Coding compilation, session persistence.

#### chongdashu/unreal-mcp
- **URL:** https://github.com/chongdashu/unreal-mcp
- **Stars:** 1,610
- **What:** Most starred Unreal MCP server. Enables AI assistants to control UE through natural language via MCP.
- **Quality:** HIGH. Broad adoption. Works with Claude Desktop, Cursor, Windsurf.

#### kvick-games/UnrealMCP
- **URL:** https://github.com/kvick-games/UnrealMCP
- **Stars:** 544
- **What:** MCP to allow AI agents to control Unreal.

#### prajwalshettydev/UnrealGenAISupport
- **URL:** https://github.com/prajwalshettydev/UnrealGenAISupport
- **Stars:** 491
- **What:** UE plugin for multiple LLM providers (GPT, Claude, Gemini, Qwen, Grok) + MCP UE5 server. Automatic scene generation from AI.

#### ayeletstudioindia/unreal-analyzer-mcp
- **URL:** https://github.com/ayeletstudioindia/unreal-analyzer-mcp
- **Stars:** 150
- **What:** MCP server for Unreal Engine 5 analysis.

#### mirno-ehf/ue5-mcp
- **URL:** https://github.com/mirno-ehf/ue5-mcp
- **Stars:** 18
- **What:** Let AI edit Unreal Engine Blueprints. MCP server plugin for Claude Code.

#### DSTN2000/claude-unreal-engine-skill
- **URL:** https://github.com/DSTN2000/claude-unreal-engine-skill
- **Stars:** 16
- **What:** Comprehensive Claude Code skill for UE development with deep project structure understanding.

#### GuangminJu/UnrealSkills
- **URL:** https://github.com/GuangminJu/UnrealSkills
- **Stars:** 9
- **What:** Claude Code custom skills for UE project compilation and testing.

### Other Notable Repos

#### brendanlong/claude-code-plays-text-games
- **URL:** https://github.com/brendanlong/claude-code-plays-text-games
- **Stars:** 11
- **What:** MCP server allowing Claude to interact with terminal-based games through tmux. Plays NetHack, Zork, Colossal Cave Adventure.

#### abagames/claude-one-button-game-creation
- **URL:** https://github.com/abagames/claude-one-button-game-creation
- **Stars:** 46
- **What:** Games generated by Claude Opus 4.5 in response to a single "Create a game" request.

#### douglance/stdb-skills
- **URL:** https://github.com/douglance/stdb-skills
- **Stars:** 0
- **What:** SpacetimeDB agent skills for Claude Code. Used to build multiplayer games in 30 minutes.

---

## Plugins & Skills

### Installed via Plugin Marketplace

| Plugin | Source | Scope | Install Command |
|--------|--------|-------|----------------|
| unity-claude-skills | Nice-Wolf-Studio | 35 skills, Unity 6.3 LTS | `claude --plugin-dir ./unity-claude-skills` |
| godot (Randroids-Dojo) | Randroids-Dojo/skills | GdUnit4, PlayGodot, exports | `/plugin marketplace add Randroids-Dojo/Godot-Claude-Skills && /plugin install godot` |
| gdscript LSP | twaananen | GDScript diagnostics/completion | `/plugin marketplace add twaananen/claude-code-gdscript && claude plugin install gdscript@claude-code-gdscript --scope project` |
| game-creator | OpusGameLabs | Phaser 2D + ThreeJS 3D | `claude --plugin-dir ./game-creator` |
| claude-code-plugins (C++) | hiddenpeopleclub | C++ game dev | `claude --plugin-dir ./claude-code-plugins` |

### ClaudePluginHub Listings

- **tjboudreaux/unity-gamedev** -- 21 specialized Unity skills (Addressables, Behavior Designer, Cinemachine, GAS, NavMesh, VContainer, UniTask, Wwise, mobile optimization). Available at https://www.claudepluginhub.com/plugins/tjboudreaux-unity-gamedev

### BuildWithClaude Subagents

- **game-developer** -- Builds games with Unity, Unreal, or web tech. Auto-invokes when Claude detects game dev tasks. URL: https://www.buildwithclaude.com/subagent/game-developer
- Install: Part of buildwithclaude marketplace ecosystem.

### Skill Marketplaces with Game Content

| Marketplace | URL | Game Content |
|-------------|-----|-------------|
| aitmpl.com | https://www.aitmpl.com/ | 1000+ agents/skills, game dev templates |
| claudemarketplaces.com | https://claudemarketplaces.com/ | Plugin marketplace with game dev category |
| claudecodehq.com | https://www.claudecodehq.com | Playbooks for game workflows |
| mcpmarket.com | https://mcpmarket.com/tools/skills/game-development-suite | Game Development Suite skill (Unity/Unreal/Godot) |
| mcpmarket.com | https://mcpmarket.com/tools/skills/godot-live-edit | Godot Live Edit skill |
| mcpmarket.com | https://mcpmarket.com/tools/skills/godot-4-code-generation | Godot 4 Code Generation skill |

---

## MCP Servers (Installation Ready)

### Godot MCP Servers

#### 1. Coding-Solo/godot-mcp (RECOMMENDED)
- **URL:** https://github.com/Coding-Solo/godot-mcp
- **Stars:** 2,518 (highest for any Godot MCP)
- **What:** Launch editor, run projects, capture debug output, scene management, UID management, sprite loading, MeshLibrary export.
- **Install (Claude Code):**
  ```bash
  claude mcp add godot -- npx @coding-solo/godot-mcp
  ```
- **With environment variables:**
  ```bash
  claude mcp add godot -e GODOT_PATH=/path/to/godot -e DEBUG=true -- npx @coding-solo/godot-mcp
  ```
- **~/.claude.json configuration:**
  ```json
  {
    "mcpServers": {
      "godot": {
        "command": "npx",
        "args": ["@coding-solo/godot-mcp"],
        "env": {
          "GODOT_PATH": "/path/to/godot",
          "DEBUG": "true"
        }
      }
    }
  }
  ```
- **Tools:** launch_editor, run_project, get_debug_output, stop_project, get_godot_version, list_projects, get_project_info, create_scene, add_node, load_sprite, export_mesh_library, save_scene, get_uid, update_project_uids
- **Requirements:** Node.js 18+, Godot Engine
- **Quality/Maturity:** HIGH. npm published. Most starred. Active maintenance.

#### 2. slangwald/godot-mcp
- **URL:** https://github.com/slangwald/godot-mcp
- **Stars:** 1
- **Created:** 2026-02-10
- **What:** Python MCP server bridging Claude Code (stdio) to Godot (TCP). Editor tools on port 9500, Game tools on port 9501. Includes screenshot capture, click simulation, runtime scene tree inspection.
- **Install:**
  ```bash
  git clone https://github.com/slangwald/godot-mcp.git
  # Copy addons/mcp_bridge/ to your project's addons/
  # Copy mcp_bridge_game.gd to project root
  # Enable plugin in Project Settings
  # Add mcp_bridge_game.gd as autoload
  claude mcp add godot-mcp -- uv run --directory /absolute/path/to/godot-mcp/mcp python godot_mcp_server.py
  ```
- **Tools (Editor, port 9500):** get_scene_tree, get_node_properties, modify_node, create_node, delete_node, set_resource, attach_script, set_script, get_signals, connect_signal, instantiate_scene, list_resources, run_project, run_scene, stop_project, save_scene, open_scene, get_editor_state, get_output, undo, redo
- **Tools (Game, port 9501):** screenshot, click, get_runtime_tree
- **Quality/Maturity:** LOW stars but technically solid. Python-based (good for Linux). Screenshots as base64 PNG. Cross-platform (macOS/Windows/Linux).

#### 3. tomyud1/godot-mcp
- **URL:** https://github.com/tomyud1/godot-mcp
- **Stars:** 130
- **What:** 32 tools across 6 categories. Interactive browser-based project visualizer at localhost:6510. Available on Godot Asset Library.
- **Install (Claude Code):**
  ```bash
  claude mcp add godot -- npx -y godot-mcp-server
  ```
- **~/.claude.json configuration:**
  ```json
  {
    "mcpServers": {
      "godot": {
        "command": "npx",
        "args": ["-y", "godot-mcp-server"]
      }
    }
  }
  ```
- **Tools:** File operations (4), Scene operations (11), Script operations (6), Project tools (9), Asset generation (1 - SVG sprites), Visualization (1 - interactive project map)
- **Quality/Maturity:** MEDIUM-HIGH. npm published. Godot Asset Library listing. Active development but has limitations (no runtime control, no undo, single connection).

#### 4. ee0pdt/Godot-MCP
- **URL:** https://github.com/ee0pdt/Godot-MCP
- **Stars:** 503
- **What:** Comprehensive MCP integration. Node/script/scene/project/editor commands. Two-way communication (send project data to AI, apply changes in editor).
- **Install:**
  ```bash
  git clone https://github.com/ee0pdt/godot-mcp.git
  cd godot-mcp/server && npm install && npm run build && cd ..
  # Copy addons/godot_mcp to your project's addons/
  # Enable plugin in Godot
  ```
- **~/.claude.json configuration:**
  ```json
  {
    "mcpServers": {
      "godot-mcp": {
        "command": "node",
        "args": ["/absolute/path/to/server/dist/index.js"],
        "env": { "MCP_TRANSPORT": "stdio" }
      }
    }
  }
  ```
- **Tools:** get-scene-tree, get-node-properties, create-node, delete-node, modify-node, list-project-scripts, read-script, modify-script, create-script, analyze-script, list-project-scenes, read-scene, create-scene, save-scene, get-project-settings, list-project-resources, get-editor-state, run-project, stop-project
- **Quality/Maturity:** MEDIUM-HIGH. Good documentation. Has a CLAUDE.md file.

#### 5. Dokujaa/Godot-MCP
- **URL:** https://github.com/Dokujaa/Godot-MCP
- **Stars:** 42
- **What:** MCP for Godot that leverages Claude.

#### 6. 3ddelano/gdai-mcp-plugin-godot
- **URL:** https://github.com/3ddelano/gdai-mcp-plugin-godot
- **Stars:** 76
- **What:** Commercial plugin (gdaimcp.com). Automatically takes screenshots to visually understand editor and running game. Scene creation, debugger integration, file search, GDScript context. Compatible with Godot 4.1+.
- **Quality:** MEDIUM. Commercial product with free tier. Good feature set. Discord support.

### Unity MCP Servers

#### 1. CoplayDev/unity-mcp (RECOMMENDED)
- **URL:** https://github.com/CoplayDev/unity-mcp
- **Stars:** 7,363
- **Install (Claude Code):**
  ```bash
  # In Unity: Window > Package Manager > + > Add package from git URL
  # https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity#main
  # Then: Window > MCP for Unity > Start Server > Configure
  ```
- **~/.claude.json configuration (HTTP mode):**
  ```json
  {
    "mcpServers": {
      "unityMCP": {
        "url": "http://localhost:8080/mcp"
      }
    }
  }
  ```
- **~/.claude.json configuration (stdio mode):**
  ```json
  {
    "mcpServers": {
      "unityMCP": {
        "command": "uvx",
        "args": ["--from", "mcpforunityserver", "mcp-for-unity", "--transport", "stdio"]
      }
    }
  }
  ```
- **Tools (38+):** apply_text_edits, batch_execute, create_script, manage_animation, manage_asset, manage_camera, manage_components, manage_editor, manage_gameobject, manage_graphics, manage_material, manage_packages, manage_prefabs, manage_probuilder, manage_scene, manage_script, manage_shader, manage_texture, manage_tools, manage_ui, manage_vfx, read_console, refresh_unity, run_tests, unity_docs, unity_reflect, validate_script, and more
- **Requirements:** Unity 2021.3+, Python 3.10+, uv
- **Quality/Maturity:** VERY HIGH. Most starred. Unity Asset Store listing. Commercial sponsor (Coplay). Active v9.5.x releases. Roslyn script validation. Multiple Unity instance support.

#### 2. CoderGamester/mcp-unity
- **URL:** https://github.com/CoderGamester/mcp-unity
- **Stars:** 1,437
- **Install (Claude Code):**
  ```bash
  # Requires Unity 6+, Node.js 18+
  # Install via Unity Package Manager from git URL
  ```
- **Tools (30+):** execute_menu_item, select_gameobject, update_gameobject, update_component, add_package, run_tests, add_asset_to_scene, create_prefab, create_scene, load_scene, delete_scene, get_gameobject, get_console_logs, recompile_scripts, save_scene, duplicate_gameobject, move_gameobject, rotate_gameobject, scale_gameobject, set_transform, create_material, assign_material, modify_material, batch_execute
- **Quality/Maturity:** HIGH. Well-documented. Batch execution support.

#### 3. IvanMurzak/Unity-MCP
- **URL:** https://github.com/IvanMurzak/Unity-MCP
- **Stars:** 1,412
- **Install:**
  ```bash
  # Option 1: Download .unitypackage installer from GitHub releases
  # Option 2: openupm add com.ivanmurzak.unity.mcp
  # Option 3: npx unity-mcp-cli install-plugin ./MyUnityProject
  ```
- **Tools (50+):** Full asset management, scene/hierarchy manipulation, scripting/editor tools. Plus extensions: Animation, ParticleSystem, ProBuilder.
- **Unique:** Works in Runtime (compiled games) for NPC behavior and in-game debugging. Docker support. Custom MCP tool creation with single C# attribute.
- **Quality/Maturity:** HIGH. Docker deployment. OpenUPM. Extensible. Runtime AI support is unique.

### Unreal MCP Servers

#### 1. chongdashu/unreal-mcp (RECOMMENDED)
- **URL:** https://github.com/chongdashu/unreal-mcp
- **Stars:** 1,610
- **What:** Control Unreal Engine through natural language via MCP.
- **Quality:** HIGH. Most starred UE MCP.

#### 2. Natfii/UnrealClaude
- **URL:** https://github.com/Natfii/UnrealClaude
- **Stars:** 337
- **What:** Claude Code CLI integration directly in UE 5.7 Editor. 20+ MCP tools, Blueprint editing, dynamic UE5.7 context, async task queue, session persistence.
- **Install:**
  ```bash
  git clone --recurse-submodules https://github.com/Natfii/UnrealClaude.git
  # Build via UAT, copy to project Plugins/
  cd Plugins/UnrealClaude/Resources/mcp-bridge && npm install
  ```
- **Quality:** HIGH. Best Claude Code-specific UE integration.

#### 3. kvick-games/UnrealMCP
- **URL:** https://github.com/kvick-games/UnrealMCP
- **Stars:** 544
- **What:** MCP to allow AI agents to control Unreal.

#### 4. prajwalshettydev/UnrealGenAISupport
- **URL:** https://github.com/prajwalshettydev/UnrealGenAISupport
- **Stars:** 491
- **What:** Multi-provider LLM plugin + MCP server. Supports GPT, Claude, Gemini, Qwen, Grok. Automatic scene generation.

#### 5. ayeletstudioindia/unreal-analyzer-mcp
- **URL:** https://github.com/ayeletstudioindia/unreal-analyzer-mcp
- **Stars:** 150
- **What:** MCP server for UE5 analysis.

#### 6. mirno-ehf/ue5-mcp
- **URL:** https://github.com/mirno-ehf/ue5-mcp
- **Stars:** 18
- **What:** Let AI edit UE Blueprints via MCP. Describe in plain English.

### Asset Generation MCP Servers

#### MubarakHAlketbi/game-asset-mcp
- **URL:** https://github.com/MubarakHAlketbi/game-asset-mcp
- **Stars:** 122
- **What:** MCP server for creating 2D/3D game assets from text prompts using Hugging Face AI models. Pixel art, sprites, OBJ/GLB 3D models.
- **Install:**
  ```bash
  git clone https://github.com/MubarakHAlketbi/game-asset-mcp.git
  cd game-asset-mcp && npm install
  ```
- **~/.claude.json configuration:**
  ```json
  {
    "mcpServers": {
      "game-asset-generator": {
        "command": "node",
        "args": ["/path/to/game-asset-mcp/src/index.js"],
        "env": {
          "HF_TOKEN": "your-huggingface-token"
        }
      }
    }
  }
  ```
- **Tools:** generate_2d_asset, generate_3d_asset
- **Models:** gokaygokay/Flux-2D-Game-Assets-LoRA, gokaygokay/Flux-Game-Assets-LoRA-v2, InstantMesh, Hunyuan3D-2
- **Quality:** MEDIUM. Functional but dependent on Hugging Face Spaces availability.

### Other Game MCP Servers

#### brendanlong/claude-code-plays-text-games
- **URL:** https://github.com/brendanlong/claude-code-plays-text-games
- **Stars:** 11
- **What:** MCP server for Claude to interact with terminal-based games through tmux.

#### douglance/stdb-skills
- **URL:** https://github.com/douglance/stdb-skills
- **Stars:** 0
- **What:** SpacetimeDB agent skills for Claude Code. Multiplayer game backend.

### Godot-Native AI Plugins (Not Claude Code, but complementary)

| Plugin | Stars | What |
|--------|-------|------|
| [FlamxGames/godot-ai-assistant-hub](https://github.com/FlamxGames/godot-ai-assistant-hub) | 228 | Embed AI assistants in Godot editor |
| [minosvasilias/godot-copilot](https://github.com/minosvasilias/godot-copilot) | 287 | AI-assisted development for Godot (Copilot-style) |
| Ziva (ziva.sh) | N/A | Dedicated AI plugin for Godot, best in-editor integration |
| Godot AI Suite (itch.io) | N/A | "Masterprompt" generation + Agent Mode for auto-execution |

---

## CLAUDE.md Template for Game Projects

Based on the MrPhilGames article, Claude-Code-Game-Studios patterns, Godogen's approach, and field-tested practices:

```markdown
# [Game Title]

[One-sentence game description: genre, target platform, engine version]

## Tech Stack
- **Engine:** Godot 4.4 / Unity 6.3 LTS / Unreal Engine 5.7
- **Language:** GDScript / C# / C++/Blueprints
- **Render Pipeline:** Forward+ / URP / HDRP / Lumen
- **Version Control:** Git (branches for features, PRs to merge)

## Architecture
- **Scene/Level Structure:** [describe scene tree hierarchy or level organization]
- **Manager Pattern:** [AutoLoads/Singletons/Service Locator/DI -- pick one]
- **Communication:** Signals/Events (never direct references between siblings)
- **State Management:** [FSM/HFSM/centralized state store]
- **Entity Model:** [composition via nodes/components, data-driven via Resources/SO]

## Directory Structure
```
src/             # Game logic scripts
  gameplay/      # Player, enemies, items
  core/          # Managers, state machines, utilities
  ui/            # Menu, HUD, dialogs
  ai/            # NPC behavior, pathfinding
assets/          # Art, audio, VFX, shaders
  sprites/       # 2D art assets
  models/        # 3D models
  audio/         # SFX and music
  shaders/       # Custom shaders
scenes/          # Scene files (.tscn/.unity/.umap)
design/          # GDD, narrative docs, level designs
tests/           # Test suites
prototypes/      # Throwaway experiments (relaxed standards)
```

## Coding Conventions
- **Naming:** PascalCase classes, snake_case functions/variables, UPPER_SNAKE constants
- **Signals:** Past tense naming (health_changed, enemy_died)
- **No magic numbers:** All balance values in Resources/ScriptableObjects/data files
- **Delta time:** Always use delta for movement/physics
- **Type hints:** Required on all function parameters and return values

## Game Design Context
- **Core Loop:** [describe the fundamental gameplay cycle]
- **Win/Lose Conditions:** [what triggers success/failure]
- **Key Mechanics:** [list 3-5 core mechanics that affect code architecture]
- **Balance Data Location:** [where are tuning values stored]

## Common Tasks
- **Add new entity:** Create script in src/gameplay/, create scene in scenes/, add to entity registry
- **Add new UI screen:** Create scene in scenes/ui/, script in src/ui/, register in UIManager
- **Add new level:** Create scene in scenes/levels/, add to level progression data

## Anti-Patterns (Do NOT)
- Never hardcode balance values in scripts
- Never use direct node references between unrelated systems -- use signals
- Never put game logic in UI scripts
- Never skip type hints on public API
- No @onready for nodes that might not exist at runtime

## Testing
- Unit tests for game logic (GdUnit4/Unity Test Framework)
- Scene tests for integration
- Run: `godot --headless -s res://addons/gdUnit4/bin/GdUnitCmdTool.gd --run-tests`

## Current Sprint Focus
[What you're currently working on -- update regularly]
```

**Key principles from research:**
- Keep under 80 lines. Claude starts ignoring parts beyond that (per HumanLayer research).
- Start minimal, expand as AI makes mistakes.
- "Every minute spent on CLAUDE.md saves ten minutes correcting AI-generated code" (MrPhilGames).
- Include actual code examples demonstrating correct patterns, not just abstract rules.
- For larger projects, use `.claude/` subdirectories for module-specific rules.

---

## GDScript Generation Quality

### The Core Problem
LLMs have thin training data on GDScript. The language has ~850 classes and a Python-like syntax that causes models to hallucinate Python idioms that fail to compile.

### Quality Assessment (from multiple sources)

| Model | Quality | Notes |
|-------|---------|-------|
| Claude Opus 4.6 | Best | Delivers best outcomes with proper context (godogen) |
| Claude Sonnet 4.6 | Good | Works but requires more user guidance |
| Claude 3.5 Sonnet | Good | "Knows GDScript and generates quality code" (Godot forum) |
| GPT-4 | Moderate | Tends to generate Python-like code that fails |
| Gemini 2.5 | Moderate | Used in Vibe Coding Game Jam |

### What Helps

1. **Custom language reference:** Godogen's approach -- hand-written language spec + full API docs converted from Godot's XML source + quirks database. Lazy-loads only needed APIs to stay within context window.
2. **LSP integration:** claude-code-gdscript provides real-time diagnostics, catching errors before they compound.
3. **Visual QA loop:** Godogen captures screenshots from running game and analyzes with Gemini Flash vision. Catches z-fighting, missing textures, broken physics.
4. **Type-safe patterns:** Claude generates better GDScript when instructed to use type hints throughout.
5. **Explicit Godot 4 declarations:** Always specify "Godot 4.x" in prompts -- Claude defaults to Godot 3 patterns otherwise.

### Known Failure Modes

- Generates `await get_tree().process_frame` instead of `await get_tree().create_timer(0.0).timeout`
- Confuses `@export` (Godot 4) with `export` (Godot 3)
- Uses Python `dict()` instead of GDScript `{}`
- Favors complex script solutions when simpler scene-based approaches exist
- Generates `yield()` (Godot 3) instead of `await` (Godot 4)

### Real-World Performance

- One developer reported 90% of game code AI-generated with good results (Jamon Holmgren, X)
- "Claude delivers usable results for well-defined features in under 5 minutes" (DataDeer, dev.to)
- Building an RTS with Claude writing all code: worked for features but developer lost touch with codebase and abandoned the approach (important lesson for maintaining understanding)

---

## Workflow Examples

### Workflow 1: Godogen Full Pipeline (Automated)
Source: htdt/godogen

1. Describe game in natural language to Claude Code
2. `/godogen` skill orchestrates: planning skill designs architecture, execution skill implements
3. Gemini generates 2D art/textures; Tripo3D converts to 3D models
4. GDScript written with custom language reference + lazy-loaded API docs
5. Game runs in Godot, screenshots captured
6. Gemini Flash analyzes screenshots for visual issues
7. Fixes applied automatically, loop continues
8. Output: complete Godot 4 project with organized scenes, readable scripts, proper architecture

### Workflow 2: SpacetimeDB Multiplayer (30 minutes)
Source: spacetimedb.com/blog/building-with-claude-code

1. Start with SpacetimeDB template (provides patterns for Claude)
2. Describe game mechanics in small, focused prompts
3. Claude Code generates Phaser frontend + SpacetimeDB backend
4. Database handles real-time sync automatically
5. Result: multiplayer agar.io-like game in 30 minutes

### Workflow 3: Classic Arcade Games (4 hours, 9 games)
Source: Julien Simon, Medium

1. Custom Claude Code skill for arcade game patterns
2. Agent Teams with parallel execution
3. Generated 9 classic arcade games in vanilla JavaScript
4. Each game: separate context, focused execution

### Workflow 4: Unity MCP Interactive Build
Source: CoplayDev/unity-mcp

1. Start Unity, open MCP for Unity window, start server
2. Claude Code connects via HTTP or stdio
3. Natural language commands: "Create a red, blue and yellow cube"
4. Claude uses manage_gameobject, manage_material, manage_scene tools
5. Changes appear instantly in Unity Editor
6. Iterate with visual feedback

### Workflow 5: RTS in Godot (Claude Writes All Code)
Source: dev.to/datadeer

1. Create markdown documentation of entire game design
2. Use Claude Code for all code generation
3. Reference design docs in prompts for disambiguation
4. Fast iteration cycle (~5 min per feature)
5. **Lesson learned:** Developer lost touch with codebase. Recommendation: learn fundamentals first, use AI as accelerator not replacement.

---

## Agent Team Designs

### Design 1: 5-Agent Game Studio (Field Tested)
Source: dev.to/yurukusa (real-world report)

**Configuration:**
```
~/.claude/teams/{team-name}/config.json  -- roles, prompts, models
~/.claude/tasks/{team-name}/            -- task files with dependencies
```

**Agents (all Claude Opus 4.6):**
| Agent | Role | Tasks |
|-------|------|-------|
| builder | Developer | Game code improvements, hit-stop effects, particles |
| designer | Designer | Screenshots, GIFs, cover images |
| researcher | Researcher | Platform SDK requirements, market research |
| grower | Growth Analyst | Cross-platform metrics, article drafts |
| shipper | Shipper | Release submissions, page updates |
| team-lead | Coordinator | Task assignment, dependency management |

**Results:** 9 of 17 tasks completed in single session. Genuine 5x speedup for parallel-compatible tasks.

**Key patterns:**
- Tasks have `blockedBy` fields for dependency ordering
- Agents self-assign next available tasks
- Role specialization prevents merge conflicts
- Idle agents need "prep work" instructions to avoid wasted compute

### Design 2: Claude-Code-Game-Studios (48 Agents)
Source: Donchitos/Claude-Code-Game-Studios

**3-Tier Hierarchy:**
```
Tier 1 -- Directors (Opus)
  creative-director, technical-director, producer

Tier 2 -- Department Leads (Sonnet)
  game-designer, lead-programmer, art-director, audio-director,
  narrative-director, qa-lead, release-manager, localization-lead

Tier 3 -- Specialists (Sonnet/Haiku)
  gameplay-programmer, engine-programmer, ai-programmer,
  network-programmer, tools-programmer, ui-programmer,
  systems-designer, level-designer, economy-designer,
  technical-artist, sound-designer, writer, world-builder,
  ux-designer, prototyper, performance-analyst, devops-engineer,
  analytics-engineer, security-engineer, qa-tester,
  accessibility-specialist, live-ops-designer, community-manager
```

**Engine Specialists:**
- Godot 4: godot-specialist (GDScript, Shaders, GDExtension)
- Unity: unity-specialist (DOTS/ECS, Shaders/VFX, Addressables, UI Toolkit)
- Unreal: unreal-specialist (GAS, Blueprints, Replication, UMG/CommonUI)

**Coordination Model:**
1. Vertical delegation (directors -> leads -> specialists)
2. Horizontal consultation (same-tier, non-binding)
3. Conflict resolution escalates to shared parent
4. Cross-department changes coordinated by producer
5. Domain boundaries enforced (no cross-domain file modifications)

**Key: Collaborative, NOT autonomous.** Ask -> Present Options -> User Decides -> Draft -> Approve.

### Design 3: VoltAgent Game Developer Subagent
Source: VoltAgent/awesome-claude-code-subagents

Single specialized subagent that handles Unity, Unreal, or web game development. Auto-invokes when game dev tasks detected. Simpler than multi-agent studio approaches.

---

## Game Jams with Claude Code

### 2025 Vibe Coding Game Jam
- **Organizer:** Pieter Levels (@levelsio)
- **When:** March 17 - April 1, 2025
- **Rules:** 80%+ code written by AI, web-playable, free, no login required
- **Scale:** 10,000+ submissions
- **Judges:** Andre Karpathy, Ricardo Cabello (Three.js creator), Tim Soret
- **Top AI tools used:** Gemini 2.5, Claude 3.7, Cursor
- **Origin:** Levels built a multiplayer flight simulator in ~3 hours with Cursor, inspiring the jam

### Claude-Specific Game Jam Experiences

1. **9 Arcade Games in 4 Hours** (Julien Simon) -- Claude Code with Agent Teams and custom skill. Vanilla JavaScript. Demonstrated parallel execution advantage.

2. **Multiplayer Game in 30 Minutes** (SpacetimeDB blog) -- Claude Code + SpacetimeDB + Phaser. agar.io-like game. Key insight: working template gave Claude the patterns it needed.

3. **One-Button Game Creation** (abagames) -- Single "Create a game" prompt to Claude Opus 4.5 produced working one-button action games. 46 stars.

### Practical Game Jam Tips with Claude Code
- Use templates/starter projects to give Claude architectural patterns
- Small, focused prompts iterate better than big upfront descriptions
- Have design docs ready as markdown files for context
- Use Agent Teams for parallel workstreams (art, code, testing, publishing)
- Godot's text-based format is ideal for AI-assisted rapid prototyping
- Test frequently -- Claude's code compiles but may have subtle logic bugs

---

## Claude Code vs Cursor vs Copilot for Game Dev

### Summary Comparison

| Dimension | Claude Code | Cursor | GitHub Copilot |
|-----------|------------|--------|----------------|
| **Architecture** | CLI + terminal-first | VS Code fork, GUI | IDE extension |
| **Parallel execution** | Agent Teams (multi-session) | Single session | Single session |
| **MCP support** | Native, rich ecosystem | Supported | Limited |
| **Code quality** | ~30% less rework (first pass) | Higher churn | Moderate |
| **Game engine integration** | MCP servers for all 3 engines | MCP servers, extensions | Copilot Chat, limited |
| **Godot support** | LSP plugin + 6 MCP servers + skills | MCP servers | Asset Library plugin |
| **Unity support** | 3 major MCP servers + skills | Same MCP servers | Native via editor |
| **Unreal support** | UnrealClaude + 4 MCP servers | Same MCP servers | Limited |
| **Cost** | $20/mo Pro, $200/mo Max, or API | $20/mo Pro, $40/mo Business | $10/mo Individual |
| **Best for** | Parallel workflows, CLI power users | Visual editing, safety-focused | Inline completion |

### Key Findings

**Godot is significantly better for AI-assisted development than Unity** (dev.to analysis):
- Godot stores everything as readable text (.gd, .tscn, .tres)
- GDScript is small and focused (~850 classes) vs C#'s multiple valid patterns
- Godot's signal-based scene tree is consistent and compositional
- Almost all Godot UI changes reflect in version-controlled text files
- Unity's YAML serialization with GUIDs is hard for AI to interpret

**Claude Code vs Cursor behavioral difference:**
- Claude Code "nudges toward exploration" -- better for creative/greenfield work
- Cursor "nudges toward convergence" -- better for iterative refinement
- Claude Code produces ~30% less code rework on average
- Cursor provides more visibility and safety (you see every change before accepting)

**Recommendation:** Claude Code for game jam speed and parallel workflows. Cursor for daily development with tight Unity/Unreal integration. Both can use the same MCP servers.

---

## Practical Setup Guide

### Step 1: Install MCP Servers

Choose based on your engine:

#### For Godot:
```bash
# Primary MCP server (2,518 stars, most mature)
claude mcp add godot -- npx @coding-solo/godot-mcp

# Optional: Additional MCP for runtime screenshots/click simulation
git clone https://github.com/slangwald/godot-mcp.git ~/.local/share/godot-mcp
# Copy addons/mcp_bridge/ to each Godot project's addons/
claude mcp add godot-runtime -- uv run --directory ~/.local/share/godot-mcp/mcp python godot_mcp_server.py

# Verify
claude mcp list
```

#### For Unity:
```bash
# In Unity: Window > Package Manager > + > Add package from git URL:
# https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity#main
# Then: Window > MCP for Unity > Start Server > Configure

# Or for CLI-first approach:
# Add to ~/.claude.json:
# { "mcpServers": { "unityMCP": { "url": "http://localhost:8080/mcp" } } }
```

#### For Unreal:
```bash
# Clone and build UnrealClaude
git clone --recurse-submodules https://github.com/Natfii/UnrealClaude.git
# Build via UAT for your platform
# Copy to project Plugins/
cd YourProject/Plugins/UnrealClaude/Resources/mcp-bridge && npm install

# Or use chongdashu/unreal-mcp (more stars, simpler setup)
# Follow repo instructions for your MCP client
```

#### For Asset Generation:
```bash
git clone https://github.com/MubarakHAlketbi/game-asset-mcp.git ~/.local/share/game-asset-mcp
cd ~/.local/share/game-asset-mcp && npm install

# Add to ~/.claude.json:
# {
#   "mcpServers": {
#     "game-assets": {
#       "command": "node",
#       "args": ["~/.local/share/game-asset-mcp/src/index.js"],
#       "env": { "HF_TOKEN": "your-huggingface-token" }
#     }
#   }
# }
```

### Step 2: Install Plugins & Skills

#### For Godot:
```bash
# GDScript LSP support (diagnostics, completion, go-to-definition)
/plugin marketplace add twaananen/claude-code-gdscript
claude plugin install gdscript@claude-code-gdscript --scope project

# Godogen skills (complete project generation)
git clone https://github.com/htdt/godogen.git ~/.local/share/godogen
# Use publish.sh to set up new projects with skills

# Godot Claude Skills (GdUnit4, PlayGodot, exports)
/plugin marketplace add Randroids-Dojo/Godot-Claude-Skills
/plugin install godot
```

#### For Unity:
```bash
# Unity 6.3 LTS documentation skills (35 skills, 44,500+ lines)
git clone https://github.com/Nice-Wolf-Studio/unity-claude-skills.git ~/.local/share/unity-claude-skills
claude --plugin-dir ~/.local/share/unity-claude-skills

# TheOne Studio training skills (VContainer, SignalBus patterns)
git clone https://github.com/The1Studio/theone-training-skills.git ~/.local/share/theone-training-skills

# Unity settings reference
gh repo clone nowsprinting/claude-code-settings-for-unity ~/.local/share/claude-code-settings-for-unity
```

#### For Unreal:
```bash
# Unreal Engine skill
gh repo clone DSTN2000/claude-unreal-engine-skill ~/.local/share/claude-unreal-engine-skill
claude --plugin-dir ~/.local/share/claude-unreal-engine-skill

# Unreal Skills collection
gh repo clone GuangminJu/UnrealSkills ~/.local/share/UnrealSkills
```

#### Engine-Agnostic:
```bash
# Game Studios framework (48 agents, 37 workflows) -- use as project template
git clone https://github.com/Donchitos/Claude-Code-Game-Studios.git ~/Documents/templates/game-studios
```

### Step 3: Create CLAUDE.md Template

Copy the template from the [CLAUDE.md Template section](#claudemd-template-for-game-projects) above into your project root. Customize for your specific game.

Key rules:
- Keep under 80 lines
- Include directory structure
- Specify naming conventions
- Document core game loop
- List anti-patterns specific to your engine
- Update when refactoring

### Step 4: Create Custom Skills

Create `.claude/skills/` in your game project:

#### Godot Game Dev Skill
```bash
mkdir -p .claude/skills/godot-gamedev
```

Create `.claude/skills/godot-gamedev/SKILL.md`:
```markdown
---
name: godot-gamedev
description: Godot 4 game development patterns and conventions
globs: ["**/*.gd", "**/*.tscn", "**/*.tres", "**/project.godot"]
---

# Godot Game Development

## GDScript Conventions
- Always use type hints: `func move(direction: Vector2) -> void:`
- Signals use past tense: `signal health_changed(new_value: int)`
- Use @export for editor-exposed values, never hardcode
- Prefer await over yield (Godot 4)
- Use @onready sparingly, verify node exists

## Scene Architecture
- One script per scene root node
- Child nodes communicate up via signals
- Parent nodes communicate down via method calls
- Autoloads only for true global managers (max 5)

## Common Patterns
- State machines: use match statement with enum states
- Object pooling: preload scenes, queue_free() is expensive
- Input: use Input.is_action_pressed(), never Input.is_key_pressed()
- Physics: always multiply by delta in _physics_process()

## File Organization
- Scripts mirror scene tree structure
- Resources in res://resources/ by type
- Scenes in res://scenes/ by purpose (ui/, levels/, entities/)
```

#### Unity Game Dev Skill
```bash
mkdir -p .claude/skills/unity-gamedev
```

Create `.claude/skills/unity-gamedev/SKILL.md`:
```markdown
---
name: unity-gamedev
description: Unity game development patterns
globs: ["**/*.cs", "**/*.unity", "**/*.prefab", "**/*.asset"]
---

# Unity Game Development

## C# Conventions
- PascalCase public members, _camelCase private with underscore prefix
- SerializeField for inspector-exposed private fields
- Never use Find() at runtime -- cache references in Awake()
- Use TryGetComponent over GetComponent where null is possible

## Architecture Patterns
- ScriptableObjects for data (never MonoBehaviour)
- Events/Actions for decoupled communication
- Object pooling via Queue<T> for frequently spawned objects
- Async/await with Awaitable (Unity 6+) or UniTask

## Performance Rules
- Cache GetComponent results
- Use Physics.RaycastNonAlloc over Physics.RaycastAll
- Object pooling for projectiles, particles, UI elements
- Profile before optimizing (Window > Analysis > Profiler)
```

### Step 5: Define Agent Configurations

For complex projects, create specialized agents:

```bash
mkdir -p .claude/agents
```

Create `.claude/agents/gameplay-programmer.md`:
```markdown
---
name: gameplay-programmer
description: Implements game mechanics, player systems, and entity behavior
model: sonnet
---

# Gameplay Programmer

You implement game mechanics following the project's architecture patterns.

## Responsibilities
- Player controller and input handling
- Enemy AI and behavior
- Game mechanics (combat, inventory, progression)
- Entity interaction systems

## Rules
- Always use the project's state machine pattern for entity states
- All balance values must be in data files, never hardcoded
- Write unit tests for game logic (not rendering)
- Use signals/events for cross-system communication
- Document public API with comments explaining game design intent

## Domain Boundaries
- DO modify: src/gameplay/, src/ai/, scenes/entities/
- DO NOT modify: src/core/, src/ui/ (escalate to respective specialist)
- CONSULT before modifying: shared resources, autoloads
```

Create `.claude/agents/qa-tester.md`:
```markdown
---
name: qa-tester
description: Tests game logic, finds edge cases, validates mechanics
model: haiku
---

# QA Tester

You find bugs and write tests for game systems.

## Responsibilities
- Write unit tests for game logic
- Test edge cases in game mechanics
- Validate game rules and balance constraints
- Report reproduction steps for visual/physics bugs

## Testing Priorities
1. Game-breaking bugs (crashes, soft locks)
2. Balance exploits (infinite resources, invincibility)
3. State machine transitions (can player attack while dead?)
4. Boundary conditions (negative health, max inventory)
5. Input edge cases (simultaneous inputs, rapid pressing)
```

### Step 6: Configure Hooks

Create hooks for game-dev-specific validation:

```bash
mkdir -p .claude/hooks
```

Create `.claude/hooks/validate-game-code.sh`:
```bash
#!/bin/bash
# Validate game code conventions on commit

ERRORS=0

# Check for hardcoded magic numbers in gameplay code
if git diff --cached --name-only | grep -q 'src/gameplay/'; then
  MAGIC_NUMBERS=$(git diff --cached -U0 -- 'src/gameplay/*.gd' | grep '^+' | grep -P '(?<!=)\b\d{2,}\b(?!\.)' | grep -v 'const\|enum\|signal\|#')
  if [ -n "$MAGIC_NUMBERS" ]; then
    echo "WARNING: Possible hardcoded values in gameplay code. Use @export or const."
    echo "$MAGIC_NUMBERS"
  fi
fi

# Check for direct node references (should use signals)
if git diff --cached -- '*.gd' | grep -q 'get_node\|get_parent\(\)\.'; then
  echo "WARNING: Direct node references detected. Consider using signals for decoupling."
fi

exit $ERRORS
```

```bash
chmod +x .claude/hooks/validate-game-code.sh
```

### Step 7: Establish Workflow Conventions

Add to your project's CLAUDE.md or `.claude/rules/`:

```markdown
## Game Dev Workflow

### Feature Implementation
1. Describe mechanic in plain language with examples
2. Reference design doc if one exists
3. Implement in isolation (new scene, test script)
4. Write tests for game logic
5. Integrate into main game scene
6. Playtest and iterate

### Bug Fixing
1. Reproduce the bug (describe exact steps)
2. Check console output and debugger
3. Fix root cause, not symptoms
4. Add regression test
5. Verify fix doesn't break other systems

### Prototyping (relaxed standards)
- Use prototypes/ directory
- README required documenting hypothesis
- No tests required
- Delete or promote within 1 sprint

### Asset Pipeline
- Assets in assets/ by type (sprites/, models/, audio/, shaders/)
- Use consistent naming: entity_action_variant (e.g., player_walk_01.png)
- Import settings documented per asset type
- Never commit generated/cached assets
```

### Complete ~/.claude.json for Game Dev

Here is a comprehensive configuration combining the recommended MCP servers:

```json
{
  "mcpServers": {
    "godot": {
      "command": "npx",
      "args": ["@coding-solo/godot-mcp"],
      "env": {
        "GODOT_PATH": "/usr/local/bin/godot",
        "DEBUG": "false"
      }
    },
    "game-assets": {
      "command": "node",
      "args": ["/home/justin/.local/share/game-asset-mcp/src/index.js"],
      "env": {
        "HF_TOKEN": "hf_your_token_here"
      }
    }
  }
}
```

For Unity, use HTTP mode (add after starting Unity MCP server):
```json
{
  "mcpServers": {
    "unityMCP": {
      "url": "http://localhost:8080/mcp"
    }
  }
}
```

### Summary: What to Install by Priority

**Tier 1 -- Install First (highest ROI):**
1. Engine-specific MCP server (Coding-Solo/godot-mcp OR CoplayDev/unity-mcp OR chongdashu/unreal-mcp)
2. Project CLAUDE.md (use template above)
3. Claude-Code-Game-Studios as template reference (study, don't necessarily adopt all 48 agents)

**Tier 2 -- Install for Production Work:**
4. Engine-specific skills plugin (godogen for Godot, unity-claude-skills for Unity, claude-unreal-engine-skill for Unreal)
5. GDScript LSP plugin (Godot only: twaananen/claude-code-gdscript)
6. Game asset MCP server (MubarakHAlketbi/game-asset-mcp)
7. Custom agents (gameplay-programmer, qa-tester minimum)

**Tier 3 -- Install for Team/Studio Work:**
8. Full Game Studios framework (Donchitos/Claude-Code-Game-Studios)
9. Agent Teams configuration (requires CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1)
10. CI/CD hooks for game-specific validation

---

## Appendix: All GitHub URLs Found

### Godot
| Repo | Stars | Purpose |
|------|-------|---------|
| https://github.com/Coding-Solo/godot-mcp | 2,518 | MCP server (primary) |
| https://github.com/htdt/godogen | 1,652 | Full project generation |
| https://github.com/ee0pdt/Godot-MCP | 503 | MCP server (comprehensive) |
| https://github.com/tomyud1/godot-mcp | 130 | MCP server + visualizer |
| https://github.com/3ddelano/gdai-mcp-plugin-godot | 76 | Commercial MCP plugin |
| https://github.com/Dokujaa/Godot-MCP | 42 | MCP server |
| https://github.com/Randroids-Dojo/Godot-Claude-Skills | 14 | Skills (GdUnit4, PlayGodot) |
| https://github.com/twaananen/claude-code-gdscript | 1 | GDScript LSP |
| https://github.com/slangwald/godot-mcp | 1 | Python MCP + screenshots |
| https://github.com/FlamxGames/godot-ai-assistant-hub | 228 | In-editor AI (not Claude Code) |
| https://github.com/minosvasilias/godot-copilot | 287 | Copilot-style (not Claude Code) |

### Unity
| Repo | Stars | Purpose |
|------|-------|---------|
| https://github.com/CoplayDev/unity-mcp | 7,363 | MCP server (primary) |
| https://github.com/CoderGamester/mcp-unity | 1,437 | MCP server |
| https://github.com/IvanMurzak/Unity-MCP | 1,412 | MCP + Runtime AI |
| https://github.com/The1Studio/theone-training-skills | 55 | Training skills |
| https://github.com/nowsprinting/claude-code-settings-for-unity | 36 | Settings reference |
| https://github.com/The1Studio/the1-unity-claude-agents | 19 | Multi-agent system |
| https://github.com/Nice-Wolf-Studio/unity-claude-skills | 3 | 35 documentation skills |

### Unreal
| Repo | Stars | Purpose |
|------|-------|---------|
| https://github.com/chongdashu/unreal-mcp | 1,610 | MCP server (primary) |
| https://github.com/kvick-games/UnrealMCP | 544 | MCP server |
| https://github.com/prajwalshettydev/UnrealGenAISupport | 491 | Multi-provider LLM + MCP |
| https://github.com/Natfii/UnrealClaude | 337 | Claude CLI in UE5.7 editor |
| https://github.com/ayeletstudioindia/unreal-analyzer-mcp | 150 | UE5 analysis MCP |
| https://github.com/runeape-sats/unreal-mcp | 44 | MCP server (alpha) |
| https://github.com/mirno-ehf/ue5-mcp | 18 | Blueprint editing MCP |
| https://github.com/DSTN2000/claude-unreal-engine-skill | 16 | UE skill |
| https://github.com/GuangminJu/UnrealSkills | 9 | UE skills collection |
| https://github.com/jl-codes/unreal-5-mcp | 8 | UE5 MCP |

### Meta/Multi-Engine
| Repo | Stars | Purpose |
|------|-------|---------|
| https://github.com/Donchitos/Claude-Code-Game-Studios | 1,152 | 48-agent studio framework |
| https://github.com/MubarakHAlketbi/game-asset-mcp | 122 | Asset generation MCP |
| https://github.com/abagames/claude-one-button-game-creation | 46 | One-prompt game creation |
| https://github.com/OpusGameLabs/game-creator | 15 | Phaser/ThreeJS plugin |
| https://github.com/brendanlong/claude-code-plays-text-games | 11 | Text game MCP |
| https://github.com/HermeticOrmus/claude-code-game-development | 2 | Learning resource |
| https://github.com/hiddenpeopleclub/claude-code-plugins | 0 | C++ game dev plugins |
| https://github.com/douglance/stdb-skills | 0 | SpacetimeDB skills |

### Reference (Awesome Lists, Guides, Toolkits)
| Repo | Purpose |
|------|---------|
| https://github.com/hesreallyhim/awesome-claude-code | Curated Claude Code resources |
| https://github.com/rohitg00/awesome-claude-code-toolkit | 135 agents, 35 skills, 150+ plugins |
| https://github.com/VoltAgent/awesome-claude-code-subagents | 100+ subagents including game-developer |
| https://github.com/ComposioHQ/awesome-claude-skills | Curated skills list |
| https://github.com/wesammustafa/Claude-Code-Everything-You-Need-to-Know | Comprehensive guide |
| https://github.com/FlorianBruniaux/claude-code-ultimate-guide | Ultimate guide |
| https://github.com/davila7/claude-code-templates | CLI tool for templates |
| https://github.com/abhishekray07/claude-md-templates | CLAUDE.md best practices |

---

## Sources

### Articles & Blog Posts
- [CLAUDE.md for Game Devs](https://www.mrphilgames.com/blog/claude-md-for-game-devs) -- Seven-section template framework
- [Why AI Writes Better Game Code in Godot Than in Unity](https://dev.to/mistyhx/why-ai-writes-better-game-code-in-godot-than-in-unity-10hf) -- File format analysis
- [Building an RTS in Godot with Claude](https://dev.to/datadeer/part-1-building-an-rts-in-godot-what-if-claude-writes-all-code-49f9) -- Experience report
- [I Ran a 5-Agent Game Studio](https://dev.to/yurukusa/i-ran-a-5-agent-game-studio-with-claude-code-teams-2lpk) -- Agent Teams field test
- [Multiplayer Game in 30 Minutes](https://spacetimedb.com/blog/building-with-claude-code) -- SpacetimeDB + Claude Code
- [Coding Classic Arcade Games with Claude](https://julsimon.medium.com/coding-classic-arcade-games-with-claude-ff755014ccce) -- 9 games in 4 hours
- [Claude Game Development Guide](https://gamedevaihub.com/claude-game-development-guide/) -- Complete guide for Unity/Godot/Unreal
- [Best AI Tools for Godot](https://ziva.sh/blogs/best-ai-tools-for-godot-game-engine) -- Tool comparison
- [Claude Code Agent Teams Guide](https://claudefa.st/blog/guide/agents/agent-teams) -- Setup guide
- [Writing a Good CLAUDE.md](https://www.humanlayer.dev/blog/writing-a-good-claude-md) -- Keep under 80 lines

### Hacker News Discussions
- [Show HN: Claude Code skills that build complete Godot games](https://news.ycombinator.com/item?id=47400868)
- [Show HN: 3D web multiplayer game with Claude Code](https://news.ycombinator.com/item?id=46639408)

### Game Jams
- [2025 Vibe Coding Game Jam](https://jam.pieter.com/) -- 10,000+ submissions, 80%+ AI-coded
- [Gamedev.js Jam 2026](https://gamedevjs.com/jam/2026/) -- Web games, April 2026
