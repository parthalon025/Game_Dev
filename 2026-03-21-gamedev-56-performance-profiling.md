# Game Performance Profiling: Comprehensive Reference

**Date:** 2026-03-21
**Domain:** Game Development — Performance Engineering
**Confidence:** High (synthesized from vendor documentation, engine docs, and practitioner resources)
**Cynefin:** Complicated — requires expertise but has known-good workflows

---

## Table of Contents

1. [GPU Profiling Tools](#1-gpu-profiling-tools)
   - 1.1 RenderDoc
   - 1.2 NVIDIA Nsight Graphics & Nsight Systems
   - 1.3 PIX (Windows / Xbox)
   - 1.4 AMD Radeon GPU Profiler (RGP)
2. [CPU Profiling Tools](#2-cpu-profiling-tools)
   - 2.1 Tracy Profiler
   - 2.2 Superluminal
   - 2.3 Linux perf
   - 2.4 Other CPU Profilers
3. [Memory Profiling](#3-memory-profiling)
   - 3.1 Heap Analysis Tools
   - 3.2 Leak Detection
   - 3.3 VRAM / GPU Memory Profiling
4. [Godot Built-in Profiler](#4-godot-built-in-profiler)
   - 4.1 Editor Profiler
   - 4.2 Monitor Tab
   - 4.3 External Profiler Integration (Tracy, perf)
   - 4.4 GDScript Optimization
5. [Frame Time Analysis](#5-frame-time-analysis)
   - 5.1 Frame Time vs. FPS
   - 5.2 Percentile Analysis (99th, 1% Low, 0.1% Low)
   - 5.3 Frame Pacing and Stuttering
   - 5.4 Frame Time Measurement Tools
6. [Bottleneck Diagnosis Flowcharts](#6-bottleneck-diagnosis-flowcharts)
   - 6.1 CPU-Bound vs. GPU-Bound
   - 6.2 Systematic Diagnosis Process
   - 6.3 GPU Sub-Bottlenecks
7. [Draw Call Optimization](#7-draw-call-optimization)
   - 7.1 What Draw Calls Cost
   - 7.2 Batching Strategies
   - 7.3 Instancing
   - 7.4 Indirect Drawing
8. [Shader Profiling](#8-shader-profiling)
   - 8.1 Occupancy and Warps/Wavefronts
   - 8.2 Register Pressure
   - 8.3 Shader Profiling Workflow
   - 8.4 ALU vs. Texture vs. Memory Bound
9. [Physics Profiling](#9-physics-profiling)
   - 9.1 Broad Phase vs. Narrow Phase
   - 9.2 Physics Step Budget
   - 9.3 Optimization Strategies
10. [Network Profiling](#10-network-profiling)
    - 10.1 Latency, Jitter, Packet Loss
    - 10.2 Bandwidth Optimization
    - 10.3 Netcode Profiling Tools
    - 10.4 Protocol Considerations
11. [Mobile-Specific Profiling](#11-mobile-specific-profiling)
    - 11.1 Thermal Throttling
    - 11.2 Tile-Based Rendering (Mali, Adreno, PowerVR)
    - 11.3 Mobile Profiling Tools
    - 11.4 Mobile Performance Budgets
12. [Automated Performance Regression Testing](#12-automated-performance-regression-testing)
    - 12.1 CI Pipeline Integration
    - 12.2 Benchmark Automation
    - 12.3 Threshold-Based Alerting
    - 12.4 Tools and Frameworks

---

## 1. GPU Profiling Tools

### 1.1 RenderDoc

**What it is:** Free, open-source frame debugger for Vulkan, D3D11, D3D12, OpenGL, and OpenGL ES. Created by Baldur Karlsson. Not a profiler per se — it is a frame capture and inspection tool — but invaluable for understanding what the GPU is actually doing.

**Key capabilities:**
- **Frame capture:** Captures a single frame's worth of API calls, textures, buffers, shaders, and pipeline state
- **Draw call inspection:** Step through every draw call, see input/output textures, shader source, blend state, depth state
- **Mesh viewer:** Inspect vertex data pre- and post-transform
- **Texture viewer:** View any texture at any pipeline stage, with range/channel visualization
- **Shader debugger:** Step through HLSL/GLSL shaders instruction by instruction for a given pixel
- **GPU timing estimation:** Click the clock icon to get relative cost of draw calls (relative times are reliable; absolute values are estimates)
- **Pipeline state:** Full inspection of all graphics pipeline state at any draw call
- **API call trace:** Complete record of every API call with parameters

**Profiling workflow with RenderDoc:**
1. Launch game through RenderDoc or inject via global hook
2. Press F12 (default) to capture a frame
3. Open the capture — see the Event Browser listing all draw calls
4. Click the clock icon ("Calculate Timings") for per-draw-call cost estimates
5. Sort by cost to find most expensive draws
6. Inspect pipeline state and textures of expensive draws
7. Use the Mesh Viewer to check vertex counts and overdraw

**Limitations:**
- Timing data is estimated, not from hardware counters — use vendor tools (Nsight, RGP, PIX) for precise timing
- Single-frame capture only — cannot track trends across frames
- No compute profiling depth (basic support only)
- Does not support Metal or proprietary console APIs

**Source:** [RenderDoc Official Site](https://renderdoc.org/) | [GitHub - baldurk/renderdoc](https://github.com/baldurk/renderdoc) | [Unity GPU Timings with RenderDoc](https://thegamedev.guru/unity-gpu-performance/renderdoc-gpu-timings/)

---

### 1.2 NVIDIA Nsight Graphics & Nsight Systems

NVIDIA provides two complementary tools: **Nsight Systems** for system-wide CPU+GPU timeline profiling, and **Nsight Graphics** for deep GPU frame analysis.

#### Nsight Systems

**What it is:** System-wide performance analysis tool that shows CPU and GPU activity on a unified timeline. Essential for identifying CPU/GPU synchronization issues.

**Key capabilities:**
- Unified CPU + GPU timeline showing exactly when work is submitted and completed
- Thread-level CPU activity with call stacks
- CUDA, Vulkan, D3D, OpenGL API trace
- GPU workload submission and execution correlation
- Memory transfer tracking (CPU <-> GPU)
- Power and thermal monitoring

**When to use:** First-pass profiling to determine whether you are CPU-bound or GPU-bound, and to identify synchronization bottlenecks.

#### Nsight Graphics

**What it is:** Deep GPU frame analysis tool with hardware counter access. Supports D3D11, D3D12, Vulkan, OpenGL, OpenVR.

**Key capabilities:**
- **GPU Trace Profiler:** Captures GPU unit utilization throughout frame execution; detects pipeline bottlenecks by showing which GPU units (SM, ROP, L2 cache, VRAM) are saturated
- **Range Profiler:** Breaks frame into ranges of contiguous actions, shows GPU execution time and hardware statistics for each range
- **Shader Profiler:** Per-shader performance analysis including warp stall reasons, instruction throughput, memory access patterns, and occupancy
- **Frame Debugger:** RenderDoc-style frame capture with NVIDIA-specific enhancements
- **Ray tracing profiling:** BVH analysis, ray statistics, acceleration structure inspection

**Profiling workflow:**
1. Determine CPU vs. GPU bound using Nsight Systems
2. If GPU-bound, capture a frame in Nsight Graphics
3. Use GPU Trace to identify which GPU unit is the bottleneck
4. Use Range Profiler to find which draw calls / dispatches are most expensive
5. Use Shader Profiler on expensive shaders to identify stall reasons
6. Iterate on shader/pipeline changes

**Source:** [NVIDIA Nsight Graphics](https://developer.nvidia.com/nsight-graphics) | [Nsight Systems](https://developer.nvidia.com/nsight-systems) | [GPU Trace Overview](https://docs.nvidia.com/nsight-graphics/UserGuide/gpu-trace-overview.html) | [Nsight Graphics Features](https://developer.nvidia.com/nsight-graphics-features)

---

### 1.3 PIX (Windows / Xbox)

**What it is:** Microsoft's performance tuning and debugging tool for DirectX 12 games on Windows and Xbox. As of GDC 2026, Microsoft announced the largest wave of new PIX features in over a decade.

**Key capabilities:**
- **GPU Captures:** Records all D3D12 API calls with parameter data; supports replay for debugging and analysis
- **Timing Captures:** Shows CPU and GPU work on a unified timeline with threading information
- **System Monitor:** Real-time counter data (FPS, CPU/GPU utilization, memory) while game runs
- **Shader Explorer (new 2026):** Low-level compile-time performance insights alongside HLSL source
- **Hardware Counters:** Vendor-specific GPU counters via AMD and Intel plugins
- **DebugBreak() in HLSL (new 2026):** Shader-level breakpoint debugging
- **DirectX Dump Files (new 2026):** Post-mortem GPU hang analysis

**GPU capture queries available:**
- Execution duration per draw call
- Overdraw visualization
- Pixel history — trace why a pixel has a specific color
- Pipeline statistics (vertices, primitives, fragments processed)
- Resource state tracking

**Limitations:**
- Windows and Xbox only
- DirectX 12 only (no Vulkan, OpenGL)
- Requires Windows Developer Mode enabled

**Source:** [PIX Introduction](https://devblogs.microsoft.com/pix/introduction/) | [GPU Captures](https://devblogs.microsoft.com/pix/gpu-captures/) | [GDC 2026 PIX Announcements](https://blogs.windows.com/windowsdeveloper/2026/03/11/gdc-2026-announcing-new-tools-and-platform-updates-for-windows-pc-game-developers/) | [Using PIX to Optimize PC Builds](https://developer.microsoft.com/en-us/games/articles/2023/12/using-pix-to-optimize-your-pc-builds-and-diagnose-issues/)

---

### 1.4 AMD Radeon GPU Profiler (RGP)

**What it is:** Hardware-level GPU profiler for AMD Radeon GPUs. Provides unprecedented depth into how D3D12, Vulkan, OpenCL, and HIP applications interact with AMD hardware.

**Key capabilities:**
- **Wavefront Occupancy View:** Visualizes how wavefronts are scheduled and executed across GPU compute units; version 2.0 introduced a customizable UI for this view
- **Event Timing:** Per-event GPU execution timing with hardware-accurate measurements
- **Pipeline State:** Shows which pipeline stages (VS, HS, DS, GS, PS, CS) are active and their utilization
- **Barrier Analysis:** Identifies expensive synchronization barriers and suggests optimizations
- **Context Roll Detection:** Finds unnecessary GPU state changes that flush pipelines
- **Cache Utilization:** Shows how graphics and compute workloads use L0, L1, L2 caches
- **Instruction Timing:** Per-instruction cost analysis for shader optimization
- **RGA Interoperability (v2.1+):** Direct link to Radeon GPU Analyzer for static shader analysis

**Profiling workflow:**
1. Open Radeon Developer Panel (RDP)
2. Launch game through RDP or connect to a running game
3. Press Ctrl+Shift+C to capture a profile
4. Open capture in RGP
5. Start with the Overview tab — check if any queues are underutilized
6. Go to Wavefront Occupancy — look for low occupancy or idle periods
7. Identify expensive events and analyze barriers
8. Cross-reference with RGA for shader-level optimization

**Source:** [AMD RGP Official](https://gpuopen.com/rgp/) | [RGP 2.0 Wavefront Occupancy](https://gpuopen.com/learn/rgp-2-0-customizable-wavefront-occupancy-view-dark-mode/) | [RGP 2.1 RGA Interop](https://gpuopen.com/learn/rgp-2-1-rga-interoperability/) | [GDC Vault: Surfing the Wavefronts with RGP](https://gdcvault.com/play/1026438/Advanced-Graphics-Techniques-Tutorial-Surfing)

---

## 2. CPU Profiling Tools

### 2.1 Tracy Profiler

**What it is:** Real-time, nanosecond-resolution frame profiler. Hybrid instrumentation + sampling. Written in C++ with support for C, C++, Lua, Python, and Fortran. Free and open source.

**Key capabilities:**
- **Frame-aware profiling:** Frame markers split data per-frame; Frame Navigator jumps to frames above a target (e.g., 16.67ms for 60fps)
- **Zone instrumentation:** Manual `ZoneScoped` macros in C++ for function-level timing; ~5ns overhead per zone
- **Sampling profiler:** Captures call stacks at high frequency without code changes (on supported platforms)
- **Memory profiling:** Tracks allocations/frees with full call stacks and shows live memory timeline
- **Lock contention:** Visualizes mutex contention and wait times per thread
- **GPU zones:** Tracks GPU work alongside CPU work on a unified timeline (Vulkan, D3D11, D3D12, OpenGL)
- **Network streaming:** Streams profiling data over the network in real-time to a separate viewer application
- **Statistics view:** Per-zone min/max/mean/median time, call counts, histograms
- **Source code view:** Inline assembly alongside source code with per-instruction timing

**Integration pattern:**
```cpp
#include "Tracy.hpp"

void GameLoop() {
    ZoneScoped;              // Profiles this entire function
    FrameMark;               // Marks the end of a frame

    {
        ZoneScopedN("Physics");
        UpdatePhysics();
    }
    {
        ZoneScopedN("Render");
        RenderFrame();
    }
}
```

**Strengths over alternatives:**
- Real-time streaming (no post-capture wait)
- Nanosecond resolution
- Both instrumentation and sampling in one tool
- GPU + CPU in one timeline
- 200+ page manual (Tracy.pdf) included

**Source:** [GitHub - wolfpld/tracy](https://github.com/wolfpld/tracy) | [Tracy in Flax Engine](https://docs.flaxengine.com/manual/editor/profiling/tracy.html) | [Tracy in The Dark Mod](https://wiki.thedarkmod.com/index.php?title=Tracy:_timeline_profiler)

---

### 2.2 Superluminal

**What it is:** Industry-standard CPU profiler for C/C++ and Rust on Windows, Xbox One, Xbox Series X, PS4, and PS5. Commercial tool widely used in AAA game development.

**Key capabilities:**
- **Hybrid sampling + instrumentation:** Sampling runs at 8-40 kHz out of the box; instrumentation events can be added incrementally — no forced tradeoff
- **Visual timeline:** Only sampling profiler that shows data in a per-thread visual timeline (not just aggregated call trees)
- **Zero-setup start:** Begin profiling without any code changes — sampling starts from application launch, including DLL loading and static init
- **Incremental instrumentation:** Add Performance API markers to hot functions as you discover them; they blend seamlessly with sampling data
- **Deep call stacks:** Full call stack capture with source/line information
- **Wait analysis:** Shows exactly why threads are waiting (I/O, locks, sleep, etc.)
- **Context switch tracking:** Visualizes when threads are preempted and by what
- **Application startup profiling:** Captures from process creation, including CRT init

**When to choose Superluminal over Tracy:**
- When you need zero-setup profiling (no code changes required)
- When you want visual timeline + sampling combined
- When profiling console games (PS4/PS5/Xbox support)
- When profiling startup or DLL loading performance

**Source:** [Superluminal Official](https://superluminal.eu/) | [Superluminal Features](https://superluminal.eu/features/) | [Unity + Superluminal Tutorial](https://learn.unity.com/tutorial/profile-cpu-performance-with-superluminal) | [Sampling vs Instrumentation in Unity](https://gamedev.center/sampling-vs-instrumentation-profilers-in-unity-when-to-use-each-for-better-performance/)

---

### 2.3 Linux perf

**What it is:** Built into the Linux kernel. Uses hardware performance counters (PMCs) and kernel tracepoints for low-overhead profiling. Essential for Linux game development and server profiling.

**Key capabilities:**
- **Hardware counter sampling:** Instructions, cycles, cache misses, branch mispredictions, TLB misses
- **Call stack sampling:** `perf record -g` captures call stacks at configurable frequency
- **Flame graphs:** `perf script | stackcollapse-perf.pl | flamegraph.pl > perf.svg` — visualizes hot code paths with width proportional to CPU time
- **stat mode:** `perf stat ./game` — quick summary of IPC, cache hit rates, branch prediction accuracy
- **Cache analysis:** L1/L2/L3 cache hit/miss rates; high miss rates (>5-10%) indicate data layout issues
- **Branch prediction:** Misprediction rates above 2-5% suggest branchy code that could benefit from branchless patterns or data-oriented design

**Useful commands for game profiling:**
```bash
# Quick performance overview
perf stat -d ./game_binary

# Record profile for 30 seconds
perf record -g -F 997 -p $(pidof game_binary) -- sleep 30

# Cache miss analysis
perf stat -e L1-dcache-loads,L1-dcache-load-misses,LLC-loads,LLC-load-misses ./game_binary

# Branch prediction analysis
perf stat -e branches,branch-misses ./game_binary

# Generate flame graph
perf script | stackcollapse-perf.pl | flamegraph.pl > profile.svg
```

**Optimization targets from perf data:**
- **IPC < 1.0:** Memory-bound workload; investigate cache misses and memory access patterns
- **L1 miss rate > 5%:** Data layout problems; consider struct-of-arrays, cache-line alignment
- **Branch misprediction > 3%:** Consider branchless code, lookup tables, or sorting data to improve prediction
- **Context switches per second > 1000:** Thread contention or excessive syscalls

**Source:** [Brendan Gregg — Linux perf Examples](https://www.brendangregg.com/perf.html) | [CPU Flame Graphs](https://www.brendangregg.com/FlameGraphs/cpuflamegraphs.html) | [perf Wiki](https://perfwiki.github.io/main/) | [perf for C++ Applications Guide](https://gist.github.com/MangaD/bc385943fe0375b81c72d1c8da937ed9)

---

### 2.4 Other CPU Profilers

| Tool | Platform | Type | Notes |
|------|----------|------|-------|
| **VTune** | Windows/Linux | Sampling + PMC | Intel's profiler; deep microarchitecture analysis (pipeline slots, memory hierarchy) |
| **Instruments** | macOS/iOS | Sampling | Xcode's Time Profiler; required for Apple platforms |
| **Very Sleepy** | Windows | Sampling | Free, lightweight, easy to use for quick investigations |
| **Optick** | Windows | Instrumentation | Game-focused; GPU + CPU timeline; open-source |
| **Orbit** | Windows/Linux | Sampling + Instrumentation | Google's profiler; dynamic instrumentation without recompilation |
| **Microprofile** | Cross-platform | Instrumentation | Embeddable web-based UI; used in game engines (e.g., The Forge) |

---

## 3. Memory Profiling

### 3.1 Heap Analysis Tools

#### Valgrind Massif (Linux)

**What it is:** Heap profiler that snapshots all heap allocations over time, showing which code paths consume the most memory.

**Usage:**
```bash
valgrind --tool=massif ./game_binary
ms_print massif.out.<pid>
```

**Output:** Shows a timeline of heap usage with per-allocation-site breakdown. Each "band" in the output represents a single allocation site, showing how it grows and shrinks over time.

**Limitations:**
- 10-30x slowdown — not suitable for real-time profiling
- Single-threaded serialization — multithreaded games will behave differently
- Linux only

#### Heaptrack (Linux)

**What it is:** KDE's heap memory profiler. Traces all allocations with full stack traces. Significantly lower overhead than Valgrind.

**Key advantages over Massif:**
- Multithreaded applications are not serialized
- Lower time and memory overhead
- Deferred analysis — raw data is recorded, aggregation happens at analysis time, allowing richer post-hoc queries
- GUI analyzer (`heaptrack_gui`) with flame graphs, allocation histograms, and leak detection

**Usage:**
```bash
heaptrack ./game_binary
heaptrack_gui heaptrack.game_binary.<pid>.zst
```

**Source:** [GitHub - KDE/heaptrack](https://github.com/KDE/heaptrack) | [Finding Memory Leaks with Heaptrack](https://karthikkaranth.me/blog/finding-memory-leaks-in-cpp-with-heaptrack/)

#### Visual Studio Memory Diagnostic Tools (Windows)

- **Memory Usage tool:** Integrated in VS debugger; take heap snapshots, compare them, find growth
- **.NET Object Allocation tool:** Tracks managed allocations
- **CRT debug heap:** `_CrtSetDbgFlag(_CRTDBG_ALLOC_MEM_DF | _CRTDBG_LEAK_CHECK_DF)` — reports leaks on program exit

#### Platform-Specific

| Tool | Platform | Use Case |
|------|----------|----------|
| **Instruments — Allocations** | macOS/iOS | Track every malloc/free with full call stacks |
| **AddressSanitizer (ASan)** | Cross-platform | Detects buffer overflows, use-after-free, leaks; compile-time flag |
| **Dr. Memory** | Windows/Linux | Valgrind alternative with lower overhead |
| **MTuner** | Windows | Game-focused memory profiler with timeline and tagging |
| **RAD Memory Profiler** | Multi-platform | Commercial; used in AAA for budget tracking per system |

---

### 3.2 Leak Detection

**Systematic approach to finding memory leaks in games:**

1. **Baseline measurement:** Record total heap usage after initial load
2. **Stress cycle:** Transition between game states (menu -> gameplay -> pause -> gameplay -> menu) 10+ times
3. **Growth comparison:** If heap usage grows monotonically across identical state transitions, there is a leak
4. **Snapshot diff:** Take heap snapshots at equivalent program states; diff to find allocations that exist in the later snapshot but not the earlier one
5. **Stack trace analysis:** Group leaked allocations by call stack to find the allocation site

**AddressSanitizer (ASan) leak detection:**
```bash
# Compile with ASan
g++ -fsanitize=address -g game.cpp -o game
# Run — leaks reported at exit
ASAN_OPTIONS=detect_leaks=1 ./game
```

**Common game memory leak patterns:**
- **Loaded-but-never-unloaded assets:** Textures, meshes, sounds loaded during level but not freed on level exit
- **Event listener accumulation:** Subscribing to events without unsubscribing on object destruction
- **Container growth without bounds:** Caches, pools, history buffers that grow but never shrink
- **Circular references:** In reference-counted systems (e.g., `shared_ptr` cycles)
- **GPU resource leaks:** Creating GPU buffers/textures without corresponding `Release()` / `destroy()` calls — these don't show up in CPU heap profilers

---

### 3.3 VRAM / GPU Memory Profiling

**Why it matters:** Exceeding VRAM budget causes the driver to page GPU resources to system RAM, causing massive frame time spikes (100ms+).

**Profiling tools:**
- **Nsight Graphics:** Shows per-resource GPU memory usage
- **PIX:** Resource memory tracking for D3D12
- **RenderDoc:** Texture viewer shows individual resource sizes
- **AMD Memory Visualizer:** Dedicated tool for AMD GPUs showing allocations, virtual address space
- **Windows Performance Analyzer (WPA):** `GPUView` plugin shows video memory commitment over time
- **Engine-specific:** `stat streaming` (Unreal), Memory Profiler (Unity), Godot's Video RAM tab

**VRAM budget rules of thumb:**
- Keep texture memory below 75% of available VRAM to prevent stuttering during peak scenes
- Render targets (shadow maps, G-buffers, post-process buffers) can consume 30-50% of VRAM at high resolutions
- Monitor fragmentation — many small allocations can waste VRAM even when total usage looks fine

**Optimization strategies:**
- **Texture compression:** BCn/DXT (desktop), ASTC (mobile + modern desktop), ETC2 (OpenGL ES) — 4:1 to 8:1 compression with minimal quality loss
- **Mip streaming:** Load only the mip levels needed based on screen-space coverage; evict unused mips
- **Virtual textures / sparse resources:** Map only populated tiles into VRAM; unmapped tiles cost nothing
- **Resolution scaling:** Dynamic render target resolution reduces VRAM pressure alongside GPU load
- **Texture atlasing:** Reduces per-texture overhead and improves batching

**Source:** [AMD — Video Memory Profiling with WPA](https://gpuopen.com/learn/video-memory-profiling-wpa/) | [VRAM Bandwidth Optimization](https://www.proceduralpixels.com/blog/vram-bandwidth-and-its-big-role-in-optimization) | [Texture Baking — Trading VRAM for GPU Performance](https://www.proceduralpixels.com/blog/texture-baking---trading-vram-for-gpu-performance)

---

## 4. Godot Built-in Profiler

### 4.1 Editor Profiler

**Access:** Debugger panel -> Profiler tab (visible while running the game from the editor).

**Features:**
- **Function-level timing:** Shows time spent in each GDScript/C# function per frame
- **Inclusive vs. Self time:** Distinguishes between time in a function including callees (inclusive) vs. only the function itself (self)
- **Frame-by-frame navigation:** Scrub through captured frames to find spikes
- **Sorting:** Sort by self time to find the most expensive individual functions
- **CSV export:** Export captured data for offline analysis or trend tracking

**Usage workflow:**
1. Run the game from the editor
2. Click "Start" in the Profiler tab
3. Play through the problematic section
4. Look for spikes in the frame time graph
5. Click on a spike frame — see the function breakdown
6. Sort by "Self" time — the top entries are your hotspots
7. Export CSV for before/after comparison

**Important note:** Profiling adds overhead. The profiler itself consumes resources, so absolute numbers are inflated. Use relative comparisons (which function takes the most time) rather than absolute milliseconds.

---

### 4.2 Monitor Tab

**Sub-tabs and what they show:**
- **Script:** GDScript execution time breakdown
- **Rendering:** Draw calls, vertices, material changes, shader compilations
- **Audio:** Active audio streams, buffer usage
- **Physics:** Physics step time, active bodies, collision pairs

**Video RAM tab:** Shows memory used by textures, materials, shaders, and meshes — essential for mobile and lower-spec targets.

---

### 4.3 External Profiler Integration (Tracy, perf)

#### Tracy in Godot 4

**Status (as of 4.6 dev):** Native Tracy integration merged. GDScript function profiling with Tracy is available via PR #113279.

**Building Godot with Tracy:**
```bash
scons tracy_enable=true target=editor
```

**What you get:**
- All engine C++ zones appear in Tracy (rendering, physics, audio, scene tree traversal)
- GDScript function calls appear as Tracy zones (using efficient `constexpr SourceLocationData` — only one allocation per unique function, not per call)
- Frame markers are automatic
- GPU zones for Vulkan/OpenGL rendering

**When to use Tracy over the built-in profiler:**
- When you need nanosecond resolution (built-in profiler has microsecond granularity)
- When profiling engine internals (C++ level)
- When you need memory allocation tracking
- When the built-in profiler's overhead distorts results
- When you need lock contention analysis

#### Linux perf with Godot

Build Godot with debug symbols (`target=editor` or `debug_symbols=yes`), then:
```bash
perf record -g -F 997 -p $(pidof godot) -- sleep 30
perf report
```

This shows engine-level hotspots including the rendering backend, physics solver, and GDScript VM interpreter.

**Source:** [Godot Profiler Docs](https://docs.godotengine.org/en/stable/tutorials/scripting/debug/the_profiler.html) | [Godot C++ Profilers](https://docs.godotengine.org/en/4.4/contributing/development/debugging/using_cpp_profilers.html) | [Tracy in Godot Docs](https://docs.godotengine.org/en/latest/engine_details/development/profiling/tracy.html) | [GDScript Tracy PR #113279](https://github.com/godotengine/godot/pull/113279)

---

### 4.4 GDScript Optimization

**Common GDScript performance pitfalls identified through profiling:**

- **Node count:** Every node has a per-frame cost (`_process`, `_physics_process` propagation). Hundreds of nodes with `_process` enabled is a common source of frame time bloat. Disable `_process` on nodes that don't need per-frame updates.
- **Signal overhead:** High-frequency signals (every frame) between many objects add up. Consider direct function calls for performance-critical paths.
- **Dictionary/Array operations:** GDScript containers are not cache-friendly. For large collections, consider typed arrays or move to C++ via GDExtension.
- **Property access:** `$NodePath` lookups are cached after first access, but `get_node()` in a loop is expensive. Cache node references in `_ready()`.
- **GDScript vs. C#/C++:** GDScript is ~10-100x slower than C++ for compute-heavy operations. Profile first — if a GDScript function is the bottleneck, rewrite that specific function in C++ via GDExtension.

**Source:** [Godot Performance Docs](https://docs.godotengine.org/en/stable/tutorials/performance/index.html) | [Godot General Optimization Tips](https://docs.godotengine.org/en/stable/tutorials/performance/general_optimization.html) | [GDQuest — Making the Most of Godot's Speed](https://www.gdquest.com/tutorial/godot/gdscript/optimization-engine/)

---

## 5. Frame Time Analysis

### 5.1 Frame Time vs. FPS

**BLUF:** FPS is misleading. Frame time (milliseconds per frame) is the correct metric.

**Why FPS lies:**
- FPS is a rate (frames/second); frame time is a duration (ms/frame)
- Going from 60 to 30 FPS doubles frame time (16.67ms -> 33.33ms = +16.67ms)
- Going from 300 to 150 FPS also halves the rate but adds only 3.33ms (3.33ms -> 6.67ms)
- FPS averages hide stutters: 59 frames at 1ms + 1 frame at 941ms = 60 FPS average but unplayable

**Frame time targets:**
| Target FPS | Frame Budget | Typical Platform |
|-----------|-------------|-----------------|
| 30 | 33.33ms | Mobile, last-gen console |
| 60 | 16.67ms | Current-gen console, PC |
| 90 | 11.11ms | VR minimum |
| 120 | 8.33ms | High-refresh PC, PS5 performance mode |
| 144 | 6.94ms | PC competitive gaming |

---

### 5.2 Percentile Analysis (99th, 1% Low, 0.1% Low)

**What percentiles tell you that averages don't:**

- **Average frame time:** Useful for overall budget, but hides outliers
- **99th percentile (P99):** The frame time that 99% of frames are faster than. Captures occasional stutters
- **1% low FPS:** The FPS you'd see if only the worst 1% of frames were counted. Directly represents stutter severity
- **0.1% low FPS:** Even more extreme outliers — shader compilation hitches, GC pauses, asset loading stalls

**How to interpret:**
- **P99 within 2x of median:** Smooth experience; minor outliers only
- **P99 > 3x median:** Noticeable stuttering; investigate frame time spikes
- **P99 > 5x median:** Severe hitching; likely caused by asset streaming, GC, or shader compilation
- **Deviation of 4ms+ from average:** Perceptible as a hitch by most players

**Statistical best practice:**
When doing stutter analysis with large datasets (10,000+ frames), reduce percentile steps around the 98th-100th percentile from 1.0 to 0.1 to capture the tail distribution shape.

---

### 5.3 Frame Pacing and Stuttering

**Frame pacing** is the consistency of frame delivery intervals, independent of average FPS.

**Perfect pacing at 60 FPS:** Every frame delivered at exactly 16.67ms intervals.
**Poor pacing at 60 FPS:** Alternating 8ms and 25ms frames — average is 16.5ms (60.6 FPS) but feels stuttery.

**Common causes of poor frame pacing:**
- **V-Sync mismatch:** Frame takes 17ms (just over 16.67ms budget), so it waits until the next V-Sync interval, delivering at 33.33ms instead
- **GPU driver frame queuing:** Pre-rendered frames add latency variance
- **CPU/GPU synchronization:** CPU finishes frames at uneven intervals
- **Background OS activity:** GC, disk I/O, Windows Defender scans
- **Shader compilation stalls:** First use of a shader variant causes a hitch (pipeline state object compilation)
- **Asset streaming spikes:** Loading textures or meshes from disk mid-frame

**Mitigation strategies:**
- Frame time budgeting with headroom (target 14ms for a 16.67ms budget)
- Async shader compilation / pipeline state object caching
- Streaming asset preloading based on player movement prediction
- Triple buffering to smooth V-Sync interaction
- Adaptive V-Sync / FreeSync / G-Sync for variable refresh rate

---

### 5.4 Frame Time Measurement Tools

| Tool | Platform | Features |
|------|----------|----------|
| **CapFrameX** | Windows | Microsecond-precision frame capture, percentile graphs, CSV export, hardware monitoring |
| **NVIDIA FrameView** | Windows (NVIDIA) | Frame time overlay, power measurement, stutter metrics |
| **MSI Afterburner + RTSS** | Windows | Real-time overlay, frame time graph, logging to CSV |
| **MangoHud** | Linux | Vulkan/OpenGL overlay, frame time graph, percentile display |
| **OCAT** | Windows | Frame time capture with CSV output; supports D3D11/12, Vulkan |
| **Engine-specific** | Any | Unity Frame Debugger, Unreal `stat unit`, Godot Profiler |

**Source:** [CapFrameX — Performance Metrics Explained](https://www.capframex.com/blog/post/Explanation%20of%20different%20performance%20metrics) | [What is Frame Pacing](https://www.techtimes.com/articles/313731/20260103/what-frame-pacing-why-it-matters-smooth-gameplay-fps-explained.htm) | [What is Frame Time — Digital Trends](https://www.digitaltrends.com/computing/what-is-frame-time/) | [Percentile Frame Times — Oreate AI](https://www.oreateai.com/blog/beyond-the-average-unpacking-frame-times-with-percentiles/9ecc9580d6397d97f5625120c7d5ad69)

---

## 6. Bottleneck Diagnosis Flowcharts

### 6.1 CPU-Bound vs. GPU-Bound

**The fundamental question:** Is the GPU waiting for the CPU, or is the CPU waiting for the GPU?

```
START: Game is too slow
│
├─ Check GPU utilization (Task Manager, vendor overlay, Nsight Systems)
│  │
│  ├─ GPU < 75%, CPU near 100%  ──►  CPU-BOUND
│  │   │
│  │   ├─ Is it draw call overhead?
│  │   │   ├─ Yes → Reduce draw calls (batching, instancing, culling)
│  │   │   └─ No  → Profile CPU (Tracy, Superluminal, perf)
│  │   │           ├─ Game logic (AI, physics, pathfinding)
│  │   │           ├─ Scene graph traversal
│  │   │           ├─ Asset loading / I/O
│  │   │           └─ Synchronization (locks, fences)
│  │   │
│  │
│  ├─ GPU 95-100%, CPU < 60%  ──►  GPU-BOUND
│  │   │
│  │   ├─ Which GPU stage?
│  │   │   ├─ Vertex processing → Too many vertices, complex vertex shaders
│  │   │   ├─ Rasterization → Too many small triangles
│  │   │   ├─ Fragment/Pixel → Overdraw, complex fragment shaders, high resolution
│  │   │   ├─ Compute → Complex compute shaders, insufficient parallelism
│  │   │   ├─ Memory bandwidth → Large textures, uncompressed formats, no mipmaps
│  │   │   └─ ROP / blending → Many transparent layers, complex blending
│  │   │
│  │
│  └─ Both moderate (40-70%)  ──►  BALANCED or SYNCHRONIZATION ISSUE
│      │
│      ├─ Check for CPU-GPU sync stalls (Nsight Systems timeline)
│      ├─ Check for present/V-Sync waits inflating idle time
│      └─ Disable V-Sync and re-measure to get true utilization
```

---

### 6.2 Systematic Diagnosis Process

**Step 1: Establish baseline**
- Measure average frame time, P99, 1% low, 0.1% low
- Record GPU utilization, CPU utilization per core
- Note VRAM usage, system RAM usage

**Step 2: Eliminate variables**
- Disable V-Sync (removes sync waits that mask true bottleneck)
- Lower resolution to 25% → if FPS jumps dramatically, GPU fragment-bound
- Simplify shaders → if FPS jumps, shader-bound
- Reduce object count → if FPS jumps, draw-call or vertex-bound
- Disable physics → if FPS jumps, physics-bound
- Disable audio → if FPS jumps, audio-bound (rare)
- Disable networking → if FPS jumps, network-bound (multiplayer only)

**Step 3: Profile the bottleneck**
- CPU-bound: Tracy, Superluminal, or perf → find the hot function
- GPU-bound: Nsight Graphics, RGP, or PIX → find the hot draw call or shader
- Memory-bound: Heaptrack, ASan, or VRAM tools → find the leak or excess

**Step 4: Optimize and verify**
- Make one change at a time
- Re-measure with the same workload
- Compare P99 (not just average) — optimization that improves average but worsens P99 is a net negative

---

### 6.3 GPU Sub-Bottlenecks

**Vertex-bound indicators:**
- High vertex count (>1M vertices/frame for mid-range GPUs)
- Complex vertex shaders (skeletal animation, tessellation)
- Low primitive throughput in GPU counters

**Fragment/pixel-bound indicators:**
- Frame time scales linearly with resolution
- High overdraw (transparent objects, no depth prepass)
- Complex fragment shaders (PBR with many texture samples, SSR, volumetrics)

**Memory bandwidth-bound indicators:**
- High L2 cache miss rate in GPU counters
- Large uncompressed textures
- Full-screen post-processing passes reading full-res buffers
- Shadow maps without cascaded/virtual shadow maps

**ROP-bound indicators:**
- Many blended/transparent layers
- High MSAA sample count
- Frame time scales with number of render targets

**Source:** [Intel — Locate and Resolve CPU-GPU Bottlenecks](https://www.intel.com/content/www/us/en/developer/articles/technical/locate-and-resolve-cpu-gpu-bottlenecks.html) | [Intel — Unreal Engine Profiling Fundamentals](https://www.intel.com/content/www/us/en/developer/articles/technical/unreal-engine-optimization-profiling-fundamentals.html) | [Draw Call Bound — TheGamedev.Guru](https://thegamedev.guru/unity-cpu-performance/draw-call-bound/)

---

## 7. Draw Call Optimization

### 7.1 What Draw Calls Cost

A draw call is a command the CPU sends to the GPU to render geometry. The cost is primarily on the **CPU side** — preparing and submitting each draw call involves:
- Validating pipeline state
- Binding shaders, textures, constant buffers
- Setting render state (blend, depth, stencil)
- Issuing the actual draw command to the graphics API

**Approximate budgets:**
- **D3D11/OpenGL:** ~2,000-5,000 draw calls per frame (16ms budget)
- **D3D12/Vulkan:** ~10,000-50,000+ draw calls per frame (lower per-call overhead due to explicit API design)
- **Mobile:** ~100-500 draw calls per frame (varies widely by device)

---

### 7.2 Batching Strategies

**Static batching:** Pre-combine meshes that share the same material and never move. One draw call for many objects. Cost: increased memory (combined mesh stored separately).

**Dynamic batching:** Engine combines small meshes (<300 vertices typically) at runtime into a single draw call. CPU cost to combine may exceed the draw call savings — profile to verify.

**SRP Batcher (Unity):** Doesn't combine meshes but reduces state changes between draw calls by caching shader variants and material properties. Effective for complex scenes with many materials.

**Texture atlasing:** Combine many small textures into one large atlas. Objects using different sub-textures can now share a material and be batched.

---

### 7.3 Instancing

**GPU instancing:** Render many copies of the same mesh with a single draw call. Each instance can have unique transform, color, or custom per-instance data. Ideal for foliage, crowds, particles, debris.

**Instancing requirements:**
- Same mesh
- Same material (but per-instance properties allowed via instance buffers)
- Supported by all modern APIs

**Performance characteristics:**
- Dramatically reduces draw call count (1000 trees = 1 draw call instead of 1000)
- GPU-efficient for large instance counts
- Less effective for < 10 instances (overhead of instance buffer setup)

---

### 7.4 Indirect Drawing

**What it is:** `DrawIndexedInstancedIndirect` / `vkCmdDrawIndexedIndirect` — the draw call arguments (instance count, vertex count, offsets) come from a GPU buffer rather than CPU commands.

**Why it matters:** GPU can fill the argument buffer via compute shader (e.g., GPU-driven culling). CPU never needs to know how many objects survived culling — zero CPU involvement per frame for culling decisions.

**GPU-driven rendering pipeline:**
1. Compute shader performs frustum + occlusion culling on all objects
2. Surviving objects' draw arguments are written to an indirect buffer
3. Single `DrawIndirect` call renders all surviving geometry
4. CPU submits the same commands every frame — all dynamic work is on GPU

This is the state of the art for high-object-count scenes (open worlds, dense cities, vegetation).

---

## 8. Shader Profiling

### 8.1 Occupancy and Warps/Wavefronts

**Terminology:**
- **NVIDIA:** A "warp" is 32 threads executing in lockstep
- **AMD:** A "wavefront" is 64 threads (or 32 in RDNA wave32 mode)
- **Occupancy:** The ratio of active warps/wavefronts to the maximum the hardware can support simultaneously

**Why occupancy matters:**
When a warp/wavefront stalls (waiting for a texture fetch or memory access), the GPU scheduler switches to another active warp. Higher occupancy = more warps available to hide latency = better utilization.

**Low occupancy causes:**
- **High register count:** Each thread uses registers; more registers per thread = fewer concurrent threads
- **High shared memory (LDS/groupshared) usage:** Shared memory is per-workgroup; more usage = fewer concurrent workgroups
- **Large thread group size:** Mismatched to hardware capabilities

**Important nuance:** Low occupancy is not always bad. A shader that runs fast with low occupancy (e.g., because it has no memory latency to hide) may perform better than a "optimized" version with higher occupancy but more instructions. **Always measure, don't assume.**

---

### 8.2 Register Pressure

Every variable in a shader uses a hardware register. Compiler-generated temporaries also consume registers.

**How to reduce register pressure:**
- Minimize live variable ranges (use values close to where they are defined)
- Avoid complex branching that forces the compiler to keep variables alive across branches
- Use `half`/`mediump` precision where acceptable (uses fewer registers on some architectures)
- Break complex shaders into multiple passes if register pressure is extreme
- Check compiler output with RGA (AMD) or Shader Explorer in PIX

**Tools for register analysis:**
- **NVIDIA Nsight Graphics Shader Profiler:** Shows register count, theoretical occupancy, warp stall reasons
- **AMD Radeon GPU Analyzer (RGA):** Static analysis of compiled shader; shows register count, VGPR/SGPR usage, theoretical occupancy
- **PIX Shader Explorer (2026):** Shows compiled shader alongside HLSL with register mapping

---

### 8.3 Shader Profiling Workflow

1. **Identify expensive shaders** via GPU profiler (Nsight Graphics Range Profiler, RGP Event Timing, PIX GPU Capture)
2. **Determine the limiter:**
   - **ALU-bound:** Shader doing too much math; simplify calculations, use lookup textures
   - **Texture-bound:** Too many texture samples per pixel; reduce sample count, use lower-res textures, check mip levels
   - **Memory-bandwidth-bound:** Large reads/writes; compress textures, reduce buffer sizes
   - **Latency-bound:** Low occupancy prevents latency hiding; reduce register pressure or shared memory
3. **Profile the shader** with Nsight Shader Profiler or equivalent — see per-instruction cost and stall reasons
4. **Optimize and re-profile** — measure the specific shader, not just overall frame time

---

### 8.4 ALU vs. Texture vs. Memory Bound

**Testing methodology:**
- **Reduce texture resolution to 1x1:** If shader gets faster, it was texture/memory-bound
- **Replace shader with passthrough:** If frame time drops, the shader ALU was the bottleneck
- **Halve output resolution:** If shader gets ~4x faster, it was fillrate/ROP-bound

**Optimization strategies by limiter:**

| Limiter | Strategies |
|---------|-----------|
| ALU | Use half precision, precompute values, use lookup textures, simplify math |
| Texture | Reduce sample count, use texture arrays, compressed formats, proper mip levels |
| Bandwidth | Compress textures, pack data channels, reduce render target formats (R11G11B10 vs RGBA16F) |
| Latency | Increase occupancy (reduce registers/shared memory), restructure code to interleave math and fetches |

**Source:** [NVIDIA Shader Profiler](https://docs.nvidia.com/nsight-graphics/UserGuide/shader-profiler.html) | [NVIDIA Peak Performance Analysis](https://developer.nvidia.com/blog/the-peak-performance-analysis-method-for-optimizing-any-gpu-workload/) | [NVIDIA Identifying Shader Limiters](https://developer.nvidia.com/blog/identifying-shader-limiters-with-the-shader-profiler-in-nvidia-nsight-graphics/) | [AMD Occupancy Explained](https://gpuopen.com/learn/occupancy-explained/) | [GPU Optimization for GameDev (Gist)](https://gist.github.com/silvesthu/505cf0cbf284bb4b971f6834b8fec93d) | [Intel — Optimize Shaders](https://www.intel.com/content/www/us/en/docs/gpa/user-guide/2024-1/optimize-shaders.html)

---

## 9. Physics Profiling

### 9.1 Broad Phase vs. Narrow Phase

Physics engines use a two-phase collision detection pipeline:

**Broad phase** — Fast, conservative culling using bounding volumes (AABBs). Determines which object *pairs* could potentially collide. Algorithms:
- **Sweep and Prune (SAP):** Sort object bounds along each axis; overlaps on all axes = potential collision. O(n log n) with incremental updates near O(n). Best for mostly-static scenes.
- **Spatial Hashing / Grid:** Divide world into cells; only objects in the same cell can collide. O(n) insert/query. Best for uniform object sizes.
- **BVH (Bounding Volume Hierarchy):** Tree structure; good for dynamic scenes with varying object sizes. Used by PhysX, Bullet, Jolt.
- **Quadtree/Octree:** Recursive spatial subdivision. Good for sparse scenes with varying density.

**Narrow phase** — Exact collision detection between pairs identified by broad phase. Computes contact points and normals. Algorithms:
- **GJK (Gilbert-Johnson-Keerthi):** General convex-convex collision test
- **EPA (Expanding Polytope Algorithm):** Computes penetration depth after GJK confirms collision
- **SAT (Separating Axis Theorem):** Fast for simple convex shapes (boxes, polygons)
- **Mesh-mesh:** Triangle-triangle tests; expensive — avoid if possible

**Profiling insight:** Broad phase typically scales with total object count; narrow phase scales with number of close pairs. A scene with 30,000 objects but only 200 close pairs will spend most physics time in broad phase. A scene with 500 objects but 400 close pairs will spend most time in narrow phase.

---

### 9.2 Physics Step Budget

**Target budget for physics in a 60fps game:** 2-4ms per frame (of 16.67ms total)

**What consumes physics time:**
| Component | Typical Cost | Scaling Factor |
|-----------|-------------|----------------|
| Broad phase | 0.2-1ms | Number of active bodies |
| Narrow phase | 0.5-2ms | Number of close pairs |
| Constraint solver | 0.5-3ms | Number of contacts + joints × solver iterations |
| Island management | 0.1-0.3ms | Number of connected component changes |
| CCD (Continuous) | 0.2-1ms+ | Number of fast-moving objects |

**How to profile:**
- **Engine profiler:** Godot's Physics monitor shows step time breakdown; Unity has Physics.Simulate in the CPU profiler; Unreal has `stat physics`
- **Tracy / Superluminal:** Instrument physics subsystem zones
- **Per-system breakdown:** Most physics engines expose per-stage timing (broad phase, narrow phase, solver, CCD)

---

### 9.3 Optimization Strategies

- **Reduce active body count:** Sleep bodies at rest (most engines do this automatically; verify it is working)
- **Simplify collision shapes:** Use primitives (sphere, capsule, box) instead of convex hulls or trimeshes
- **Layer/mask filtering:** Configure collision layers so objects that never interact don't generate broad-phase pairs
- **Reduce solver iterations:** Default is often 8-10; try 4-6 for non-critical objects (stacking stability may suffer)
- **Fixed timestep with interpolation:** Physics at 30Hz with visual interpolation to 60Hz halves physics cost
- **Spatial partitioning tuning:** Match grid cell size to average object size; too large = too many pairs per cell; too small = too many cells
- **LOD for physics:** Distant objects use simpler shapes or no physics at all
- **Batch raycasts:** Many individual raycasts are slower than batch raycast APIs

---

## 10. Network Profiling

### 10.1 Latency, Jitter, Packet Loss

**Key metrics:**
- **Round-Trip Time (RTT):** Time for a packet to reach the server and return. Target: <100ms for action games, <200ms for strategy games
- **Jitter:** Variance in latency. High jitter (>20ms) causes rubber-banding even if average latency is acceptable
- **Packet loss:** Percentage of packets that never arrive. >1% causes noticeable teleportation/hitching; >5% is unplayable for real-time games
- **Bandwidth:** Total data sent/received per second per client

**Measurement techniques:**
- Periodic ping/pong packets with timestamps
- Sequence numbers to detect loss and reordering
- Sliding window RTT estimator (exponential moving average, similar to TCP's SRTT)
- Server-side logging of per-client metrics

---

### 10.2 Bandwidth Optimization

**Common bandwidth reduction strategies:**

- **Delta compression:** Send only what changed since the last acknowledged snapshot. Reduces bandwidth by 60-90% for typical game state.
- **Quantization:** Reduce precision of values (e.g., position from float32 to fixed16 with 0.1 unit resolution). Trade precision for bandwidth.
- **Priority-based updates:** Update nearby/visible objects more frequently than distant ones. Area of Interest (AoI) management.
- **Bit packing:** Pack multiple values into minimum bits (e.g., health 0-100 needs 7 bits, not 32)
- **Variable-rate ticking:** Send state updates at different rates for different object types (player position at 60Hz, item state at 10Hz)

**Bandwidth budgets:**
| Platform | Typical Budget |
|----------|---------------|
| PC (broadband) | 128-256 Kbps per client |
| Console | 128-256 Kbps per client |
| Mobile | 32-64 Kbps per client |

---

### 10.3 Netcode Profiling Tools

| Tool | Platform | Use Case |
|------|----------|----------|
| **Unity Network Profiler** | Unity | Per-message bandwidth, object sync cost, RPC frequency |
| **Unreal Network Profiler** | Unreal | Replication bandwidth, actor net priority, net saturation |
| **Wireshark** | Any | Raw packet capture and analysis; useful for protocol debugging |
| **Clumsy** | Windows | Network condition simulation (latency, jitter, loss, duplication, reorder) |
| **tc (Traffic Control)** | Linux | Kernel-level network simulation for testing |
| **Custom in-game overlay** | Any | Display RTT, packet loss, bandwidth, buffer status in real-time |

---

### 10.4 Protocol Considerations

**UDP vs. TCP for real-time games:**
- **UDP:** No retransmission of stale data; lower bandwidth (no ACK overhead, 15-30% savings over TCP); supports custom reliability layers for important messages while letting position updates be unreliable
- **TCP:** Reliable delivery causes head-of-line blocking; stale retransmissions waste bandwidth; acceptable for turn-based or slow-paced games
- **Modern approach:** UDP with selective reliability — critical messages (inventory changes, chat) get a custom reliable layer; position updates are unreliable and superseded by newer data

**Key netcode techniques to profile for correctness:**
- **Client-side prediction:** Client immediately applies input locally; must reconcile with server authority. Profile prediction error rate and correction magnitude.
- **Server reconciliation:** When server state disagrees with client prediction, smooth the correction. Large corrections = high latency or prediction bugs.
- **Entity interpolation:** Render other players at a past time to smooth network jitter. Interpolation buffer size affects perceived latency vs. smoothness.
- **Lag compensation:** Server rewinds time to verify hits based on the shooter's view of the world at fire time. Profile rewind depth and hit validation accuracy.

**Source:** [Valve — Latency Compensating Methods](https://developer.valvesoftware.com/wiki/Latency_Compensating_Methods_in_Client/Server_In-game_Protocol_Design_and_Optimization) | [Unity — Lag and Packet Loss](https://docs-multiplayer.unity3d.com/netcode/current/learn/lagandpacketloss/index.html) | [Unity Network Profiler](https://docs.unity3d.com/Packages/com.unity.multiplayer.tools@2.2/manual/profiler.html) | [Multiplayer Networking Resources (GitHub)](https://github.com/0xFA11/MultiplayerNetworkingResources) | [mas-bandwidth — Network Acceleration](https://mas-bandwidth.com/the-case-for-network-acceleration-for-multiplayer-games/)

---

## 11. Mobile-Specific Profiling

### 11.1 Thermal Throttling

**The unique mobile challenge:** Mobile GPUs share a thermal envelope with the CPU, modem, display controller, and memory. Performance that benchmarks well for 30 seconds collapses under sustained load as power management throttles clocks.

**Thermal profiling approach:**
1. Run the game for 30+ minutes continuously (not short benchmarks)
2. Monitor clock frequencies over time — look for step-downs
3. Track frame time trend — increasing frame time over minutes indicates thermal throttling
4. Measure skin temperature — most SoCs throttle when skin reaches 40-42C
5. Compare "cold start" performance vs. "10 minutes in" performance

**Thermal budget management strategies:**
- **Dynamic quality scaling:** Reduce resolution, LOD, or effect quality when thermal pressure increases
- **Frame rate capping:** Running at 30fps instead of uncapped reduces heat generation significantly
- **Workload smoothing:** Avoid burst workloads; spread computation across frames
- **Power-aware asset loading:** Defer heavy loading to moments of low GPU activity
- **CPU-GPU workload balancing:** Move work from whichever processor is hotter to the cooler one

---

### 11.2 Tile-Based Rendering (Mali, Adreno, PowerVR)

All major mobile GPUs use tile-based rendering (TBR) or tile-based deferred rendering (TBDR), fundamentally different from desktop's immediate-mode rendering.

**How TBR works:**
1. **Geometry pass (binning):** Process all geometry, determine which primitives overlap which screen tiles (typically 16x16 or 32x32 pixels)
2. **Fragment pass (per-tile):** For each tile, load it into on-chip tile memory, shade all fragments, resolve, and write back to main memory
3. Only the final tile result is written to main memory — intermediate state stays on-chip

**Profiling implications:**
- **Bandwidth is king:** On-chip tile memory is fast; main memory access is slow and power-hungry. Minimize main memory reads/writes.
- **Don't read from the framebuffer:** Any shader that reads the current framebuffer forces a tile flush and reload — massive cost
- **Clear, don't load:** Always clear render targets at the start of a pass. If you don't clear, the GPU must load the previous contents from main memory.
- **Minimize render passes:** Each pass that reads the previous pass's output requires a full tile flush and reload cycle
- **Overdraw is expensive:** Unlike desktop GPUs where overdraw is "just" extra fragment shader work, on mobile each overdraw consumes precious tile memory bandwidth

**Per-GPU family considerations:**

| GPU Family | Vendor | Key Profiling Considerations |
|-----------|--------|------------------------------|
| **Mali** | Arm | Streamline profiler; watch for high "external reads/writes" (bandwidth); efficient with multi-pass rendering if passes are well-structured |
| **Adreno** | Qualcomm | Snapdragon Profiler / AGI; "Low Resolution Z" pass for early depth test; flex rendering (auto-selects direct vs. binning per draw) |
| **PowerVR** | Imagination | PVRTune; true TBDR with hidden surface removal — no overdraw for opaque geometry; transparent objects still cause overdraw |
| **Apple GPU** | Apple | Xcode GPU Profiler / Metal System Trace; TBDR like PowerVR; Metal explicit load/store actions control tile memory behavior |

---

### 11.3 Mobile Profiling Tools

| Tool | Platform | GPU Support | Key Features |
|------|----------|-------------|-------------|
| **Arm Streamline** | Android | Mali | Hardware counters, bandwidth analysis, geometry culling rate, Performance Advisor auto-report |
| **Snapdragon Profiler** | Android | Adreno | GPU counters, real-time metrics, trace capture, thermal monitoring |
| **Android GPU Inspector (AGI)** | Android | Mali, Adreno, PowerVR | System-level profiling, GPU counters, frame capture |
| **Xcode Instruments** | iOS | Apple GPU | Metal System Trace, GPU counters, shader profiler, memory |
| **Xcode Metal Debugger** | iOS | Apple GPU | Frame capture, shader debugging, resource inspection |
| **PVRTune** | Android/iOS | PowerVR | Real-time GPU metrics, timeline analysis |
| **Samsung Sokatoa** | Android | Varies | Samsung's internal GPU profiler; newly public |
| **RenderDoc (Android)** | Android | Any (Vulkan/GLES) | Frame capture on-device via USB debugging |

**Source:** [Arm Streamline Performance Analyzer](https://developer.arm.com/Tools%20and%20Software/Streamline%20Performance%20Analyzer) | [Android GPU Inspector](https://gpuinspector.dev/) | [Arm Mali GPU Best Practices](https://armkeil.blob.core.windows.net/developer/Arm%20Developer%20Community/PDF/Arm%20Mali%20GPU%20Best%20Practices.pdf) | [Samsung Sokatoa](https://www.webpronews.com/samsung-built-a-secret-gpu-profiler-called-sokatoa-and-it-could-reshape-how-mobile-games-are-optimized/) | [awesome-mobile-graphics](https://github.com/shihchinw/awesome-mobile-graphics) | [Unity + Arm Mobile Profiling](https://blog.unity.com/games/tackling-profiling-for-mobile-games-with-unity-and-arm)

---

### 11.4 Mobile Performance Budgets

**Typical budgets for 30fps on a mid-range 2024 device:**

| Resource | Budget |
|----------|--------|
| Draw calls | < 100-200 per frame |
| Triangles | < 100K-300K per frame |
| Texture memory | < 256MB |
| Texture format | ASTC 4x4 or ETC2 (never uncompressed) |
| Shader instructions | < 128 ALU + 16 texture per fragment shader |
| Render passes | 2-3 maximum (depth prepass + main + post) |
| Overdraw | < 2.5x average |
| Physics bodies | < 200 active |
| Audio sources | < 32 simultaneous |
| Frame time | 33.33ms (with 5ms headroom for thermal margin) |

**Critical rule:** Always test on the **lowest-spec target device** after 15+ minutes of continuous play. Cold-start benchmarks on flagship devices are meaningless for real-world mobile performance.

---

## 12. Automated Performance Regression Testing

### 12.1 CI Pipeline Integration

**Why it matters:** Performance regressions creep in gradually — 0.5ms here, 1ms there — until the game misses its frame time target. Manual testing catches acute regressions but misses gradual drift.

**Pipeline architecture:**
```
Code Push → Build → Deploy to Test Hardware → Run Benchmark Scenes →
  Capture Metrics → Compare to Baseline → Pass/Fail Gate → Report
```

**Key requirements:**
- **Dedicated test hardware:** Performance tests must run on consistent hardware. VMs and shared CI runners have too much variance.
- **Deterministic test scenes:** Camera paths, object counts, and game state must be reproducible. Record and replay input sequences.
- **Baseline management:** Store baseline metrics per platform. Update baselines intentionally (not silently).
- **Statistical significance:** Run each benchmark 3-5 times and use median or trimmed mean. Single-run comparisons are noise.

---

### 12.2 Benchmark Automation

**What to benchmark:**
- **Frame time:** Median, P95, P99, max across a standardized camera path
- **Loading time:** Level load, asset streaming, shader compilation
- **Memory:** Peak heap usage, VRAM peak, allocation rate
- **Draw calls:** Per-frame draw call count in benchmark scene
- **Asset size:** Total build size, per-platform package size

**Benchmark scene design:**
- Cover worst-case scenarios (dense vegetation, many characters, particle effects, maximum UI elements)
- Include state transitions (menu → gameplay → pause → gameplay)
- Run for at least 60 seconds to capture thermal behavior (even on desktop)
- Use fixed camera paths with reproducible timing

**Engine-specific automation:**
- **Unity:** `Unity.PerformanceTesting` package + Test Runner; captures `SampleGroup` metrics
- **Unreal:** `FAutomationTestBase` with custom perf tests; `stat startfile` / `stat stopfile` for frame captures
- **Godot:** Custom `SceneTree` automation via `_process()` counter + CSV export; or headless mode with `--benchmark`
- **Custom engine:** Tracy's CSV export + custom harness

---

### 12.3 Threshold-Based Alerting

**Threshold strategies:**

| Strategy | Description | Pros | Cons |
|----------|-------------|------|------|
| **Absolute threshold** | Fail if median frame time > 16ms | Simple, clear target | Doesn't catch gradual drift within budget |
| **Relative threshold** | Fail if > 10% slower than baseline | Catches regressions | Baseline must be maintained |
| **Statistical threshold** | Fail if outside 2 standard deviations of historical distribution | Adapts to variance | Requires history; slow to detect trends |
| **Ratchet** | Baseline = best ever; fail if any regression | Prevents all regression | Very strict; may block legitimate tradeoffs |

**Recommended approach:** Use relative threshold (10% regression from baseline) as the CI gate, with absolute threshold as a hard stop. Track historical trends for gradual drift detection via dashboard (Grafana, DataDog).

**Alert channels:**
- CI pipeline: Block merge on regression (treat performance as a non-functional requirement)
- Dashboard: Weekly trend reports showing P99 frame time over commits
- Chat/email: Immediate notification on regressions > 20%

---

### 12.4 Tools and Frameworks

| Tool | Type | Use Case |
|------|------|----------|
| **Unity Performance Testing** | Framework | Structured perf tests within Unity Test Runner |
| **Unreal Gauntlet** | Framework | Automated test sessions with perf capture |
| **GameBench** | Service | Cross-platform mobile game benchmarking |
| **PerfDog** | Service | Mobile game performance monitoring (Tencent) |
| **Grafana + InfluxDB** | Dashboard | Store and visualize perf metrics over time |
| **GitHub Actions** | CI | Trigger benchmark runs on PR; comment results |
| **Housekeeper (custom)** | Script | Compare perf results and comment on PRs |
| **CapFrameX** | Capture | Automated frame time capture with CSV export for CI parsing |
| **Locust / K6** | Load test | Server-side load testing for multiplayer backends |

**Minimal viable performance CI:**
1. Store baseline metrics in a JSON file in the repo
2. On each PR, run the benchmark scene on dedicated hardware
3. Compare results to baseline JSON
4. If P99 frame time regresses > 10%, fail the PR check and comment with the delta
5. If the regression is intentional (e.g., new feature that adds cost), update the baseline

**Source:** [Game Testing Frameworks Guide 2025](https://generalistprogrammer.com/tutorials/game-testing-frameworks-complete-automation-guide-2025/) | [Regression Testing for Game Software](https://www.ixiegaming.com/blog/regression-testing-for-a-game-software/) | [Performance Testing in CI/CD](https://www.withcoherence.com/articles/performance-testing-in-cicd-pipelines-best-practices) | [Grafana K6 — Automated Performance Testing](https://grafana.com/docs/k6/latest/testing-guides/automated-performance-testing/)

---

## Appendix A: Tool Selection Matrix

| Scenario | Primary Tool | Secondary Tool |
|----------|-------------|----------------|
| "Is my game CPU or GPU bound?" | Nsight Systems / RGP Overview | Engine profiler (stat unit, Profiler tab) |
| "Which draw call is slowest on GPU?" | Nsight Graphics / RGP / PIX | RenderDoc (for inspection, not timing) |
| "Which C++ function is hottest?" | Tracy / Superluminal | perf (Linux) / VTune (Intel) |
| "Is my shader efficient?" | Nsight Shader Profiler / RGA | PIX Shader Explorer |
| "Am I leaking memory?" | ASan / Heaptrack | Valgrind (if overhead acceptable) |
| "Am I over VRAM budget?" | Nsight / PIX / AMD Memory Visualizer | Engine VRAM tab |
| "Why does my game stutter?" | Frame time capture (CapFrameX) | P99 analysis + Tracy timeline |
| "Is physics too expensive?" | Engine physics monitor | Tracy zones on physics subsystem |
| "Is my netcode efficient?" | Engine network profiler + Wireshark | Custom RTT/loss overlay |
| "Does my mobile game thermal throttle?" | Streamline / Snapdragon Profiler / AGI | 30-min sustained test with clock monitoring |
| "Did this commit regress performance?" | CI benchmark pipeline | Historical trend dashboard |

---

## Appendix B: Key URLs and Resources

### Official Tools
- [RenderDoc](https://renderdoc.org/)
- [NVIDIA Nsight Graphics](https://developer.nvidia.com/nsight-graphics)
- [NVIDIA Nsight Systems](https://developer.nvidia.com/nsight-systems)
- [NVIDIA Nsight Compute](https://developer.nvidia.com/nsight-compute)
- [PIX on Windows](https://devblogs.microsoft.com/pix/)
- [AMD Radeon GPU Profiler](https://gpuopen.com/rgp/)
- [AMD Radeon GPU Analyzer](https://gpuopen.com/rga/)
- [Tracy Profiler](https://github.com/wolfpld/tracy)
- [Superluminal](https://superluminal.eu/)
- [Arm Streamline](https://developer.arm.com/Tools%20and%20Software/Streamline%20Performance%20Analyzer)
- [Android GPU Inspector](https://gpuinspector.dev/)

### Engine Documentation
- [Godot Profiler](https://docs.godotengine.org/en/stable/tutorials/scripting/debug/the_profiler.html)
- [Godot Performance Index](https://docs.godotengine.org/en/stable/tutorials/performance/index.html)
- [Godot C++ Profilers](https://docs.godotengine.org/en/4.4/contributing/development/debugging/using_cpp_profilers.html)
- [Godot Tracy Integration](https://docs.godotengine.org/en/latest/engine_details/development/profiling/tracy.html)

### Guides and References
- [GPU Optimization for GameDev (Gist)](https://gist.github.com/silvesthu/505cf0cbf284bb4b971f6834b8fec93d)
- [NVIDIA Peak Performance Analysis Method](https://developer.nvidia.com/blog/the-peak-performance-analysis-method-for-optimizing-any-gpu-workload/)
- [AMD Occupancy Explained](https://gpuopen.com/learn/occupancy-explained/)
- [Intel — Locate CPU-GPU Bottlenecks](https://www.intel.com/content/www/us/en/developer/articles/technical/locate-and-resolve-cpu-gpu-bottlenecks.html)
- [Valve — Latency Compensating Methods](https://developer.valvesoftware.com/wiki/Latency_Compensating_Methods_in_Client/Server_In-game_Protocol_Design_and_Optimization)
- [Arm Mali GPU Best Practices (PDF)](https://armkeil.blob.core.windows.net/developer/Arm%20Developer%20Community/PDF/Arm%20Mali%20GPU%20Best%20Practices.pdf)
- [awesome-mobile-graphics (GitHub)](https://github.com/shihchinw/awesome-mobile-graphics)
- [Multiplayer Networking Resources (GitHub)](https://github.com/0xFA11/MultiplayerNetworkingResources)
- [Brendan Gregg — Linux perf](https://www.brendangregg.com/perf.html)
- [Game Performance Optimization Guide 2025](https://generalistprogrammer.com/tutorials/game-performance-optimization-complete-technical-guide-2025)
