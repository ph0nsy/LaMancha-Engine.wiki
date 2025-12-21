<p align=center> 🛑 The content described in this section has not yet been implemented 🛑 </p>
<p align=center> ⚠️ _The following content it's still under construction._ ⚠️ </p>

The **LaMancha Engine** is designed for performance, modularity, and low memory overhead, particularly targeting low-end devices like the **R36S**. Its architecture is optimized for predictable memory usage, asynchronous operations, and lightweight rendering; summarized with the following key points:

* **Lightweight**: Only includes essential libraries and subsystems.
* **Asynchronous-first**: Heavy operations run off the main thread.
* **Cache-conscious**: SoA layout, thread-local zones, and transient allocators improve CPU efficiency.
* **Modular**: Each subsystem (Renderer, ECS, Lua, Input, Asset Manager) is self-contained and swappable.

## TL;DR

| Subsystem | Thread | Memory Zone | Allocation Strategy | Lifetime | Purpose |
|:---------:|:------:|:-----------:|:-------------------:|:--------:|:-------:|
| **Renderer** | Main | FrameAllocator | Arena | Per-frame | Input, Draw commands, OpenGL buffers |
| **ECS** | Logic | ECSPool | Pool | Persistent | Components, entities |
| **Lua** | Logic | ScriptArena | Arena | Long | Game scripts |
| **Assets** | IO | IOArena | Arena | Variable | Textures, meshes |
| **Logging** | Utility | LogBuffer | Ring | Continuous | Async log writes |
| **Garbage Collector** | Utility | GCHeap | Pool | Continuous | Object cleanup |

## Hardware Context:

The Rockchip RK3326 inside the **R36S** is this engine's target for a 4-thread lightweight <img alt="_C++_" align=center src="https://img.shields.io/badge/C++-%2300599C.svg?logo=c%2B%2B&logoColor=white"/> engine with manual memory control and OpenGL compatible rendering since it features:

* **CPU:** Quad-core ARM Cortex-A35 (ARMv8-A) ~1.3 GHz 
	* Low-power but efficient cores, in-order pipeline → Great for parallel lightweight threads (1 per core). Avoids heavy SIMD or CPU-side batching.

* **L1 Cache:** 32 KB I + 32 KB D per core 
	* Separate instruction and data cache → Reduces instruction stalls. Code and hot data (ECS components) should be cache-friendly.

* **L2 Cache:** 256 KB shared cluster 
	* Common cache for all 4 cores → Moderate size. Thread-local memory zones minimize L2 contention.

* **GPU:** Mali-G31 (OpenGL ES 3.2, Vulkan 1.0) 
	* Tile-based deferred renderer → Low driver overhead, low power. Use GLES for rendering; batching and early-Z culling are key.

* **RAM:** 1 GB (typically LPDDR3) 
	* Limited but sufficient (~2.1 GB/s bandwidth) → Encourages arena allocators and asset streaming instead of keeping everything loaded.

* **Storage:** MicroSD (64 GB) 
	* Slow random access (often 40–80 MB/s read) → Asynchronous asset IO thread is essential to avoid stalls.

* **No Active Cooling:** Thermal limit is ~2.5 W 
	* Throttling risk if CPU stays >80% → Offload heavy logic or rendering to async threads; maintain ~70% CPU load.

> This engine's been developed with the **R36S** and similar low-end systems in mind; this means that, while allowing cross-platform builds is an important goal of the engine, the main focus is this system.

