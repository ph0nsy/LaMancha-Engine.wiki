<p align=center> 🛑 The content described in this section has not yet been implemented 🛑 </p>
<p align=center> ⚠️ _The following content it's still under construction._ ⚠️ </p>

The **LaMancha Engine** integrates _Lua 5.4_ as an optional lightweight scripting layer for gameplay logic, data-driven behaviors, and rapid iteration. It allows you to mix C++ performance with Lua flexibility, while maintaining full control over execution and memory management.

Lua integration is designed to be:
* **Modular**: Can be completely disabled (make USE_LUA=0).
* **Safe**: Runs in a sandboxed VM with controlled bindings.
* **Fast**: Uses pre-allocated ScriptArena memory to avoid heap fragmentation.
* **Unified**: Lua memory is tracked by the engine’s Garbage Collector (GC).

## Architecture Overview

| Subsystem | Responsibilities | Interaction with GC | Notes |
|:---------:|:----------------:|:-------------------:|:-----:|
| LuaVM | Executes user scripts, manages global and local states | Incremental sweep through Utility Thread | Integrated via lua_gcstep() |
| ScriptBinder | Exposes engine C++ API to Lua (Entities, Components, Input, etc.) | Tracks object handles in GC table | Reflection-like auto-registration |
| ScriptArena | Dedicated allocator for Lua state memory | Monitored by GC for leaks | Frees entire block on engine shutdown |
| ScriptSystem | ECS system that executes Lua update hooks | Indirect via ECS | Runs per-frame updates on entities with Lua scripts |

Each game instance can run a single Lua state shared across all scripts, ensuring deterministic behavior and low memory use.
<!--
## Engine-Side Lua Lifecycle

<img alt="LuaFlowSequenceDiag" src="https://github.com/user-attachments/assets/f74a49ae-832e-4f4f-8a04-dce0a30f1319" />
-->
## Using Lua in Your Project
Lua integration is built to make scripting simple. You can create behaviors, interact with entities, and define events without rebuilding the engine.

### Enabling Lua in Your Build
In the engine root:

```bash
cmake USE_LUA=1
```
> This is not correct

This compiles Lua bindings and enables the ScriptSystem.

### Project Setup
### Writing a Script
### Binding Lua to an Entity
### Calling Lua from C++
### Configuration via `project.ini`
### Debugging Lua
### Example Output

## Integration Details

| Component | Responsibility |
|:---------:|:--------------:|
| ScriptBinder.cpp | Registers engine API (e.g., Entity, Input, Math) to Lua |
| ScriptSystem.cpp | Updates script components each frame |
| LuaVM.cpp | Manages global Lua state and error handling |
| LuaBindings.inl | Auto-generated binding list for C++ → Lua |
| ScriptArena | Dedicated allocator for Lua state and script memory |

## Rationale

Lua was chosen because:
* It’s lightweight and portable (ideal for the R36S).
* Fast embedding with a minimal API.
* Simple C API integration (no complex runtime).
* Predictable incremental garbage collection.
* Compatible with C++-side memory zones and arena allocators.

> Other options (e.g., Python, AngelScript) were rejected due to larger memory footprints, longer startup times, and more complex binding layers.