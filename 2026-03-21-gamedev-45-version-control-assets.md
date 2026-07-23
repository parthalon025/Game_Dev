# Version Control for Game Projects with Large Assets

**Date:** 2026-03-21
**Type:** Deep Research
**Domain:** Game Development Infrastructure
**Confidence:** High (multiple corroborating sources, community-validated patterns)

---

## BLUF

Git + Git LFS is the right choice for solo and small-team game projects (especially Godot). It is free, well-documented, and integrates with GitHub/GitLab CI. Perforce remains the AAA standard for teams >20 or repos >200GB. The critical setup steps are: (1) commit `.gitattributes` before any binary files, (2) track all binary extensions via LFS, (3) use text-based scene formats (`.tscn`/`.tres` in Godot), (4) enforce scene ownership or file locking to prevent binary merge conflicts, and (5) adopt a modular scene architecture. This document provides copy-paste-ready configurations for `.gitattributes`, `.gitignore`, directory structure, and naming conventions.

---

## Table of Contents

1. [Git LFS Setup](#1-git-lfs-setup)
2. [Complete .gitattributes for Game Assets](#2-complete-gitattributes-for-game-assets)
3. [Godot .gitignore Template](#3-godot-gitignore-template)
4. [VCS Comparison: Git LFS vs Perforce vs Plastic SCM](#4-vcs-comparison-git-lfs-vs-perforce-vs-plastic-scm)
5. [Branching Strategies for Game Projects](#5-branching-strategies-for-game-projects)
6. [Asset Naming Conventions](#6-asset-naming-conventions)
7. [Directory Structure](#7-directory-structure)
8. [Merge Conflict Prevention for Scene Files](#8-merge-conflict-prevention-for-scene-files)
9. [File Locking Workflows](#9-file-locking-workflows)
10. [Git Submodules for Shared Assets](#10-git-submodules-for-shared-assets)
11. [Advanced: Sparse Checkout and Partial Clone](#11-advanced-sparse-checkout-and-partial-clone)
12. [Self-Hosted LFS Server Options](#12-self-hosted-lfs-server-options)
13. [Team Workflow Recommendations](#13-team-workflow-recommendations)
14. [Cost Analysis](#14-cost-analysis)
15. [Recommendations](#15-recommendations)

---

## 1. Git LFS Setup

### Why Git LFS Is Required for Game Projects

Git was designed for text-based source code. Every commit stores a full copy of each changed binary file. Without LFS, a 500MB texture atlas modified 10 times produces 5GB of history. Git LFS replaces large binary files with lightweight pointer files in the repository, storing the actual content on a separate LFS server.

### Installation and Initialization

```bash
# Install Git LFS (one-time, per machine)
# macOS
brew install git-lfs

# Ubuntu/Debian
sudo apt install git-lfs

# Windows (via Git for Windows installer, or)
choco install git-lfs

# Initialize LFS in your user profile (one-time)
git lfs install

# Initialize a new game project
mkdir my-game && cd my-game
git init
git lfs install  # Also initializes per-repo hooks
```

### Critical Setup Order

The `.gitattributes` file MUST be committed before any binary files are added to the repository. If binary files are committed before LFS tracking is configured, they will be stored directly in Git history and cannot be retroactively moved to LFS without history rewriting.

```bash
# Step 1: Create .gitattributes (see Section 2 for complete file)
# Step 2: Commit it FIRST
git add .gitattributes
git commit -m "Configure Git LFS tracking for binary assets"

# Step 3: Now add project files
git add .
git commit -m "Initial project setup"
```

### Verifying LFS Is Working

```bash
# Check which files are tracked by LFS
git lfs ls-files

# Check LFS status
git lfs status

# Verify tracking rules
git lfs track

# Check LFS environment
git lfs env
```

### GitHub LFS Limits (Free Tier)

| Resource        | Free Limit           |
|-----------------|----------------------|
| Storage         | 1 GB total           |
| Bandwidth       | 1 GB / month         |
| Max file size   | 2 GB per file        |
| Data pack addon | $5/mo for 50GB + 50GB bandwidth |

For projects exceeding these limits, consider self-hosting (Section 12) or GitLab (10 GB LFS per project on free tier).

---

## 2. Complete .gitattributes for Game Assets

This is a comprehensive `.gitattributes` file covering all common game asset types. It is assembled from the Godot community gist by karbassi, Godot forum recommendations, and general game development best practices. Engine-agnostic but includes Godot-specific notes.

```gitattributes
# =============================================================================
# .gitattributes — Game Project (Godot / Engine-Agnostic)
# =============================================================================
# IMPORTANT: Commit this file BEFORE adding any binary assets to the repo.

# Normalize line endings for all text files
* text=auto eol=lf

# =============================================================================
# Godot text formats — keep in regular Git (diffable, mergeable)
# =============================================================================
*.gd        text diff
*.tscn      text diff
*.tres      text diff
*.cfg       text diff
*.import    text diff
*.gdshader  text diff
*.gdextension text diff

# =============================================================================
# 3D Models
# =============================================================================
*.3dm       filter=lfs diff=lfs merge=lfs -text
*.3ds       filter=lfs diff=lfs merge=lfs -text
*.blend     filter=lfs diff=lfs merge=lfs -text
*.c4d       filter=lfs diff=lfs merge=lfs -text
*.collada   filter=lfs diff=lfs merge=lfs -text
*.dae       filter=lfs diff=lfs merge=lfs -text
*.dxf       filter=lfs diff=lfs merge=lfs -text
*.fbx       filter=lfs diff=lfs merge=lfs -text
*.glb       filter=lfs diff=lfs merge=lfs -text
*.gltf      filter=lfs diff=lfs merge=lfs -text
*.jas       filter=lfs diff=lfs merge=lfs -text
*.lws       filter=lfs diff=lfs merge=lfs -text
*.lxo       filter=lfs diff=lfs merge=lfs -text
*.ma        filter=lfs diff=lfs merge=lfs -text
*.max       filter=lfs diff=lfs merge=lfs -text
*.mb        filter=lfs diff=lfs merge=lfs -text
*.obj       filter=lfs diff=lfs merge=lfs -text
*.ply       filter=lfs diff=lfs merge=lfs -text
*.skp       filter=lfs diff=lfs merge=lfs -text
*.stl       filter=lfs diff=lfs merge=lfs -text
*.ztl       filter=lfs diff=lfs merge=lfs -text

# =============================================================================
# Audio
# =============================================================================
*.aif       filter=lfs diff=lfs merge=lfs -text
*.aiff      filter=lfs diff=lfs merge=lfs -text
*.flac      filter=lfs diff=lfs merge=lfs -text
*.it        filter=lfs diff=lfs merge=lfs -text
*.mod       filter=lfs diff=lfs merge=lfs -text
*.mp3       filter=lfs diff=lfs merge=lfs -text
*.ogg       filter=lfs diff=lfs merge=lfs -text
*.opus      filter=lfs diff=lfs merge=lfs -text
*.s3m       filter=lfs diff=lfs merge=lfs -text
*.wav       filter=lfs diff=lfs merge=lfs -text
*.wma       filter=lfs diff=lfs merge=lfs -text
*.xm        filter=lfs diff=lfs merge=lfs -text

# =============================================================================
# Video
# =============================================================================
*.avi       filter=lfs diff=lfs merge=lfs -text
*.flv       filter=lfs diff=lfs merge=lfs -text
*.m4v       filter=lfs diff=lfs merge=lfs -text
*.mkv       filter=lfs diff=lfs merge=lfs -text
*.mov       filter=lfs diff=lfs merge=lfs -text
*.mp4       filter=lfs diff=lfs merge=lfs -text
*.ogv       filter=lfs diff=lfs merge=lfs -text
*.webm      filter=lfs diff=lfs merge=lfs -text
*.wmv       filter=lfs diff=lfs merge=lfs -text

# =============================================================================
# Images / Textures
# =============================================================================
*.bmp       filter=lfs diff=lfs merge=lfs -text
*.dds       filter=lfs diff=lfs merge=lfs -text
*.exr       filter=lfs diff=lfs merge=lfs -text
*.gif       filter=lfs diff=lfs merge=lfs -text
*.hdr       filter=lfs diff=lfs merge=lfs -text
*.iff       filter=lfs diff=lfs merge=lfs -text
*.jpeg      filter=lfs diff=lfs merge=lfs -text
*.jpg       filter=lfs diff=lfs merge=lfs -text
*.ktx       filter=lfs diff=lfs merge=lfs -text
*.pict      filter=lfs diff=lfs merge=lfs -text
*.png       filter=lfs diff=lfs merge=lfs -text
*.psd       filter=lfs diff=lfs merge=lfs -text
*.svg       filter=lfs diff=lfs merge=lfs -text
*.tga       filter=lfs diff=lfs merge=lfs -text
*.tif       filter=lfs diff=lfs merge=lfs -text
*.tiff      filter=lfs diff=lfs merge=lfs -text
*.webp      filter=lfs diff=lfs merge=lfs -text

# =============================================================================
# Fonts
# =============================================================================
*.otf       filter=lfs diff=lfs merge=lfs -text
*.ttf       filter=lfs diff=lfs merge=lfs -text
*.woff      filter=lfs diff=lfs merge=lfs -text
*.woff2     filter=lfs diff=lfs merge=lfs -text

# =============================================================================
# Godot Binary Formats (native binary scene/resource files)
# =============================================================================
# NOTE: .tscn and .tres are TEXT formats — do NOT track with LFS.
# Only the binary variants (.scn, .res) need LFS.
*.scn       filter=lfs diff=lfs merge=lfs -text
*.res       filter=lfs diff=lfs merge=lfs -text

# =============================================================================
# Compiled / Exported Binaries
# =============================================================================
*.dll       filter=lfs diff=lfs merge=lfs -text
*.dylib     filter=lfs diff=lfs merge=lfs -text
*.exe       filter=lfs diff=lfs merge=lfs -text
*.pck       filter=lfs diff=lfs merge=lfs -text
*.so        filter=lfs diff=lfs merge=lfs -text

# =============================================================================
# Archives
# =============================================================================
*.7z        filter=lfs diff=lfs merge=lfs -text
*.gz        filter=lfs diff=lfs merge=lfs -text
*.rar       filter=lfs diff=lfs merge=lfs -text
*.tar       filter=lfs diff=lfs merge=lfs -text
*.zip       filter=lfs diff=lfs merge=lfs -text

# =============================================================================
# Documents (design docs, presentations kept in repo)
# =============================================================================
*.key       filter=lfs diff=lfs merge=lfs -text
*.odp       filter=lfs diff=lfs merge=lfs -text
*.pdf       filter=lfs diff=lfs merge=lfs -text
*.pot       filter=lfs diff=lfs merge=lfs -text
*.potx      filter=lfs diff=lfs merge=lfs -text
*.pps       filter=lfs diff=lfs merge=lfs -text
*.ppsx      filter=lfs diff=lfs merge=lfs -text
*.ppt       filter=lfs diff=lfs merge=lfs -text
*.pptx      filter=lfs diff=lfs merge=lfs -text
```

### Godot-Specific Notes

- `.tscn` (Text SCeNe) and `.tres` (Text RESources) are human-readable text formats. They should stay in regular Git for diffing and merging. Never track them with LFS.
- `.scn` and `.res` are the binary equivalents. Track these with LFS.
- `.import` files are text-based metadata that Godot uses for asset import settings. Keep in regular Git.
- `.gdshader` and `.gd` are text source files. Keep in regular Git.

---

## 3. Godot .gitignore Template

This is derived from the official GitHub gitignore template for Godot, plus community additions.

```gitignore
# =============================================================================
# .gitignore — Godot 4.x Project
# =============================================================================

# Godot 4+ specific
.godot/
.nomedia

# Godot 3.x legacy (safe to include for compatibility)
.import/

# Export configuration (contains platform-specific paths, not portable)
export.cfg
export_presets.cfg
export_credentials.cfg

# Imported translations (auto-generated from CSV)
*.translation

# Temporary files
*.tmp

# Mono / C# specific
.mono/
data_*/
mono_crash.*.json

# =============================================================================
# IDE / Editor
# =============================================================================
.vscode/
.idea/
*.swp
*.swo
*~
.DS_Store
Thumbs.db

# =============================================================================
# Build / Export Output
# =============================================================================
build/
export/
dist/

# =============================================================================
# OS-specific
# =============================================================================
# macOS
.DS_Store
.AppleDouble
.LSOverride

# Windows
Thumbs.db
ehthumbs.db
Desktop.ini

# Linux
*~
.directory

# =============================================================================
# Raw / Source Art (if keeping originals in a separate location)
# =============================================================================
# Uncomment if you keep raw source files outside the project
# raw_assets/
# *.xcf        # GIMP
# *.kra        # Krita
# *.blend1     # Blender backup files
```

### What to Commit vs. Ignore

| Include in Git          | Ignore / Exclude          |
|-------------------------|---------------------------|
| `project.godot`         | `.godot/` (cache, imports)|
| `*.gd` (scripts)        | `export_credentials.cfg`  |
| `*.tscn` (text scenes)  | `*.translation` (generated)|
| `*.tres` (text resources)| `.mono/` (C# build cache) |
| `*.import` (import cfg) | `build/`, `export/`       |
| `.gitattributes`        | IDE folders               |
| `.gitignore`            | OS junk files             |
| `addons/` (plugins)     | Blender `.blend1` backups |

---

## 4. VCS Comparison: Git LFS vs Perforce vs Plastic SCM

### Feature Matrix

| Feature                    | Git + LFS                      | Perforce Helix Core           | Unity Version Control (Plastic SCM) |
|----------------------------|--------------------------------|-------------------------------|--------------------------------------|
| **Architecture**           | Distributed                    | Centralized                   | Distributed + Centralized hybrid     |
| **Cost**                   | Free (open source)             | Free up to 5 users; enterprise pricing after | Free up to 3 seats + 5GB; paid tiers |
| **Binary handling**        | Via LFS extension              | Native, first-class           | Native, first-class                  |
| **Max practical repo size**| ~50-100GB (LFS-backed)         | Terabytes+                    | Hundreds of GB                       |
| **File locking**           | LFS locking (manual, CLI)      | Exclusive checkout (native)   | Lock/check-out (native GUI)          |
| **Branching**              | Excellent, lightweight         | Streams (heavier, less flexible)| Excellent branching + merging       |
| **Offline work**           | Full local history             | Requires server connection    | Full local history                   |
| **Artist friendliness**    | Low (CLI-heavy)                | High (P4V GUI)                | High (GUI-first)                     |
| **CI/CD ecosystem**        | Massive (GitHub Actions, etc.) | Moderate                      | Limited                             |
| **Engine integration**     | All (via plugins)              | Deep UE integration           | Deep Unity integration               |
| **Access control**         | Repo-level only                | File/folder/path granularity  | Repo-level                          |
| **Partial checkout**       | Sparse checkout + partial clone| Native workspace mapping      | Native partial workspace             |
| **Community/docs**         | Massive (93% dev market share) | Moderate, enterprise-focused  | Moderate, Unity-focused              |
| **Self-hosting**           | Many options (Gitea, GitLab)   | Helix Core server             | Cloud or on-prem                     |

### When to Use Each

**Git + LFS** — Best for:
- Solo developers and small teams (<10)
- Godot or engine-agnostic projects
- Teams comfortable with CLI
- Budget-conscious operations
- Projects requiring strong CI/CD integration
- Open-source or community projects
- Repos under ~100GB total

**Perforce** — Best for:
- AAA studios with 20+ team members
- Unreal Engine projects (first-class integration)
- Teams with non-technical artists who need GUI workflows
- Projects exceeding 200GB
- Studios requiring granular access control (department-level permissions)
- Organizations with dedicated IT staff for server management

**Unity Version Control (Plastic SCM)** — Best for:
- Unity-specific projects
- Teams wanting distributed VCS with native binary support
- Studios transitioning from Perforce wanting lower cost
- Projects needing visual diff tools for assets

### Migration Considerations

Moving from Git to Perforce (or vice versa) mid-project is painful. Choose based on your expected team size at peak, not current size. For a solo Godot project that may grow to a 5-person team, Git + LFS is the right choice. For a studio with 30 artists and 10 engineers, start with Perforce.

---

## 5. Branching Strategies for Game Projects

### Recommended: Modified Git Flow for Game Dev

Game projects differ from web applications: they have distinct milestones (alpha, beta, release candidates), art/code diverge significantly, and binary files complicate merging. A simplified Git Flow works well:

```
main (stable / release builds)
  └── develop (integration branch)
        ├── feature/player-movement
        ├── feature/inventory-ui
        ├── art/character-redesign
        └── fix/collision-bug
```

### Branch Types

| Branch Type    | Naming Convention      | Purpose                          | Merges Into |
|----------------|------------------------|----------------------------------|-------------|
| Main           | `main`                 | Stable, releasable builds        | —           |
| Development    | `develop`              | Integration of completed work    | `main`      |
| Feature        | `feature/<name>`       | New gameplay, systems, mechanics | `develop`   |
| Art            | `art/<name>`           | Art asset batches                | `develop`   |
| Fix            | `fix/<name>`           | Bug fixes                        | `develop`   |
| Release        | `release/<version>`    | Release candidate stabilization  | `main`      |
| Hotfix         | `hotfix/<name>`        | Emergency production fix         | `main`      |

### Key Rules for Game Projects

1. **Binary assets stay on `develop` or `main` when possible.** Feature branches with binary changes create large LFS overhead and complicate merging. If artists must work on branches, use file locking (Section 9).

2. **Short-lived branches.** Merge feature branches within 1-2 weeks. Long-lived branches diverge and produce painful merges, especially with scene files.

3. **Code and art in separate branches when practical.** A programmer's `feature/player-movement` and an artist's `art/player-animations` can be developed in parallel and integrated in `develop`.

4. **Tag milestones.** Use annotated tags for playtest builds, alpha, beta:
   ```bash
   git tag -a v0.1.0-alpha -m "First playtest build"
   git push origin v0.1.0-alpha
   ```

5. **Trunk-Based Development (alternative for small teams).** For solo or 2-person teams, skip `develop` entirely. Work on short-lived feature branches off `main` and merge directly back. The overhead of Git Flow is not justified for teams under 3.

### Milestone-Based Release Flow (Game-Specific)

```
main ──●──────────────●───────────────●──────── (releases)
       │              │               │
       └─ develop ────┼───────────────┼──────── (integration)
          │           │               │
          ├─ feature/ │               │
          ├─ art/     │               │
          └─ fix/     └─ release/0.1  │
                        (stabilize)   └─ release/0.2
```

---

## 6. Asset Naming Conventions

### Universal Principles

1. **No spaces** — use underscores (`_`) or PascalCase
2. **Lowercase for file names** — prevents cross-platform issues (Linux is case-sensitive, Windows is not)
3. **Prefix by type** — enables sorting and search
4. **Suffix for variants** — resolution, state, texture channel
5. **Two-digit numbering** — `_01`, `_02` (not `_1`, `_2`)
6. **Descriptive but brief** — `snd_footstep_dirt_01.ogg` not `sound_effect_for_walking_on_dirt_surface_version_1.ogg`

### Asset Type Prefixes

These are adapted from the UE community standard (widely used across engines):

| Asset Type           | Prefix   | Example                        |
|----------------------|----------|--------------------------------|
| Texture / Image      | `tex_`   | `tex_grass_01_d.png`           |
| Normal Map           | `tex_`   | `tex_grass_01_n.png`           |
| Static Mesh / Model  | `mdl_`   | `mdl_wall_01.glb`             |
| Skeletal Mesh        | `sk_`    | `sk_character_01.glb`          |
| Animation            | `anim_`  | `anim_walk_forward.tres`       |
| Material             | `mat_`   | `mat_grass_01.tres`            |
| Sound Effect         | `snd_`   | `snd_hit_impact_01.ogg`       |
| Music                | `mus_`   | `mus_overworld_theme.ogg`      |
| Particle / VFX       | `vfx_`   | `vfx_explosion_01.tscn`       |
| UI Element           | `ui_`    | `ui_health_bar.tscn`          |
| Font                 | `fnt_`   | `fnt_main_regular.ttf`         |
| Shader               | `shd_`   | `shd_water_surface.gdshader`  |
| Scene (level)        | `lvl_`   | `lvl_forest_01.tscn`          |
| Scene (component)    | `cmp_`   | `cmp_door_interactive.tscn`   |
| Script               | (none)   | `player_controller.gd`        |
| Blueprint / Prefab   | `bp_`    | `bp_wall_light_01.tscn`       |

### Texture Channel Suffixes

| Channel             | Suffix | Example                    |
|----------------------|--------|----------------------------|
| Diffuse / Color      | `_d`   | `tex_rock_01_d.png`        |
| Normal               | `_n`   | `tex_rock_01_n.png`        |
| Roughness            | `_r`   | `tex_rock_01_r.png`        |
| Metallic             | `_mt`  | `tex_rock_01_mt.png`       |
| Ambient Occlusion    | `_ao`  | `tex_rock_01_ao.png`       |
| Emissive             | `_e`   | `tex_rock_01_e.png`        |
| Height / Displacement| `_h`   | `tex_rock_01_h.png`        |
| Mask                 | `_m`   | `tex_rock_01_m.png`        |
| Specular             | `_s`   | `tex_rock_01_s.png`        |
| Opacity / Alpha      | `_a`   | `tex_rock_01_a.png`        |

### Godot-Specific Conventions

- Node names: `PascalCase` (matches Godot built-in nodes)
- Script files: `snake_case.gd`
- Scene files: `snake_case.tscn`
- Resource files: `snake_case.tres`
- Folders: `snake_case/`
- Signals: `snake_case` (past tense verb: `health_changed`, `enemy_died`)
- Constants: `UPPER_SNAKE_CASE`

---

## 7. Directory Structure

### Godot 4 Project — Recommended Layout

Two primary organizational philosophies exist: **type-based** (group by asset type) and **feature-based** (group by game element). The Godot documentation and community strongly recommend feature-based organization for anything beyond trivial projects. Below is a hybrid approach that works well in practice:

```
my-game/
├── .gitattributes              # LFS tracking rules (commit FIRST)
├── .gitignore                  # Exclusion rules
├── project.godot               # Godot project file
├── icon.svg                    # Project icon
│
├── addons/                     # Third-party plugins (git submodules OK)
│   ├── plugin_a/
│   └── plugin_b/
│
├── assets/                     # Shared raw assets (global, not feature-specific)
│   ├── fonts/
│   │   ├── fnt_main_regular.ttf
│   │   └── fnt_main_bold.ttf
│   ├── music/
│   │   ├── mus_menu_theme.ogg
│   │   └── mus_overworld_theme.ogg
│   ├── sfx/
│   │   ├── snd_ui_click.ogg
│   │   └── snd_ui_hover.ogg
│   └── textures/               # Shared textures (tilesets, UI)
│       ├── tex_tileset_grass.png
│       └── tex_ui_panel.png
│
├── scenes/                     # Feature-based scene organization
│   ├── player/
│   │   ├── player.tscn
│   │   ├── player.gd
│   │   ├── sk_player.glb
│   │   ├── tex_player_d.png
│   │   └── anim_player_walk.tres
│   ├── enemies/
│   │   ├── goblin/
│   │   │   ├── goblin.tscn
│   │   │   ├── goblin.gd
│   │   │   └── sk_goblin.glb
│   │   └── boss/
│   │       ├── boss.tscn
│   │       └── boss.gd
│   ├── ui/
│   │   ├── hud/
│   │   │   ├── hud.tscn
│   │   │   └── hud.gd
│   │   ├── main_menu/
│   │   │   ├── main_menu.tscn
│   │   │   └── main_menu.gd
│   │   └── pause_menu/
│   │       ├── pause_menu.tscn
│   │       └── pause_menu.gd
│   ├── levels/
│   │   ├── lvl_forest_01.tscn
│   │   ├── lvl_dungeon_01.tscn
│   │   └── shared/              # Reusable level components
│   │       ├── cmp_door.tscn
│   │       └── cmp_chest.tscn
│   └── effects/
│       ├── vfx_explosion_01.tscn
│       └── vfx_hit_spark.tscn
│
├── scripts/                    # Global / autoload scripts
│   ├── autoload/
│   │   ├── game_manager.gd
│   │   ├── audio_manager.gd
│   │   └── save_manager.gd
│   └── utils/
│       ├── state_machine.gd
│       └── math_helpers.gd
│
├── shaders/                    # Global shaders
│   ├── shd_water_surface.gdshader
│   └── shd_outline.gdshader
│
└── raw_assets/                 # Source art (optional, .gdignore this)
    ├── .gdignore               # Prevents Godot from importing
    ├── character.blend
    ├── tileset.kra
    └── music_stems/
```

### Key Principles

1. **Feature > type.** Keep a character's model, texture, script, and scene together in `scenes/player/`. Don't scatter them across `models/`, `textures/`, `scripts/`.

2. **Shared assets get their own directory.** Fonts, UI sounds, and music used across multiple features live in `assets/`.

3. **Autoloads in a dedicated folder.** Global scripts (singletons) go in `scripts/autoload/`.

4. **Raw source art gets `.gdignore`.** Place an empty `.gdignore` file in any folder you want Godot to skip during import. This is essential for `.blend`, `.kra`, `.xcf` source files that are version-controlled but not directly used by the engine.

5. **Addons are sacred.** Never modify files inside `addons/` directly — they are third-party code. Use submodules for plugins you maintain (Section 10).

6. **3-4 levels of nesting max.** Deeper nesting creates friction. `scenes/enemies/goblin/goblin.tscn` (3 levels) is fine. `scenes/enemies/humanoid/small/goblin/variants/forest/goblin_forest_v2.tscn` (7 levels) is not.

---

## 8. Merge Conflict Prevention for Scene Files

### The Problem

Godot `.tscn` files are text-based, which is better than binary for version control — but they still produce difficult merge conflicts when two people edit the same scene simultaneously. Godot serializes node properties in a specific order, and even minor editor actions (selecting a node, moving the viewport) can change metadata that produces diffs.

### Prevention Strategies (Ordered by Effectiveness)

#### 1. Modular Scene Architecture (Most Important)

Split large scenes into smaller, independently-editable sub-scenes. Instead of one `level.tscn` containing everything, use scene instancing:

```
# BAD: Monolithic scene
level.tscn
  ├── Environment (terrain, props, lighting)
  ├── Player
  ├── Enemies
  ├── UI
  └── PostProcessing

# GOOD: Modular scenes
level.tscn
  ├── Instance: environment.tscn     (artist A owns this)
  ├── Instance: player.tscn          (programmer B owns this)
  ├── Instance: enemy_spawner.tscn   (programmer C owns this)
  ├── Instance: hud.tscn             (UI designer D owns this)
  └── Instance: post_process.tscn    (artist A owns this)
```

Each sub-scene is its own `.tscn` file. Multiple people can work on different sub-scenes simultaneously without conflicts.

#### 2. Scene Ownership

Assign each scene file to a single owner. Only that person edits the file. Others contribute via sub-scenes that the owner integrates. This is a team convention, not a technical enforcement — but it is the single most effective conflict prevention strategy.

For small teams, a simple `OWNERSHIP.md` file works:

```markdown
# Scene Ownership
| Scene                  | Owner    |
|------------------------|----------|
| scenes/levels/*.tscn   | Alice    |
| scenes/player/*        | Bob      |
| scenes/ui/*            | Charlie  |
| scenes/enemies/*       | Bob      |
```

#### 3. Frequent Integration

Merge branches into `develop` at least daily. The longer branches diverge, the worse conflicts become. Short-lived branches (hours to days, not weeks) dramatically reduce conflict frequency and severity.

#### 4. Communication

Before editing a scene that others might touch, communicate: "I'm editing `level_01.tscn` for the next hour." Slack, Discord, or even a shared spreadsheet works. Low-tech but effective.

#### 5. File Locking for Binary Scenes

For `.scn` (binary scene) files, use Git LFS file locking (Section 9). Binary scenes cannot be merged at all — one version must win entirely. Locking prevents the conflict from occurring.

#### 6. Git Merge Tool Configuration

Configure a 3-way merge tool that handles `.tscn` files reasonably:

```bash
# In ~/.gitconfig or project .git/config
[merge]
    tool = meld   # or kdiff3, or Beyond Compare

[mergetool "meld"]
    cmd = meld "$LOCAL" "$MERGED" "$REMOTE" --output "$MERGED"
```

#### 7. Deterministic UIDs

In Godot Project Settings, ensure `Config > Keep UUIDs` is enabled. This prevents Godot from regenerating resource UIDs on import, which causes spurious diffs.

### Resolving .tscn Conflicts When They Happen

1. **Don't panic.** `.tscn` files are text — you can read and edit them manually.
2. **Open both versions side by side** in a merge tool (Meld, KDiff3).
3. **Look at the structure:** `[node]` sections define the scene tree. Usually, each person added/modified different nodes.
4. **Accept both additions** if they are in different parts of the tree.
5. **For property conflicts** on the same node, pick the version that matches the intended design.
6. **Re-open in Godot** after resolving to verify the scene loads without errors.

---

## 9. File Locking Workflows

### Why File Locking Matters

Binary files (textures, models, audio) cannot be merged. If two people modify the same `.png` or `.glb`, one version must overwrite the other. File locking prevents this by ensuring only one person can edit a file at a time.

### Git LFS File Locking Commands

```bash
# Lock a file before editing
git lfs lock assets/textures/tex_hero_d.png

# Check who has locks
git lfs locks

# Unlock after committing and pushing
git lfs unlock assets/textures/tex_hero_d.png

# Force unlock (admin, use sparingly)
git lfs unlock --force assets/textures/tex_hero_d.png

# Unlock by ID
git lfs unlock --id=123
```

### Making Files Lockable in .gitattributes

Add the `lockable` attribute to require locking before editing:

```gitattributes
# Require lock before editing (appended to LFS tracking)
*.png filter=lfs diff=lfs merge=lfs -text lockable
*.glb filter=lfs diff=lfs merge=lfs -text lockable
*.blend filter=lfs diff=lfs merge=lfs -text lockable
*.ogg filter=lfs diff=lfs merge=lfs -text lockable
*.wav filter=lfs diff=lfs merge=lfs -text lockable
```

When a file is marked `lockable`, Git will make it read-only on disk until you lock it. This provides a physical reminder that you need to lock before editing.

### Team Workflow for File Locking

```
1. Pull latest:        git pull
2. Lock the file:      git lfs lock <file>
3. Edit in DCC tool:   (Blender, Krita, etc.)
4. Export to project:  (save .glb, .png, etc.)
5. Stage and commit:   git add <file> && git commit
6. Push and unlock:    git push && git lfs unlock <file>
```

### Challenges and Mitigations

| Challenge                              | Mitigation                                           |
|----------------------------------------|------------------------------------------------------|
| Artist forgets to lock                 | Use `lockable` attribute (makes file read-only)      |
| Artist forgets to unlock               | Daily lock audit: `git lfs locks`                    |
| CLI is intimidating for artists        | Use GUI tools: Fork, GitKraken, or Anchorpoint       |
| Lock contention on shared assets       | Modularize assets; avoid monolithic texture atlases   |
| Locks don't transfer across branches   | Keep binary changes on `develop` or `main`            |
| Bulk unlocking is slow on GitHub       | Self-host with Gitea for instant bulk unlock          |

### GUI Tools That Support LFS Locking

| Tool          | LFS Locking Support | Platform      | Cost            |
|---------------|---------------------|---------------|-----------------|
| Fork          | Yes                 | Mac, Windows  | $50 one-time    |
| GitKraken     | Yes                 | All           | $4.95/user/mo   |
| Anchorpoint   | Yes (auto-lock)     | All           | ~$20/user/mo    |
| TortoiseGit   | Partial             | Windows       | Free            |
| GitHub Desktop| No (as of 2026)     | Mac, Windows  | Free            |

---

## 10. Git Submodules for Shared Assets

### Use Cases in Game Development

1. **Shared engine/framework code** — A custom game framework used across multiple projects
2. **Shared asset libraries** — Common textures, shaders, or UI components
3. **Third-party plugins** — Godot addons maintained in separate repos
4. **Shared tooling** — Build scripts, export pipelines

### Setup

```bash
# Add a submodule (e.g., a shared shader library)
git submodule add https://github.com/yourteam/shared-shaders.git addons/shared-shaders

# Clone a project with submodules
git clone --recurse-submodules <repo-url>

# Update submodules to latest
git submodule update --remote --merge

# Initialize submodules after a regular clone
git submodule init
git submodule update
```

### Submodule Best Practices for Game Projects

1. **Pin to specific commits.** Submodules reference a specific commit, not a branch. This prevents unexpected breakage from upstream changes.

2. **Use for code, not for large binary assets.** Submodules clone the entire sub-repository. A 10GB asset library as a submodule means every team member downloads 10GB even if they only need a subset. Use LFS sparse checkout instead for large asset libraries.

3. **Document in README.** List all submodules, their purpose, and how to update them.

4. **Godot addons as submodules work well.** Clone addons into `addons/<plugin-name>/` to keep third-party code separate and updatable.

5. **Alternative: Godot Asset Library.** For published addons, consider using Godot's built-in AssetLib instead of submodules. Simpler for non-technical team members.

### When NOT to Use Submodules

- Large binary asset libraries (use LFS + sparse checkout instead)
- Rapidly changing shared code (submodule update friction slows teams down)
- Non-technical team members (submodule commands are confusing)
- Monorepo approaches (everything in one repo is simpler for small teams)

---

## 11. Advanced: Sparse Checkout and Partial Clone

For large game repositories (10GB+), not every team member needs every file. Sparse checkout and partial clone reduce clone times and disk usage.

### Sparse Checkout (Git 2.25+)

```bash
# Clone without checking out files
git clone --no-checkout <repo-url>
cd my-game

# Initialize sparse checkout in cone mode (Git 2.27+)
git sparse-checkout init --cone

# Specify which directories to check out
git sparse-checkout set scenes/player scenes/ui scripts addons

# Verify what's checked out
git sparse-checkout list

# Add more directories later
git sparse-checkout add scenes/enemies

# Disable sparse checkout (get everything)
git sparse-checkout disable
```

### Partial Clone + Sparse Checkout (Maximum Efficiency)

```bash
# Partial clone: download tree structure but not blob content
git clone --filter=blob:none --no-checkout <repo-url>
cd my-game

# Set up sparse checkout
git sparse-checkout init --cone
git sparse-checkout set scenes/player scripts

# Checkout (only downloads blobs for specified directories)
git checkout main
```

This combination can turn a 30GB, multi-hour clone into a targeted 2-minute operation.

### Use Cases for Game Teams

| Role              | Sparse Checkout Set                          |
|-------------------|----------------------------------------------|
| Programmer        | `scripts/ scenes/player scenes/enemies addons/` |
| Level Designer    | `scenes/levels/ assets/ scenes/shared/`       |
| UI Artist         | `scenes/ui/ assets/fonts/ assets/textures/ui/`|
| Sound Designer    | `assets/music/ assets/sfx/`                   |
| CI/CD Pipeline    | Full checkout (needs everything for builds)   |

---

## 12. Self-Hosted LFS Server Options

GitHub's free LFS tier (1GB storage, 1GB bandwidth/month) is quickly exhausted by game projects. Self-hosting eliminates these limits.

### Options Compared

| Solution           | Hosting          | LFS Support | File Locking | Cost           | Complexity |
|--------------------|------------------|-------------|--------------|----------------|------------|
| **Gitea**          | Self-hosted      | Native      | Yes          | Free (OSS)     | Low        |
| **GitLab CE**      | Self-hosted      | Native      | Yes (EE only)| Free (OSS)     | Medium     |
| **Forgejo**        | Self-hosted      | Native      | Yes          | Free (OSS)     | Low        |
| **local-lfs**      | Local + cloud    | Dedicated   | No           | Free (OSS)     | Low        |
| **Serverless LFS** | AWS Lambda + S3  | Custom      | No           | Pay-per-use    | High       |
| **Gitea Cloud**    | Managed          | Native      | Yes          | $9.50/user/mo  | None       |

### Gitea (Recommended for Small Studios)

Gitea is a lightweight, self-hosted Git server written in Go. It runs on minimal hardware (even a NAS), supports Git LFS natively with unlimited storage, and provides file locking.

```bash
# Docker Compose deployment
# docker-compose.yml
version: "3"
services:
  gitea:
    image: gitea/gitea:latest
    environment:
      - USER_UID=1000
      - USER_GID=1000
    volumes:
      - ./gitea-data:/data
    ports:
      - "3000:3000"  # Web UI
      - "2222:22"    # SSH
    restart: unless-stopped
```

Key Gitea LFS configuration (`app.ini`):
```ini
[lfs]
PATH = /data/lfs
MAX_FILE_SIZE = 0  # No limit
```

### Backup Strategy for Self-Hosted LFS

- `gitea dump` backs up config and Git repos but NOT LFS data (by design — LFS objects are immutable and named by hash)
- Use `rsync` for LFS data directories
- Store backups in at least two locations (local + offsite/encrypted)

---

## 13. Team Workflow Recommendations

### Solo Developer

```
Branching:     Trunk-based (main + short feature branches)
VCS:           Git + LFS on GitHub/GitLab
File Locking:  Not needed
Scene Mgmt:    Not needed (you're the only editor)
Merge Strategy: Squash merge feature branches
```

### 2-3 Person Team

```
Branching:     Simple feature branches off main
VCS:           Git + LFS on GitHub/GitLab
File Locking:  Informal (communicate in chat)
Scene Mgmt:    Modular scenes, informal ownership
Merge Strategy: Merge commits or squash
CI/CD:         GitHub Actions for export builds
```

### 5-10 Person Team

```
Branching:     Modified Git Flow (main + develop + feature/)
VCS:           Git + LFS, self-hosted Gitea or GitLab
File Locking:  Enforced via lockable attribute
Scene Mgmt:    Formal ownership doc, modular scenes mandatory
Merge Strategy: Merge commits with PR review
CI/CD:         Automated builds, test pipeline
Tools:         GUI client (Fork, Anchorpoint) for artists
```

### 10+ Person Team

```
Branching:     Full Git Flow or Perforce streams
VCS:           Evaluate Perforce or continue Git+LFS with strict process
File Locking:  Mandatory for all binary assets
Scene Mgmt:    Formal ownership, scene locking, sub-scene architecture
Merge Strategy: PR-based with code review
CI/CD:         Full pipeline with automated testing and builds
Tools:         Perforce P4V or Anchorpoint for all non-engineers
```

### Daily Workflow (Team of 5, Git + LFS)

```
Morning:
  1. git pull                          # Get latest changes
  2. git lfs locks                     # Check who has what locked
  3. Communicate plans in standup      # "I'll be editing level_02 today"

Working:
  4. git lfs lock <file>               # Lock files you'll edit
  5. Make changes                      # Work in Godot / DCC tools
  6. git add <specific files>          # Stage only your files
  7. git commit -m "descriptive msg"   # Commit frequently

End of day:
  8. git push                          # Push your commits
  9. git lfs unlock <files>            # Release locks
 10. Notify team of significant changes
```

---

## 14. Cost Analysis

### Annual Cost Comparison (5-Person Indie Team, ~50GB Assets)

| Solution                      | Year 1 Cost | Annual Recurring | Notes                         |
|-------------------------------|-------------|------------------|-------------------------------|
| GitHub Free + LFS Data Packs  | $300        | $300             | 5x $5/mo data packs           |
| GitHub Team + LFS             | $588        | $588             | $4/user/mo + LFS packs        |
| GitLab Free (Self-managed)    | $0          | $0               | 10GB LFS free, self-host      |
| Gitea (Self-hosted)           | ~$120       | ~$120            | VPS cost only (~$10/mo)       |
| Gitea Cloud                   | $570        | $570             | $9.50/user/mo                 |
| Perforce (Free tier)          | $0          | $0               | Up to 5 users, self-hosted    |
| Perforce (Cloud, 5 users)     | $2,340      | $2,340           | $39/user/mo                   |
| Unity VC (Free tier)          | $0          | $0               | 3 seats, 5GB storage          |
| Anchorpoint (Git wrapper)     | $1,200      | $1,200           | $20/user/mo                   |

### Recommendation by Budget

- **$0/year:** Gitea self-hosted on existing hardware, or Perforce free tier (5 users)
- **$0-300/year:** GitHub Free + LFS data packs (simplest setup)
- **$300-600/year:** GitHub Team or Gitea Cloud (managed, no ops burden)
- **$1,000+/year:** Anchorpoint (if team needs GUI, auto-locking)
- **$2,000+/year:** Perforce Cloud (AAA standard, maximum capability)

---

## 15. Recommendations

### For a Solo Godot Developer

1. **Use Git + Git LFS on GitHub** (or GitLab for more free LFS storage)
2. **Copy the `.gitattributes` from Section 2** and the `.gitignore` from Section 3 verbatim
3. **Commit `.gitattributes` before any binary files**
4. **Use the directory structure from Section 7** (feature-based organization)
5. **Use trunk-based development** (main + short feature branches)
6. **Adopt naming conventions from Section 6** from day one — retrofitting is painful
7. **Use `.tscn` (text) format for all scenes** — never save as `.scn` (binary) unless you have a specific performance reason
8. **Keep raw source art (`.blend`, `.kra`) in a `raw_assets/` folder** with `.gdignore`
9. **Tag milestone builds** (`v0.1.0-alpha`, etc.)
10. **Monitor LFS usage**: `git lfs ls-files -s` to check sizes

### For a Small Team (2-5 people)

All of the above, plus:
1. **Enforce file locking** for binary assets using `lockable` attribute
2. **Set up modular scene architecture** from the start
3. **Create an `OWNERSHIP.md`** for scene/asset ownership
4. **Use a GUI Git client** for non-programmers (Fork, Anchorpoint)
5. **Consider self-hosting Gitea** if LFS costs exceed $300/year
6. **Run daily lock audits** to catch orphaned locks

### For Growing Teams (5+)

All of the above, plus:
1. **Evaluate Perforce** if hitting Git LFS limitations regularly
2. **Implement sparse checkout** for role-based partial repos
3. **Formalize branching strategy** with documented merge rules
4. **Set up CI/CD** for automated builds and exports
5. **Consider Unity Version Control** if using Unity engine

---

## Sources

### Git LFS Setup and Configuration
- [Mastering Git LFS: A Game Developer's Guide (Medium)](https://medium.com/@Brian_David/mastering-git-lfs-a-game-developers-guide-to-managing-large-assets-c3468551c398)
- [Serverless Git LFS for Game Development (Alan Edwardes)](https://alanedwardes.com/blog/posts/serverless-git-lfs-for-game-dev/)
- [Setting Up Git LFS for Unreal Engine Projects (Medium)](https://vijayasimhabr.medium.com/setting-up-git-large-file-storage-for-unreal-engine-projects-1854d6337177)
- [Git LFS Official Site](https://git-lfs.com/)
- [Working with Large Binary Game Assets Using Git LFS (Microsoft Learn)](https://learn.microsoft.com/en-us/shows/level-up/working-with-large-binary-game-assets-using-git-large-file-system)

### Git LFS vs Perforce Comparison
- [Git vs Perforce for Game Development (Anchorpoint)](https://www.anchorpoint.app/blog/git-vs-perforce-for-game-development)
- [Git LFS or Perforce for Unreal Development (Rime.red)](https://blog.rime.red/git-lfs-or-perforce-for-unreal-in-2024/)
- [Git vs Perforce: Which Is Better for Game Development? (Assembla)](https://get.assembla.com/blog/git-vs-perforce-game-development/)
- [Perforce vs Git for Game Development (ArtStash)](https://www.artstash.io/resources/perforce-vs-git-for-game-development)

### Godot + Git Configuration
- [Godot 4.3 gitignore, git LFS (GitHub Gist — karbassi)](https://gist.github.com/karbassi/ce1f3cb68b3c6fc3c471cf992aed0053)
- [Official Godot .gitignore (GitHub)](https://github.com/github/gitignore/blob/main/Godot.gitignore)
- [Godot Binary File Types for Git LFS Tracking (Godot Forum)](https://forum.godotengine.org/t/godot-binary-file-types-for-git-lfs-tracking/46681)
- [Best Practices for Setting Up Git LFS (Godot Forum)](https://forum.godotengine.org/t/best-practices-for-setting-up-git-lfs/75357)
- [Git Version Control for Godot (Anchorpoint)](https://www.anchorpoint.app/blog/git-version-control-for-godot)
- [How to Properly Setup Git for UE, Unity, and Godot (Alfred Baudisch)](https://alfredbaudisch.com/gamedev/how-to-properly-setup-git-for-unreal-engine-unity-and-godot-projects/)

### Merge Conflict Prevention
- [Resolving Conflicts in Game Development Projects (Diversion)](https://www.diversion.dev/blog/resolving-conflicts-in-game-development-projects)
- [Constant Merge Conflicts in .tscn Files (Godot Forum)](https://forum.godotengine.org/t/constant-merge-conflictions-in-tscn-files/116509)
- [Game Development Version Control: Complete Git Workflow Guide 2025 (Generalist Programmer)](https://generalistprogrammer.com/tutorials/game-development-version-control-complete-git-workflow-guide-2025)

### File Locking
- [Using File Locking in Git (Anchorpoint)](https://www.anchorpoint.app/blog/using-file-locking-in-git)
- [My UE4 VCS Setup: Gitea + Git + LFS + Locking (Steve Streeting)](https://www.stevestreeting.com/2020/08/09/my-ue4-vcs-setup---gitea---git---lfs---locking/)
- [Improving the Git LFS Locking API Workflow (Medium)](https://morwoen.medium.com/improving-the-git-lfs-locking-api-workflow-6833de5ece8e)

### Asset Naming and Organization
- [Assets Naming Convention (ikrima / UE4 Guide)](https://ikrima.dev/ue4guide/wip/assets-naming-convention/)
- [Project Organization (Godot Engine Documentation)](https://docs.godotengine.org/en/stable/tutorials/best_practices/project_organization.html)
- [How Naming Conventions Can Boost Your Game Dev Workflow (Diversion)](https://www.diversion.dev/blog/how-naming-conventions-can-boost-your-game-dev-workflow)
- [Game Asset Management Guide (Anchorpoint)](https://www.anchorpoint.app/blog/a-proper-guide-to-game-asset-management)

### Branching Strategies
- [What Is the Best Git Branch Strategy? (GitKraken)](https://www.gitkraken.com/learn/git/best-practices/git-branch-strategy)
- [Branching Strategies in Git (GeeksforGeeks)](https://www.geeksforgeeks.org/git/branching-strategies-in-git/)

### Plastic SCM / Unity Version Control
- [Unity Version Control (Unity)](https://unity.com/features/version-control)
- [Unity Version Control Documentation](https://docs.unity.com/en-us/unity-version-control)

### Submodules
- [Git Submodules (Official Git Documentation)](https://git-scm.com/book/en/v2/Git-Tools-Submodules)
- [A Method for Working With Shared Code in Unity and Git (prime31)](https://prime31.github.io/A-Method-for-Working-with-Shared-Code-with-Unity-and-Git/)

### Sparse Checkout
- [Bring Your Monorepo Down to Size with Sparse-Checkout (GitHub Blog)](https://github.blog/open-source/git/bring-your-monorepo-down-to-size-with-sparse-checkout/)
- [Managing Large Repositories with Git LFS and Sparse-Checkout (DEV)](https://dev.to/arasosman/managing-large-repositories-with-git-lfs-and-sparse-checkout-2ek7)

### Git LFS Alternatives
- [Git LFS Alternatives for Game Development (Anchorpoint)](https://www.anchorpoint.app/blog/5-alternatives-to-git-lfs-for-game-development)
- [The Git-Based Game Studio (Anchorpoint)](https://www.anchorpoint.app/blog/git-based-game-studio)