## Engine Dependencies
This section provides a detailed reference for all external libraries used in _LaMancha Engine_. It includes rationale, memory/footprint considerations, and optional alternatives for contributors.
<!--
| Library | Purpose | Rationale / Notes |
|:-------:|:-------:|:-----------------:|
| **chrono** _(C++ standard)_ | High-resolution timers for frame timing, delta time, and profiling | Standard, no external dependency, lightweight and precise |
| **glad** | OpenGL/GLES function loader | Enables cross-platform rendering without heavy wrappers; header-only; runtime resolves API function pointers |
| **glfw** | Window, input, and OpenGL context management | Lightweight, portable, provides joystick, keyboard, and mouse input; simpler than SDL for this use-case |
| **glm** | Math library (vectors, matrices, quaternions) | Header-only, GLSL-style API, no runtime allocations, ideal for transforms and camera math |
| **inih** | INI parser for configuration | Dependency-free, small, fast, and human-readable; supports project.ini and `input.ini` |
| **lua** (5.4) | Embedded scripting VM | Optional scripting; allows dynamic game logic without recompiling; integrates with ECS and cinematic systems |
| **miniz** | Compression/decompression | Single-header zlib-compatible library; used for asset streaming and packaged resources |
| **spdlog** | High-performance async logging | Thread-safe, minimal overhead, supports .log and .txt; integral to background profiling and GC diagnostics |
| **stb** | Image/audio loaders (stb_image, stb_vorbis, etc.) | Lightweight single-header utilities; avoids large engine dependencies for basic asset formats |
| **thread-pool** | Dispatch background tasks | Lightweight C++ thread pool; used for asynchronous asset loading, GC sweeps, profiling tasks |
| **tinyfiledialogs** | Native file dialogs & message boxes | Provides cross-platform UI for tools (ProjectConfigurator, AssetPacker) without requiring full GUI frameworks like ImGui |

### Key Design Considerations:

* **Lightweight & minimal heap usage** – Most libraries are header-only or manage memory predictably.
* **Cross-platform** – Ensures uniform APIs across Linux, Windows, and embedded targets (e.g., R36S).
* **Tooling support without bloat** – Avoids GUI libraries like ImGui for development tools to keep engine runtime footprint minimal.
* **Performance-conscious** – Threaded asset loading, logging, and ECS systems minimize frame stalls.

> **Examples for Alternatives**: _tinyfiledialogs_ could be swapped with _ImGui_ file dialogs, but _ImGui_ would introduce additional rendering, input handling, and runtime overhead. Tinyfiledialogs is intentionally lightweight to support development tools without affecting the main engine.
-->
## Thread Model

