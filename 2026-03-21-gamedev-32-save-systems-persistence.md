# Game Save Systems and Data Persistence — Deep Research

**Date:** 2026-03-21
**Series:** GameDev #32
**Scope:** Save system architecture, serialization formats, versioning/migration, autosave/checkpoint design, cloud saves, anti-corruption patterns, genre-specific approaches, Godot-specific implementation
**Confidence:** High (multiple primary sources, official documentation, developer postmortems)
**Cynefin Domain:** Complicated — established patterns with engineering tradeoffs requiring expertise

---

## Table of Contents

1. [What to Save vs. What Not to Save](#1-what-to-save-vs-what-not-to-save)
2. [Serialization Format Comparison](#2-serialization-format-comparison)
3. [Save Patterns: Snapshot, Delta, Command Log](#3-save-patterns-snapshot-delta-command-log)
4. [Versioning and Migration Chains](#4-versioning-and-migration-chains)
5. [Autosave and Checkpoint Systems](#5-autosave-and-checkpoint-systems)
6. [Cloud Save Systems](#6-cloud-save-systems)
7. [Genre-Specific Save Design](#7-genre-specific-save-design)
8. [Godot Save System (FileAccess, ConfigFile, Resource)](#8-godot-save-system)
9. [Anti-Corruption: Atomic Writes and Backup Rotation](#9-anti-corruption-atomic-writes-and-backup-rotation)
10. [Anti-Savescum: Roguelike Permadeath Enforcement](#10-anti-savescum-roguelike-permadeath-enforcement)
11. [Settings Persistence](#11-settings-persistence)
12. [Decision Framework](#12-decision-framework)
13. [Sources](#13-sources)

---

## 1. What to Save vs. What Not to Save

The single most important architectural decision in a save system is separating **essential state** from **derived state**. Getting this wrong leads to bloated save files, desync bugs on load, and painful migration when game logic changes.

### Essential State (Always Save)

Essential state is data that cannot be reconstructed from any other available information. It must be provided by the player's actions or external input.

| Category | Examples |
|----------|----------|
| Player identity | Character name, class, creation choices |
| Progression | Story flags, quest completion bitmask, unlocked areas |
| Inventory | Item IDs, quantities, equipped slots, durability values |
| Core stats | Experience points, skill points spent, currency |
| World mutations | Doors opened, NPCs killed, terrain destroyed |
| Position | Player coordinates, current scene/level ID |
| Timestamps | Play time, last save date, session count |
| RNG seed | If deterministic replay is needed, the seed at save time |

### Derived State (Do Not Save)

Derived state can be recomputed from essential state plus game data. Saving it creates two problems: (1) larger files, and (2) potential desync if the derivation logic changes between versions.

| Category | Why Not to Save | Recompute From |
|----------|----------------|----------------|
| Character level | Changes if XP curve is rebalanced | XP + level table |
| DPS / stats summary | UI-only value | Equipment + buffs + base stats |
| Minimap fog | Can be large; reconstructable | Visited tile set (essential) + map data |
| Enemy positions (checkpoint) | Only needed for mid-combat saves | Spawn tables + RNG state |
| Cached pathfinding | Implementation detail | Navigation mesh at load time |
| UI layout | Session-ephemeral | Default + user settings |
| Audio state | Mid-track position irrelevant | Scene + trigger state |

### The Gray Zone

Some data falls between essential and derived. Apply this test: **if the game version changes the derivation formula, would loading the saved derived value produce wrong behavior?** If yes, do not save it.

Examples of gray-zone decisions:
- **NPC relationship values**: Essential (player-driven), save them
- **NPC dialogue state**: Often derived from relationship + quest flags — prefer derivation
- **Crafting recipe unlocks**: Essential if player-discovered; derived if level-gated
- **Weather state**: Usually derived from in-game clock + RNG seed, unless player can modify it

### Architectural Principle

Store the **minimum set of facts** from which the full game state can be reconstructed. This is the same principle behind event sourcing in distributed systems: the log of events (essential state) is the source of truth; the current materialized view (derived state) is rebuilt on demand.

---

## 2. Serialization Format Comparison

### Format Overview

| Format | Type | Human-Readable | Schema Required | Zero-Copy | Godot Native |
|--------|------|----------------|-----------------|-----------|--------------|
| JSON | Text | Yes | No | No | Yes (limited) |
| Binary (custom) | Binary | No | Implicit | Possible | — |
| Protocol Buffers | Binary | No | Yes (.proto) | No | No |
| FlatBuffers | Binary | No | Yes (.fbs) | Yes | No |
| MessagePack | Binary | No | No | No | No |
| Godot Resource (.tres/.res) | Text/Binary | .tres yes | Class-based | No | Yes |
| ConfigFile (INI) | Text | Yes | No | No | Yes |
| CBOR | Binary | No | No | No | No |

### Performance Characteristics

Binary serialization is **5-10x faster** than JSON for both read and write operations. File sizes are **50-80% smaller**. In benchmarks, Protocol Buffers performed up to **6x faster** than JSON for equivalent data structures.

**ASCII representation inefficiency**: An integer like `2,147,483,647` requires 10 bytes as ASCII text but only 4 bytes as a 32-bit binary integer. Multiply this across thousands of game entities and the difference becomes significant.

FlatBuffers' zero-copy deserialization means the serialized buffer is accessed in-place without parsing into intermediate objects. Objects don't contain the data — they resolve values via offset calculations when getter methods are called. This makes FlatBuffers the fastest option for deserialization-heavy workloads (e.g., loading large save files).

MessagePack is "binary JSON" — same structure, no schema required, but compressed into binary. It leads on **serialization speed** while FlatBuffers leads on **deserialization speed**.

### When to Use Each

| Format | Best For | Avoid When |
|--------|----------|------------|
| **JSON** | Debug builds, web interop, small saves, modding support | Performance-critical loads, large worlds |
| **Binary (custom)** | Full control, minimal dependencies | Team needs cross-language support |
| **Protobuf** | Network transmission, cross-language, schema evolution | Simple indie games (overhead not justified) |
| **FlatBuffers** | Large game worlds, fast load times, custom engines | Small projects, dynamic schemas |
| **MessagePack** | Drop-in JSON replacement with better perf | Need schema validation |
| **Godot Resource** | Godot projects, editor-inspectable saves | Cross-engine portability |
| **ConfigFile** | User settings, simple key-value data | Complex nested structures |

### Hybrid Approach

Many production games use multiple formats:
- **Settings**: ConfigFile or JSON (human-editable, small)
- **Game state**: Binary or Resources (performance, type safety)
- **Debug/dev saves**: JSON or .tres text (inspector-friendly)
- **Network sync**: Protobuf or FlatBuffers (bandwidth-efficient)

---

## 3. Save Patterns: Snapshot, Delta, Command Log

### Pattern 1: Full Snapshot

The entire game state is serialized into a single blob at save time. This is the simplest and most common approach.

**How it works:**
1. Pause or gate game logic
2. Walk the scene tree / entity list
3. Serialize every persistent object into a flat structure
4. Write to file

**Pros:**
- Simple to implement and debug
- Each save file is self-contained — no dependencies
- Loading is straightforward: deserialize and reconstruct

**Cons:**
- Save files grow with world size
- Save operation can cause frame hitches in large games
- Redundant data if most of the world hasn't changed

**Best for:** Linear games, games with small worlds, checkpoint systems

### Pattern 2: Delta (Differential) Saves

Only changes since a baseline are stored. The baseline can be the initial game state or a previous save.

**How it works:**
1. Maintain a reference state (e.g., level default)
2. At save time, diff current state against reference
3. Store only the delta (changed fields/entities)
4. On load, apply delta to reference to reconstruct

**Networking parallel:** This is exactly how game netcode works — the server stores each tick's game state in a circular buffer, and clients receive delta snapshots based on their last acknowledged state. The same compression logic applies to save files.

**Pros:**
- Much smaller save files for large worlds
- Save operations touch less data (faster)
- Natural fit for open-world games with sparse mutations

**Cons:**
- Requires a reliable baseline (initial state must be deterministic)
- More complex load logic (apply delta to base)
- Migration is harder — changing the baseline breaks existing deltas
- Corruption in the baseline makes all deltas useless

**Best for:** Open-world games, sandbox games, games with large static worlds and localized player changes

### Pattern 3: Command Log (Event Sourcing)

Instead of saving state, save the sequence of player actions. The game state is reconstructed by replaying commands from the start.

**How it works:**
1. Every meaningful player action is recorded as a command object
2. Commands are appended to a persistent log
3. On load, replay all commands from initial state
4. Optional: periodic state snapshots as replay checkpoints

**Variant — Deterministic Replay:** If the game simulation is fully deterministic (same inputs produce same outputs), only the input stream + RNG seed need to be saved. Common in strategy games and fighting games.

**Pros:**
- Perfect replay/undo support (time travel debugging)
- Save files are tiny (just inputs)
- Natural audit trail of player decisions

**Cons:**
- Requires deterministic simulation (no floating-point variance, frame-independent logic)
- Replay time grows with play time (mitigated by periodic snapshots)
- Game logic changes break replay compatibility (every version must reproduce identical simulation)
- Not practical for physics-heavy or real-time action games

**Best for:** Turn-based strategy, puzzle games, roguelikes with replay features

### Hybrid: Snapshot + Command Log

Many production systems combine patterns:
- **Periodic full snapshots** (every N minutes or at checkpoints)
- **Command log between snapshots** (for undo/replay within a session)
- **Delta from last snapshot** (for efficient save between checkpoints)

This gives you fast saves (delta/commands), fast loads (nearest snapshot + short replay), and undo capability.

---

## 4. Versioning and Migration Chains

### The Problem

Games ship updates. Save file schemas evolve. Players expect old saves to work with new versions. Without a versioning strategy, any schema change breaks existing saves.

### Version Number Strategy

Every save file must include a version number in its header. Semantic versioning works well:

| Version Component | Meaning | Save Impact |
|-------------------|---------|-------------|
| **MAJOR** (v2.x.x) | Breaking schema change | Requires migration function |
| **MINOR** (v1.3.x) | New optional fields added | Backward compatible (defaults) |
| **PATCH** (v1.2.4) | Bug fix, no schema change | No migration needed |

### Migration Chain Pattern

The standard approach is a chain of migration functions, each upgrading from version N to N+1:

```
v1 → migrate_v1_to_v2() → v2 → migrate_v2_to_v3() → v3 → ... → current
```

**Implementation principles:**
1. Each save file stores its schema version in the header
2. On load, compare file version to current game version
3. Apply migration functions sequentially until versions match
4. Each migration function transforms the data structure and bumps the version
5. Save the migrated file (optional — avoids re-migration on next load)

**Key rule:** Migration functions must be **preserved forever**. Even if v1 was 3 years ago, a player with a v1 save who skipped updates must be able to load it by running the full chain: v1→v2→v3→...→current.

### Default Values for New Fields

When adding new fields in a minor version, provide defaults so old saves load cleanly:

```
# Pseudocode
if save_data.version < 3:
    save_data.new_difficulty_setting = "normal"  # default
    save_data.new_quest_log = []  # empty
```

This is the simplest form of backward compatibility and handles the majority of save evolution cases.

### Failsafe Objects

The Sims franchise uses a pattern where removed objects (e.g., from uninstalled DLC) are replaced with guaranteed-to-exist base game objects (a basic door, a wooden table). This prevents crashes from missing references without losing the save file entirely.

### Schema Evolution in Binary Formats

Protocol Buffers and FlatBuffers handle versioning at the format level:
- **Protobuf:** New fields get new field numbers; old readers skip unknown fields. Deprecated fields keep their numbers forever (never reuse).
- **FlatBuffers:** Fields identified by position in the vtable. New fields added at the end. Old readers ignore them. Removed fields leave gaps.

This built-in forward/backward compatibility is a major advantage of schema-based binary formats over custom binary serialization.

### Testing Migration

Maintain a library of save files from each shipped version. Automated tests should verify:
1. Each historical save file loads without errors
2. Migrated data matches expected values
3. Re-saving a migrated file produces a valid current-version file
4. Round-trip: save → load → save produces identical output

---

## 5. Autosave and Checkpoint Systems

### Taxonomy of Save Triggers

| Type | Trigger | Player Awareness | Example |
|------|---------|------------------|---------|
| **Manual save** | Player opens menu, selects slot | Explicit | Elder Scrolls, classic RPGs |
| **Quick save** | Single keypress (F5) | Semi-explicit | PC FPS games |
| **Checkpoint** | Reaching a location or event | Implicit (icon flash) | Gears of War, Uncharted |
| **Autosave** | Timer or event-based | Background | Most modern games |
| **Save-on-exit** | Closing the game | Implicit | Roguelikes, mobile games |
| **Continuous** | Every meaningful action | Invisible | Mobile/idle games |

### Checkpoint Design

**What makes a good checkpoint location:**
- **Hallway rule**: Place checkpoints in transitions between encounters, not mid-combat. This minimizes the state that needs saving (no enemy positions, no active projectiles, no animation states).
- **Frequency**: Too sparse = frustration after failure. Too frequent = trivializes difficulty. Celeste's one-screen-one-checkpoint model works because screens are small, discrete challenge units.
- **No-backtrack guarantee**: After a checkpoint, the player should never need to re-traverse already-cleared content to attempt the next challenge.

**What to save at a checkpoint vs. mid-action:**
- **Checkpoint**: Inventory, progression flags, player stats, current level ID, position at checkpoint marker. Simple.
- **Mid-action save** (save-anywhere): All of the above PLUS enemy positions, ongoing events, animation states, physics state, AI state machines, environmental changes. Much harder.

### Autosave Timing

**Event-driven autosave** (preferred):
- After completing a quest/mission
- When entering a new area
- After acquiring a key item
- After significant player decisions
- At natural pause points (cutscene start/end)

**Timer-driven autosave** (supplement):
- Every N minutes of active gameplay
- Must avoid saving during boss fights, cutscenes, or scripted sequences
- Should be throttled (minimum interval between saves to avoid disk thrashing)

**Technical considerations for autosave timing:**
- **Frame budget**: Serialization must complete within acceptable frame time or be done asynchronously on a background thread
- **State consistency**: If saving asynchronously, the game state must be snapshotted atomically (copy-on-write or pause-and-serialize)
- **Save indicator**: Always show a visual indicator during saves (spinning icon). Console certification requirements mandate this.
- **Slot rotation**: Autosaves should rotate through 2-3 slots. If the latest autosave is corrupt, the player falls back to the previous one. Never overwrite the only copy.

### Dual Save Systems

Many modern games combine checkpoint + manual save:
- **God of War, Resident Evil 4**: Save points for permanent progress, checkpoints for death recovery
- **Castlevania: Dawn of Sorrow**: Pause-to-save creates a temporary marker destroyed on load — enables breaks without reducing difficulty
- **Super Mario 64**: Saves progression (stars collected) but not exact position — player always restarts at the hub

### Accessibility Considerations

- Disabled players need frequent checkpoints divorced from lives systems
- Allow save-and-quit at any time (don't punish real-life interruptions)
- Multiple save slots prevent accidental overwrite of progress
- Separate difficulty from save restrictions — hard gameplay does not require limiting saves

---

## 6. Cloud Save Systems

### Steam Cloud

Steam provides two integration paths:

**1. ISteamRemoteStorage API (Full Control)**

Direct API integration giving granular control over cloud file management.

Key methods:
- `FileWrite()` / `FileRead()` — read/write files up to 100MB per call
- `SetSyncPlatforms()` — control which platforms sync which files (default: all)
- `BeginFileWriteBatch()` / `EndFileWriteBatch()` — batch hints for suspend/resume (Steam Deck)
- `GetLocalFileChangeCount()` / `GetLocalFileChange()` — dynamic sync notifications

**2. Steam Auto-Cloud (Zero Code)**

File-based configuration in Steamworks admin panel. Requires five settings per root path:
- **Root**: Predefined location (App Install Dir, WinMyDocuments, LinuxXdgDataHome, etc.)
- **Subdirectory**: Relative path (supports `{64BitSteamID}`, `{Steam3AccountID}` variables)
- **Pattern**: File mask (e.g., `*.sav`, `save_*.dat`)
- **OS**: Target platforms
- **Recursive**: Include subdirectories

**Cross-platform sync with Auto-Cloud:** Default behavior syncs files only within the specified OS. For cross-platform saves, define a single root path (typically Windows) and add Root Overrides for other platforms.

**Quotas:** Per-user per-game basis. Files over 256MB may cause suboptimal endpoint selection. Recommended: keep individual files small and split by change frequency.

**Dynamic Cloud Sync (Steam Deck):** Enables mid-session sync for suspend/resume scenarios. Uploads changes at suspend time, downloads on resume, posts `RemoteStorageLocalFileChange_t` callback.

**Conflict Resolution:** When Steam detects a mismatch between local and cloud versions (e.g., playing offline then reconnecting), it presents a conflict dialog asking the player to choose local or cloud files. Developers cannot customize this behavior — it is platform-controlled.

**Best practices from Valve:**
- Avoid syncing machine-specific settings (resolution, keybindings)
- Split save data by change frequency (settings change rarely; game state changes often)
- Use smaller files for better sync performance
- Include Steam ID in save paths for multi-user machines
- Debug via `%Steam Install%/logs/cloud_log.txt`

### Epic Online Services (EOS)

EOS Cloud Save provides cross-platform synchronization with:
- **1GB baseline sync quota** per user (adjustable)
- Developer Portal configuration (no API code required for basic setup)
- Conflict detection with platform-managed resolution dialog
- Support for Windows and Mac; cross-platform via EOS account linking

Hades (Supergiant Games) uses EOS for cross-platform cloud saves between Nintendo Switch and PC, demonstrating the engine/platform-agnostic nature of the service.

### Cross-Platform Cloud Save Architecture

For true cross-platform saves (PC + console + mobile):

1. **Central account system**: Link platform accounts to a single game identity (EOS, custom backend)
2. **Canonical save format**: Platform-agnostic serialization (no platform-specific types)
3. **Conflict resolution strategy**:
   - **Last-write-wins**: Simple but risks data loss
   - **Merge**: Complex but preserves both changes (only works for certain data structures)
   - **Player choice**: Show both timestamps and let the player decide (Steam's approach)
   - **Hybrid**: Auto-merge non-conflicting fields, prompt on conflicts
4. **Bandwidth optimization**: Sync only changed files, not the full save directory
5. **Offline support**: Queue changes when offline, resolve on reconnect

### Console Platform Requirements

- **PlayStation**: PS Plus required for cloud saves. Platform APIs for safe save operations.
- **Xbox**: Xbox Live cloud saves automatic for all digital games.
- **Nintendo Switch**: Nintendo Switch Online required. Limited cloud save support (some games excluded by developer choice).

---

## 7. Genre-Specific Save Design

### RPGs / Open World

**Characteristics:** Large world state, dozens of hours of play, complex inventory/progression
**Pattern:** Full snapshot with multiple manual save slots + autosave rotation
**What to save:** Player stats, inventory, quest flags, world mutations (doors opened, NPCs killed, items looted), map exploration state, party composition
**Key challenge:** Save file size grows with world exploration. Delta saves from initial world state help.
**Example:** Skyrim — manual saves, quick saves, 3 rotating autosaves. Notorious for save bloat in long playthroughs.

### Linear Action / FPS

**Characteristics:** Level-based progression, minimal persistent state between levels
**Pattern:** Checkpoint-only or checkpoint + quick save
**What to save:** Current level, checkpoint ID, inventory/loadout, difficulty setting
**Key challenge:** Checkpoint placement determines difficulty perception. Save state at checkpoints is minimal (hallway rule).
**Example:** Gears of War — invisible checkpoints, no manual save. State is just level progress + inventory.

### Strategy / 4X / City Builders

**Characteristics:** Enormous world state, hundreds of entities, deterministic simulation
**Pattern:** Full snapshot (manual save) + autosave on turn boundaries
**What to save:** Full map state, all entity positions/stats, tech trees, diplomacy state, RNG state
**Key challenge:** Save files can be massive (Civilization 6 saves are 1-5MB compressed). Serialization time can cause multi-second pauses.
**Possible optimization:** Deterministic replay (save initial state + all player inputs). Factorio uses this approach — saves are a replay log from a known initial state.

### Roguelikes / Permadeath

**Characteristics:** Single life, procedurally generated content, run-based progression
**Pattern:** Save-on-exit + delete-on-load (or delete-on-death)
**What to save:** Current run state (floor, inventory, HP, map seed). Meta-progression (unlocks, achievements) saved separately and persists across runs.
**Key challenge:** Preventing savescumming while allowing legitimate pause/resume (see Section 10).
**Example:** Cogmind — save-on-exit in all modes, quicksave in non-Rogue modes, leaderboard exclusion for quickloaded runs.

### Mobile / Casual / Idle

**Characteristics:** Frequent interruptions, short sessions, offline progress
**Pattern:** Continuous autosave (every meaningful action) + cloud sync
**What to save:** Currency, progression, timestamp of last session (for offline progress calculation)
**Key challenge:** Battery/storage efficiency. Save operations must be lightweight. Conflict resolution for multi-device play.

### Sandbox / Creative (Minecraft, Terraria)

**Characteristics:** Player-created content is the game state. World is the save.
**Pattern:** Chunked world saves (only modified chunks written) + autosave timer
**What to save:** World chunks (terrain + placed blocks + entities), player inventory, world settings
**Key challenge:** World size can be unbounded. Chunk-based saving limits I/O to modified regions. Corruption in one chunk should not invalidate the entire world.

### Visual Novels / Narrative

**Characteristics:** Branching story paths, text-heavy, minimal game state
**Pattern:** Manual save at any point + autosave at decision points
**What to save:** Current scene ID, dialogue index, choice history, character relationship values, CG unlock flags
**Key challenge:** Players create many save files to explore branches. Storage is cheap (saves are tiny).

---

## 8. Godot Save System

Godot 4 provides four native approaches to saving data, all sharing the same underlying serialization engine for Godot-specific types (Vector2, Color, NodePath, etc.).

### Method 1: FileAccess.store_var / get_var (Simple Binary)

Binary serialization using Godot's internal var_to_bytes / bytes_to_var. Supports all native Godot types. Disables object serialization by default (no code execution risk).

```gdscript
# Save
var data := {
    "player_pos": player.global_position,
    "health": player.health,
    "inventory": player.inventory_ids,
    "quest_flags": quest_manager.completed
}
var file := FileAccess.open("user://savegame.dat", FileAccess.WRITE)
file.store_var(data)

# Load
var file := FileAccess.open("user://savegame.dat", FileAccess.READ)
var data = file.get_var()
player.global_position = data["player_pos"]
```

**Use when:** Simple data structures, don't need human-readable files.
**Limitation:** No type safety, no schema — just dictionaries.

### Method 2: ConfigFile (INI Format)

Section-based key-value storage. Best for user settings.

```gdscript
# Save settings
var config := ConfigFile.new()
config.set_value("Graphics", "fullscreen", true)
config.set_value("Graphics", "resolution", Vector2i(1920, 1080))
config.set_value("Audio", "master_volume", 0.8)
config.save("user://settings.cfg")

# Load settings
var config := ConfigFile.new()
config.load("user://settings.cfg")
var fullscreen: bool = config.get_value("Graphics", "fullscreen", false)
var resolution: Vector2i = config.get_value("Graphics", "resolution", Vector2i(1280, 720))
```

**Use when:** User-modifiable settings, simple config.
**Limitation:** Flat structure (sections + keys), not suited for nested data.

### Method 3: Custom Resources (.tres / .res)

The most powerful Godot-native approach. Define a class extending Resource with @export variables. Godot handles serialization, type safety, and editor integration automatically.

```gdscript
# Define save data structure
class_name SaveGame
extends Resource

@export var player_health := 100
@export var player_position := Vector2.ZERO
@export var inventory: Array[InventoryItem] = []
@export var quest_flags: Dictionary = {}
@export var play_time_seconds: float = 0.0

# Save
func save_game(save_data: SaveGame) -> void:
    var path := "user://savegame.tres" if OS.is_debug_build() else "user://savegame.res"
    var error := ResourceSaver.save(save_data, path)
    if error != OK:
        push_error("Save failed: " + error_string(error))

# Load
func load_game() -> SaveGame:
    var path := "user://savegame.tres" if OS.is_debug_build() else "user://savegame.res"
    if ResourceLoader.exists(path):
        return ResourceLoader.load(path, "", ResourceLoader.CACHE_MODE_IGNORE) as SaveGame
    return SaveGame.new()  # Return defaults if no save exists
```

**Key details:**
- Variables MUST be `@export` to be serialized
- `.tres` = text format (human-readable, good for dev). `.res` = binary (smaller, good for release)
- `CACHE_MODE_IGNORE` prevents stale cached data on repeated loads
- Resources can contain other Resources (nested save structures)
- Arrays of Resources are serialized automatically (e.g., `Array[Character]`)

**Use when:** Complex structured data, need type safety, want editor inspection during development.

**Security note:** Loading `.tres` files from untrusted sources can execute arbitrary code (GDScript embedded in resources). Use the Godot Safe Resource Loader addon for user-generated content.

### Method 4: JSON (Cross-Platform Interop)

Standard JSON via Godot's JSON class. Requires manual conversion for Godot-specific types.

```gdscript
# Save
var data := {"health": 100, "position": {"x": player.position.x, "y": player.position.y}}
var json_string := JSON.stringify(data)
var file := FileAccess.open("user://savegame.json", FileAccess.WRITE)
file.store_line(json_string)

# Load
var file := FileAccess.open("user://savegame.json", FileAccess.READ)
var json := JSON.new()
json.parse(file.get_as_text())
var data = json.data
```

**Limitations:** No int vs. float distinction (everything is float). No native Vector2/Color support. Requires manual type conversion code that the other methods handle automatically.

**Use when:** Exchanging data with web backends, modding support, cross-engine portability.

### Method 5: var_to_str / str_to_var (Foundation Layer)

Low-level text serialization that the other methods build on. Converts any Godot data structure to a human-readable string representation.

**Security warning:** `str_to_var()` can execute arbitrary code. Never use on untrusted input.

### Godot File Paths

- `user://` — Player data directory. Writable. Location varies by OS (query with `OS.get_user_data_dir()`)
- `res://` — Project directory. **Read-only in exported builds.** Never save player data here.

### Godot Method Comparison

| Method | Format | Type Safety | Human-Readable | Nested Data | Security |
|--------|--------|-------------|----------------|-------------|----------|
| store_var/get_var | Binary | Moderate | No | Yes (dict) | Safe (default) |
| ConfigFile | INI text | Low | Yes | Flat only | Safe |
| Resource (.tres) | Text | High | Yes | Yes (nested Resources) | Caution with untrusted |
| Resource (.res) | Binary | High | No | Yes (nested Resources) | Caution with untrusted |
| JSON | Text | Low | Yes | Yes | Safe |

### GDQuest Recommendation Summary

- **Most projects**: FileAccess.store_var (simple, safe, fast)
- **Complex/structured data**: Custom Resources (type safety, editor integration)
- **Settings**: ConfigFile or Resources
- **External integration**: JSON

### Godot Save Migration Strategy

When save structures change between versions:
1. Keep old Resource classes in the project (renamed, e.g., `SaveGameV1`)
2. Write migration code: load old format → create new Resource → copy/transform data
3. Save the migrated instance as the new format
4. Include a version number in the save data for routing to the correct migration path

---

## 9. Anti-Corruption: Atomic Writes and Backup Rotation

Save file corruption is one of the most damaging bugs a game can have. A player loses hours of progress because the game wrote a partial file during a crash or power loss. Prevention requires understanding the OS I/O stack.

### Why Corruption Happens

1. **Write-behind buffers**: All modern filesystems buffer writes in RAM before flushing to disk. A crash between buffer and flush = data loss.
2. **Non-atomic multi-page writes**: OS splits files into pages (typically 4KB on Linux). A write spanning multiple pages can complete partially — some pages flushed, others not.
3. **Direct overwrite**: Writing to the same file being read. If the process dies mid-write, neither old nor new data is intact.

### The Atomic Write Pattern

The gold standard for safe file writes:

```
1. Write data to a temporary file (e.g., savegame.tmp)
2. fsync(temp_file)           — flush file content to disk
3. close(temp_file)
4. rename(temp_file → savegame.dat)  — atomic on POSIX
5. fsync(parent_directory)    — flush the directory entry
```

**Why this works:**
- `rename()` is guaranteed atomic on POSIX systems. The filesystem either sees the old file or the new file, never a partial state.
- `fsync(file)` ensures the data is on physical media, not just in OS buffers.
- `fsync(directory)` ensures the rename operation itself is durable. Without it, a reboot could show the old filename pointing to the old data.

**Critical detail often missed:** Many implementations skip the directory fsync. Without it, after a crash the rename may not be durable — the old file could reappear. PostgreSQL, SQLite, and other databases that care about durability all fsync the directory.

### Backup Rotation Pattern

Even with atomic writes, defense in depth is essential:

```
# Before saving:
1. If savegame.dat.bak2 exists, delete it
2. Rename savegame.dat.bak1 → savegame.dat.bak2
3. Rename savegame.dat → savegame.dat.bak1
4. Atomic-write new savegame.dat (temp + fsync + rename)

# On load, try in order:
1. savegame.dat (latest)
2. savegame.dat.bak1 (previous)
3. savegame.dat.bak2 (fallback)
```

This gives three generations of saves. If the latest is corrupt, fall back. The cost is 3x storage per save slot — negligible for most games.

### Autosave Slot Rotation

For autosaves specifically, rotate through numbered slots:

```
autosave_0.dat → autosave_1.dat → autosave_2.dat → autosave_0.dat → ...
```

Write the next slot, then update a pointer file indicating the latest valid slot. If a write fails, the previous slot is still valid.

### Validation on Load

After reading a save file, validate before using:

1. **Magic number**: First 4 bytes identify the file format (e.g., `SAVE`)
2. **Version check**: Second field is the schema version
3. **Checksum**: CRC32 or SHA-256 hash of the payload stored in the header. Recompute on load and compare.
4. **Structural validation**: Verify required fields exist, arrays have expected lengths, enum values are in range
5. **Graceful degradation**: If validation fails, try backup files. If all fail, offer to start a new game rather than crashing.

### Console Platform Requirements

Console certification (PlayStation, Xbox, Nintendo) often mandates:
- Visual save indicator shown during writes
- Minimum display time for save indicator (e.g., 2 seconds)
- Use of platform-specific safe save APIs (which handle atomicity internally)
- Warning against removing storage during saves
- Graceful handling of full storage media

### Write-Ahead Logging (WAL)

For continuous-save games (idle games, MMO-like persistence), WAL provides crash-safe incremental updates:

1. All state changes written to a log file first
2. Log periodically flushed to the main save file
3. On crash recovery, replay uncommitted log entries
4. Periodic compaction merges log into main file

This is the same technique used by SQLite, PostgreSQL, and most databases. Overkill for most games, but valuable for always-on persistence requirements.

---

## 10. Anti-Savescum: Roguelike Permadeath Enforcement

### The Fundamental Problem

On platforms where the player controls the filesystem, **technical prevention of savescumming is impossible** for a sufficiently motivated player. Any local save file can be copied, and the game cannot prevent OS-level file operations. The roguelike community broadly considers technological anti-savescum measures a waste of development effort.

### Design-Based Approaches (Preferred)

Rather than fighting the player, make savescumming unnecessary or unrewarding:

**1. Procedural Generation**
If the dungeon layout, enemy placement, and loot are random each run, there is no single "correct" path to savescum toward. The classic roguelike philosophy: "nobody could ruin the fun by savescumming and then publishing the map of the rogue maze; the rogue maze changed every game."

**2. Save-on-Exit / Delete-on-Load**
The standard roguelike save pattern:
- Game saves automatically when the player quits
- On load, the save file is deleted (or invalidated)
- If the player dies, the save is deleted
- This allows pause/resume across sessions without enabling save-restore loops

**3. Run-Based Meta-Progression**
Design the progression system so death is part of the loop:
- Dead characters yield resources for permanent unlocks
- More successful runs yield more upgrade currency
- Players are incentivized to play forward, not reload backward
- Examples: Hades, Dead Cells, Rogue Legacy

**4. Visibility, Not Prevention**
Cogmind's approach: allow quicksave/load but make it visible:
- HUD displays the number of times the current run has been loaded
- Quickloaded runs are excluded from leaderboards
- Players can disable quicksave in settings to avoid temptation
- Rogue mode (highest difficulty) disables quicksave entirely

**5. Conditional Save Restrictions**
Cogmind also restricts *when* quicksaving is available:
- Can only save when no enemies are visible and no enemies know the player's location
- Prevents save-before-every-combat while allowing legitimate save-and-quit

### Technical Approaches (Limited Effectiveness)

For games that want some technical friction:

| Technique | How It Works | Circumvention |
|-----------|-------------|---------------|
| **Delete-on-load** | Save file removed after loading | Copy file before loading |
| **Save file hash** | Hash stored separately; mismatch = invalid | Find and update hash |
| **Server-side saves** | State stored on developer's server | Only works with always-online |
| **Save file encryption** | Encrypted with device-specific key | Reverse-engineer the key |
| **OS file locking** | Lock save file while game runs | Kill process, copy file |
| **Timestamp validation** | Detect file modification outside game | Modify file timestamps |

**Server-side saves** are the only truly effective technical solution, but they require always-online connectivity — unacceptable for most single-player games.

### Philosophical Position

The roguelike development community's consensus: **persuasion over prevention**. A clear explanation of why permadeath matters to the game experience is more effective than technical countermeasures. Players who want to savescum will find a way; players who understand the design intent will play as intended.

---

## 11. Settings Persistence

Game settings (graphics, audio, controls) have different requirements from game state saves and should be stored separately.

### Settings vs. Game State

| Aspect | Settings | Game State |
|--------|----------|------------|
| **Scope** | Per-installation or per-user | Per-save-slot |
| **Size** | Tiny (< 1KB) | Variable (KB to MB) |
| **Change frequency** | Rarely (options menu only) | Constantly (gameplay) |
| **Format** | Human-readable preferred | Performance preferred |
| **Cloud sync** | Usually no (machine-specific) | Yes |
| **Loss impact** | Minor inconvenience | Major frustration |

### What Goes in Settings

- Graphics: resolution, fullscreen mode, VSync, quality presets, FoV
- Audio: master/music/SFX/voice volumes, device selection
- Controls: keybindings, mouse sensitivity, controller deadzone
- Accessibility: subtitles, colorblind mode, screen shake, difficulty
- Language / locale
- UI scale

### What Does NOT Go in Settings

- Save-slot-specific data (difficulty chosen at game start)
- Machine-specific hardware detection results (recalculate at startup)
- Anything requiring migration when the options menu changes

### Storage Recommendations by Engine

| Engine | Recommended | File |
|--------|-------------|------|
| **Godot** | ConfigFile | `user://settings.cfg` |
| **Unity** | PlayerPrefs or JSON file | Registry (Win) / plist (Mac) |
| **Unreal** | GameUserSettings | `GameUserSettings.ini` |
| **Custom** | INI, TOML, or JSON | App data directory |

### Default Values Pattern

Always define defaults in code, not in the settings file. On first launch (no settings file exists), the game uses code defaults. When the player changes a setting, only the changed value is written. On load, merge saved settings over code defaults. This naturally handles new settings added in updates — they get the code default until the player explicitly changes them.

---

## 12. Decision Framework

### Choosing a Save Pattern

```
Is the game turn-based with deterministic simulation?
  └─ Yes → Consider command log / deterministic replay
  └─ No
      │
      Is the world large with sparse player changes?
        └─ Yes → Delta saves from initial state
        └─ No → Full snapshot
```

### Choosing a Serialization Format

```
Is human-readability required for modding/debugging?
  └─ Yes → JSON (cross-platform) or Godot .tres (Godot only)
  └─ No
      │
      Is load speed critical (large worlds)?
        └─ Yes → FlatBuffers (zero-copy) or custom binary
        └─ No
            │
            Is cross-language/cross-engine support needed?
              └─ Yes → Protobuf or MessagePack
              └─ No → Engine-native format (Godot Resources, Unity BinaryFormatter)
```

### Minimum Viable Save System Checklist

1. [ ] Version number in save header
2. [ ] Essential state only (no derived state)
3. [ ] Atomic writes (temp + fsync + rename)
4. [ ] Backup rotation (at least 2 generations)
5. [ ] Validation on load (magic number + checksum)
6. [ ] Graceful failure (fall back to backup, then offer new game)
7. [ ] Settings stored separately from game state
8. [ ] Autosave with slot rotation
9. [ ] Visual save indicator during writes
10. [ ] Migration path for version N-1 → N

---

## 13. Sources

### Save System Architecture & Design
- [Game Design Patterns: Complete Guide to Scalable Game Architecture](https://generalistprogrammer.com/game-design-patterns)
- [Game Programming Patterns](https://gameprogrammingpatterns.com/)
- [Save Game Patterns — Game Design Wiki](https://www.ludism.org/gamedesign/SaveGamePatterns)
- [Saving the Day: Save Systems in Games — Gamedeveloper.com](https://www.gamedeveloper.com/design/saving-the-day-save-systems-in-games)
- [Serialization For Games — Gabriel's Virtual Tavern](https://jorenjoestar.github.io/post/serialization_for_games/)
- [Serialization for C# Games — Chickensoft](https://chickensoft.games/blog/serialization-for-csharp-games)
- [Beginning Game Development: Save Systems — Medium](https://medium.com/@lemapp09/beginning-game-development-save-systems-28ac38064b54)
- [Saved game — Wikipedia](https://en.wikipedia.org/wiki/Saved_game)

### Serialization Formats
- [JSON vs Binary Serialization — That One Game Dev](https://thatonegamedev.com/cpp/json-vs-binary-serialization/)
- [A Comparison Of Serialization Formats — mbedded.ninja](https://blog.mbedded.ninja/programming/serialization-formats/a-comparison-of-serialization-formats/)
- [Beating JSON Performance with Protobuf — Auth0](https://auth0.com/blog/beating-json-performance-with-protobuf/)
- [Comparing Data Serialization Formats — Qt Blog](https://www.qt.io/blog/comparing-data-serialization-formats)
- [Binary Serialization Formats: A Technical Benchmark — Medium](https://medium.com/@shekhar.manna83/binary-serialization-formats-e2703f053010)
- [FlatBuffers — Wikipedia](https://en.wikipedia.org/wiki/FlatBuffers)
- [MessagePack — msgpack.org](https://msgpack.org/index.html)
- [Protobuf vs JSON — Gravitee](https://www.gravitee.io/blog/protobuf-vs-json)

### Godot Save System
- [Saving and Loading Games in Godot 4 (with resources) — GDQuest](https://www.gdquest.com/library/save_game_godot4/)
- [Save and Load: Godot 4 Cheat Sheet — GDQuest](https://www.gdquest.com/library/cheatsheet_save_systems/)
- [Saving/loading data — Godot 4 Recipes (KidsCanCode)](https://kidscancode.org/godot_recipes/4.x/basics/file_io/index.html)
- [Saving games — Godot Engine Documentation](https://docs.godotengine.org/en/stable/tutorials/io/saving_games.html)
- [Godot Save & Load System: Complete Developer's Guide](https://eathealthy365.com/godot-save-load-system-a-complete-developer-s-guide/)
- [Simple Save Systems in Godot with ConfigFiles — Wayline](https://www.wayline.io/blog/godot-save-systems-configfiles)
- [Implementing Save/Load Systems — Complete Comparison — uhiyama-lab](https://uhiyama-lab.com/en/notes/godot/save-load-system/)
- [Custom Resources are OP in Godot 4 — Ezcha](https://ezcha.net/news/3-1-23-custom-resources-are-op-in-godot-4)
- [Resource Management and Saving — Godot Docs DeepWiki](https://deepwiki.com/godotengine/godot-docs/8.4-resource-management-and-saving)

### Versioning & Migration
- [Backward Compatible Save Files — Unity Discussions](https://discussions.unity.com/t/backward-compatible-save-files/779866)
- [How to Transfer Save Data Through Versions — GameDev.net](https://gamedev.net/forums/topic/702903-how-to-transfer-save-data-through-versions/)
- [Updating Save Files in New Game Versions — Unreal Forums](https://forums.unrealengine.com/t/updating-save-files-in-new-game-versions/1978015)
- [Backward Compatibility: Versioning, Migrations, and Testing — Medium](https://medium.com/@QuarkAndCode/backward-compatibility-versioning-migrations-and-testing-b69637ca5e3d)
- [Schema Evolution and Compatibility — Confluent Documentation](https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html)

### Autosave & Checkpoints
- [Experienced Points: Why We Have Checkpoint Saves — Twenty Sided](https://www.shamusyoung.com/twentysidedtale/?p=19519)
- [Saving the Game Guidelines — Accessible Game Design](https://accessiblegamedesign.com/guidelines/saving.html)
- [Checkpoints, Save States, and Save Availability — Access-Ability](https://access-ability.uk/2022/04/25/checkpoints-save-states-and-save-availability/)
- [Understanding Checkpoints and Respawn Mechanics — Zen & Chill](https://zenandchill.com/checkpoints-and-respawn/)

### Cloud Saves
- [Steam Cloud — Steamworks Documentation](https://partner.steamgames.com/doc/features/cloud)
- [ISteamRemoteStorage Interface — Steamworks Documentation](https://partner.steamgames.com/doc/api/ISteamRemoteStorage)
- [Cloud Saves — Epic Online Services Developer](https://dev.epicgames.com/docs/epic-games-store/services/cloud-save)
- [Quick Guide to Steam Cloud Saves — Gamedeveloper.com](https://www.gamedeveloper.com/programming/quick-guide-to-steam-cloud-saves)
- [Hades Uses EOS for Cross-Platform Cloud Saves — Epic Games](https://dev.epicgames.com/en-US/news/hades-uses-epic-online-services-to-incorporate-cross-platform-cloud-saves-and-achievements)
- [Persistent Data: How to Save Your Game States and Settings — Unity Blog](https://unity.com/blog/games/persistent-data-how-to-save-your-game-states-and-settings)

### Anti-Corruption & Atomic Writes
- [Towards Atomic File Modifications — DEV Community](https://dev.to/martinhaeusler/towards-atomic-file-modifications-2a9n)
- [PSA: Avoid Data Corruption by Syncing to the Disk — ELL Blog](https://blog.elijahlopez.ca/posts/data-corruption-atomic-writing/)
- [atomically — npm (fabiospampinato)](https://github.com/fabiospampinato/atomically)
- [python-atomicwrites — Documentation](https://python-atomicwrites.readthedocs.io/)
- [Console Game Saves and Corruption — GameDev.net](https://gamedev.net/forums/topic/598615-console-game-saves-and-corruption/4791249/)
- [How Does a Video Game Get Corrupted — Quora](https://www.quora.com/How-exactly-does-a-video-game-get-corrupted-when-turning-it-off-while-saving)

### Anti-Savescum & Roguelike Design
- [Permadeath — RogueBasin](https://www.roguebasin.com/index.php/Permadeath)
- [Alternatives to Permadeath — RogueBasin](https://www.roguebasin.com/index.php/Alternatives_to_Permadeath)
- [Cheating — RogueBasin](https://www.roguebasin.com/index.php?title=Cheating)
- [Save Scumming Prevention — rec.games.roguelike.development](https://groups.google.com/d/topic/rec.games.roguelike.development/IdE-ezofal0)
- [Quicksaving and Restore Points — Cogmind / Grid Sage Games](https://www.gridsagegames.com/blog/2019/09/quicksaving-restore-points/)
- [Permaconsequence and Permadeath — Zeno Rogue (Medium)](https://zenorogue.medium.com/permaconsequence-and-permadeath-c39967116c0a)

### State Serialization Patterns
- [Snapshot Deltas and Serialization — GameDev.net](https://www.gamedev.net/forums/topic/717013-how-best-to-handle-snapshot-deltas-and-serialization/)
- [Command Pattern for Game Architecture — Medium](https://medium.com/gamedev-architecture/decoupling-game-code-via-command-pattern-debugging-it-with-time-machine-2b177e61556c)
- [State Management — Naninovel Documentation](https://naninovel.com/guide/state-management.html)

### Settings Persistence
- [Persistent Data: How to Save Your Game States and Settings — Unity Blog](https://blog.unity.com/games/persistent-data-how-to-save-your-game-states-and-settings)
- [How to Use PlayerPrefs in Unity — Medium](https://medium.com/@joshua.wiscaver/how-to-use-playerprefs-in-unity-saving-and-retrieving-player-data-9661b50d4259)
- [Proper Way to Save Game Settings — Unreal Forums](https://forums.unrealengine.com/t/proper-way-to-save-various-game-settings/417210)
