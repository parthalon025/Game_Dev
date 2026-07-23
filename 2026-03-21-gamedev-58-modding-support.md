# Designing Moddable Games and Workshop Integration

**Date:** 2026-03-21
**Type:** Deep Research
**Domain:** Game Development — Modding Architecture
**Confidence:** High (multiple primary sources, proven production systems)

---

## Table of Contents

1. [Lua Scripting API for Mods](#1-lua-scripting-api-for-mods)
2. [Data-Driven Architecture](#2-data-driven-architecture)
3. [Steam Workshop Integration](#3-steam-workshop-integration)
4. [mod.io Cross-Platform](#4-modio-cross-platform)
5. [Modding Tools Design](#5-modding-tools-design)
6. [Content Pipeline for Mods](#6-content-pipeline-for-mods)
7. [Mod Security and Sandboxing](#7-mod-security-and-sandboxing)
8. [Community Management](#8-community-management)
9. [Successful Modding Ecosystems](#9-successful-modding-ecosystems)
10. [Godot Modding Support](#10-godot-modding-support)
11. [Resource Packs vs Code Mods](#11-resource-packs-vs-code-mods)
12. [Architecture Decision Framework](#12-architecture-decision-framework)
13. [Sources](#13-sources)

---

## 1. Lua Scripting API for Mods

### Why Lua Dominates Game Modding

Lua remains the most widely embedded scripting language for game modding as of 2026. Its dominance stems from specific technical properties:

- **Tiny footprint**: ~250KB compiled, embeds into any C/C++ host
- **Deterministic GC**: Reference counting + incremental collector avoids frame spikes
- **C API simplicity**: Stack-based FFI with ~100 functions covers the full surface
- **Battle-tested**: 25+ years of production use in AAA (World of Warcraft, Dark Souls, Civilization, Factorio, Roblox)

### Architectural Layering

The standard modding stack follows a strict hierarchy:

```
Game Engine (C/C++)     [Rendering, Physics, Networking, Core Systems]
  └─ Embedded Lua VM   [Standard Runtime, Restricted Libraries, Engine API]
      └─ Mods/Scripts   [Gameplay Logic, UI, Event Handlers]
```

**Key constraint:** Lua does not control execution flow. It reacts to engine-driven events and invokes explicitly exposed native functions. This inversion of control is fundamental — the engine retains authority while Lua provides behavior descriptions.

### API Exposure Patterns

Games typically expose a curated surface to Lua:

| Category | Examples |
|----------|----------|
| Entity manipulation | `create_entity()`, `destroy()`, `set_position()` |
| Player state | `get_player()`, `player.health`, `player.inventory` |
| Event registration | `on_event()`, `on_tick()`, `on_player_joined()` |
| UI primitives | `create_gui()`, `add_button()`, `show_dialog()` |
| World queries | `find_entities_filtered()`, `surface.get_tile()` |
| Math utilities | Standard `math` library (safe subset) |

**Design principle:** Expose the minimum viable surface. Every exposed function is a compatibility contract. Adding APIs is easy; removing them breaks mods.

### Binding Libraries (C++ to Lua)

| Library | Approach | Strengths | Weaknesses |
|---------|----------|-----------|------------|
| **sol2/sol3** | Header-only, template metaprogramming | Type-safe, modern C++17, excellent error handling | Compile time cost, template error messages |
| **LuaBridge** | Lightweight header-only | Simple API, low overhead | Less feature-complete than sol |
| **tolua++** | Code generation from .pkg files | Automated binding generation | Requires build step, less flexible |
| **LuaJIT FFI** | JIT-compiled foreign function interface | Near-native performance | LuaJIT stuck on Lua 5.1 semantics |
| **Luau** | Roblox fork of Lua 5.1 | Typed, fast, battle-tested sandbox | Non-standard, Roblox-centric ecosystem |

**Recommendation:** sol3 for new C++ projects. It provides the best balance of type safety, ergonomics, and sandbox support. For maximum performance, LuaJIT FFI — but accept the Lua 5.1 lock-in.

### Event-Driven Execution Model

All major Lua-moddable games use event-driven architecture:

```lua
-- Factorio-style event registration
script.on_event(defines.events.on_player_changed_position, function(event)
    local player = game.get_player(event.player_index)
    -- React to player movement
end)

-- Generic pattern
mod.register_event("entity_spawned", function(entity)
    if entity.type == "enemy" then
        entity.health = entity.health * difficulty_multiplier
    end
end)
```

Core event categories:
- **Lifecycle**: `on_init`, `on_load`, `on_configuration_changed`
- **Entity**: spawn, destroy, damaged, healed
- **Player**: joined, left, crafted, researched
- **World**: chunk generated, day/night cycle
- **Tick**: per-frame or per-N-frames update

This model improves determinism, performance, and debuggability while reducing the risk of runaway scripts.

### Mod Module Organization

Recommended structure for scalable mods:

```
my_mod/
├── init.lua          # Entry point, registers hooks
├── config.lua        # User-configurable settings
├── events.lua        # Event handler registrations
├── entities/         # Entity definitions and behaviors
│   ├── weapons.lua
│   └── npcs.lua
├── ui/               # GUI definitions
│   └── menu.lua
└── locale/           # Localization strings
    └── en.lua
```

### Lifecycle and Load Order

Standard initialization flow:
1. Engine discovers mod directory
2. Reads manifest/metadata (dependencies, version, load order)
3. Resolves dependency graph, determines load order
4. Creates Lua VM (or per-mod sandboxed environment)
5. Loads `init.lua` (or equivalent entry point)
6. Engine invokes lifecycle callbacks (`on_init`, `on_load`)
7. Mod registers event handlers and hooks
8. Normal gameplay begins — events dispatched to registered handlers

### Alternatives to Lua

| Language | Embedding | Performance | Safety | Ecosystem | Best For |
|----------|-----------|-------------|--------|-----------|----------|
| **Lua 5.4** | Excellent | Good | Sandboxable | Moderate | General modding |
| **Luau** | Excellent | Very Good | Excellent sandbox | Growing | Roblox-adjacent |
| **JavaScript (V8/QuickJS)** | Moderate | Excellent | Moderate | Huge | Web-adjacent games |
| **Python** | Poor | Poor | Poor sandbox | Huge | Tools, not runtime |
| **C# (Mono/.NET)** | Heavy | Excellent | AppDomain isolation | Excellent | Unity ecosystem |
| **WASM** | Good | Near-native | Excellent isolation | Growing | Security-critical |
| **GDScript** | Godot-only | Good | Moderate | Godot | Godot games |

---

## 2. Data-Driven Architecture

### Core Principle

Data-driven design separates **what** (data) from **how** (code). Game behavior is controlled by external data files rather than hard-coded logic. This is the single most important architectural decision for moddability.

**Key distinction:** Data-driven design (behavior from data files) is orthogonal to data-oriented design (memory layout optimization for cache coherence). Both are valuable; they solve different problems.

### Architecture Layers

```
┌─────────────────────────────────────────┐
│  Mod Layer (user-editable)              │
│  JSON/XML/YAML + Lua scripts            │
├─────────────────────────────────────────┤
│  Data Definition Layer                  │
│  Prototypes, Defs, Blueprints           │
├─────────────────────────────────────────┤
│  Data Loading Pipeline                  │
│  Parse → Validate → Merge → Register    │
├─────────────────────────────────────────┤
│  Runtime Systems                        │
│  ECS / Component Systems / Simulation   │
├─────────────────────────────────────────┤
│  Engine Core (compiled, not moddable)   │
│  Rendering, Physics, Audio, Networking  │
└─────────────────────────────────────────┘
```

### What to Put in Data Files

| Data-Driven (Moddable) | Hard-Coded (Engine) |
|-------------------------|---------------------|
| Entity stats (HP, speed, damage) | Rendering pipeline |
| Recipes and crafting rules | Physics solver |
| Tech trees and progression | Networking protocol |
| Dialogue and quest definitions | Memory management |
| Loot tables and drop rates | Audio mixing |
| Map generation parameters | Input handling core |
| UI layout and theming | Save/load serialization |
| Localization strings | Core ECS framework |

### Data Format Choices

| Format | Pros | Cons | Used By |
|--------|------|------|---------|
| **JSON** | Universal, tooling everywhere | No comments, verbose | Hytale, Minecraft (Bedrock) |
| **XML** | Schemas, validation, XPath | Verbose, heavyweight | RimWorld, Dwarf Fortress |
| **YAML** | Human-readable, comments | Indentation errors, slow parsing | Some indie games |
| **TOML** | Simple config, comments | Not great for deep nesting | Rust ecosystem games |
| **Lua tables** | Native to Lua host, flexible | Requires Lua runtime | Factorio, Don't Starve |
| **Custom DSL** | Optimized for domain | Learning curve, tooling cost | Paradox games |
| **Binary (protobuf/FlatBuffer)** | Fast loading, compact | Not human-editable | Internal caching only |

**Recommendation:** JSON for asset definitions (universal tooling), Lua tables for scripted configuration (native integration), XML if you need schema validation and XPath queries. Always provide a human-readable source format even if you compile to binary for runtime.

### Entity-Component-System (ECS) and Moddability

ECS is the most mod-friendly runtime architecture because:

1. **Components are data bags** — modders add new components without touching engine code
2. **Systems are decoupled** — new systems process new components independently
3. **Composition over inheritance** — no rigid class hierarchies to fight
4. **Runtime assembly** — entities are composed from data definitions, not class constructors

Hytale's ECS implementation gives modders "total freedom to manipulate game data efficiently" — modders can theoretically "remove Hytale from Hytale" to create independent game experiences.

### Prototype/Def Pattern

Both Factorio and RimWorld use a variant of the Prototype pattern for data-driven definitions:

**Factorio approach (Lua prototypes):**
```lua
-- data.lua — loaded at startup, defines templates
data:extend({
    {
        type = "item",
        name = "super-module",
        icon = "__my-mod__/graphics/super-module.png",
        stack_size = 50,
        subgroup = "module",
    }
})

-- Modifying existing prototypes
data.raw["item"]["iron-plate"].stack_size = 200
```

**RimWorld approach (XML Defs):**
```xml
<ThingDef ParentName="BaseMeleeWeapon">
    <defName>MeleeWeapon_CustomSword</defName>
    <label>custom sword</label>
    <statBases>
        <MarketValue>200</MarketValue>
        <Mass>2.0</Mass>
    </statBases>
</ThingDef>
```

### Merge and Override Strategies

When multiple mods define conflicting data, the engine needs deterministic conflict resolution:

| Strategy | Behavior | Example |
|----------|----------|---------|
| **Last-wins** | Later mod overwrites earlier | RimWorld textures, Factorio data-updates |
| **Deep merge** | Merge object properties recursively | JSON Patch (RFC 6902) |
| **Patch operations** | Targeted modifications | RimWorld PatchOperations, Factorio data-final-fixes |
| **Layered** | Priority layers with fallthrough | CSS-like cascade |
| **Explicit conflict** | Require manual resolution | Mod manager warnings |

**Best practice:** Provide both "replace" and "patch" mechanisms. Let mods define entirely new content (extend) or surgically modify existing content (patch) without full replacement.

---

## 3. Steam Workshop Integration

### ISteamUGC API Overview

The ISteamUGC interface is the primary API for Workshop integration. It handles the complete lifecycle: creation, upload, discovery, download, and consumption.

### Item Lifecycle

```
Create → Configure → Upload → Publish
                                  ↓
              Browse ← Query ← Workshop
                ↓
           Subscribe → Download → Install → Load
```

### Key API Calls

**Item Creation:**
```cpp
// Create a new Workshop item
SteamAPICall_t hCall = SteamUGC()->CreateItem(
    nConsumerAppId,                    // Your game's App ID
    k_EWorkshopFileTypeCommunity       // User-shared content
);
// Handle CreateItemResult_t callback to get PublishedFileId_t
```

**Item Upload (Update Workflow):**
```cpp
UGCUpdateHandle_t handle = SteamUGC()->StartItemUpdate(appId, publishedFileId);

SteamUGC()->SetItemTitle(handle, "My Awesome Mod");
SteamUGC()->SetItemDescription(handle, "Adds new weapons");
SteamUGC()->SetItemContent(handle, "/path/to/mod/folder");
SteamUGC()->SetItemPreview(handle, "/path/to/preview.png");
SteamUGC()->SetItemVisibility(handle, k_ERemoteStoragePublishedFileVisibilityPublic);
SteamUGC()->SetItemTags(handle, &tagArray);
SteamUGC()->SetItemMetadata(handle, "{ \"version\": \"1.2.0\" }");
SteamUGC()->AddItemKeyValueTag(handle, "category", "weapons");

SteamAPICall_t hCall = SteamUGC()->SubmitItemUpdate(handle, "v1.2: Added plasma rifle");
// Cannot cancel once called
```

**Item Consumption:**
```cpp
// Check subscription state
uint32 state = SteamUGC()->GetItemState(publishedFileId);
if (state & k_EItemStateInstalled) {
    uint64 sizeOnDisk;
    char folder[1024];
    uint32 timestamp;
    SteamUGC()->GetItemInstallInfo(publishedFileId, &sizeOnDisk, folder, sizeof(folder), &timestamp);
    // Load mod from 'folder' path
}
```

**Content Querying:**
```cpp
UGCQueryHandle_t query = SteamUGC()->CreateQueryAllUGCRequest(
    k_EUGCQuery_RankedByVote,
    k_EUGCMatchingUGCType_Items,
    creatorAppId, consumerAppId,
    1  // page number (starts at 1)
);
SteamUGC()->SetSearchText(query, "weapons");
SteamUGC()->AddRequiredTag(query, "balanced");
SteamUGC()->SetReturnMetadata(query, true);
SteamUGC()->SendQueryUGCRequest(query);
// Handle SteamUGCQueryCompleted_t, iterate with GetQueryUGCResult (max 50/page)
// MUST call ReleaseQueryUGCRequest when done
```

### Workshop Models

| Model | Description | Use Case |
|-------|-------------|----------|
| **Ready-To-Use** | Auto-download on subscribe, available immediately | Maps, textures, mods |
| **Curated** | Developer review before visibility | Quality-controlled content |
| **Paid** | Revenue sharing (Valve + developer + creator) | Premium content (rare) |

### Playtime Tracking

Steam tracks how long players use each Workshop item, enabling sorting by:
- `k_EUGCQuery_RankedByPlaytimeTrend` — Trending by recent playtime
- `k_EUGCQuery_RankedByTotalPlaytime` — All-time most used
- `k_EUGCQuery_RankedByLifetimeAveragePlaytime` — Best engagement ratio

### Version Control (2026)

Steam added version control for Workshop items, giving developers and modders better control over mod updates when games receive updates. This helps manage compatibility between game versions and mod versions.

### Configuration Checklist

1. Enable ISteamUGC in Steam Cloud Settings
2. Configure byte quota and file limits for preview images
3. Set Workshop visibility (Developers Only → Everyone)
4. Complete the Workshop checklist for public visibility
5. Set up the legal agreement redirect flow
6. Configure logging (`Steam/logs/Workshop_log.txt`, `Steam/workshopbuilds/depot_build_<appid>.log`)

### Dedicated Server Support

Game servers can download Workshop items without user subscription:
1. Supply `PublishedFileId_t` to the server
2. Call `ISteamUGC::DownloadItem`
3. Retrieve path via `GetItemInstallInfo`
4. Works with anonymous Steam logins (temporary cached copies)

---

## 4. mod.io Cross-Platform

### Platform Overview

mod.io is a cross-platform UGC/modding middleware built by the team behind ModDB. It provides a unified API across 11+ platforms with a single integration.

### Supported Platforms

| Platform | Status | Features |
|----------|--------|----------|
| Windows | Full | SDK, REST API, Plugin |
| macOS | Full | SDK, REST API, Plugin |
| Linux | Full | SDK, REST API, Plugin |
| Xbox Series X/S | Full (authorized) | Native SDK, SSO, cert-compliant |
| Xbox One | Full (authorized) | Native SDK, SSO |
| PS5 | Full (authorized) | Native SDK, SSO, cert-compliant |
| PS4 | Full (authorized) | Native SDK |
| Nintendo Switch / Switch 2 | Full (authorized) | Native SDK, SSO |
| Meta Quest | Full | Native SDK |
| iOS | Full | Native SDK |
| Android | Full | Native SDK |

### Integration Options

| Method | Best For | Complexity |
|--------|----------|------------|
| **REST API** | Custom implementations, web tools | Medium |
| **C/C++ SDK** | Native game engines | Medium |
| **Unity Plugin** | Unity games | Low |
| **Unreal Plugin** | Unreal Engine games | Low |
| **GameMaker 2 Plugin** | GameMaker games | Low |

### Key Features vs Steam Workshop

| Feature | Steam Workshop | mod.io |
|---------|---------------|--------|
| PC support | Steam only | Any store/launcher |
| Console support | No | Xbox, PS, Switch |
| Mobile support | No | iOS, Android |
| Cross-platform sync | No | Yes |
| Store-agnostic | No | Yes |
| Self-hostable | No | No (SaaS) |
| Monetization | Limited | Built-in |
| Moderation tools | Basic | Advanced (rules-based) |
| Auto-download on join | Via Steam | Via SDK |
| Free tier | Included with Steamworks | Yes (limited) |

### Authentication Flow

mod.io integrates with each platform's native SSO:
- Steam authentication for PC
- Xbox Live for Xbox
- PSN for PlayStation
- Nintendo Account for Switch
- Email/OAuth fallback for other platforms

### Content Management

- Platform-specific UGC file uploads (different binaries per platform)
- Tagging and metadata systems for content organization
- Platform and portal headers for automatic localization
- Rules-based moderation flows automatable per platform
- Dashboard tools for cross-platform UGC control

### When to Choose mod.io vs Steam Workshop

**Choose Steam Workshop when:**
- Your game is Steam-exclusive
- You want zero additional cost (included with Steamworks)
- Your modding community is PC-only
- You want the largest built-in audience

**Choose mod.io when:**
- You ship on multiple platforms (especially consoles)
- You need cross-platform mod sync
- You ship on multiple PC stores (Epic, GOG, itch.io)
- You need advanced moderation tooling
- You want platform-independent mod distribution

**Choose both when:**
- Primary on Steam, secondary on consoles
- Use Steam Workshop for PC discovery, mod.io for cross-platform delivery

---

## 5. Modding Tools Design

### Tool Categories

| Tool Type | Purpose | Examples |
|-----------|---------|---------|
| **Level/Map Editor** | Spatial content creation | Hammer (Source), Creation Kit (Bethesda) |
| **Data Editor** | Modify stats, recipes, configs | Spreadsheet-like editors |
| **Script Editor** | Write mod logic | IDE with autocomplete, debugging |
| **Asset Pipeline** | Convert art/audio to game format | Texture converters, model importers |
| **Packaging Tool** | Bundle mod for distribution | Workshop uploader, zip creator |
| **Testing Framework** | Validate mod correctness | Console commands, debug overlays |

### Design Principles for Modding Tools

1. **Ship the tools you use.** If your team uses internal editors, polish and ship them. Modders work best with the same tools the developers use (Bethesda's Creation Kit, Valve's Hammer).

2. **Progressive complexity.** Offer no-code tools for simple mods (config editors, drag-and-drop), scripting for intermediate modders, and full API access for advanced modders.

3. **Live preview / hot reload.** The feedback loop between "change" and "see result" must be as short as possible. Hot reload is the single highest-impact feature for modder productivity.

4. **Documentation is a tool.** API docs, tutorials, example mods, and code samples are as important as the editor itself. Factorio's lua-api.factorio.com is the gold standard.

5. **Version the API.** Breaking changes kill modding ecosystems. Deprecate before removing. Provide migration guides.

### Hytale's Modding Tool Maturity Model

Hytale categorizes their modding surface into maturity tiers:

| Tier | Interface | Examples |
|------|-----------|---------|
| **Mature (No-Code)** | In-game node-graph editor | Blocks, world gen, items, VFX, animations, weather, loot tables |
| **Moddable (JSON/Plugins)** | JSON config + plugin API | NPCs, interactions, inventories, camera systems |
| **Prototype** | Hardcoded during refinement | Physics, inputs, shaders |
| **Deprecated** | Phased out | Legacy UI, old event bus |

This maturity model is a useful template for planning which systems to expose first.

### Hot Reload Implementation

Hot reload is critical for modder iteration speed. Implementation approaches:

| Approach | Mechanism | Latency | Complexity |
|----------|-----------|---------|------------|
| **File watcher** | OS file change notification → reload | ~100ms | Low |
| **Lua `dofile` reload** | Re-execute script files | ~10ms | Low |
| **Asset streaming** | Replace loaded assets at runtime | ~500ms | Medium |
| **Full state reload** | Serialize state → reload code → deserialize | ~2s | High |
| **Module hot-swap** | Replace individual modules in registry | ~50ms | Medium |

Hytale's asset system (JSON) supports full hot reloading — modify a data file and see the result in-game instantly without restarting the server. This is the target to aim for.

---

## 6. Content Pipeline for Mods

### Pipeline Stages

```
Modder Creates Content
        ↓
  Source Assets (PNG, OBJ, WAV, JSON, Lua)
        ↓
  Validation (schema check, file size limits, format verification)
        ↓
  Transformation (texture compression, model optimization, script compilation)
        ↓
  Packaging (zip/pck/pak bundle with manifest)
        ↓
  Distribution (Workshop upload, mod.io, direct download)
        ↓
  Installation (download, extract, register)
        ↓
  Loading (engine reads manifest, loads assets, executes init scripts)
        ↓
  Runtime (mod active in game)
```

### Manifest / Metadata Format

Every mod needs a machine-readable manifest. Common fields:

```json
{
    "id": "com.author.my-cool-mod",
    "name": "My Cool Mod",
    "version": "1.2.0",
    "game_version": ">=2.0.0",
    "author": "AuthorName",
    "description": "Adds laser weapons and space battles",
    "dependencies": [
        { "id": "com.author.core-lib", "version": ">=1.0.0" },
        { "id": "com.other.optional-compat", "version": ">=0.5.0", "optional": true }
    ],
    "load_order": "after:base",
    "entry_point": "init.lua",
    "tags": ["weapons", "space", "combat"],
    "permissions": ["network", "filesystem:read:config"]
}
```

**Factorio uses `info.json`** with `name`, `version`, `title`, `author`, `factorio_version`, `dependencies`, `description`.

**RimWorld uses `About/About.xml`** with the same concepts in XML format, plus `LoadFolders.xml` for conditional content loading based on active DLCs/mods.

### Dependency Resolution

Dependency resolution follows standard package manager patterns:

1. Parse all mod manifests
2. Build dependency graph (directed acyclic graph)
3. Detect cycles (error if found)
4. Topological sort for load order
5. Resolve version conflicts (newest compatible, or error)
6. Flag missing required dependencies
7. Skip unavailable optional dependencies

### Asset Override Mechanics

When mods provide assets with the same path as base game content:

**RimWorld:** "If a mod contains a texture file with the same path and file name as another mod or even the vanilla game or DLCs, then the last one to be loaded in your mod list will overwrite the others."

**Godot:** `ProjectSettings.load_resource_pack()` can optionally replace existing files in the virtual filesystem if paths match.

**Factorio:** Three-phase loading (`data.lua` → `data-updates.lua` → `data-final-fixes.lua`) gives modders explicit hooks for "I want to define new stuff" vs "I want to modify other mods' stuff" vs "I want the final word."

### Versioned Content

RimWorld supports version-targeted content:
```
my_mod/
├── Common/          # Loaded for all versions
├── 1.4/             # Loaded only for RimWorld 1.4
├── 1.5/             # Loaded only for RimWorld 1.5
└── LoadFolders.xml  # Optional: conditional loading rules
```

This allows a single mod distribution to support multiple game versions.

---

## 7. Mod Security and Sandboxing

### Threat Model

| Threat | Vector | Impact |
|--------|--------|--------|
| **Malware distribution** | Malicious code in popular mods | System compromise |
| **Data exfiltration** | Network access from mod scripts | Privacy breach |
| **Filesystem access** | Arbitrary file read/write/delete | Data loss |
| **Denial of service** | Infinite loops, memory bombs | Game crash |
| **Supply chain attack** | Compromised dependency mod | Widespread impact |
| **Privilege escalation** | OS command execution | Full system access |
| **Save corruption** | Malformed data writes | Player progress loss |

### Sandboxing Approaches

#### Lua Sandbox (Whitelist Pattern)

The correct approach is to start with an empty environment and whitelist safe functions:

```cpp
// sol3 sandbox pattern
auto env = sol::environment(lua, sol::create);
env["_G"] = env;  // Self-referential global

// Whitelist safe globals
for (auto& name : {"assert", "error", "pcall", "xpcall",
                     "ipairs", "pairs", "next",
                     "type", "tonumber", "tostring",
                     "select", "unpack", "rawequal",
                     "rawget", "rawset", "setmetatable"}) {
    env[name] = lua.globals()[name];
}

// Copy safe modules entirely
for (auto& mod : {"coroutine", "string", "table", "math"}) {
    env[mod] = lua.globals()[mod];  // Copy, don't reference
}

// Partial os — only safe functions
sol::table safe_os = lua.create_table();
safe_os["clock"] = lua["os"]["clock"];
safe_os["date"] = lua["os"]["date"];
safe_os["time"] = lua["os"]["time"];
env["os"] = safe_os;
```

**Must block:**
- `io.*` — filesystem access
- `os.execute`, `os.rename`, `os.remove` — system commands
- `debug.*` (except `traceback`) — runtime inspection/manipulation
- `dofile`, `loadfile` — arbitrary file execution
- `string.dump` — bytecode access
- `load` with bytecode — memory safety bypass
- `package.*` — arbitrary module loading
- `collectgarbage` — GC manipulation (DoS vector)
- `rawset` on metatables of protected objects

#### Luau Sandbox (Roblox Production Model)

Luau (Roblox's Lua fork) implements the most battle-tested sandbox in production:

**Removed entirely:** `io.*`, `package.*`, most `debug.*`, `dofile`, `loadfile`, `string.dump`, `load`, `module`, `__gc` metamethods

**Restricted:**
- `os.*` — only `clock`, `date`, `difftime`, `time`
- `debug.*` — only `traceback`, `info`
- `collectgarbage` — only accepts `"count"`
- `newproxy` — only `true`/`false`/`nil` arguments
- `loadstring` — cannot process bytecode (source only)

**Memory safety:** Bytecode is never accepted from untrusted sources. The VM assumes bytecode originates from the Luau compiler. Embedders should encrypt/sign bytecode to prevent MITM attacks.

**Read-only protection:** Built-in globals (`string`, `math`, etc.) and the global table are marked readonly. This prevents monkey-patching while allowing per-script globals via `__index` pointing to builtins.

**CPU limits:** Interrupt handlers allow external script termination. The host sets a callback triggered at function calls or loop iterations. Roblox uses a watchdog timer limiting scripts to 10 seconds.

#### WASM Sandbox

WebAssembly provides the strongest isolation model:

- No instructions for modifying executable code
- All capabilities must be explicitly provided by the host
- Memory is bounds-checked
- No direct filesystem/network/OS access
- Near-native performance

**Hytale uses WASM** to sandbox UI and client scripts, achieving near-native performance with full security isolation. This is the emerging standard for high-security mod environments.

**Trade-off:** WASM requires a compilation step and is harder for modders to iterate with compared to Lua's edit-and-reload workflow.

### Execution Limits

| Resource | Mechanism | Example |
|----------|-----------|---------|
| **CPU time** | Instruction count hook, watchdog timer | Lua `lua_sethook`, 10s timeout |
| **Memory** | Custom allocator with hard cap | 64MB per mod |
| **Stack depth** | Recursion limit | 200 frames |
| **File access** | Path validation, chroot | Only mod directory |
| **Network** | Disabled or whitelisted endpoints | No raw sockets |
| **Disk writes** | Size quotas | 10MB save data |

### Path Validation

For any file access exposed to mods, validate paths to prevent directory traversal:

```cpp
bool checkPath(const std::string& path, const std::string& allowedDir) {
    auto normalized = std::filesystem::canonical(path);
    auto allowed = std::filesystem::canonical(allowedDir);
    // Verify normalized path starts with allowed directory
    auto [it, _] = std::mismatch(allowed.begin(), allowed.end(), normalized.begin());
    return it == allowed.end();
}
```

### Defense in Depth Strategy

1. **Layer 1 — Language sandbox:** Restrict API surface (whitelist approach)
2. **Layer 2 — Resource limits:** CPU, memory, disk quotas
3. **Layer 3 — OS isolation:** Process sandbox, seccomp, containers
4. **Layer 4 — Content scanning:** Automated malware/pattern detection on upload
5. **Layer 5 — Community review:** Trusted modder programs, peer review
6. **Layer 6 — Incident response:** Ability to force-revoke malicious mods remotely

---

## 8. Community Management

### Curation and Quality Control

#### Trusted Modder Programs

Experienced creators receive special badges or privileges that highlight reliable content sources. This creates a reputation economy that incentivizes quality:

- **Verification tiers:** New → Established → Trusted → Featured
- **Benefits scale with tier:** Upload limits, visibility boost, beta access, direct dev contact
- **Criteria:** Consistent quality, community engagement, no policy violations, minimum active mods

#### Review and Rating Systems

| System | Pros | Cons |
|--------|------|------|
| **Star ratings** | Simple, universal | Vulnerable to brigading |
| **Thumbs up/down** | Binary clarity | No nuance |
| **Staff picks** | Quality signal | Doesn't scale |
| **Community votes** | Democratic | Popularity bias |
| **Playtime-weighted** | Measures actual usage | Favors addictive over quality |
| **Compatibility scores** | Reduces broken installs | Hard to automate |

**Best practice:** Combine automated metrics (download count, playtime, crash reports) with human curation (staff picks, community votes).

#### Content Standards

Every modding platform needs:

1. **Code of Conduct** — Acceptable behavior and content standards
2. **Technical requirements** — File format specs, size limits, naming conventions
3. **Legal terms** — IP rights, license requirements, revenue sharing
4. **Enforcement policy** — Warning → temp ban → permanent ban pipeline
5. **Appeal process** — Transparent path for contesting decisions

### Automated Quality Enforcement

| Check | What It Catches | Implementation |
|-------|-----------------|----------------|
| **Malware scan** | Known malicious patterns | ClamAV, custom signatures |
| **Schema validation** | Malformed data files | JSON Schema, XSD |
| **Dependency check** | Missing or broken deps | Graph resolution |
| **Size limits** | Oversized assets | File size validation |
| **Content filtering** | Offensive text/images | NLP + image classification |
| **Duplicate detection** | Stolen/repackaged mods | Hash comparison |
| **API usage audit** | Restricted function calls | Static analysis |

### Moderation at Scale

- **Automated first pass** — Scan uploads for malware, validate format, check dependencies
- **Community flagging** — Users report broken, stolen, or malicious content
- **Moderator review** — Trained volunteers or staff review flagged content
- **Developer escalation** — Complex cases (IP disputes, security issues) to dev team
- **Transparency reports** — Regular public reporting on moderation actions

### Community Growth Strategies

1. **First-party example mods** — Ship official mods demonstrating best practices
2. **Modding tutorials** — In-game or web-based, progressive complexity
3. **Mod jams** — Time-limited contests to boost activity
4. **Mod showcases** — Developer streams/posts highlighting community work
5. **Revenue sharing** — Financial incentives for top creators
6. **Direct communication** — Developer presence in modding forums/Discord
7. **Feedback pipeline** — Community-requested features for the modding API

---

## 9. Successful Modding Ecosystems

### Factorio

**Architecture:** Three-stage Lua pipeline (Settings → Data → Runtime)

**Key design decisions:**
- **Separate data and runtime**: Prototypes (data stage) define templates; scripts (control stage) handle runtime behavior. Mods cannot mix the two.
- **Deterministic load order**: Dependencies first, then alphabetical. No ambiguity.
- **Three-phase data loading**: `data.lua` → `data-updates.lua` → `data-final-fixes.lua`. This lets mods define new content, then modify other mods' content, then apply final overrides. Eliminates most load-order conflicts.
- **`data.raw` direct access**: Mods can read and modify any prototype via `data.raw["type"]["name"]`. Full transparency.
- **Remote interfaces**: Mods can expose APIs to other mods via `remote.add_interface()`.
- **Multiplayer safety**: The `storage` table (not local variables) must be used for mutable state to prevent desyncs. Event subscriptions must be top-level, not conditional.
- **Migration scripts**: When mods rename prototypes, migration scripts preserve save compatibility.
- **In-game mod portal**: Discover, install, update mods without leaving the game.

**Result:** One of the deepest modding ecosystems in gaming. Overhaul mods (Space Exploration, Krastorio, SeaBlock) create entirely new game experiences.

### Minecraft

**Architecture:** Multi-layer modding system

| Layer | Mechanism | Capabilities |
|-------|-----------|-------------|
| **Resource Packs** | Asset replacement (textures, models, sounds) | Cosmetic only, no code |
| **Data Packs** | JSON + mcfunction commands | Recipes, loot tables, worldgen, advancements |
| **Mods (Java)** | Forge/Fabric/NeoForge loader + Java code | Full game modification |
| **Plugins (Server)** | Bukkit/Spigot/Paper API | Server-side behavior |
| **Bedrock Add-Ons** | JSON behavior/resource packs | Cross-platform, limited scope |

**Key design decisions:**
- **Layered access**: Resource packs for artists, data packs for designers, mods for programmers
- **Multiple mod loaders**: Forge (legacy, comprehensive) vs Fabric (lightweight, modern) vs NeoForge (Forge successor) creates ecosystem competition
- **Forge's event bus**: Extensive event system for hooking into vanilla behavior
- **MixIn framework (Fabric)**: Bytecode-level patching for fine-grained modifications
- **Modpack culture**: Curated collections (CurseForge, Modrinth) with dependency management

**Result:** The largest modding ecosystem in gaming history. 100,000+ mods across platforms.

### Skyrim / Bethesda Games

**Architecture:** Plugin-based data overrides + script extension

| Component | Purpose |
|-----------|---------|
| **ESP/ESM/ESL plugins** | Data records (items, NPCs, quests, world) |
| **Creation Kit** | Official editor (same tool devs use) |
| **Papyrus** | Bethesda's scripting language |
| **SKSE** | Community script extender (C++ hooks) |
| **xEdit** | Community record editor |
| **Mod managers** | MO2, Vortex — load order management |

**Key design decisions:**
- **Ship the editor**: Creation Kit uses the same interface as internal development
- **Record-based data**: Every game object is a data record that can be overridden by a later-loaded plugin
- **Master/plugin hierarchy**: Plugins declare master dependencies; load order determines override priority
- **Community-driven extension**: SKSE provides capabilities Bethesda didn't (or wouldn't) expose
- **Nexus Mods ecosystem**: Third-party platform became the de facto distribution hub

**Result:** Skyrim modding has sustained the game's popularity for 14+ years. Total conversion mods (Enderal, Skyblivion) rival commercial releases.

### RimWorld

**Architecture:** XML Defs + C# assemblies + Harmony patching

**Key design decisions:**
- **XML for data, C# for code**: Most mods are XML-only (no compilation needed). Complex mods use compiled C# DLLs.
- **Automatic DLL loading**: Place compiled assemblies in `Assemblies/` and RimWorld loads them automatically.
- **PatchOperations**: XML patching system lets mods modify vanilla or other mods' Defs without replacing files. Operations include Add, Remove, Replace, SetAttribute, and conditional logic.
- **Harmony library**: Community-standard runtime patching framework for C# methods (prefix, postfix, transpiler patches).
- **LoadFolders.xml**: Conditional content loading based on game version and active mods/DLCs.
- **Namespace conventions**: `Textures/MyNamespace/`, `Sounds/MyNamespace/` to avoid path collisions.
- **Versioned folders**: `1.4/`, `1.5/`, `Common/` directories let one mod support multiple game versions.

**Result:** 10,000+ mods on Steam Workshop. Complex mods like Combat Extended, Vanilla Expanded series, and RimThreaded fundamentally transform gameplay.

### Cross-Ecosystem Patterns

| Pattern | Factorio | Minecraft | Skyrim | RimWorld |
|---------|----------|-----------|--------|----------|
| Data files | Lua tables | JSON | Binary records | XML |
| Scripting | Lua | Java | Papyrus | C# |
| Patching | data-final-fixes | MixIn/Events | Plugin override | PatchOps/Harmony |
| Distribution | In-game portal | CurseForge/Modrinth | Nexus Mods | Steam Workshop |
| Editor shipped | No (text only) | No | Yes (Creation Kit) | No (text only) |
| Multiplayer safe | Yes (enforced) | Varies by mod | N/A (mostly SP) | N/A (mostly SP) |
| Version support | Built-in | Loader-managed | Plugin format | LoadFolders.xml |

### Lessons from Successful Ecosystems

1. **Lower the floor, raise the ceiling.** Easy mods should be trivial (change a number in XML/JSON). Complex mods should be possible (full scripting, new systems).
2. **Data-first architecture pays compound interest.** Every prototype/def exposed to modders multiplies creative possibilities.
3. **Patching > Replacing.** Systems that let mods surgically modify existing content (PatchOperations, MixIn, data-final-fixes) produce fewer conflicts than full-file replacement.
4. **Load order must be deterministic.** Ambiguous ordering creates unreproducible bugs. Explicit dependency declarations + deterministic sort = stability.
5. **Ship your tools or the community will build their own.** Either way, tools will exist. Shipping yours ensures quality and reduces reverse-engineering.
6. **Multiplayer modding needs special architecture.** Deterministic state, server-authoritative design, and sync constraints must be designed from day one.
7. **Backward compatibility is sacred.** Every API change that breaks existing mods erodes trust. Deprecate, migrate, then remove.
8. **The community will exceed your imagination.** Design for extensibility you haven't thought of yet. The best modding APIs are the ones that surprise their creators.

---

## 10. Godot Modding Support

### Native PCK System

Godot has built-in support for loading additional content via PCK (Pack) files:

```gdscript
# Load a mod pack at runtime
var success = ProjectSettings.load_resource_pack("user://mods/my_mod.pck")
if success:
    # Resources in the PCK are now accessible via their original paths
    var mod_scene = load("res://mods/my_mod/main.tscn")
    var instance = mod_scene.instantiate()
    add_child(instance)
```

**Key behaviors:**
- `load_resource_pack()` integrates a .zip or .pck into the engine's virtual filesystem
- If `replace_files` is true (default), mod files override base game files at matching paths
- If false, files with duplicate paths are skipped
- Loaded files are accessible via `load()` and `preload()` like native resources
- Supports both PCK format and standard ZIP files

### Godot Mod Loader (Community)

The [Godot Mod Loader](https://github.com/GodotModding/godot-mod-loader) is the standard community solution for GDScript-based games:

**Features:**
- Mod format: zipped resource packs
- Script extension: modify existing scripts without redistributing originals
- Mod manifest with metadata and dependencies
- Load order management
- Steam Workshop and Thunderstore integration
- Supports Godot 3.x and 4.x

**Notable games using it:** Brotato, Dome Keeper, Windowkill, Endoparasitic

### GDScript Limitations for Modding

GDScript has inherent limitations as a modding language:
- **No runtime modification facilities** — limited reflection
- **Compiled bytecode distribution** — game scripts are opaque compiled bytecode in exports
- **No eval equivalent exposed** — the engine includes the GDScript compiler internally, but it's not easily accessible for mod loading
- **No built-in sandbox** — GDScript runs with full engine access

### Security Considerations in Godot

Godot modding has a known open issue ([#7753](https://github.com/godotengine/godot/issues/7753)) regarding sandbox support. Current state:

- **No built-in sandbox** for loaded scripts
- PCK files can contain GDScript that runs with full permissions
- C# mods in Godot cannot be loaded from PCK files (security and technical limitations)
- Community solutions rely on trust or manual review rather than technical sandboxing

**Mitigation strategies:**
- Restrict mods to data/resource packs only (no code execution)
- Use a separate scripting language (Lua) embedded via GDNative/GDExtension
- Implement manual review for Workshop-distributed mods
- Use process isolation for untrusted mod code

### Recommended Godot Modding Architecture

```
Game Project
├── Core/                    # Engine + core systems (not moddable)
├── Content/                 # Base game content (overridable by mods)
│   ├── Entities/
│   ├── Items/
│   ├── Levels/
│   └── UI/
├── ModLoader/               # Godot Mod Loader integration
│   ├── mod_loader.gd
│   └── mod_manifest.gd
└── user://mods/             # User mod directory
    ├── mod_a.zip
    └── mod_b.zip
```

For security-sensitive modding in Godot, embed a Lua VM via GDExtension and expose a curated API surface, rather than allowing GDScript execution from mod packs.

---

## 11. Resource Packs vs Code Mods

### Modding Type Taxonomy

Game mods exist on a spectrum from purely cosmetic to fundamentally transformative:

```
Cosmetic ◄────────────────────────────────────────► Transformative

Resource    Data        Script       Full Code    Total
Packs       Packs       Mods         Mods         Conversions
```

### Detailed Comparison

| Aspect | Resource Packs | Data Packs | Script Mods | Code Mods |
|--------|---------------|------------|-------------|-----------|
| **What changes** | Textures, models, sounds, fonts | Recipes, loot tables, worldgen params | Behavior via scripting API | Core game logic |
| **Requires coding** | No | Minimal (JSON/XML) | Yes (Lua/GDScript) | Yes (C#/Java/C++) |
| **Mod loader needed** | Usually no | Sometimes | Yes | Yes |
| **Compatibility risk** | Very low | Low | Medium | High |
| **Multiplayer safe** | Usually yes (client-side) | Depends | Needs sync | Needs sync |
| **Security risk** | None (no code) | Very low | Medium (sandboxable) | High |
| **Creative ceiling** | Art/audio replacement | Rule modification | New behaviors | Anything |
| **Barrier to entry** | Low (art skills) | Low (editing files) | Medium (scripting) | High (programming) |

### Minecraft's Layered Example

Minecraft provides the clearest real-world taxonomy:

1. **Resource Packs** — Replace textures, models, sounds, fonts, and language files. Applied from the game menu. No loader required. Cannot add new blocks or change behavior. Stack with priority ordering.

2. **Data Packs** — Modify recipes, loot tables, advancements, worldgen, dimensions, tags, and functions (mcfunction commands). Use JSON files in a specific directory structure. Can change gameplay significantly without "real" code. Cannot add truly new block types or entities.

3. **Mods** (Forge/Fabric) — Full Java code modifications. Can add any content, change any behavior, access any system. Require a mod loader. Version-specific, compatibility-sensitive.

4. **Behavior Packs** (Bedrock) — JSON-defined entity behaviors, animations, and spawn rules. Cross-platform (mobile, console, PC). More capable than data packs, less than Java mods.

### Design Recommendation: The Three-Tier Model

For a new game, design three tiers of moddability:

**Tier 1 — Asset Replacement (No Code)**
- Textures, models, audio, fonts, localization
- Simple file replacement with path-based override
- No mod loader needed; game scans a directory
- Safe, accessible, low conflict risk
- Target audience: Artists, casual players

**Tier 2 — Data Configuration (No Code or Minimal Scripting)**
- Entity stats, recipes, loot tables, progression
- JSON/XML/TOML files with schema validation
- Light scripting for conditional logic (if/then in data files)
- Game validates data on load, rejects malformed content
- Target audience: Designers, experienced players

**Tier 3 — Scripted Behavior (Sandboxed Code)**
- New gameplay systems, AI, UI, events
- Lua (or equivalent) with sandboxed API
- Full event-driven lifecycle hooks
- Dependency management, load ordering
- Target audience: Programmers, dedicated modders

This three-tier model maximizes the modder population (Tier 1 has the lowest barrier) while still enabling deep modifications (Tier 3 has the highest ceiling).

---

## 12. Architecture Decision Framework

### Decision Matrix for Modding Support

Use this framework when designing modding support for a new game:

| Decision | Options | Key Trade-off |
|----------|---------|---------------|
| **Scripting language** | Lua, Luau, WASM, GDScript, C# | Safety vs. accessibility vs. performance |
| **Data format** | JSON, XML, Lua tables, custom | Tooling vs. expressiveness |
| **Distribution** | Steam Workshop, mod.io, self-hosted | Reach vs. control vs. cost |
| **Sandbox model** | Language-level, process-level, WASM | Security vs. capability |
| **Mod types** | Assets only, data+assets, full code | Safety vs. creative freedom |
| **Load order** | Dependency-sorted, manual, layered | Determinism vs. flexibility |
| **Override model** | Last-wins, patch ops, merge | Simplicity vs. compatibility |
| **Hot reload** | File watcher, manual, restart | Dev experience vs. complexity |
| **Multiplayer** | Server-authoritative, client-side, both | Security vs. freedom |
| **Monetization** | Free, donations, paid, revenue share | Community vs. sustainability |

### Minimum Viable Modding (MVM)

If starting from scratch, implement in this order:

1. **Data-driven architecture** — Move all content definitions to data files (JSON/XML)
2. **Asset override** — Let users replace textures/sounds by placing files in a mod directory
3. **Data patching** — Let users modify data definitions (add/change/remove)
4. **Scripting API** — Embed Lua with a sandboxed, event-driven API
5. **Mod manifest** — Metadata, dependencies, versioning
6. **Mod manager UI** — In-game enable/disable, load order, conflict detection
7. **Workshop integration** — Steam Workshop or mod.io for discovery and distribution
8. **Modding tools** — Editor, documentation, example mods
9. **Hot reload** — File watcher for instant feedback during development
10. **Community infrastructure** — Forums, showcases, mod jams, trusted modder program

### Anti-Patterns to Avoid

| Anti-Pattern | Why It's Bad | Better Approach |
|-------------|-------------|-----------------|
| **Hard-coded content** | Can't mod what isn't data | Data-driven from day one |
| **Blacklist sandbox** | Miss dangerous functions | Whitelist only safe functions |
| **No versioning** | Updates break all mods | Semantic versioning + migration |
| **Monolithic mod format** | Small changes require full replacement | Patch operations |
| **No load order control** | Unreproducible conflicts | Dependency-based deterministic sort |
| **Silent failures** | Modders can't debug | Verbose error logging + mod console |
| **No API docs** | Modders reverse-engineer | Ship docs with the game |
| **Expose everything** | Security holes, compatibility debt | Curated API surface, expand on request |

---

## 13. Sources

### Lua Scripting and API Design
- [Lua Modding: Architecture, APIs, and Real-World Patterns — DEV Community](https://dev.to/volt1480/lua-modding-architecture-apis-and-real-world-patterns-1341)
- [Game Scripting Languages: Complete Comparison Guide 2025](https://generalistprogrammer.com/tutorials/game-scripting-languages-complete-comparison-guide-2025)
- [Lua Game Development & Scripting: Complete Guide 2025](https://generalistprogrammer.com/tutorials/lua-game-development-scripting-complete-guide-2025)
- [Developing games in Lua or another scripting language — Game Developer](https://www.gamedeveloper.com/design/developing-games-in-lua-or-another-scripting-language)
- [Lua Game Engines in 2025 — GameFromScratch](https://gamefromscratch.com/lua-game-engines-in-2025/)

### Data-Driven Architecture
- [Composition based and Data Driven Approach to Game Design Data — Unity Discussions](https://discussions.unity.com/t/composition-based-and-data-driven-approach-to-game-design-data/915244)
- [Game Programming Patterns — Robert Nystrom](https://gameprogrammingpatterns.com/contents.html)
- [Architecture, Performance, and Games — Game Programming Patterns](https://gameprogrammingpatterns.com/architecture-performance-and-games.html)
- [Techniques and Strategies for Data-driven design in Game Development — UMich](https://web.eecs.umich.edu/~soar/Classes/494/talks/Schumaker.pdf)
- [Data-Oriented Design Patterns](https://www.dataorienteddesign.com/dodmain/node16.html)
- [Enjoyable Game Architecture — Chickensoft](https://chickensoft.games/blog/game-architecture)

### Steam Workshop
- [Steam Workshop Documentation — Steamworks](https://partner.steamgames.com/doc/features/workshop)
- [Steam Workshop Implementation Guide — Steamworks](https://partner.steamgames.com/doc/features/workshop/implementation)
- [New! Version Control For Steam Workshop Mods — Steam](https://steamcommunity.com/groups/steamworks/announcements/detail/497183817277113901)
- [How to add Steam Workshop support to your Unity game — Wikkl](https://wikkl.me/en/blog/how-to-add-steam-workshop-support-to-your-unity-game)

### mod.io
- [Cross Platform Mod Support for Games — mod.io](https://mod.io/)
- [mod.io Documentation — Overview](https://docs.mod.io/platforms/console)
- [SDK Access — mod.io Documentation](https://docs.mod.io/platforms/console-sdks)
- [Cross Platform Mod API & SDK — itch.io](https://modio.itch.io/sdk)
- [mod.io Unity Plugin — GitHub](https://github.com/modio/modio-unity)
- [Cross Platform Mods & UGC Available Now — mod.io Blog](https://blog.mod.io/fully-cross-platform-mods-ugc-now-supported-everywhere-158341ee0f13)

### Security and Sandboxing
- [Mods and User-Generated Content — Stage Four Security](https://stagefoursecurity.com/blog/2025/05/13/mods-and-user-generated-content/)
- [Embedding a sandboxed Luau virtual machine — Luau.org](https://luau.org/sandbox)
- [Writing a Lua sandbox using sol2/sol3 — rubenwardy](https://blog.rubenwardy.com/2020/07/26/sol3-script-sandbox/)
- [Lua Sandboxing — MoonSharp](https://www.moonsharp.org/sandbox.html)
- [Lua-users wiki: Sand Boxes](http://lua-users.org/wiki/SandBoxes)
- [Security of the Lua Sandbox — CVUT Thesis](https://dspace.cvut.cz/bitstream/handle/10467/101898/F8-BP-2022-Adamek-Petr-thesis.pdf)
- [Luanti sandbox isolation — GitHub Issue](https://github.com/luanti-org/luanti/issues/15071)
- [Running untrusted code (video game modding) — dotnet/roslyn Discussion](https://github.com/dotnet/roslyn/discussions/48726)
- [How can you secure Lua scripts for game modding effectively? — LinkedIn](https://www.linkedin.com/advice/0/how-can-you-secure-lua-scripts-game-modding-effectively-okjff)

### Community Management
- [How can game modding communities best maintain quality control and mitigate toxicity? — 18ws](https://www.18ws.com/how-can-game-modding-communities-best-maintain-quality-control-and-mitigate-toxicity/)
- [Understanding Modding Devotion, Practices and... — ACM](https://dl.acm.org/doi/pdf/10.1145/3638380.3638386)

### Successful Ecosystems
- [Factorio Lua API Documentation](https://lua-api.factorio.com/latest/)
- [Factorio Modding Tutorial — Gangsir](https://wiki.factorio.com/Tutorial:Modding_tutorial/Gangsir)
- [RimWorld Mod Folder Structure — RimWorld Wiki](https://rimworldwiki.com/wiki/Modding_Tutorials/Mod_Folder_Structure)
- [Minecraft Data Pack vs Resource Pack — Sportskeeda](https://www.sportskeeda.com/minecraft/minecraft-data-pack-vs-resource-pack-what-s-difference)
- [Minecraft Mod vs Resource Pack — Quora](https://www.quora.com/What-is-the-difference-between-a-mod-and-a-resource-pack-in-Minecraft)

### Godot Modding
- [Exporting packs, patches, and mods — Godot Docs](https://docs.godotengine.org/en/stable/tutorials/export/exporting_pcks.html)
- [Godot Mod Loader — GitHub](https://github.com/GodotModding/godot-mod-loader)
- [Godot Mod Loader — Godot Asset Library](https://godotengine.org/asset-library/asset/1938)
- [Modding for Godot — CyberShadow Blog](https://blog.cy.md/2022/05/27/modding-for-godot/)
- [Godot sandbox & modding support — GitHub Issue #7753](https://github.com/godotengine/godot/issues/7753)
- [Cassette Beasts Mod Developer Guide](https://wiki.cassettebeasts.com/wiki/Modding:Mod_Developer_Guide)

### Content Pipeline and Tools
- [Hytale: Everything About the Engine, Modding, and Infrastructure](https://hytale.game/en/hytale-everything-about-the-engine-modding-and-infrastructure-technical-interview-with-slikey/)
- [Hytale Modding Guide: Tools, Scripting & Customization 2026 — xmodhub](https://www.xmodhub.com/info/xmod-blog/hytale-mods-guide-tools-scripting-customization/)
- [Introduction to Modding Unity Games With Addressables — Kodeco](https://www.kodeco.com/14494028-introduction-to-modding-unity-games-with-addressables)
- [Ampere: Game asset build pipeline tool — GitHub](https://github.com/MikePopoloski/ampere)
- [RE-UE4SS: Injectable LUA scripting for UE4/5 — GitHub](https://github.com/UE4SS-RE/RE-UE4SS)
