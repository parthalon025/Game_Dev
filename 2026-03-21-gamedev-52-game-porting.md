# Game Porting Across Platforms — Deep Research

**Date:** 2026-03-21
**Series:** gamedev-52
**Scope:** PC-to-console-to-mobile-to-web pipeline, platform-specific adaptation, certification, cost estimates, abstraction layers, Godot export targets, porting houses, decision frameworks, performance budgets, FNA/MonoGame success stories

---

## Table of Contents

1. [The Porting Pipeline: PC to Console to Mobile to Web](#1-the-porting-pipeline)
2. [Platform-Specific Input and UI Adaptation](#2-platform-specific-input-and-ui-adaptation)
3. [Resolution and Aspect Ratio Handling](#3-resolution-and-aspect-ratio-handling)
4. [Certification Requirements Per Platform](#4-certification-requirements-per-platform)
5. [Porting Cost Estimates](#5-porting-cost-estimates)
6. [Abstraction Layers and Cross-Platform Architecture](#6-abstraction-layers-and-cross-platform-architecture)
7. [Godot Export Targets and Console Support](#7-godot-export-targets-and-console-support)
8. [Porting Houses: BlitWorks, Panic Button, and Others](#8-porting-houses)
9. [When to Port vs. When Not To](#9-when-to-port-vs-when-not-to)
10. [Performance Budgets Per Platform](#10-performance-budgets-per-platform)
11. [FNA and MonoGame Porting Success Stories](#11-fna-and-monogame-porting-success-stories)
12. [Sources](#12-sources)

---

## 1. The Porting Pipeline

### Overview

Game porting is not a single operation — it is a multi-phase engineering project that touches every layer of a game's technical stack. The industry has moved from "port when successful" to "plan for multi-platform from day one," but the actual porting work remains substantial regardless of preparation.

### The Seven-Stage Pipeline

Based on synthesis across multiple porting studios and technical references, the standard porting pipeline follows this sequence:

**Stage 1: Platform Analysis and Feasibility**
- Examine target hardware specifications (CPU, GPU, RAM, storage)
- Evaluate SDK requirements and development kit availability
- Identify middleware dependencies and their platform availability
- Assess graphics API compatibility (DirectX, Vulkan, Metal, GNM/GNMX for PlayStation)
- Estimate performance gap between source and target platforms
- Review certification requirements for the target platform

**Stage 2: Code Adaptation and Compilation**
- Get the game compiling on target hardware — this alone can take weeks
- Panic Button describes this phase as encountering "thousands of compile errors, followed by thousands of linker errors"
- Replace platform-specific API calls (file I/O, threading, networking)
- Address language/runtime issues (e.g., C# games targeting platforms without .NET support may require C++ conversion)
- BlitWorks converted all of Fez's C# codebase and MonoGame framework to C++ for the PlayStation port rather than risk Mono runtime performance overhead

**Stage 3: "First Light" — Getting Something on Screen**
- Strip away graphics, audio, and networking to get a minimal build running
- Engineers work to get even a single pixel rendering correctly
- Initial runs typically show garbled output or black screens
- This is purely an engineering milestone, not a playable build

**Stage 4: First Playable**
- Reconnect input systems so the game can be navigated
- Not all features function, but the core loop is testable
- Performance is typically terrible at this stage — optimization comes later

**Stage 5: Feature Parity and Platform Integration**
- Implement all platform-specific features (achievements/trophies, cloud saves, social features)
- Handle suspend/resume, Quick Resume (Xbox), background mode behavior
- Integrate platform-specific APIs for save data, user profiles, multiplayer
- Address loading times — consoles use cinematic sequences, narrow passages, or elevators to mask loading

**Stage 6: Graphics and Performance Optimization**
- This is consistently identified as the most challenging and time-consuming phase
- Resize textures, rebuild shaders for target GPU architecture
- Implement dynamic resolution scaling for weaker hardware
- Optimize draw calls, batch rendering, reduce overdraw
- Address fillrate limitations on mobile and handheld platforms
- Implement LOD (Level of Detail) systems appropriate for each platform
- BlitWorks notes: "there is no bad hardware — just unoptimized software"

**Stage 7: UI/UX Redesign, Certification, and Polish**
- Adapt UI layouts for different screen sizes and input methods
- Remap controls for platform-native input (gamepad, touch, Joy-Con)
- Localization verification across all supported languages
- Platform certification testing (TRC, TCR, Lotcheck)
- Post-launch support planning

### Direction-Specific Challenges

**PC to Console:**
- PC games use DirectX or Vulkan; consoles use specialized low-level APIs requiring shader conversion
- Consoles have unified memory architectures (CPU and GPU share RAM), requiring aggressive memory optimization
- Fixed hardware means consistent performance targets, but less headroom
- Controller input requires aim-assist, dead zone tuning, and radial menu redesign
- Certification is mandatory and strict (see Section 4)

**PC/Console to Mobile:**
- Most technically demanding porting direction
- Battery drain and thermal throttling impose dynamic performance limits
- Touch input requires completely redesigned UI (virtual joysticks, gesture controls)
- Extreme device fragmentation: hundreds of screen sizes, GPU variants, OS versions
- App Store compliance adds additional requirements (memory limits, monetization policies)
- Asset compression is critical — mobile GPUs use ETC2/ASTC texture formats, not desktop BC/DXT

**PC/Console to Web (HTML5/WebAssembly):**
- WebGL/WebGPU provide the rendering backend
- Asset streaming and memory management are constrained by browser sandbox
- No local file system access — save data goes to IndexedDB or cloud
- Audio context restrictions (must be triggered by user interaction)
- Performance gap is significant compared to native — typically 30-60% of native performance
- Godot, Unity, and Unreal all support WebAssembly export with varying degrees of completeness

**Console to PC:**
- Requires scalable graphics presets for hardware fragmentation
- Must support multiple aspect ratios (16:9, 21:9, 32:9 ultrawide)
- Mouse/keyboard remapping with rebindable keys
- Uncapped framerate support expected by PC audience
- Late PC releases risk "missing the early-audience window"

---

## 2. Platform-Specific Input and UI Adaptation

### Input Abstraction

The core principle is to build an input abstraction layer that maps platform-specific input devices to game-agnostic actions. This allows the same game logic to respond to a keyboard press, a gamepad button, or a touch gesture without modification.

**Key Components:**
- **Action mapping system:** Define logical actions (jump, attack, interact) mapped to physical inputs per platform
- **Dead zones:** Controller joysticks require configurable dead zones (typically 0.15-0.25 range)
- **Aim assist:** Console shooters require some form of aim assistance — magnetic targeting, velocity reduction near targets, or aim snapping. Without aim assist, a PC-to-console shooter port will feel unplayable
- **Rebindable controls:** PC players expect full rebinding; console players expect standard presets with optional customization
- **Platform-specific features:** Joy-Con motion controls and HD Rumble (Switch), DualSense haptic feedback and adaptive triggers (PS5), Xbox impulse triggers

### UI Adaptation by Platform

**PC:**
- Designed for mouse interaction: small clickable elements, hover states, tooltips
- Supports arbitrary window sizes and aspect ratios
- Text-heavy UIs work well at monitor distance
- Expects keyboard shortcuts and right-click context menus

**Console (TV):**
- Designed for controller navigation: larger buttons, focus-based navigation
- "10-foot UI" — all elements must be readable from couch distance
- Safe area margins required (5-10% from screen edges for overscan)
- Text minimum size: typically 24px at 1080p (platform-specific requirements vary)
- D-pad and joystick navigation must feel natural with clear focus indicators

**Mobile:**
- Touch-first: minimum tap target of 44x44 points (Apple HIG) or 48x48 dp (Material)
- Virtual joysticks for movement-based games
- Gesture-based interactions (swipe, pinch, long-press)
- One-handed operation considerations for phones
- Notch/punch-hole camera safe areas on modern phones
- Must adapt to both portrait and landscape orientations depending on game type

**Switch Handheld vs. Docked:**
- Dual-mode optimization required
- Handheld: smaller screen (6.2" / 7" OLED), lower resolution (720p), touch support available
- Docked: TV output (1080p Switch 1 / up to 4K Switch 2), no touch, Pro Controller or Joy-Con grip

### HUD Redesign Patterns

When porting between platforms, HUD elements typically require:
- Repositioning anchored elements (health, minimap, ammo) to platform-appropriate corners
- Scaling font sizes for viewing distance
- Replacing mouse-hover tooltips with button-press information panels on console
- Simplifying nested menus for controller navigation
- Adding/removing elements based on platform (e.g., touch buttons visible only on mobile)

---

## 3. Resolution and Aspect Ratio Handling

### Common Resolutions by Platform

| Platform | Target Resolution | Aspect Ratio |
|----------|------------------|--------------|
| PC (1080p) | 1920x1080 | 16:9 |
| PC (1440p) | 2560x1440 | 16:9 |
| PC (4K) | 3840x2160 | 16:9 |
| PC (Ultrawide) | 2560x1080 / 3440x1440 | 21:9 |
| PC (Super UW) | 5120x1440 | 32:9 |
| PS5 / Xbox Series X | 3840x2160 (native or upscaled) | 16:9 |
| Xbox Series S | 2560x1440 | 16:9 |
| Switch 1 (Docked) | 1920x1080 | 16:9 |
| Switch 1 (Handheld) | 1280x720 | 16:9 |
| Switch 2 (Docked) | Up to 3840x2160 (via DLSS) | 16:9 |
| Switch 2 (Handheld) | 1920x1080 | 16:9 |
| Mobile (Phones) | 1080x2400 to 1440x3200 | 19.5:9 to 20:9 |
| Mobile (Tablets) | 2048x1536 to 2732x2048 | 4:3 to 4:3 |
| Steam Deck | 1280x800 | 16:10 |

### Scaling Strategies

**1. Letterboxing / Pillarboxing (Safe and Simple)**
- Maintain the designed aspect ratio; add black bars on sides (pillarbox for wider screens) or top/bottom (letterbox for taller screens)
- Guarantees the game scene is always fully visible
- Common for 2D games and pixel art titles
- Downside: wasted screen real estate

**2. Stretch Projection**
- Scale the entire frame to fill the screen regardless of aspect ratio
- Simple to implement but causes distortion when aspect ratios differ significantly
- Rarely acceptable for shipped games

**3. Expand/Crop Strategy**
- Design for a base aspect ratio (e.g., 16:9)
- Wider screens see more horizontal content; taller screens see more vertical content
- The "safe area" always contains the critical game elements
- Most common approach for 3D games and modern 2D games
- Requires careful level design to avoid showing out-of-bounds content

**4. Dynamic Resolution Scaling (DRS)**
- Render at a lower internal resolution and upscale to display resolution
- Common on consoles: PS5/Xbox use checkerboard rendering, Switch uses aggressive DRS
- Switch ports often hover at 540p-720p internal resolution (original Switch)
- DLSS 3.1 on Switch 2 enables rendering at lower resolution while maintaining visual quality

**5. UI-Specific Scaling**
- Game world and UI scale independently
- UI uses anchor-based positioning: elements pin to screen edges/corners
- Canvas scalers (Unity) or CanvasLayer (Godot) manage DPI-aware scaling
- Match mode blends width and height reference dimensions for intermediate aspect ratios

### Godot Multi-Resolution Configuration

Godot provides project-level settings for multi-resolution handling:
- **Stretch Mode:** `canvas_items` (2D scaling) or `viewport` (pixel-perfect)
- **Stretch Aspect:** `keep` (letterbox), `expand` (show more content), `keep_width`/`keep_height` (crop one axis)
- **Window size vs. viewport size:** Design at a reference resolution, engine handles scaling
- For pixel art: use `viewport` stretch mode with integer scaling to prevent sub-pixel artifacts

### Mobile-Specific Challenges

- Android devices span aspect ratios from 16:9 to 21:9, plus tablets at 4:3
- iOS devices span from 19.5:9 (iPhone) to 4:3 (iPad)
- Notch/Dynamic Island safe areas must be respected — use platform APIs to query insets
- Foldable devices introduce mid-session aspect ratio changes
- Landscape vs. portrait orientation may need entirely different layouts

---

## 4. Certification Requirements Per Platform

### Overview

Every major console platform requires games to pass a certification process before release. These requirements are under NDA, so specific test cases cannot be publicly documented. However, the categories and common failure modes are well-known.

### Platform-Specific Certification Systems

**Sony PlayStation — TRC (Technical Requirements Checklist)**
- Covers technical behavior, UI standards, trophy integration, memory management
- Specific requirements for save data handling using PlayStation-specific APIs
- Profile switching during suspend operations must be handled correctly
- Trophy unlock timing, descriptions, and image requirements
- Network connectivity handling (graceful degradation when PSN is unavailable)
- Certification process for patches and updates can take weeks
- Recommendation: book first-day patches 1-1.5 months before release

**Microsoft Xbox — TCR (Technical Certification Requirements)**
- Quick Resume handling is mandatory — games must save/restore state correctly during mid-save scenarios
- Store compliance and metadata consistency
- Networking requirements (Xbox Live integration)
- Storage hot-swap functionality must be supported
- Xbox Accessibility Guidelines (XAG) have become increasingly important
- Generally considered the fastest certification turnaround of the three

**Nintendo — Lotcheck (XR)**
- Tests Joy-Con behavior, text handling, and eShop integration
- Handheld-to-TV mode transitions must be seamless
- Touch input validation in handheld mode
- Sleep/wake functionality
- Known to be thorough — Nintendo's reputation for quality control
- Switch 2 compatibility requirements are emerging as new testing area

### Common Certification Failure Reasons

These are the most frequent reasons games fail certification across all platforms:

1. **Crashes during suspend/resume** — the #1 failure across all platforms
2. **Improper save data handling** — corruption, loss, or incorrect cloud sync
3. **Debug strings left in shipping build** — error messages, placeholder text, console output
4. **Deprecated API usage** — using functions marked for removal
5. **Unapproved data collection behavior** — privacy compliance failures
6. **Inconsistent button mapping** — A/B swap issues, non-standard control schemes
7. **Localization errors** — truncated text, missing translations, incorrect character encoding
8. **Missing region-specific warnings** — seizure/epilepsy warnings, ESRB/PEGI/CERO disclosures
9. **Metadata inconsistencies** — store page info doesn't match in-game content
10. **Memory limit violations** — exceeding platform memory allocation

### The "Three Strikes" Policy

Console license-holders often employ a policy where all testing on a title ceases if three minor TRC/TCR failures, or one major failure, are found during a single certification submission. This means a single critical bug can halt the entire certification process.

### Timeline and Process

1. **Begin compliance testing during alpha** — not at feature freeze
2. **Incorporate platform test suites into regression testing** early
3. **Automate suspend/resume and controller disconnect scenarios**
4. **Conduct weekly compliance reviews** with cross-functional teams
5. **Run internal certification simulations** before official submission
6. **Designate a certification liaison** for platform holder communication
7. Early detection reduces late-cycle rework costs by 6-10x

### Rating Requirements

Before submission, games need age ratings from regional bodies:
- **ESRB** (North America)
- **PEGI** (Europe)
- **CERO** (Japan)
- **USK** (Germany)
- **GRAC** (South Korea)
- **GSRR** (Taiwan)

The IARC (International Age Rating Coalition) process can handle multiple regions through a single questionnaire for digital-only releases.

---

## 5. Porting Cost Estimates

### Cost Ranges by Project Scale

| Port Type | Cost Range | Timeline |
|-----------|-----------|----------|
| Small/Simple (2D indie, single platform) | $5,000 - $40,000 | 1-3 months |
| Mid-Scale (indie with complex systems) | $50,000 - $150,000 | 3-7 months |
| Large/Complex (3D, heavy optimization needed) | $150,000 - $500,000+ | 8-14 months |
| AAA Full Port | $500,000 - $2,000,000+ | 12-18+ months |
| Multi-Platform Simultaneous | Varies | 6-18 months |

### Cost Breakdown by Category

**Engineering (40-50% of total):**
- Code adaptation and platform API integration
- Graphics pipeline conversion (shader rewriting, rendering backend)
- Performance optimization (the single largest engineering cost)
- Memory optimization for constrained platforms

**Quality Assurance (20-30% of total):**
- Functional testing across all platform-specific features
- Performance testing (frame rate stability, load times, memory usage)
- Certification compliance testing (internal simulation before submission)
- Regression testing after each optimization pass
- Device fragmentation testing (especially mobile)

**Art and Asset Adaptation (10-15% of total):**
- Texture compression for target platform formats
- Asset LOD creation for lower-spec hardware
- UI redesign for different screen sizes and input methods
- Icon, splash screen, and store asset creation

**Certification and Platform Fees (5-10% of total):**
- Platform registration fees: $100-$2,000 per platform
- Development kit costs (confidential but typically $2,500-$25,000 per unit)
- Certification submission fees (varies by platform)
- Age rating fees (IARC is free for digital; ESRB/PEGI have separate fee structures)
- Revenue share: up to 30% per platform (Steam, PlayStation Store, Xbox Store, Nintendo eShop)

**Licensing and Middleware (Variable):**
- Engine royalties: Unreal Engine charges 5% after first $1M in revenue
- Physics middleware: Havok licenses around $25,000
- Audio middleware: FMOD/Wwise have tiered licensing
- IP licensing: 10-15% of retail price if applicable

### Cost Multipliers

Several factors can significantly increase porting costs:

- **Closed-source middleware dependencies:** If a middleware component doesn't support the target platform, it must be replaced entirely
- **Custom engine games:** No built-in cross-platform support; everything must be built
- **C# to C++ conversion:** Required when target platform doesn't support .NET (adds 50-100% to engineering costs)
- **Switch optimization:** Due to extreme hardware constraints, Switch ports often cost 1.5-2x what PS5/Xbox ports cost
- **Mobile optimization:** Device fragmentation testing alone can double QA costs

### Budget Planning Guidance

- Reserve 20-30% of budget as contingency — unexpected technical issues are the norm, not the exception
- Post-release support (patches, updates, hotfixes) consumes an additional 10-20% of the original porting budget
- Budget an additional 20-40% of base development costs for each additional platform beyond the primary target
- Factor in opportunity cost: engineering time spent porting is time not spent on new content

---

## 6. Abstraction Layers and Cross-Platform Architecture

### The Purpose of Abstraction

The fundamental porting challenge is that every platform has different APIs for graphics, audio, input, file I/O, networking, and system services. Abstraction layers sit between game code and platform APIs, translating generic requests into platform-specific calls.

### SDL (Simple DirectMedia Layer)

SDL is the most widely used open-source platform abstraction library in game development.

**What SDL Abstracts:**
- Video (window creation, display management)
- Audio (mixing, playback)
- Input (keyboard, mouse, joystick, gamepad, touch)
- Threads and synchronization
- File I/O
- Timers
- Shared object loading
- Networking (via SDL_net)

**Supported Platforms:** Windows, macOS, Linux, iOS, Android, AmigaOS, MorphOS, and more

**Graphics Backend Support:**
- OpenGL, OpenGL ES
- Vulkan
- Metal
- Direct3D 11
- SDL_GPU (SDL 3) — new unified API abstracting over Vulkan, D3D12, and Metal

**SDL 3 GPU API:**
SDL 3 introduces SDL_GPU, a modern low-level graphics API providing abstraction over Vulkan, Direct3D 12, and Metal. It uses a driver-based architecture where platform-specific backends implement a common virtual function table interface. This follows explicit graphics API design patterns with command buffers, pipeline state objects, and resource binding.

**Industry Usage:**
SDL is used by Valve (Steam client and many Source engine games), FNA (reimplements XNA on top of SDL2), and countless indie and commercial games. It serves as the platform layer for the Homeworld port to Pandora and Jagged Alliance 2 on Android.

### Graphics Abstraction Layer Design

Based on the Diligent Engine architecture (a well-documented cross-platform graphics abstraction), modern RHI (Render Hardware Interface) designs follow these patterns:

**Core Components:**
- **IRenderDevice:** Creates all GPU objects (textures, buffers, shaders, pipeline states)
- **IDeviceContext:** Records rendering commands; supports immediate and deferred contexts for multithreading
- **IPipelineState:** Consolidates all configurable GPU pipeline stages into a monolithic state object (following D3D12/Vulkan patterns)
- **IShaderResourceBinding:** Maps shader variables to actual GPU resources

**Design Principles:**
1. Stay as close to native APIs as possible — don't over-abstract
2. Low performance overhead — the abstraction must not be the bottleneck
3. Multithreading support — modern APIs (D3D12, Vulkan) are designed for parallel command recording
4. Extensibility — allow direct access to native API when the abstraction doesn't cover a need

**Shader Compilation Challenge:**
The biggest fragmentation point in graphics abstraction is shader languages:
- DirectX: HLSL
- OpenGL/Vulkan: GLSL (Vulkan also accepts SPIR-V)
- Metal: MSL (Metal Shading Language)
- PlayStation: PSSL

Solutions include SPIR-V as an intermediate representation, shader cross-compilation tools (SPIRV-Cross, Naga), or maintaining separate shader sources per platform.

### Engine-Level Abstraction

Modern game engines (Unity, Unreal, Godot) provide their own abstraction layers:

**Unity:**
- Scriptable Render Pipeline (SRP) abstracts rendering across platforms
- Input System package provides unified input handling
- Platform-specific player settings configure per-platform behavior
- IL2CPP converts C# to C++ for platforms without JIT support

**Unreal Engine:**
- RHI (Render Hardware Interface) abstracts all graphics APIs
- Enhanced Input System provides platform-agnostic input mapping
- Platform abstraction layer handles file I/O, threading, networking
- Shader cross-compilation pipeline targets all supported platforms

**Godot:**
- RenderingServer abstracts between Vulkan, OpenGL ES, and compatibility renderers
- Input singleton maps all input types to actions
- Export templates contain platform-specific runtime implementations

### Custom Abstraction Patterns

For custom engines or framework-less games, the recommended abstraction architecture:

```
Game Logic Layer
    |
Platform Abstraction Layer (PAL)
    |-- Graphics Backend (Vulkan | D3D12 | Metal | OpenGL)
    |-- Audio Backend (WASAPI | CoreAudio | ALSA | OpenSL ES)
    |-- Input Backend (XInput | GameController | evdev | Touch)
    |-- File I/O Backend (POSIX | Win32 | platform-specific)
    |-- Network Backend (BSD Sockets | platform-specific)
```

Each backend implements a common interface. The PAL selects the correct backend at build time (compile-time polymorphism) or runtime (plugin loading). Compile-time selection is preferred for performance.

---

## 7. Godot Export Targets and Console Support

### Built-In Export Targets

Godot natively supports exporting to:

| Platform | Export Type | Notes |
|----------|-----------|-------|
| Windows | Desktop | Direct export, MSVC or MinGW |
| macOS | Desktop | Universal binaries (Intel + Apple Silicon) |
| Linux | Desktop | x86_64, AppImage or Flatpak |
| Android | Mobile | APK or AAB, min API level configurable |
| iOS | Mobile | Requires macOS for build, Xcode for signing |
| Web (HTML5) | Browser | WebAssembly + WebGL, GLES3 or Compatibility renderer |

### Console Support — The Third-Party Model

Godot's MIT license prevents the engine from including proprietary console SDKs. Console export templates must be built using official platform SDKs that are only available to licensed developers under NDA.

**The Process:**
1. Register as a developer with the console manufacturer (Sony, Microsoft, Nintendo)
2. Obtain platform approval and sign NDAs
3. Purchase or receive on loan a development kit
4. Obtain console export templates from a third-party provider
5. Complete regional age rating requirements
6. Build and submit through the platform's publishing pipeline

### Third-Party Console Providers for Godot

**Middleware Providers (provide export templates):**

| Provider | Platforms | Godot Versions | Notes |
|----------|----------|----------------|-------|
| W4 Games | Switch 1, Switch 2 (beta), PS5, Xbox Series | 4.3, 4.4, 4.5 | Primary provider, founded by Godot developers |
| RAWRLAB Games | Various | Various | Alternative middleware provider |

**Porting Houses (full-service porting):**

| Company | Notes |
|---------|-------|
| W4 Games | Also offers full porting service |
| Lone Wolf Technology | Established Godot console porting |
| Pineapple Works | Godot-specialized porting |
| mazette! | European studio |
| Tuanisapps | Latin American studio |
| Seaven Studio | French studio |
| Sickhead Games | US-based, cross-engine porting |

### W4 Games Pricing (2025-2026)

| Tier | Per Platform | All Platforms | Max Employees | Revenue Cap |
|------|-------------|---------------|---------------|-------------|
| Starter | $800/year | $2,000/year | 30 | < $300K |
| Pro | $4,000/year | $10,000/year | 30 | > $300K |
| Enterprise | Custom | Custom | Unlimited | Unlimited |

**Premium Support Add-on:** $7,000/year (Pro and Enterprise only)

**Includes:** Full source code access, all engine features, achievements/trophies/cloud saves, ongoing updates

**Limitations:**
- Annual subscriptions only, no refunds
- No PS4 or Xbox One support
- C# support is in beta for Switch and Xbox Series X|S
- Porting houses cannot publish unless holding majority IP ownership
- License access revoked upon subscription end

### Godot Web Export

Godot's HTML5 export compiles the entire engine and game to WebAssembly. Considerations:
- Works with the Compatibility renderer (OpenGL ES 3.0 / WebGL 2.0)
- Vulkan renderer not available in web builds
- SharedArrayBuffer required for threading (needs proper CORS headers)
- Audio works but requires user interaction to start (browser policy)
- File access through IndexedDB for persistence
- Total download size matters — Godot web exports typically range from 20-50 MB for simple games

---

## 8. Porting Houses

### BlitWorks

**Location:** Barcelona, Spain
**Founded:** 2012
**Portfolio:** 65+ indie game ports over 9+ years
**Platforms:** PS3, PS4, PS5, PS Vita, Xbox 360, Xbox One, Xbox Series X|S, Nintendo Switch, Wii U, Steam, iOS, Android, Stadia

**Notable Ports:**
- Sonic CD (2011, their founding project)
- Jet Set Radio (multi-platform)
- Fez (converted entire C#/MonoGame codebase to C++ for PlayStation)
- Super Meat Boy (Nintendo Switch)
- Bastion (multi-platform)
- Spelunky 1 & 2 (console ports; co-developed Spelunky 2, doing all programming)
- Don't Starve (console ports)
- Divinity: Original Sin 2 (Nintendo Switch — Metascore 93)
- N++ (multi-platform)
- They Are Billions (console)
- Forager (multi-platform)
- Heroes of Hammerwatch (published and ported)

**Technical Approach:**
BlitWorks' founders came from console and arcade emulator development, giving them deep low-level hardware knowledge. Their four-phase process:
1. **Get it running:** Compilation and basic functionality on target platform
2. **Graphics implementation:** Extract graphics calls into platform-agnostic interfaces
3. **Performance optimization:** The hardest phase — CPU, shader, and fillrate bottlenecks on constrained hardware
4. **Polish and certification:** Controls, UI, localization, compliance

**Key Quote:** "There is no bad hardware — just unoptimized software."

**What They Don't Do:** Free-to-play, MMOs, AR/VR, or mobile-only games

**Publishing Services:** BlitWorks also operates as a publisher for select titles, handling testing, porting, and publishing through a seven-step workflow: NDA → source evaluation → cost proposal → acceptance → porting → launch → post-launch support.

**Contact:** gamepitch@blitworks.com

### Panic Button

**Location:** Austin, Texas, USA
**Founded:** 2007 (by four veterans from Acclaim Entertainment and Inevitable Entertainment)
**Team Size:** Fewer than 50 employees
**Specialty:** AAA-to-Nintendo Switch porting; widely regarded as the premier Switch porting studio

**Notable Ports:**
- Rocket League (Nintendo Switch, 2017 — their breakout title)
- DOOM (2016) (Nintendo Switch)
- DOOM Eternal (Nintendo Switch)
- Wolfenstein II: The New Colossus (Nintendo Switch)
- Wolfenstein: Youngblood (Nintendo Switch, as co-developer)
- Warframe (Nintendo Switch)
- Fortnite (Nintendo Switch, contributed to launch)
- Subnautica + Below Zero (Nintendo Switch)
- Various Switch 2 launch optimization work (confirmed 2026)

**Technical Approach — Eight Stages:**
1. **Evaluation:** Identify team members familiar with the game; request source code; assess feasibility
2. **Technical Due Diligence (3 months):** Deep code analysis; strip graphics/audio/networking to compile on target hardware
3. **First Light:** Get any pixel rendering correctly
4. **First Playable:** Reconnect controls for navigation
5. **Feature Parity:** All systems implemented and polished
6. **Quality Assurance:** Internal testing before submission
7. **Pre-Submission and Submission:** Platform certification
8. **Live Support:** Post-release optimization based on player feedback

**Key Technical Details:**
- Started working with Switch hardware around 2012, earlier than most studios
- Close partnership with Nintendo and Nvidia
- For Wolfenstein II, they literally "inserted a new building into a level" to hide objects when a camera angle proved too demanding for Switch hardware
- Switch ports typically run at adaptive resolutions frequently below 720p but maintain gameplay integrity
- The team is described as "tech heavy" — their engineers are the core strength
- Recently more selective about projects: they pursue work that is "hard, but we're pretty sure we can do it"

**Co-Development Model:**
For newer projects, Panic Button works alongside original development teams rather than receiving a finished game to port. This allows better communication but requires flexibility when the original team makes changes.

### Other Notable Porting Studios

**Pingle Studio**
- Specialization: AAA game porting, complex title rebuilding
- Notable: Hello Neighbor series, Risk of Rain 2, Five Nights at Freddy's VR
- Strengths: Code refactoring, memory management optimization, certification processes

**Room 8 Studio**
- Platforms: Switch, PS4/PS5, Xbox One/Series X|S, PC, Steam Deck, iOS, Android
- Notable: ABZU
- Services: End-to-end porting, co-development, content adaptation, UX/UI transformation, multiplayer integration, live-ops support

**Abstraction Games**
- Known for: Hades (PS4/PS5), Titan Quest (Switch), Saints Row: The Third (Switch)
- Focus: High-quality console ports of indie and mid-tier games

**Virtuos**
- One of the largest game development service companies globally
- Notable: Dark Souls Remastered (Switch), L.A. Noire (Switch), Final Fantasy XII: The Zodiac Age (Switch/Xbox)
- Also handles AAA co-development

**Iron Galaxy Studios**
- Notable: Skyrim (Switch), Crash Bandicoot N. Sane Trilogy (Switch/PC), Overwatch 2 (Switch)
- Based in Chicago, larger studio with AAA porting capabilities

**Sickhead Games**
- Known for: Stardew Valley (console ports), many MonoGame/FNA-based ports
- Specializes in framework-level porting (XNA/MonoGame/FNA ecosystem)

**iLogos Game Studios**
- Location: Gibraltar
- 18+ years experience, 500+ projects
- Notable: Hungry Shark Evolution (with Ubisoft), Shadow Fight 2 (Switch), Angry Birds 2 (Windows)

**Mainleaf**
- Focus: Console and mobile adaptation
- Strength: Budget/mid-range device optimization, certification support

**Kevuru Games**
- Markets: Europe, US, Asia
- Focus: Fast turnarounds, mobile-to-console ports, casual/mid-core games

---

## 9. When to Port vs. When Not To

### Decision Framework

Porting should be treated as a business decision, not a default next step. Use these gates before committing resources.

**Gate 1: Is the Game Healthy on Its Current Platform?**

Check these metrics before considering a port:
- **Weekly active players:** Consistent, not just launch spike
- **Retention:** D1/D7 retention meeting or beating genre benchmarks
- **Store conversion rate (CVR):** ≥ 25% means your store page is compelling
- **Organic content:** Players creating clips, posts, fan content
- **Revenue trajectory:** Stable or growing, not declining

If the game is struggling on its home platform, porting won't fix fundamental issues — it'll multiply them across more platforms.

**Gate 2: Does the Game Fit the Target Platform?**

Not every game belongs on every platform:
- **Complex strategy games with dense UIs** → difficult on mobile, may not suit console
- **Twitch shooters** → poor fit for mobile touch controls
- **Casual/puzzle games** → natural mobile fit, may struggle to justify console price
- **Graphically demanding titles** → Switch/mobile may require too many compromises
- **Short-session games** → great for mobile/Switch handheld, less compelling for PS5/Xbox

**Gate 3: Is the ROI Positive?**

Calculate expected return:
- Estimate addressable audience on target platform (genre sales data, comparable titles)
- Subtract porting costs (Section 5), certification costs, ongoing support costs
- Factor in the marketing value of a new platform launch (visibility spike on a new storefront)
- Account for revenue share (typically 30% to platform holders)
- Consider the opportunity cost: what else could your team build with that time and money?

**Gate 4: Can You Support It?**

Each platform added is a permanent support commitment:
- Patches must ship across all platforms (some with certification delays)
- Bug reports from multiple platforms increase support load
- Platform-specific issues (controller quirks, OS updates, API deprecations) need ongoing attention
- Multiplayer cross-play adds significant complexity

### When TO Port

- Game is proven successful on its original platform
- Target platform has a demonstrated audience for your genre
- You have (or can hire) technical expertise for the target platform
- The game's technical requirements fit the target hardware without crippling compromises
- Porting serves as a "second launch" — new visibility, new marketing window
- Publisher or platform holder is offering funding or development support
- Cross-play with existing player base adds value

### When NOT to Port

- The game is underperforming on its current platform
- The genre is a poor fit for the target platform's dominant play patterns
- Technical constraints would require removing features or significantly degrading quality
- You don't have the expertise and can't afford a porting house
- The port would divert resources from more impactful work (new content, sequel, new game)
- Market data shows your genre underperforms on the target platform
- You can't commit to long-term support across multiple platforms

### Strategic Porting Sequence

The optimal launch sequence for maximum revenue and minimal risk:

1. **Steam (PC) first** — largest addressable market, fastest iteration, no certification overhead, early access available for feedback
2. **PlayStation / Xbox** — if the game proves successful on PC, console ports are lower-risk. Consider simultaneous launch on both to maximize marketing impact
3. **Nintendo Switch** — requires more technical optimization work but has a highly engaged audience for indie games
4. **Mobile** — highest technical adaptation cost (complete UI redesign), different monetization model, but largest total addressable market
5. **Web** — lowest barrier, useful for demo/marketing, limited monetization

Each new platform launch provides a fresh marketing opportunity — treat it as a "re-launch" with dedicated marketing, press outreach, and trailer.

---

## 10. Performance Budgets Per Platform

### Hardware Specifications Comparison

| Spec | PS5 | Xbox Series X | Xbox Series S | Switch 1 | Switch 2 | Mobile (High-End 2025) |
|------|-----|---------------|---------------|----------|----------|----------------------|
| CPU | Zen 2, 8c/16t, 3.5 GHz | Zen 2, 8c/16t, 3.8 GHz | Zen 2, 8c/16t, 3.6 GHz | ARM A57, 4c, 1.02 GHz | ARM A78C, 8c (6 for games) | Snapdragon 8 Gen 3/A17 Pro |
| GPU | RDNA 2, 10.28 TFLOPS | RDNA 2, 12 TFLOPS | RDNA 2, 4 TFLOPS | Maxwell, 0.4/0.5 TFLOPS | Ampere, ~1536 CUDA cores | Adreno 750/Apple GPU |
| RAM (Total) | 16 GB GDDR6 | 16 GB GDDR6 | 10 GB GDDR6 | 4 GB LPDDR4 | 12 GB LPDDR5X | 8-16 GB LPDDR5X |
| RAM (Games) | ~13.5 GB | ~13.5 GB | ~8 GB | ~3 GB | ~9 GB | ~4-6 GB usable |
| Storage | 825 GB NVMe SSD | 1 TB NVMe SSD | 512 GB NVMe SSD | 32 GB eMMC + microSD | 256 GB+ (est.) | 128-512 GB UFS 4.0 |
| Storage Speed | 5.5 GB/s raw | 2.4 GB/s raw | 2.4 GB/s raw | ~100 MB/s | TBD | ~4 GB/s |

### Frame Rate Targets

| Platform | Minimum | Standard | Premium |
|----------|---------|----------|---------|
| PS5 | 30 fps (Quality mode) | 60 fps (Performance mode) | 120 fps (select titles) |
| Xbox Series X | 30 fps (Quality mode) | 60 fps (Performance mode) | 120 fps (select titles) |
| Xbox Series S | 30 fps (Quality mode) | 60 fps (Performance mode) | — |
| Switch 1 (Docked) | 30 fps (many ports) | 60 fps (first-party titles) | — |
| Switch 1 (Handheld) | 30 fps | 60 fps (simple games) | — |
| Switch 2 | 30 fps (demanding titles) | 60 fps (standard target) | 120 fps (simple titles, TBD) |
| Mobile | 30 fps (battery-conscious) | 60 fps (high-performance mode) | 120 fps (select devices) |
| PC | 30 fps (absolute minimum) | 60 fps (standard) | 144+ fps (competitive) |
| Steam Deck | 30 fps (battery life) | 60 fps (plugged in) | — |

### Frame Time Budgets

At the target frame rate, you have this much time per frame for all CPU + GPU work:

| Target FPS | Frame Time Budget |
|------------|------------------|
| 30 fps | 33.3 ms |
| 60 fps | 16.7 ms |
| 120 fps | 8.3 ms |

Rendering at 60 fps requires roughly double the sustained GPU and CPU throughput compared with 30 fps, leaving less budget for resolution, textures, effects, draw distance, and physics.

### Platform-Specific Performance Constraints

**Switch 1 (Most Constrained Console):**
- 4 GB total RAM means aggressive asset streaming and texture compression
- GPU is roughly equivalent to a 2014 mobile chip
- Ports frequently drop to 540p internal resolution (25% of the Switch's 720p handheld display)
- Shader complexity must be dramatically reduced
- Draw call budgets typically in the hundreds, not thousands
- CPU-bound games suffer most — single-threaded performance is very low

**Switch 2 (Major Improvement):**
- 3x RAM increase (4 GB → 12 GB) makes porting dramatically easier
- DLSS 3.1 support allows rendering at lower internal resolution with AI upscaling
- Ray tracing hardware (limited but present)
- 6 CPU cores available to games (vs. 3 on Switch 1)
- Still significantly less powerful than PS5/Xbox Series X, but the gap is manageable

**Mobile (Most Variable):**
- Thermal throttling reduces sustained performance by 30-50% after 10-15 minutes
- Battery life creates user resistance to high-performance modes
- No guaranteed sustained clock speeds
- GPU architectures vary wildly between vendors (Qualcomm, Apple, MediaTek, Samsung)
- Minimum spec Android devices may have 3 GB RAM total
- Must test on actual devices — emulators don't reproduce thermal and memory pressure

**PS5 / Xbox Series X:**
- These platforms are generous — 13.5 GB game RAM, modern GPU architectures
- SSD speeds change the asset streaming paradigm — no more hiding loading behind corridors
- Main challenge is meeting player expectations for visual quality at 4K/60fps
- Quality/Performance mode split is standard: 4K/30 vs. 1440p/60 (or dynamic resolution)

**PC:**
- Infinite hardware variability from integrated graphics to RTX 4090
- Must support at least Low/Medium/High/Ultra preset tiers
- Minimum spec must be clearly defined and tested
- VRAM budgets vary from 2 GB (ancient cards) to 24 GB (enthusiast)
- Steam Hardware Survey provides real data on player hardware distribution

### Draw Call and Polygon Budgets (Approximate Guidelines)

| Platform | Draw Calls/Frame | Triangle Budget/Frame |
|----------|-----------------|----------------------|
| PS5 / Xbox Series X | 5,000-10,000+ | 10-50M+ |
| Xbox Series S | 3,000-7,000 | 5-20M |
| Switch 1 | 500-1,500 | 100K-500K |
| Switch 2 | 2,000-5,000 (est.) | 2-10M (est.) |
| Mobile (High-End) | 500-2,000 | 200K-1M |
| Mobile (Mid-Range) | 200-500 | 50K-200K |

These are rough guidelines — actual budgets depend on shader complexity, fill rate, overdraw, and rendering technique.

---

## 11. FNA and MonoGame Porting Success Stories

### FNA (Accuracy-Focused XNA Reimplementation)

**What It Is:**
FNA is a reimplementation of Microsoft's XNA Game Studio 4.0 Refresh libraries, primarily developed by video game porter Ethan "flibitijibibo" Lee. The project's philosophy: "either we do it right or we don't do it at all."

**Technical Foundation:**
- Built on top of SDL2 for platform abstraction
- Uses FAudio for audio, FNA3D for graphics (wrapping Vulkan, D3D11, OpenGL, Metal)
- A single set of output assemblies works across Windows and Linux without preprocessor conditionals
- No game-specific hacks — everything is implemented at the framework level

**Supported Platforms:**
- Windows, GNU/Linux, macOS (primary)
- iOS, tvOS (via Xamarin/native builds)
- Xbox One, Xbox Series X|S (via UWP and GDK)
- Nintendo Switch (via custom runtime, under NDA)
- PlayStation 5 (via custom runtime, under NDA)

**Scale:**
Ethan Lee has shipped more than four dozen ports of XNA games using FNA. The exact branch on GitHub is what ships in commercial products.

**Notable FNA Games:**
- Celeste (originally built on FNA via Monocle Engine; ported to Switch, PS4, Xbox One, Stadia)
- TowerFall Ascension (uses FNA's GetGUIDEXT for controller hardware identification and button icon support)
- Bastion (Linux port)
- Transistor (Linux port)
- Dust: An Elysian Tail (Linux port)
- Escape Goat 2
- FEZ (Linux — note: BlitWorks handled the PlayStation ports separately by converting to C++)
- Hacknet
- Rogue Legacy (Linux/macOS port)
- Salt and Sanctuary
- Stardew Valley (Linux/macOS — Tom Coxon handled additional console ports)
- Terraria (Linux port — Re-Logic's DR Studios handled other platform work)

### MonoGame (Evolved XNA Framework)

**What It Is:**
MonoGame is a mature cross-platform framework that extends XNA with modern platform support and additional features. Unlike FNA's strict accuracy focus, MonoGame adds new functionality beyond the XNA specification.

**Supported Platforms:**
- Windows (DirectX and OpenGL)
- macOS, Linux
- iOS, Android
- PlayStation 4/5 (via licensed SDK)
- Xbox One, Xbox Series X|S (via GDK)
- Nintendo Switch (via licensed SDK)

**Notable MonoGame Games:**
- Celeste (uses MonoGame on some target platforms)
- Stardew Valley (original development used XNA; console/mobile ports via various approaches)
- Streets of Rage 4 (DotEmu/Lizardcube/Guard Crush — commercial success and critical acclaim)
- Carrion (Devolver Digital — reverse horror indie hit)
- Axiom Verge 1 & 2 (metroidvania)
- Fez (original PC version — later ports by BlitWorks used C++)
- Bastion (original PC version)
- Owlboy (D-Pad Studio)
- Wargroove (Chucklefish)

### FNA vs. MonoGame: Key Differences

| Aspect | FNA | MonoGame |
|--------|-----|----------|
| Philosophy | Exact XNA 4.0 reproduction | XNA-inspired + extensions |
| Accuracy | Strict — no deviations from XNA spec | Pragmatic — adds new features |
| Platform Layer | SDL2 | Custom per-platform |
| Console Support | Available (NDA) | Available (NDA) |
| Community | Smaller, porter-focused | Larger, new-development-focused |
| Game-Specific Hacks | Never — fix at framework level | Occasionally |
| Best For | Porting existing XNA games | New games wanting XNA-like workflow |
| Primary Developer | Ethan Lee (one person + contributors) | Community-driven (Microsoft alumni) |

### Why FNA/MonoGame Porting Works

The XNA ecosystem demonstrates a key porting lesson: **framework-level abstraction enables game-level portability.** When the framework handles platform differences, individual games can target new platforms without significant code changes.

**Celeste Case Study:**
- Built using the Monocle Engine (custom engine by Matt Thorson) on top of FNA
- FNA's cross-platform layer (SDL2 + FAudio + FNA3D) handled the heavy lifting
- Ported to PS4, Xbox One, Nintendo Switch, Stadia, and mobile
- The game's code didn't need to know about platform differences — FNA abstracted them away
- Console-specific features (trophies, achievements, cloud saves) still required per-platform integration

**Stardew Valley Case Study:**
- Originally developed using XNA (Microsoft's framework)
- ConcernedApe (Eric Barone) chose XNA because it was straightforward for solo development
- When XNA was discontinued, the game's structure allowed migration to alternative runtimes
- Successfully ported to Xbox One, PS4, Nintendo Switch, iOS, Android
- Sickhead Games handled several console ports
- Mobile versions required significant UI redesign for touch controls

### Lessons from the FNA/MonoGame Ecosystem

1. **Choose frameworks with proven porting track records** — not just theoretical cross-platform support
2. **Framework-level fixes benefit all games** — FNA's "no game-specific hacks" policy means every fix improves the entire ecosystem
3. **SDL2 as platform abstraction is battle-tested** — it's been used successfully on dozens of platforms for decades
4. **C# games can reach all platforms** — through MonoGame/FNA's native runtime support or, in extreme cases, full C++ conversion (as BlitWorks did with Fez)
5. **Solo developers can reach multiple platforms** — the XNA/MonoGame/FNA pipeline has enabled numerous solo and small-team developers to ship on console
6. **Console-specific features still require per-platform work** — no framework can fully abstract achievements, cloud saves, and platform-specific social features

---

## 12. Sources

### Porting Pipeline and Process
- [Game Porting Guide: PC to Console / Mobile to PC](https://medium.com/@redappletechnologies/game-porting-guide-pc-to-console-mobile-to-pc-what-you-must-update-4be35e1af625) — Red Apple Technologies, Medium, 2026
- [What Game Porting Is and How to Successfully Port Your Game](https://www.gianty.com/game-porting-and-how-to-port-your-game/) — Gianty
- [Cross-Platform Game Development in 2025](https://galaxy4games.com/en/knowledgebase/blog/cross-platform-game-development-in-2025-from-build-once-deploy-to-every-screen-to-a-unified-player-universe) — Galaxy4Games

### Certification Requirements
- [Console Compliance QA: Certification Testing](https://www.ixiegaming.com/blog/console-compliance-testing/) — Ixie Gaming
- [Certification & Submission Testing (TRC, TCR, Lotcheck)](https://www.kudosqa.com/services/certification-submission-testing) — Kudos QA
- [Technical Requirements Checklist Summary](https://research.ncl.ac.uk/game/mastersdegree/workshops/technicalrequirementschecklists/Technical%20Requirements%20Checklist%20Workshop.pdf) — Newcastle University
- [Console Certification Process and Releasing a Game](https://gamestudio.n-ix.com/console-certification-process-and-releasing-a-game-on-playstation-xbox-and-switch-what-you-should-know/) — N-iX Game & VR Studio
- [What Does TRC Involve for Platform Compliance](https://playgama.com/blog/unity/what-does-trc-technical-requirements-checklist-involve-for-platform-compliance-in-console-game-development/) — Playgama Blog
- [What is TRC?](https://www.whatgamesare.com/trc.html) — What Games Are

### Cost Estimates
- [Game Porting Costs: What It Really Takes](https://ilogos.biz/how-much-does-it-really-cost-to-port-a-game/) — iLogos
- [Game Development Cost Analysis: Complete Budget Guide 2025](https://generalistprogrammer.com/tutorials/game-development-cost-analysis-complete-budget-guide-2025) — Generalist Programmer
- [Indie Game Development Cost Guide 2026](https://www.juegostudio.com/blog/indie-game-development-cost) — Juego Studios
- [Indie Game Budgets: 2026 Cost Breakdown](https://vsquad.art/blog/indie-game-budgets-what-it-really-costs-to-build-a-game) — Vsquad

### Porting Studios
- [Top 5 Game Porting Companies in 2025](https://ilogos.biz/best-game-porting-companies/) — iLogos
- [10 Best Game Porting Outsourcing Studios in 2026](https://devotedstudios.com/10-best-game-porting-outsourcing-studios-in-2025/) — Devoted Studios
- [How Panic Button Became Masters of the Switch Port](https://www.engadget.com/2019-06-11-panic-button-nintendo-switch-port-interview.html) — Engadget
- [Sitting Down With Panic Button](https://www.nintendolife.com/news/2018/12/feature_sitting_down_with_panic_button_nintendo_switchs_most_important_third-party_studio) — Nintendo Life
- [Panic Button Helped Update Original Switch Games for Switch 2](https://www.shacknews.com/article/146915/panic-button-nintendo-switch-2-ports) — Shacknews
- [What Exactly Goes Into Porting a Game? BlitWorks Explains](https://www.gamedeveloper.com/production/what-exactly-goes-into-porting-a-video-game-blitworks-explains) — Game Developer (Gamasutra)
- [BlitWorks Legacy Portfolio](https://blitworks.com/legacy/) — BlitWorks
- [BlitWorks Publishing FAQ](https://blitworks.com/publish/) — BlitWorks

### Abstraction Layers and Graphics Architecture
- [Simple DirectMedia Layer (SDL) Wikipedia](https://en.wikipedia.org/wiki/Simple_DirectMedia_Layer)
- [SDL Official Homepage](https://www.libsdl.org/)
- [Designing a Modern Cross-Platform Low-Level Graphics Library](https://www.gamedeveloper.com/programming/designing-a-modern-cross-platform-low-level-graphics-library) — Game Developer (Diligent Engine)
- [SDL_GPU API in SDL 3.0](https://forum.beyond3d.com/threads/sdl_gpu-api-sdl-3-0-new-cross-platform-graphics-api.63710/) — Beyond3D

### Godot Console Support
- [Godot Console Support — Official Page](https://godotengine.org/consoles/) — Godot Engine
- [Console Support in Godot — Documentation](https://docs.godotengine.org/en/4.4/tutorials/platform/consoles.html) — Godot Docs
- [W4 Consoles](https://www.w4games.com/w4consoles) — W4 Games
- [W4 Games Says Godot Console Porting Solutions Land in October](https://www.gamedeveloper.com/console/w4-games-says-godot-console-porting-solutions-land-in-october) — Game Developer

### Resolution and Aspect Ratio
- [Multiple Resolutions — Godot Documentation](https://docs.godotengine.org/en/stable/tutorials/rendering/multiple_resolutions.html) — Godot Docs
- [Designing UI for Multiple Resolutions](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/HOWTO-UIMultiResolution.html) — Unity
- [How to Make Games for Multiple Screen Sizes](https://blog.felgo.com/cross-platform-app-development/the-ultimate-guide-to-responsive-design-for-multiple-screen-sizes) — Felgo
- [Responsive UI Design for Games](https://genieee.com/responsive-ui-design-for-games/) — Genieee
- [Support Multiple Form Factors](https://developer.android.com/games/engines/defold/defold-formfactor) — Android Developers

### FNA and MonoGame
- [FNA Official Site](https://fna-xna.github.io/) — FNA-XNA
- [FNA Documentation](https://fna-xna.github.io/docs/) — FNA Docs
- [MonoGame Official Site](https://monogame.net/) — MonoGame
- [What is MonoGame — Documentation](https://docs.monogame.net/articles/tutorials/building_2d_games/01_what_is_monogame/) — MonoGame Docs
- [Celeste Tools Page](https://celestegame.tumblr.com/tools) — Celeste Official
- [MonoGame GitHub](https://github.com/MonoGame/MonoGame) — GitHub

### Performance Budgets and Hardware
- [Nintendo Switch 2 Confirmed Specs](https://www.resetera.com/threads/digital-foundry-nintendo-switch-2-confirmed-specs-cpu-gpu-memory-system-reservation-more-6-cpu-cores-for-games-9gb-ram-for-games.1188981/) — ResetEra / Digital Foundry
- [Switch 2's Faster SoC and 3x RAM Increase to Make Ports Easier](https://www.notebookcheck.net/Game-developers-expect-Nintendo-Switch-2-s-faster-SoC-and-3x-RAM-increase-to-make-ports-easier.964163.0.html) — NotebookCheck
- [Nintendo Switch Limited CPU and RAM Made Optimization a Fun Puzzle](https://automaton-media.com/en/game-development/the-nintendo-switch-limited-cpu-and-ram-but-it-also-made-optimization-a-fun-puzzle-to-figure-out-japanese-engineers-talk-about-difficulties-they-faced/) — AUTOMATON

### When to Port — Decision Framework
- [Entering Indie Games in 2025: A Senior Engineer's Go-to-Market Playbook](https://medium.com/design-bootcamp/entering-indie-games-in-2025-a-senior-engineers-go-to-market-playbook-cdc507f3bf0f) — Medium / Bootcamp
- [Why Developers Port Games to Other Platforms](https://kokkugames.com/why-developers-port-games-to-other-platforms-how-it-affects-engagement/) — Kokku Games
- [Top Indie Game Platforms in 2025](https://polydin.com/top-indie-game-platforms-2025/) — Polydin
