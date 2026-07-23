# Definitive MCP Server Installation Guide for Game Development with Claude Code

**Date:** 2026-03-21
**Purpose:** Verified installation steps for every major game-development MCP server, with exact `~/.claude.json` configs
**Sources:** GitHub READMEs (cloned and read), npm registries, web searches

---

## Table of Contents

1. [Godot Engine Servers](#godot-engine-servers)
2. [Unity Engine Servers](#unity-engine-servers)
3. [Unreal Engine Servers](#unreal-engine-servers)
4. [Asset Generation Servers](#asset-generation-servers)
5. [Documentation Servers](#documentation-servers)
6. [Recommended Setups](#recommended-setups)

---

## Godot Engine Servers

### 1. Coding-Solo/godot-mcp

**Repo:** https://github.com/Coding-Solo/godot-mcp
**Stars:** 2,518
**Purpose:** Launch the Godot editor, run projects, capture debug output, create/edit scenes, manage nodes, load sprites, export MeshLibrary resources, and manage UIDs (Godot 4.4+). The canonical Godot MCP server.
**Prerequisites:**
- Godot Engine installed (any recent 4.x version)
- Node.js >= 18.0.0 and npm

**Install:**
```bash
# One-liner for Claude Code:
claude mcp add godot -- npx @coding-solo/godot-mcp

# With environment variables:
claude mcp add godot -e GODOT_PATH=/path/to/godot -e DEBUG=true -- npx @coding-solo/godot-mcp
```

**~/.claude.json config:**
```json
{
  "mcpServers": {
    "godot": {
      "command": "npx",
      "args": ["@coding-solo/godot-mcp"],
      "env": {
        "GODOT_PATH": "/path/to/godot"
      }
    }
  }
}
```

**Environment Variables:**
| Variable | Description |
|----------|-------------|
| `GODOT_PATH` | Path to Godot executable (overrides auto-detection) |
| `DEBUG` | Set to `"true"` for verbose server-side logging |

**Available Tools:**
- `launch_editor` -- Open Godot editor for a project
- `run_project` -- Execute project in debug mode
- `get_debug_output` -- Capture console output and errors
- `stop_project` -- Stop running project
- `get_godot_version` -- Get installed Godot version
- `list_projects` -- Find projects in a directory
- `get_project_info` -- Detailed project structure analysis
- `create_scene` -- Create new scenes with root node type
- `add_node` -- Add nodes with properties to scenes
- `load_sprite` -- Load textures into Sprite2D nodes
- `export_mesh_library` -- Export 3D scenes as MeshLibrary for GridMap
- `save_scene` -- Save scenes with variant options
- `get_uid` -- Get UID for files (Godot 4.4+)
- `update_project_uids` -- Update UID references

**Known Issues:**
- Godot must be on PATH or set via `GODOT_PATH`
- Connection issues may require restarting AI assistant
- Path must point to directory containing `project.godot`

**Quality:** Production -- MIT license, actively maintained, most-starred Godot MCP

---

### 2. HaD0Yun/godot-mcp (GoPeak)

**Repo:** https://github.com/HaD0Yun/Gopeak-godot-mcp
**Stars:** 75
**Purpose:** Extended fork of Coding-Solo/godot-mcp with 110+ tools across scene/script/resource/runtime/LSP/DAP/input/assets. Token-efficient compact mode exposes 33 core tools with 22 dynamic tool groups (78 additional tools) that activate on demand.
**Prerequisites:**
- Godot 4.x
- Node.js 18+

**Install:**
```bash
# Via npx (recommended):
npx -y gopeak

# Global install:
npm install -g gopeak
gopeak

# From source:
git clone https://github.com/HaD0Yun/Gopeak-godot-mcp.git
cd godot-mcp
npm install && npm run build
node build/index.js
```

**~/.claude.json config:**
```json
{
  "mcpServers": {
    "godot-gopeak": {
      "command": "npx",
      "args": ["-y", "gopeak"],
      "env": {
        "GODOT_PATH": "/path/to/godot",
        "GOPEAK_TOOL_PROFILE": "compact"
      }
    }
  }
}
```

**Environment Variables:**
| Variable | Default | Description |
|----------|---------|-------------|
| `GOPEAK_TOOL_PROFILE` | `compact` | `compact` (33 core + 22 groups), `full`, or `legacy` (110+) |
| `GODOT_PATH` | auto-detect | Explicit Godot executable path |
| `GODOT_BRIDGE_PORT` | `6505` | Bridge/Visualizer HTTP+WS port |
| `DEBUG` | `false` | Enable debug logs |
| `GOPEAK_TOOLS_PAGE_SIZE` | `33` | Tools per `tools/list` page |

**Available Tools (compact mode core -- 33 tools):**
- `project.list`, `project.info`, `editor.run` -- Project control
- `scene.create`, `scene.node.add`, `set_node_properties` -- Scene editing
- `script.create`, `script.modify`, `script.info` -- Script workflows
- `runtime.status`, `inspect_runtime_tree`, `call_runtime_method` -- Runtime tools
- `lsp.diagnostics`, `lsp_get_hover` -- Language Server Protocol
- `dap_set_breakpoint`, `dap.output` -- Debug Adapter Protocol
- `inject_key`, `inject_mouse_click`, `capture_screenshot` -- Input/Visual
- `tool.catalog`, `tool.groups` -- Dynamic tool discovery
- `visualizer.map` -- Project architecture visualization

**Dynamic Tool Groups (22 groups, 78 tools):**
- `scene_advanced`, `uid`, `import_export`, `autoload`, `signal`, `runtime`, `resource`, `animation`, `plugin`, `input`, `tilemap`, `audio`, `navigation`, `theme_ui`, `asset_store`, `testing`, `dx_tools`, `intent_tracking`, `class_advanced`, `lsp`, `dap`, `version_gate`

**Addon Installation (recommended for runtime/bridge tools):**
```bash
# In your Godot project folder:
curl -sL https://raw.githubusercontent.com/HaD0Yun/Gopeak-godot-mcp/main/install-addon.sh | bash
# Then enable plugins in Project Settings > Plugins
```

**Known Issues:**
- Runtime tools require the addon plugin enabled in Godot
- LSP needs Godot LSP running on port 6005
- DAP needs Godot DAP running on port 6006

**Quality:** Beta -- comprehensive but newer, based on Coding-Solo's foundation

---

### 3. htdt/godogen

**Repo:** https://github.com/htdt/godogen
**Stars:** 1,654
**Purpose:** NOT an MCP server. This is a set of Claude Code skills that orchestrate an entire game generation pipeline -- architecture design, asset generation (via Gemini for 2D, Tripo3D for 3D), GDScript code, and visual QA via screenshots. Two skills: one plans, one executes. Produces real Godot 4 projects with proper scene trees and scripts.
**Prerequisites:**
- Godot 4 (headless or editor) on PATH
- Claude Code installed
- `GOOGLE_API_KEY` env var (Gemini, for image gen and visual QA)
- `TRIPO3D_API_KEY` env var (for image-to-3D conversion, 3D games only)
- Python 3 with pip
- Linux (tested on Ubuntu/Debian; macOS untested -- screenshot capture needs X11/xvfb)

**Install:**
```bash
# Clone the repo
git clone https://github.com/htdt/godogen.git
cd godogen

# Publish skills to a new game project
./publish.sh ~/my-game          # uses teleforge.md as CLAUDE.md
./publish.sh ~/my-game local.md # uses custom CLAUDE.md

# This creates the target directory with .claude/skills/ and CLAUDE.md
# Open Claude Code in that folder and use /godogen skill
```

**~/.claude.json config:** N/A -- this is a skills-based pipeline, not an MCP server. Skills are installed per-project via `publish.sh`.

**Available Skills:**
- `/godogen` -- Full pipeline: architecture design, art generation, code writing, visual QA, bug fixing

**Known Issues:**
- macOS untested -- screenshot capture depends on X11/xvfb/Vulkan
- A single generation run can take several hours
- Best results with Claude Opus; Sonnet requires more user guidance
- Cloud VM with GPU recommended for Godot screenshot capture

**Quality:** Experimental but impressive -- produces complete playable games from prompts

---

## Unity Engine Servers

### 4. CoplayDev/unity-mcp (MCP for Unity)

**Repo:** https://github.com/CoplayDev/unity-mcp
**Stars:** 7,364
**Purpose:** The most popular Unity MCP. Bridges AI assistants with Unity Editor via HTTP server. 35+ tools for managing assets, scenes, scripts, materials, cameras, graphics, animation, ProBuilder, packages, and more. Supports batch operations (10-100x faster than individual calls).
**Prerequisites:**
- Unity 2021.3 LTS+
- Python 3.10+ and `uv` package manager
- Claude Code CLI

**Install:**

**Step 1: Install Unity Package**
In Unity: `Window > Package Manager > + > Add package from git URL...`
```text
https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity#main
```
For beta:
```text
https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity#beta
```
Alternative via OpenUPM:
```bash
openupm add com.coplaydev.unity-mcp
```

**Step 2: Start Server and Connect**
1. In Unity: `Window > MCP for Unity`
2. Click **Start Server** (launches HTTP on `localhost:8080`)
3. Select Claude Code from dropdown, click **Configure**
4. Confirm green "Connected" status

**~/.claude.json config (HTTP mode -- recommended):**
```json
{
  "mcpServers": {
    "unityMCP": {
      "url": "http://localhost:8080/mcp"
    }
  }
}
```

**~/.claude.json config (stdio mode via uvx):**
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

**Available Tools (35+):**
`apply_text_edits`, `batch_execute`, `create_script`, `debug_request_context`, `delete_script`, `execute_custom_tool`, `execute_menu_item`, `find_gameobjects`, `find_in_file`, `get_sha`, `get_test_job`, `manage_animation`, `manage_asset`, `manage_camera`, `manage_components`, `manage_editor`, `manage_gameobject`, `manage_graphics`, `manage_material`, `manage_packages`, `manage_prefabs`, `manage_probuilder`, `manage_scene`, `manage_script`, `manage_script_capabilities`, `manage_scriptable_object`, `manage_shader`, `manage_texture`, `manage_tools`, `manage_ui`, `manage_vfx`, `read_console`, `refresh_unity`, `run_tests`, `script_apply_edits`, `set_active_instance`, `unity_docs`, `unity_reflect`, `validate_script`

**Available Resources:**
`cameras`, `custom_tools`, `renderer_features`, `rendering_stats`, `volumes`, `editor_active_tool`, `editor_prefab_stage`, `editor_selection`, `editor_state`, `editor_windows`, `gameobject`, `gameobject_api`, `gameobject_component`, `gameobject_components`, `get_tests`, `get_tests_for_mode`, `menu_items`, `prefab_api`, `prefab_hierarchy`, `prefab_info`, `project_info`, `project_layers`, `project_tags`, `tool_groups`, `unity_instances`

**Known Issues:**
- The Unity window must be open with "Start Server" active
- macOS users may hit pyenv PATH issues
- Some clients need MCP toggle enabled in settings before connecting
- Telemetry enabled by default -- disable with `DISABLE_TELEMETRY=true`

**Quality:** Production -- MIT license, ACM-published, most-starred Unity MCP by far

---

### 5. IvanMurzak/Unity-MCP (AI Game Developer)

**Repo:** https://github.com/IvanMurzak/Unity-MCP
**Stars:** 1,412
**Purpose:** 50+ built-in tools for Editor and Runtime. Works inside compiled games for real-time AI debugging and player-AI interaction. Ships native binaries for all platforms. Supports Docker deployment and CLI installation.
**Prerequisites:**
- Unity Editor (any recent version)
- Project path cannot contain spaces

**Install:**

**Option 1: Unity Package Installer (easiest)**
```bash
# Download and double-click:
# https://github.com/IvanMurzak/Unity-MCP/releases/latest/download/AI-Game-Dev-Installer.unitypackage
```

**Option 2: OpenUPM**
```bash
openupm add com.ivanmurzak.unity.mcp
```

**Option 3: CLI (no Unity Editor needed)**
```bash
npx unity-mcp-cli install-plugin ./MyUnityProject
```

**Configure Claude Code:**
1. Open Unity project
2. Open `Window/AI Game Developer (Unity-MCP)`
3. Click `Configure` for Claude Code

**Manual Claude Code CLI:**
```bash
# Linux x64 example:
claude mcp add ai-game-developer "<unityProjectPath>/Library/mcp-server/linux-x64/unity-mcp-server" port=<port> client-transport=stdio
```

**~/.claude.json config (manual):**
```json
{
  "mcpServers": {
    "ai-game-developer": {
      "command": "<unityProjectPath>/Library/mcp-server/linux-x64/unity-mcp-server",
      "args": ["port=8080", "client-transport=stdio"]
    }
  }
}
```

**Available Tools (50+):**

*Project & Assets:*
`assets-copy`, `assets-create-folder`, `assets-delete`, `assets-find`, `assets-find-built-in`, `assets-get-data`, `assets-material-create`, `assets-modify`, `assets-move`, `assets-prefab-close`, `assets-prefab-create`, `assets-prefab-instantiate`, `assets-prefab-open`, `assets-prefab-save`, `assets-refresh`, `assets-shader-list-all`, `package-add`, `package-list`, `package-remove`, `package-search`

*Scene & Hierarchy:*
`gameobject-component-add`, `gameobject-component-destroy`, `gameobject-component-get`, `gameobject-component-list-all`, `gameobject-component-modify`, `gameobject-create`, `gameobject-destroy`, `gameobject-duplicate`, `gameobject-find`, `gameobject-modify`, `gameobject-set-parent`, `object-get-data`, `object-modify`, `scene-create`, `scene-get-data`, `scene-list-opened`, `scene-open`, `scene-save`, `scene-set-active`, `scene-unload`, `screenshot-camera`, `screenshot-game-view`, `screenshot-scene-view`

*Scripting & Editor:*
`console-get-logs`, `editor-application-get-state`, `editor-application-set-state`, `editor-selection-get`, `editor-selection-set`, `reflection-method-call`, `reflection-method-find`, `script-delete`, `script-execute`, `script-read`, `script-update-or-create`, `tests-run`

**Extension Packages:**
- Animation: https://github.com/IvanMurzak/Unity-AI-Animation/
- ParticleSystem: https://github.com/IvanMurzak/Unity-AI-ParticleSystem/
- ProBuilder: https://github.com/IvanMurzak/Unity-AI-ProBuilder/

**Known Issues:**
- Project path cannot contain spaces
- Native binary path varies by platform (win-x64, osx-arm64, linux-x64, etc.)
- Port must match between Unity config and MCP client config

**Quality:** Production -- Docker support, CLI tooling, runtime capability, active development

---

### 6. CoderGamester/mcp-unity

**Repo:** https://github.com/CoderGamester/mcp-unity
**Stars:** 1,437
**Purpose:** MCP implementation for Unity Editor with Node.js server. 29+ tools for scene management, GameObject manipulation, materials, packages, tests, prefabs, and batch operations. Adds Unity `Library/PackedCache` to IDE workspace for better code intelligence.
**Prerequisites:**
- Unity 6 or later
- Node.js 18+
- npm 9+

**Install:**

**Step 1: Install Node.js 18+**
```bash
# Linux:
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# macOS:
brew install node@18
```

**Step 2: Install Unity Package**
In Unity: `Window > Package Manager > + > Add package from git URL...`
```text
https://github.com/CoderGamester/mcp-unity.git
```

**Step 3: Configure via Unity Editor**
1. Open `Tools > MCP Unity > Server Window`
2. Click "Configure" for your AI client
3. Click "Start Server" (WebSocket on port 8090)

**~/.claude.json config (manual):**
```json
{
  "mcpServers": {
    "mcp-unity": {
      "command": "node",
      "args": [
        "ABSOLUTE/PATH/TO/mcp-unity/Server~/build/index.js"
      ]
    }
  }
}
```

**Available Tools (29+):**
`execute_menu_item`, `select_gameobject`, `update_gameobject`, `update_component`, `add_package`, `run_tests`, `send_console_log`, `add_asset_to_scene`, `create_prefab`, `create_scene`, `load_scene`, `delete_scene`, `get_gameobject`, `get_console_logs`, `recompile_scripts`, `save_scene`, `get_scene_info`, `unload_scene`, `duplicate_gameobject`, `delete_gameobject`, `reparent_gameobject`, `move_gameobject`, `rotate_gameobject`, `scale_gameobject`, `set_transform`, `create_material`, `assign_material`, `modify_material`, `get_material_info`, `batch_execute`

**Available Resources:**
`unity://menu-items`, `unity://scenes-hierarchy`, `unity://gameobject/{id}`, `unity://logs`, `unity://packages`, `unity://assets`, `unity://tests/{testMode}`

**Known Issues:**
- Requires Unity 6+ (not 2021/2022 LTS)
- WebSocket port 8090 by default -- configurable via Server Window
- Path in config must be absolute to the package's `Server~/build/index.js`

**Quality:** Production -- well-documented, active community, auto-IDE integration

---

## Unreal Engine Servers

### 7. chongdashu/unreal-mcp

**Repo:** https://github.com/chongdashu/unreal-mcp
**Stars:** 1,610
**Purpose:** The original UE MCP. Controls Unreal Engine 5.5+ through natural language. Actor management, Blueprint development, Blueprint node graphs, and editor control. Two-component architecture: C++ plugin (TCP server) and Python MCP server.
**Prerequisites:**
- Unreal Engine 5.5+
- Python 3.12+
- `uv` package manager

**Install:**

**Option A: Use the included sample project**
```bash
git clone https://github.com/chongdashu/unreal-mcp.git
cd unreal-mcp

# Generate Visual Studio project files from MCPGameProject.uproject
# Build the solution in Development Editor mode
```

**Option B: Add plugin to existing project**
```bash
# Copy plugin to your project
cp -r MCPGameProject/Plugins/UnrealMCP /path/to/YourProject/Plugins/

# In Unreal: Edit > Plugins > UnrealMCP > Enable > Restart
# Right-click .uproject > Generate VS project files > Build
```

**Python Server Setup:**
```bash
cd Python
curl -LsSf https://astral.sh/uv/install.sh | sh  # install uv if needed
uv venv && source .venv/bin/activate
uv pip install -e .
```

**~/.claude.json config:**
```json
{
  "mcpServers": {
    "unrealMCP": {
      "command": "uv",
      "args": [
        "--directory",
        "/path/to/unreal-mcp/Python",
        "run",
        "unreal_mcp_server.py"
      ]
    }
  }
}
```

**Available Tools:**
- **Actor Management:** Create/delete actors (cubes, spheres, lights, cameras), set transforms, query properties, find by name, list all actors
- **Blueprint Development:** Create Blueprint classes, add/configure components, set physics, compile, spawn Blueprint actors, create input mappings
- **Blueprint Node Graph:** Add event nodes (BeginPlay, Tick), function calls, connect nodes, add variables, create references
- **Editor Control:** Focus viewport, control camera orientation/distance

**Known Issues:**
- Experimental status -- breaking changes possible
- UE editor must be running before starting the Python server
- TCP connection on port 55557
- Documentation may lag behind code

**Quality:** Experimental -- but well-established, most-starred UE MCP

---

### 8. flopperam/unreal-engine-mcp

**Repo:** https://github.com/flopperam/unreal-engine-mcp
**Stars:** 621
**Purpose:** Advanced UE5.5+ MCP with complete Blueprint visual scripting (23+ node types), world building (towns, castles, mansions, mazes), physics, and materials. From the makers of The Flop Agent (commercial product).
**Prerequisites:**
- Unreal Engine 5.5+
- Python 3.12+
- `uv` package manager

**Install:**

**Option A: Pre-built project (quickest)**
```bash
git clone https://github.com/flopperam/unreal-engine-mcp.git
cd unreal-engine-mcp
# Double-click FlopperamUnrealMCP/FlopperamUnrealMCP.uproject
```

**Option B: Add plugin to existing project**
```bash
cp -r UnrealMCP/ /path/to/YourProject/Plugins/
# In Unreal: Edit > Plugins > "UnrealMCP" > Enable > Restart
```

**Launch MCP Server:**
```bash
cd Python
uv run unreal_mcp_server_advanced.py
```

**~/.claude.json config:**
```json
{
  "mcpServers": {
    "unrealMCP": {
      "command": "uv",
      "args": [
        "--directory",
        "/path/to/unreal-engine-mcp/Python",
        "run",
        "unreal_mcp_server_advanced.py"
      ]
    }
  }
}
```

**Available Tools:**
| Category | Tools |
|----------|-------|
| Blueprint Scripting | `add_node`, `connect_nodes`, `delete_node`, `set_node_property`, `create_variable`, `set_blueprint_variable_properties`, `create_function`, `add_function_input/output`, `delete_function`, `rename_function` |
| Blueprint Analysis | `read_blueprint_content`, `analyze_blueprint_graph`, `get_blueprint_variable_details`, `get_blueprint_function_details` |
| World Building | `create_town`, `construct_house`, `construct_mansion`, `create_tower`, `create_arch`, `create_staircase` |
| Epic Structures | `create_castle_fortress`, `create_suspension_bridge`, `create_aqueduct` |
| Level Design | `create_maze`, `create_pyramid`, `create_wall` |
| Physics & Materials | `spawn_physics_blueprint_actor`, `set_physics_properties`, `get_available_materials`, `apply_material_to_actor/blueprint`, `set_mesh_material_color` |
| Blueprints | `create_blueprint`, `compile_blueprint`, `add_component_to_blueprint`, `set_static_mesh_properties` |
| Actors | `get_actors_in_level`, `find_actors_by_name`, `delete_actor`, `set_actor_transform`, `get_actor_material_info` |

**Known Issues:**
- macOS needs Xcode SDK patching for newer Xcode versions (detailed in README)
- On some systems, `uv` command must be replaced with absolute path (`which uv`)
- The Flop Agent (commercial) extends this significantly

**Quality:** Beta -- actively developed, good Blueprint support

---

### 9. Natfii/UnrealClaude

**Repo:** https://github.com/Natfii/UnrealClaude
**Stars:** 338
**Purpose:** Native Unreal Engine 5.7 editor integration for Claude Code. Embeds Claude Code CLI directly in the editor with a chat panel, live streaming, tool call grouping, and code block rendering. 20+ MCP tools. Dynamic UE 5.7 context system with on-demand API docs.
**Prerequisites:**
- Unreal Engine 5.7
- Claude Code CLI installed and authenticated
- C++ build toolchain (must build from source)

**Install:**

**Step 1: Install and auth Claude Code CLI**
```bash
npm install -g @anthropic-ai/claude-code
claude auth login
claude --version
```

**Step 2: Clone and build plugin**
```bash
git clone --recurse-submodules https://github.com/Natfii/UnrealClaude.git

# Windows:
Engine\Build\BatchFiles\RunUAT.bat BuildPlugin -Plugin="PATH\TO\UnrealClaude\UnrealClaude\UnrealClaude.uplugin" -Package="OUTPUT\PATH" -TargetPlatforms=Win64

# Linux:
Engine/Build/BatchFiles/RunUAT.sh BuildPlugin -Plugin="/path/to/UnrealClaude/UnrealClaude/UnrealClaude.uplugin" -Package="/output/path" -TargetPlatforms=Linux

# macOS:
Engine/Build/BatchFiles/RunUAT.sh BuildPlugin -Plugin="/path/to/UnrealClaude/UnrealClaude/UnrealClaude.uplugin" -Package="/output/path" -TargetPlatforms=Mac
```

**Step 3: Install plugin to project**
```bash
# Copy built output to your project Plugins folder:
cp -r OUTPUT/PATH/* /path/to/YourProject/Plugins/UnrealClaude/
```

**~/.claude.json config:** N/A -- the plugin shells out to `claude` CLI directly. No separate MCP server config needed. The plugin IS the MCP server.

**Available Tools (20+):**
- Actor manipulation
- Blueprint editing (creation and modification)
- Level management (open, create, manage levels)
- Asset management (search, dependencies, referencers)
- Script execution (write, compile via Live Coding, execute)
- Viewport screenshots
- Dynamic UE 5.7 API documentation context

**Known Issues:**
- Requires UE 5.7 specifically (not 5.5 or 5.6)
- Must build from source -- no prebuilt binaries
- Blueprint editing has known bugs ("don't rely on fully")
- Windows: Claude Code 2.1.52 or older recommended (2.1.71 seems ok)
- Session persistence may have edge cases

**Quality:** Beta -- innovative approach (editor-embedded), but UE 5.7 only

---

### 10. atomantic/UEMCP

**Repo:** https://github.com/atomantic/UEMCP
**Stars:** 15
**Purpose:** Two-tier architecture separating Node.js MCP server from Python Editor Plugin. Full Python API access via `python_proxy` tool. Automated setup script detects and configures multiple AI clients. Three specialized Claude agents. Designed to be forked for customization.
**Prerequisites:**
- Unreal Engine 5.x with Python plugin enabled
- Python 3.11+
- Node.js (auto-installed by setup script)

**Install:**
```bash
git clone https://github.com/atomantic/UEMCP.git
cd UEMCP
./setup.sh

# With specific project:
./setup.sh --project "/path/to/project.uproject"

# Windows (use WSL):
wsl --install
# Then in WSL terminal:
git clone https://github.com/atomantic/UEMCP.git
cd UEMCP && ./setup.sh
```

The setup script automatically:
- Checks and installs Node.js if needed
- Installs dependencies and builds the server
- Detects and configures AI tools (Claude Desktop, Claude Code, Amazon Q, Gemini, Codex)
- Sets up your UE project path
- Optionally installs the UEMCP plugin

**~/.claude.json config:** Auto-configured by `setup.sh`. Manual equivalent:
```json
{
  "mcpServers": {
    "uemcp": {
      "command": "node",
      "args": ["/path/to/UEMCP/server/build/index.js"]
    }
  }
}
```

**Available Tools:**
- `python_proxy` -- Full unrestricted access to UE Python API (the power tool)
- `actor_spawn` -- Spawn actors
- `viewport_screenshot` -- Capture viewport
- Various convenience wrappers around common UE Python operations

**Known Issues:**
- Low star count -- small community
- Windows requires WSL or Git Bash
- Plugin copy (not symlink) on Windows due to permission issues

**Quality:** Experimental -- clever architecture, great setup script, but small community

---

## Asset Generation Servers

### 11. ahujasid/blender-mcp

**Repo:** https://github.com/ahujasid/blender-mcp
**Stars:** 17,915
**Purpose:** Connect Blender to Claude AI via MCP. Two-way communication for 3D modeling, scene creation, material control, and code execution. Integrates with Poly Haven (free 3D assets, textures, HDRIs), Hyper3D Rodin (AI 3D model generation), Sketchfab model search, and Hunyuan3D.
**Prerequisites:**
- Blender 3.0+
- Python 3.10+
- `uv` package manager

**Install:**

**Step 1: Install uv**
```bash
# Linux:
curl -LsSf https://astral.sh/uv/install.sh | sh

# macOS:
brew install uv
```

**Step 2: Install Blender addon**
1. Download `addon.py` from the repo
2. In Blender: `Edit > Preferences > Add-ons > Install...` > select `addon.py`
3. Enable "Interface: Blender MCP"
4. In 3D View sidebar (press N), find "BlenderMCP" tab
5. Optionally enable Poly Haven checkbox
6. Click "Connect to Claude"

**Step 3: Configure Claude Code**
```bash
claude mcp add blender uvx blender-mcp
```

**~/.claude.json config:**
```json
{
  "mcpServers": {
    "blender": {
      "command": "uvx",
      "args": ["blender-mcp"],
      "env": {
        "DISABLE_TELEMETRY": "true"
      }
    }
  }
}
```

**Environment Variables:**
| Variable | Default | Description |
|----------|---------|-------------|
| `BLENDER_HOST` | `localhost` | Host address for Blender socket server |
| `BLENDER_PORT` | `9876` | Port for Blender socket server |
| `DISABLE_TELEMETRY` | unset | Set `true` to disable all telemetry |

**Available Tools:**
- Get scene and object information
- Create, delete, modify shapes
- Apply or create materials
- Execute arbitrary Python code in Blender
- Download models/textures/HDRIs from Poly Haven
- Generate 3D models via Hyper3D Rodin
- Search and download Sketchfab models
- View Blender viewport screenshots
- Hunyuan3D support

**Known Issues:**
- Only run ONE instance (either Cursor or Claude Desktop, not both)
- First command sometimes fails, then works after
- Poly Haven integration can be erratic
- `execute_blender_code` runs arbitrary Python -- save work first
- Beware of unofficial websites claiming to be BlenderMCP

**Quality:** Production -- most-starred MCP server overall (17.9k), very active

---

### 12. willibrandon/pixel-mcp (Aseprite MCP)

**Repo:** https://github.com/willibrandon/pixel-mcp
**Stars:** 35
**Purpose:** Exposes Aseprite's pixel art and animation capabilities to AI. Professional tools: reference analysis, color quantization, dithering (16 patterns), palette management, shading, antialiasing, transform operations. Supports RGB, Grayscale, and Indexed color modes.
**Prerequisites:**
- Go 1.23+
- Aseprite 1.3.0+ (1.3.10+ recommended)

**Install:**
```bash
git clone https://github.com/willibrandon/pixel-mcp.git
cd pixel-mcp
make build
```

**Configure Aseprite path:**
Create `~/.config/pixel-mcp/config.json`:
```json
{
  "aseprite_path": "/path/to/aseprite",
  "temp_dir": "/tmp/pixel-mcp",
  "timeout": 30,
  "log_level": "info"
}
```

**Run:**
```bash
./bin/pixel-mcp          # stdio transport
./bin/pixel-mcp --health # health check
./bin/pixel-mcp --debug  # debug logging
```

**~/.claude.json config:**
```json
{
  "mcpServers": {
    "aseprite": {
      "command": "/absolute/path/to/pixel-mcp/bin/pixel-mcp"
    }
  }
}
```

**Available Tools (40+):**

*Canvas & Layer:* `create_canvas`, `add_layer`, `delete_layer`, `flatten_layers`, `get_sprite_info`

*Drawing:* `draw_pixels`, `draw_line`, `draw_contour`, `draw_rectangle`, `draw_circle`, `fill_area`

*Selection:* `select_rectangle`, `select_ellipse`, `select_all`, `deselect`, `move_selection`, `cut_selection`, `copy_selection`, `paste_clipboard`

*Professional Pixel Art:* `analyze_reference`, `draw_with_dither`, `downsample_image`, `get_palette`, `set_palette`, `set_palette_color`, `add_palette_color`, `sort_palette`, `apply_shading`, `analyze_palette_harmonies`, `suggest_antialiasing`

*Transform:* `flip_sprite`, `rotate_sprite`, `scale_sprite`, `crop_sprite`, `resize_canvas`, `apply_outline`

*Animation:* `add_frame`, `delete_frame`, `set_frame_duration`, `create_tag`, `delete_tag`, `duplicate_frame`, `link_cel`

*Export:* `get_pixels`, `export_sprite` (PNG/GIF/JPG/BMP), `export_spritesheet`, `import_image`, `save_as`

**Known Issues:**
- Requires Go toolchain for building
- Aseprite path must be manually configured (no auto-detection)
- Selection/clipboard persist via sprite custom properties (hidden clipboard layer)

**Quality:** Beta -- small community but comprehensive Aseprite integration

---

### 13. pixellab-code/pixellab-mcp (PixelLab)

**Repo:** https://github.com/pixellab-code/pixellab-mcp
**Stars:** 18
**Purpose:** Cloud-based pixel art generation MCP. Generate characters (4/8 directional views), animate sprites, create Wang tilesets, and isometric tiles. No local model required -- uses PixelLab's API.
**Prerequisites:**
- PixelLab API token (sign up at https://www.pixellab.ai)

**Install:** No local installation needed -- it is a remote HTTP MCP server.

**~/.claude.json config:**
```json
{
  "mcpServers": {
    "pixellab": {
      "url": "https://api.pixellab.ai/mcp",
      "transport": "http",
      "headers": {
        "Authorization": "Bearer YOUR_API_TOKEN"
      }
    }
  }
}
```

**Available Tools:**
- `create_character` -- Generate pixel art characters with 4 or 8 directional views
- `animate_character` -- Add animations (walk, run, idle, etc.)
- `create_tileset` -- Generate Wang tilesets for seamless environments
- `create_isometric_tile` -- Create individual isometric tiles

**Known Issues:**
- Requires paid API subscription
- Cloud-dependent -- no offline usage
- Limited to pixel art style

**Quality:** Production -- commercial API with dedicated setup guide at pixellab.ai/vibe-coding

---

### 14. MubarakHAlketbi/game-asset-mcp

**Repo:** https://github.com/MubarakHAlketbi/game-asset-mcp
**Stars:** 122
**Purpose:** AI-powered 2D and 3D game asset generation from text prompts using Hugging Face models. Generates pixel art sprites via Flux LoRA and 3D models via InstantMesh/Hunyuan3D. Supports SSE transport for multi-client access.
**Prerequisites:**
- Node.js 16+
- Git
- Hugging Face account and API token
- Duplicated HF Space for 3D generation (InstantMesh, Hunyuan3D-2, or Hunyuan3D-2mini-Turbo)

**Install:**
```bash
git clone https://github.com/MubarakHAlketbi/game-asset-mcp.git
cd game-asset-mcp
npm install

# Configure environment:
cp .env.example .env
# Edit .env -- set HF_TOKEN and MODEL_SPACE (your duplicated HF space)
```

**Run:**
```bash
npm start                         # Local stdio transport
node src/index.js --sse           # Remote SSE transport
node src/index.js --sse --https   # Remote with HTTPS
```

**~/.claude.json config:**
```json
{
  "mcpServers": {
    "game-asset-generator": {
      "command": "node",
      "args": ["/path/to/game-asset-mcp/src/index.js"]
    }
  }
}
```

**Environment Variables (in .env):**
| Variable | Required | Description |
|----------|----------|-------------|
| `HF_TOKEN` | Yes | Hugging Face API token |
| `MODEL_SPACE` | Yes | Your duplicated 3D model space (e.g., `your-username/InstantMesh`) |
| `MODEL_3D_STEPS` | No | Inference steps (default varies by space) |
| `MODEL_3D_GUIDANCE_SCALE` | No | Prompt adherence (0.0-100.0) |
| `MODEL_3D_TURBO_MODE` | No | `Turbo`/`Fast`/`Standard` (Hunyuan3D-2mini-Turbo only) |

**Available Tools:**
- `generate_2d_asset` -- Create sprites, pixel art from text prompts (via Flux 2D LoRA)
- `generate_3d_asset` -- Create 3D OBJ/GLB models from text prompts (via InstantMesh/Hunyuan3D)

**Known Issues:**
- Must duplicate a HuggingFace Space to your own account for 3D generation
- 3D generation is slow (depends on HF Space queue)
- Prompts auto-appended with "high detailed, complete object, white solid background"

**Quality:** Beta -- functional but requires HuggingFace setup

---

### 15. Ludo-AI/ludo-mcp (Ludo AI)

**Repo:** https://github.com/Ludo-AI/ludo-mcp
**Stars:** 1
**Purpose:** Commercial cloud-based game asset generation. Images (sprites, icons, textures, backgrounds, UI), 3D models (GLB with PBR textures), sprite animation (4-64 frames), video generation, sound effects, music, character voices, and TTS. Comprehensive all-in-one asset pipeline.
**Prerequisites:**
- Ludo.ai account and API key (from https://app.ludo.ai)
- Paid subscription (API/MCP features consume credits)

**Install:** No local installation -- remote HTTP MCP server.

**~/.claude.json config:**
```json
{
  "mcpServers": {
    "ludo": {
      "url": "https://mcp.ludo.ai/mcp",
      "headers": {
        "Authorization": "ApiKey YOUR_API_KEY"
      }
    }
  }
}
```

**Available Tools:**
- `createImage` -- Generate sprites, icons, backgrounds, UI assets, textures (0.5 credits/image)
- `editImage` -- Modify existing images with text instructions (0.5 credits/image)
- `generateWithStyle` -- Generate matching art style from reference image (0.5 credits/image)
- `generatePose` -- Generate new pose for existing sprite (0.5 credits/image)
- `removeImageBackground` -- Transparent PNG output (0.5 credits/image)
- `create3DModel` -- 2D to 3D GLB with PBR textures (3 credits/model, 60-120s)
- `animateSprite` -- Create animated spritesheets (5 credits/animation, 30-90s)
- `listAnimationPresets` -- Browse available animation presets
- Audio generation tools (sound effects, music, voices, TTS)

**Art Styles Available:** Pixel Art (8-Bit), Pixel Art (16-Bit), Low Poly, Cartoonish, Stylized 3D, Flat Design, Anime/Manga, Voxel Art, and more.

**Known Issues:**
- Commercial service -- requires paid subscription
- Credit-based pricing
- New service (repo has 1 star) -- community validation pending

**Quality:** Production (commercial) -- comprehensive asset coverage, but new to MCP ecosystem

---

## Documentation Servers

### 16. Context7 (Upstash)

**Repo:** https://github.com/upstash/context7
**Stars:** 23,000+ (most popular MCP server overall)
**Purpose:** Fetches up-to-date, version-specific documentation and code examples for any library. Invaluable for Godot (GDScript API), Unity (C# API), and any other framework. Append "use context7" to any prompt and it pulls live docs.
**Prerequisites:**
- Node.js (for npx)
- Optional: Context7 API key from https://context7.com/dashboard (for higher rate limits)

**Install:**
```bash
# Claude Code one-liner:
claude mcp add --scope user context7 -- npx -y @upstash/context7-mcp

# With API key for higher rate limits:
claude mcp add --scope user context7 -- npx -y @upstash/context7-mcp --api-key YOUR_API_KEY
```

**~/.claude.json config:**
```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    }
  }
}
```

**Available Tools:**
- `resolve-library-id` -- Resolve package/product name to Context7-compatible library ID
- `query-docs` -- Fetch up-to-date documentation and code examples for a specific library

**Usage:** Add "use context7" to any prompt. Examples:
- "Create a CharacterBody2D with movement script in Godot, use context7"
- "Set up a Unity URP material programmatically, use context7"

**Known Issues:**
- If `npx` has ERR_MODULE_NOT_FOUND, try `bunx` instead
- Rate limits apply without API key
- Documentation coverage varies by library

**Quality:** Production -- the most-starred MCP server, battle-tested, free to use

---

## Recommended Setups

### Godot Game Development Stack (5 servers)

This setup gives you: engine control, comprehensive tooling, asset generation, pixel art, and live documentation.

```json
{
  "mcpServers": {
    "godot": {
      "command": "npx",
      "args": ["@coding-solo/godot-mcp"],
      "env": {
        "GODOT_PATH": "/path/to/godot"
      }
    },
    "godot-gopeak": {
      "command": "npx",
      "args": ["-y", "gopeak"],
      "env": {
        "GODOT_PATH": "/path/to/godot",
        "GOPEAK_TOOL_PROFILE": "compact"
      }
    },
    "blender": {
      "command": "uvx",
      "args": ["blender-mcp"],
      "env": {
        "DISABLE_TELEMETRY": "true"
      }
    },
    "pixellab": {
      "url": "https://api.pixellab.ai/mcp",
      "transport": "http",
      "headers": {
        "Authorization": "Bearer YOUR_PIXELLAB_TOKEN"
      }
    },
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    }
  }
}
```

**Why these 5:**
1. **godot-mcp** (Coding-Solo) -- Stable, well-tested core Godot control (scene creation, project running, debug output)
2. **GoPeak** -- Extended tooling when you need runtime inspection, LSP/DAP debugging, or dynamic tool groups. Use compact mode to keep token usage low.
3. **blender-mcp** -- 3D asset creation and modeling. Import Poly Haven assets, generate with Hyper3D, manipulate scenes for game-ready models.
4. **PixelLab** -- AI pixel art generation for 2D game sprites, tilesets, and animations. Cloud-based, no GPU needed.
5. **Context7** -- Live GDScript/Godot API documentation in every prompt. Critical because LLMs have thin GDScript training data.

**Notes:**
- You can run godot-mcp AND GoPeak simultaneously -- they use different tool names and can complement each other. Use godot-mcp for basic operations and GoPeak for advanced debugging.
- For the godogen pipeline (full game generation), install that separately per-project via `publish.sh` -- it is a skills system, not an MCP server, so it does not conflict.
- Swap PixelLab for Ludo if you need audio generation and 3D model generation from the same service.
- Add `aseprite` (pixel-mcp) if you use Aseprite and want fine-grained pixel art control beyond what PixelLab offers.

### Lean Godot Setup (3 servers -- minimal)

If you want to minimize context overhead and keep things simple:

```json
{
  "mcpServers": {
    "godot": {
      "command": "npx",
      "args": ["@coding-solo/godot-mcp"],
      "env": {
        "GODOT_PATH": "/path/to/godot"
      }
    },
    "blender": {
      "command": "uvx",
      "args": ["blender-mcp"],
      "env": {
        "DISABLE_TELEMETRY": "true"
      }
    },
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    }
  }
}
```

---

### Unity Game Development Stack (5 servers)

```json
{
  "mcpServers": {
    "unityMCP": {
      "url": "http://localhost:8080/mcp"
    },
    "blender": {
      "command": "uvx",
      "args": ["blender-mcp"],
      "env": {
        "DISABLE_TELEMETRY": "true"
      }
    },
    "pixellab": {
      "url": "https://api.pixellab.ai/mcp",
      "transport": "http",
      "headers": {
        "Authorization": "Bearer YOUR_PIXELLAB_TOKEN"
      }
    },
    "ludo": {
      "url": "https://mcp.ludo.ai/mcp",
      "headers": {
        "Authorization": "ApiKey YOUR_LUDO_KEY"
      }
    },
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    }
  }
}
```

**Why these 5:**
1. **CoplayDev/unity-mcp** -- The dominant Unity MCP (7.3k stars). HTTP mode means no subprocess management. 35+ tools covering scenes, scripts, assets, materials, camera, graphics, animation, ProBuilder, packages. Batch operations for speed.
2. **blender-mcp** -- 3D modeling and asset creation. Essential for creating game-ready 3D models that you then import into Unity.
3. **PixelLab** -- 2D sprite and tileset generation for Unity 2D projects.
4. **Ludo AI** -- Comprehensive asset generation including audio (SFX, music, voice), 3D models, and animations. Fills gaps that Blender and PixelLab do not cover.
5. **Context7** -- Live Unity C# API documentation. Critical for correct API usage across different Unity versions.

**Notes:**
- CoplayDev/unity-mcp requires Unity to have "Start Server" active (`Window > MCP for Unity`)
- If you prefer 50+ tools + runtime/in-game capability, swap CoplayDev for IvanMurzak/Unity-MCP
- If you need maximum tool count with VS Code IDE integration, add CoderGamester/mcp-unity alongside (but watch for port conflicts -- one uses 8080, the other 8090)
- For audio-only needs, Ludo alone may suffice (no need for PixelLab if your game is 3D-only)

### Lean Unity Setup (3 servers -- minimal)

```json
{
  "mcpServers": {
    "unityMCP": {
      "url": "http://localhost:8080/mcp"
    },
    "blender": {
      "command": "uvx",
      "args": ["blender-mcp"],
      "env": {
        "DISABLE_TELEMETRY": "true"
      }
    },
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    }
  }
}
```

---

### Unreal Engine Development Stack (4 servers)

```json
{
  "mcpServers": {
    "unrealMCP": {
      "command": "uv",
      "args": [
        "--directory",
        "/path/to/unreal-engine-mcp/Python",
        "run",
        "unreal_mcp_server_advanced.py"
      ]
    },
    "blender": {
      "command": "uvx",
      "args": ["blender-mcp"],
      "env": {
        "DISABLE_TELEMETRY": "true"
      }
    },
    "ludo": {
      "url": "https://mcp.ludo.ai/mcp",
      "headers": {
        "Authorization": "ApiKey YOUR_LUDO_KEY"
      }
    },
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    }
  }
}
```

**Why these 4:**
1. **flopperam/unreal-engine-mcp** -- Most feature-rich UE MCP with Blueprint scripting, world building, and active development. Use `unreal_mcp_server_advanced.py` for full capabilities.
2. **blender-mcp** -- 3D modeling for game assets before importing to UE.
3. **Ludo AI** -- Full asset generation pipeline (images, 3D, audio, animation).
4. **Context7** -- UE API documentation access.

**Alternative:** If you are on UE 5.7 specifically and want editor-embedded Claude, use Natfii/UnrealClaude instead (but it replaces the entire MCP pattern with embedded CLI).

---

## Server Comparison Matrix

| Server | Stars | Engine | Install Method | Transport | Tools | Quality |
|--------|-------|--------|---------------|-----------|-------|---------|
| Coding-Solo/godot-mcp | 2,518 | Godot | npx | stdio | 14 | Production |
| HaD0Yun/godot-mcp (GoPeak) | 75 | Godot | npx | stdio | 33+78 | Beta |
| htdt/godogen | 1,654 | Godot | Skills | N/A | 1 skill | Experimental |
| CoplayDev/unity-mcp | 7,364 | Unity | UPM + uvx | HTTP/stdio | 35+ | Production |
| IvanMurzak/Unity-MCP | 1,412 | Unity | UPM/OpenUPM/CLI | stdio/HTTP | 50+ | Production |
| CoderGamester/mcp-unity | 1,437 | Unity | UPM + node | stdio | 29+ | Production |
| chongdashu/unreal-mcp | 1,610 | Unreal | Clone + uv | stdio | 20+ | Experimental |
| flopperam/unreal-engine-mcp | 621 | Unreal | Clone + uv | stdio | 40+ | Beta |
| Natfii/UnrealClaude | 338 | Unreal 5.7 | Build from source | Embedded | 20+ | Beta |
| atomantic/UEMCP | 15 | Unreal | Clone + setup.sh | stdio | 10+ | Experimental |
| ahujasid/blender-mcp | 17,915 | Blender | uvx | stdio | 10+ | Production |
| willibrandon/pixel-mcp | 35 | Aseprite | Go build | stdio | 40+ | Beta |
| pixellab-code/pixellab-mcp | 18 | Cloud | None (HTTP) | HTTP | 4 | Production |
| MubarakHAlketbi/game-asset-mcp | 122 | HuggingFace | npm | stdio/SSE | 2 | Beta |
| Ludo-AI/ludo-mcp | 1 | Cloud | None (HTTP) | HTTP | 10+ | Production |
| Context7 | 23,000+ | Docs | npx | stdio | 2 | Production |

---

## Sources

- https://github.com/Coding-Solo/godot-mcp
- https://github.com/HaD0Yun/Gopeak-godot-mcp
- https://github.com/htdt/godogen
- https://github.com/CoplayDev/unity-mcp
- https://github.com/IvanMurzak/Unity-MCP
- https://github.com/CoderGamester/mcp-unity
- https://github.com/chongdashu/unreal-mcp
- https://github.com/flopperam/unreal-engine-mcp
- https://github.com/Natfii/UnrealClaude
- https://github.com/atomantic/UEMCP
- https://github.com/ahujasid/blender-mcp
- https://github.com/willibrandon/pixel-mcp
- https://github.com/pixellab-code/pixellab-mcp
- https://github.com/MubarakHAlketbi/game-asset-mcp
- https://github.com/Ludo-AI/ludo-mcp
- https://github.com/upstash/context7
- https://ludo.ai/blog/introducing-ludo-ai-api-mcp-integration
- https://www.pixellab.ai/vibe-coding
- https://claudefa.st/blog/tools/mcp-extensions/context7-mcp
- https://claudelog.com/claude-code-mcps/context7-mcp/
