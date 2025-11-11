<p align=center> 🛑 ***The content described in this section has not yet been implemented*** 🛑 </p>
<p align=center> ⚠️ _The following content it's still under construction._ ⚠️ </p>

The Tools suite in the **LaMancha Engine** provides development utilities for building, packaging, profiling, and visually scripting cinematic sequences. These tools are designed to run both natively on desktop (for development) and on embedded systems like the **R36S**, depending on capability and interface. Each tool integrates tightly with the engine’s file and asset systems while maintaining modular, standalone operation — meaning you can run them separately without the entire runtime.

## Tools Overview

| Tool | Purpose | Typical I/O | Notes / Integration |
|:----:|:-------:|:-----------:|:-------------------:|
| ProjectCreator | Initializes a new LaMancha project with default folders and configuration | project.ini, input.ini, Makefile | Sets up directory structure (/Source, /Assets, /Scripts), generates default Makefile for building |
| ProjectConfigurator | Edits existing projects and adjusts settings | project.ini, input.ini, Makefile | Can modify engine paths, project metadata, input bindings, and build options |
| ProjectPacker | Prepares the project for deployment | .ini + assets → build output | Copies required files, applies compression if needed, ensures runtime-ready directory structure |
| AssetPacker | Packs and organizes assets for runtime streaming | .ini + /Assets/ → /Build/Data/ | Handles textures, audio, shaders, meshes. Outputs are referenced by engine asset loaders; supports optional compression |
| ProfilerViewer | Displays runtime performance metrics | .log, .txt | Connects to live engine instance or parses log files for FPS, memory usage, allocator timings, thread activity |
| CinematicSequenceMaker | Creates in-engine cutscenes and scripted camera sequences | .ini (Cinematic instructions) | Timeline-based editor for keyframes, camera paths, audio cues, and event triggers. Loaded by the CinematicSystem on the logic thread |

### Development Philosophy

* **Lightweight** — Each tool focuses on a single responsibility.
* **Cross-platform** — All tools run on Windows, Linux, and embedded systems like R36S.
* **Asynchronous I/O** — Tools perform heavy operations (packing, asset processing, logging) off the main thread.
* **`.ini`-based, human-readable configuration** — `.ini` files replace heavier formats like JSON or XML for simplicity.

## Project Creator
Creates a complete skeleton project with default `.ini` configuration and `Makefile` for building.

### Features:

* Run `ProjectCreator` with the target project name.
* Tool generates:

```
MyGame/
├─ Assets/
├─ Source/
├─ Scripts/
├─ project.ini
├─ input.ini
└─ Makefile
```

* Ready for immediate build with make or make USE_LUA=1.

## Project Configurator
Edits `.ini` configuration or Makefile settings for an existing project.

### Features:

* Change project metadata (title, author, version)
* Update input bindings in `input.ini`
* Modify build options in `Makefile` (e.g., enable/disable Lua)
* Adjust engine paths and tool integration

## Project Packer
Bundles all necessary project files for deployment or testing on target devices.

### Features:

* Collects `.ini` configurations, compiled binaries, and packed assets
* Ensures all dependencies exist in output folder
* Supports optional compression of asset folder

## Asset Packer
Processes assets for runtime use.

### Features:

* Packs textures, audio, shaders, and meshes into engine-ready format
* Updates .ini references for asset paths
* Prepares streaming assets for efficient loading on low-end hardware (e.g., R36S)

## Profiler Viewer
Analyzes and visualizes engine runtime logs and displays a debug/performance information overlay in-game while open.

### Features:

* Open .log or .txt files produced by the engine’s async logging
* Displays per-frame metrics, memory zone usage, and thread timings
* Supports live connection to running engine instance for real-time profiling

## Cinematic Sequence Maker
This tool allows the design and management of cinematic sequences visually.

### Features:

* Timeline-based keyframes for camera positions, entity animations, and triggers
* Audio and subtitle event integration
* Generates `.ini` files describing cinematic sequences
* Can be played directly by the engine via `CinematicSystem`

Example Entry in `cinematics.ini`:

```ini
[IntroScene]
camera_path=0,2,-5;0,1,0;0.0|0,1,2;0,0,0;3.0
event_1=time=1.0;action=play_audio;param=voice_intro
event_2=time=2.5;action=fade_in
```