| **Subsystem** | **Core Affinity** | **Responsibilities** | **Zone** | 
|:--------------|:-----------------:|:--------------------:|:---------| 
| **Main Thread** | Core 0 | Poll input, update timing, execute render pipeline (OpenGL context owner) | `FrameAllocator`, `RenderArena` - Transient GPU data (framebuffers, matrices, draw lists); freed every frame | 
| **Logic Thread** | Core 1 | Runs [ECS](## "Entity-Component System") systems, AI, game logic, Lua polling, project manager | `ECSPools`, `ScriptArena` - Game logic, components, Lua variables (stable, long-lived memory) | 
| **Asset Thread** | Core 2 | Handles asset loading, decompression, background resource prep | `IOArena` - Streaming assets (often temporary or bulk freed after load) | 
| **Utility Thread** | Core 3 | Async log writes, [GC](## "Garbage Collector") sweeps, performance profiling | `LogBuffers`, `GCHeap` - Buffers for log messages, small allocations for background [GC](## "Garbage Collector") and profiling data |

Each _Zone_ is a thread-local memory region managed by custom allocators (Arena, Pool, or Frame). This avoids cross-thread heap contention, improves cache locality, and allows O(1) cleanup.

### Why This Matters

On the R36S (with its small cache and limited RAM), cache contention and heap locks can become major bottlenecks. Giving each thread its own zone means: 
* No cross-thread malloc/free contention 
* Predictable memory footprint 
* Easier debugging (logs know which zone failed) 
* Fast cleanup (zone reset vs. individual frees)

| Hardware Constraint | Design Response |
|:-------------------:|:---------------:|
| 1 GB LPDDR3 RAM | Allocators avoid heap fragmentation, improving memory predictability |
| 256 KB shared L2 Cache | Thread-local zones prevent cache thrashing |
| In-order ARM Cortex-A35 cores | Sequential access patterns from arenas/pools improve CPU efficiency |
| No hardware cooling | Minimizing CPU stall time reduces power and heat |
| MicroSD storage (slow random access) | Asynchronous IO with streaming arenas prevents frame stalls |

> In effect, it’s a manual version of _NUMA-aware allocation_, scaled down to an embedded device.
<!--
### Thread Execution Flow 

<img alt="ThreadSequenceDiag" src="https://github.com/user-attachments/assets/40772edf-8c28-43ac-a7c3-167aa793e673" />
-->
### Synchronization Model 

* Lock-free queues for event passing. 
* Double-buffered render data (logic builds → render consumes). 
* Atomic flags for async signals (asset readiness, frame completion). 
* _spdlog_ async sink for thread-safe file logging. 
* Condition variables used only during frame synchronization (2 per frame max).

### Memory Zones and Allocators
#### TL;DR
| Allocator | Lifetime | Typical Usage | Thread Safety | Free Model | Reset Time | References |
|:---------:|:--------:|:-------------:|:-------------:|:----------:|:----------:|:-----------|
| **Arena** | Medium | Streaming, temporary buffers | Thread-local | All-at-once | O(1) | <ul><li>Game Engine Architecture (3rd Edition, Ch 15)</li><li>[Handmade Hero](https://guide.handmadehero.org/code/)</li><li>[XXI SINFO - Jason Gregory - Dogged Determination](https://www.youtube.com/watch?v=f8XdvIO8JxE)</li></ul> |
| **Pool** | Long | ECS components, small objects | Thread-local | Individual | O(1) | <ul><li>Game Programming Patterns - [Object Pool](https://gameprogrammingpatterns.com/object-pool.html)</li><li>Unreal Engine Memory Management [1](https://guneetsasan.com/blogs/unreal-memory-management) [2](https://unrealcommunity.wiki/memory-management-6rlf3v4i)</li><li>[Doom III Source Code](https://fabiensanglard.net/doom3/)</li></ul> |
| **Frame** | Short (per frame) | Rendering, transient math | Thread-local | All-at-once | O(1/frame) | <ul><li>[Parallelizing the Naughty Dog Engine](https://www.gdcvault.com/play/1022186/Parallelizing-the-Naughty-Dog-Engine)</li><li>[Low-level Optimizations in The Last of Us Part II](https://www.naughtydog.com/blog/naughty_dog_at_siggraph_2020)</li></ul>|
| **Zone** | Permanent (thread lifetime) | Subsystem memory grouping | Thread-exclusive | N/A | N/A | <ul><li>Game Engine Black Book: Doom - Fabien Sanglard</li><li>[Arena and Memory Pool Allocators: The 50–100x Performance Secret Behind Game Engines and Browsers](https://medium.com/@ramogh2404/arena-and-memory-pool-allocators-the-50-100x-performance-secret-behind-game-engines-and-browsers-1e491cb40b49)</li><li>[Wisdom from Working at AAA Studios for 15 Years](https://isetta.io/interviews/ElanRuskin-interview/)</li></ul> |

#### Arena
An **Arena Allocator** (also known as a Region or Linear Allocator) pre-allocates a large, contiguous block of memory and doles it out sequentially. There are no individual frees, you can only reset the entire arena when all allocations become invalid. 

**Advantages**: 
* O(1) allocation 
* No fragmentation 
* Cache-friendly 
* Very small code footprint 
* Perfect for transient data (e.g., decompression buffers, frame-local allocations) 

**Disadvantages**: 
* Cannot free individual allocations 
* Must know approximate usage pattern Example:

```cpp
struct Arena {
    uint8_t* base;
    size_t size;
    size_t offset;
};

void* arena_alloc(Arena& a, size_t bytes) {
    assert(a.offset + bytes <= a.size);
    void* ptr = a.base + a.offset;
    a.offset += bytes;
    return ptr;
}

void arena_reset(Arena& a) {
    a.offset = 0;
}
```

#### Pool
A **Pool Allocator** (or Free List Allocator) divides memory into equal-sized chunks and recycles them efficiently. This pattern is ideal for systems like an Entity-Component System, where components of a given type all have the same size (this avoids STL and uses a small custom ring buffer instead). 

**Advantages**:
* O(1) alloc/dealloc 
* Predictable memory footprint 
* Eliminates heap fragmentation 
* Perfect for frequently created/destroyed small objects (ECS components, tasks, entities)

**Disadvantages**: 
* Wastes memory if object sizes vary 
* Initialization overhead (need to pre-fill free list)

```cpp
struct Pool {
    uint8_t* memory;
    size_t element_size;
    std::vector<void*> free_list;
};

void* pool_alloc(Pool& p) {
    if (p.free_list.empty()) return nullptr;
    void* ptr = p.free_list.back();
    p.free_list.pop_back();
    return ptr;
}

void pool_free(Pool& p, void* ptr) {
    p.free_list.push_back(ptr);
}
```

#### Frame
A **Frame Allocator** is a variant of the Arena pattern that resets once per frame. It’s typically used for transient per-frame allocations such as temporary vertex buffers, culling data, or camera matrices. Each frame, the offset pointer is reset. All objects allocated during that frame are implicitly freed. 

**Advantages**:
* Zero cleanup cost: O(1) reset 
* Great temporal locality 
* Predictable frame-time performance 
* Ideal for data that only lives one frame

```cpp 
struct FrameAllocator : public Arena { 
    void begin_frame() { offset = 0; } 
};
```

#### Zone
A **Memory Zone** is a high-level abstraction representing one or more allocators dedicated to a subsystem or thread. Each zone manages its own allocators (e.g., one Arena + one Pool) and ensures no cross-thread heap contention. Each thread might own one Memory Zone, isolating memory access and making cleanup deterministic. This pattern echoes _NUMA-aware design_, scaled down for embedded or console systems.

#### Performance Implications (Empirical + Theoretical)

| Metric | malloc/new | Custom Allocators |
|:------:|:----------:|:-----------------:|
| Allocation latency | 0.5–5 µs | <0.05 µs |
| Deallocation latency | 0.5–5 µs | <0.01 µs |
| Cache miss rate (ECS update) | ~20% | <10% |
| Heap fragmentation | High | None |
| Frame variance | ±3 ms | <0.5 ms |
| Memory reuse efficiency | 60–70% | >95% |


## Event-Driven Architecture

The _LaMancha Engine_ follows a fully event-driven architecture. Every subsystem communicates through messages and signals, ensuring loose coupling and predictable performance even on constrained devices like the R36S.

### Design Goals

* No direct dependencies between systems.
* Lock-free, single-writer/multi-reader message queues.
* Lightweight data payloads. Events carry just IDs or pointers, not full structs.

### Event Types

| Type | Origin | Destination | Frequency | Example |
|:----:|:------:|:-----------:|:---------:|:-------:|
| **InputEvent** | Input System | Logic Thread | High (per frame) | ButtonPress, AnalogChange |
| **LogicEvent** | Game Logic | Renderer, Audio, Scripting | Variable | PlayerDied, ItemCollected (can be user-created) |
| **AssetEvent** | Asset Manager | Logic/Renderer | Medium | TextureLoaded, ShaderCompiled |
| **SystemEvent** | Engine Core | All | Rare | Shutdown, GCComplete |

### Implementation

## Entity-Component-System (ECS)
The ECS implementation is built for speed, simplicity, and memory locality; heavily inspired by rlyeh’s lightweight ECS and EnTT, but reduced to essentials.

### Core Concepts

* **Entity**: 32-bit handle (ID + generation).
* **Component Pools**: Contiguous arrays of structs, one per component type.
* **Systems**: Stateless update functions operating on matching components.

### Memory Model

* Each component pool is allocated from a Pool Allocator, ensuring:
* No per-component heap allocations.
* Tight SoA (Structure of Arrays) layout for SIMD-friendly iteration.
* O(1) add/remove for entities.

### Implementation

> The Logic Thread processes ECS updates sequentially to avoid cache thrashing, while rendering consumes a snapshot of the ECS state via double-buffering.

## Input System
LaMancha Engine features a custom input system designed for low memory overhead and high performance. The system leverages bitwise operations and compact storage to track input state efficiently.

### Key Concepts

### Features

### Implementation

## Rendering Pipeline Overview
The **Rendering Pipeline** is designed to be minimal yet flexible, tailored for _OpenGL ES 2.0_ (the target of **R36S**’s Mali GPU).

### Design Overview
| Stage | Thread | Description |
|:-----:|:------:|:-----------:|
| Command Build | Logic Thread | Collects visible entities, materials, and lights; builds a compact command list |
| Command Consume | Main Thread | Executes draw calls using glDrawArrays / glDrawElements |
| Presentation | Main Thread | Swaps buffers, applies post-processing if enabled |

### Key Features
* Double-buffered command lists for parallel logic/rendering.
* Single UBO per draw for low CPU overhead.
* Batching-friendly render groups by material ID.
* Static shader binding. GLSL programs precompiled on startup, avoiding runtime reflection.
* Optional depth pre-pass for overdraw reduction.
<!--
### Rendering Flow
<div align=center><img width=50% alt="RenderingSequenceDiag" src="https://github.com/user-attachments/assets/684c2d45-b7f7-4ff2-a82e-ca547144846a" /></div>

> Lighting uses a **simple deferred light accumulation pass with a maximum of 8 dynamic lights**: calculated per-pixel in a lightweight fragment shader. Shadows are optional and projected analytically for performance.
-->

### Implementation

## Scripting and Lua Integration
Lua acts as the extension layer of the engine, driving: gameplay, events, and UI scripts.

### Virtual Machine Overview
The runtime environment that executes Lua bytecode. The engine embeds it as a single global context, isolated from system threads.

| Subsystem | Integration Level | Memory Model | Notes |
|:---------:|:-----------------:|:------------:|:-----:|
| Logic Thread | Full | Allocates from ScriptArena | Scripts updated per frame; yield/resume allowed |
| Utility Thread | Partial (async jobs) | GC heap in GCHeap | Runs incremental GC sweeps |
| C++ ↔ Lua Bridge | sol2-style thin wrappers | Pooled userdata | Minimal overhead, type-safe binding |

### Implementation

## Garbage Collector
The **Garbage Collector** in _LaMancha Engine_ is a hybrid, **lightweight, incremental memory reclamation system designed for embedded or low-end hardware**. It manages both engine-level transient allocations and Lua VM memory, while remaining thread-safe, deterministic, and non-blocking.

### Design Goals
* **Non-intrusive**: GC never halts the main loop; it runs incrementally on the Utility Thread.
* **Unified**: Handles Lua, ECS transient objects, and engine-side resource disposal uniformly.
* **Predictable**: Uses fixed time or step budgets per frame to avoid latency spikes.
* **Thread-aware**: Each thread reports allocation metrics to the GC asynchronously.

### Architecture Overview

| Subsystem | Memory Source | Reclamation Method | GC Interaction |
|:---------:|:-------------:|:------------------:|:--------------:|
| **Lua VM** | ScriptArena | Lua incremental mark-sweep | Direct (C API hooks) |
| **ECS System** | ECSPools | Deferred entity destruction | Via GC job queue |
| **Renderer** | FrameAllocator | Frame reset (automatic) | None (transient) |
| **Asset Loader** | IOArena | Bulk release on unload | Queued in GC |
| **Logging & Profiling** | LogBuffers | Ring overwrite | Periodic cleanup |

<!--
### Lifecycle

<div align=center><img width=50% alt="GCLifecycle" src="https://github.com/user-attachments/assets/03aac1e5-c918-44b8-8288-c82457c26a6d" /></div>
-->
### Key Features
* **Incremental Step Execution**: GC work is distributed across multiple frames.
* **Adaptive Step Budget**: Automatically adjusts based on average frame time.
* **Zone Awareness**: Each memory zone (Logic, IO, Script) registers its allocation map for deterministic freeing.
* **Profiling Hooks**: Exposes per-zone GC stats via profiler.
* **Fail-Safe Recovery**: If memory pressure exceeds thresholds, GC temporarily raises its step budget.

### Performance Characteristics

| Parameter | Target | R36S (~1.5GHz) |
|:---------:|:------:|:------------------------:|
| GC Tick Time | ≤ 2ms/frame | ~1.3ms average |
| Lua Sweep Cycle | Every 120 frames | 118–122 frames |
| ECS Dealloc Delay | ≤ 2 frames | 1–2 frames |
| Asset Free Latency | ≤ 500ms | 340–420ms |
| Memory Overhead | < 2% of total RAM | ~1.6% typical |

> This are currently theoretical estimates

### Operation Model

The GC is organized into three layers:

1. **Tracker Layer** – Collects allocation events from all zones.
1. **Job Layer** – Queues cleanup jobs (entity deletion, Lua sweep, asset unload).
1. **Sweep Layer** – Executes low-priority cleanup work asynchronously.

Each frame, a **GC tick** occurs on the **Utility Thread**, performing limited cleanup steps.
This prevents spikes, ensures consistent frame pacing, and allows systems to yield control mid-cycle.
<!--
### Implementation
-->