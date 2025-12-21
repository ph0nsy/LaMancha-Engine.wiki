# Tasks

## Foundations

| Task | Priority | Dependencies | Blocks | Progress |
|:----:|:--------:|:------------|:------:|:--------:|
| Specialized Custom Data Structures / Type Definitions | Critical |  | Most Systems | 45% |
| INI Parser | Critical |  | Most Systems | 10% |
| Memory Allocators / Zones | Critical |  | ECS, Rendering, Assets | 0% |
| Multithread Structure | Critical | Memory | ECS, Rendering, Assets | 0% |
| Logging System | Critical | INI Parser | Debugging, Profiling | 0% |
| CMake Dependency System | Critical |  | Build System | 0% |
| Backend Abstraction (GLFW/DRM) | Critical | INI Parser | Rendering, Input | 10% |
| Input System (Bitwise) | Critical | Backend, CMake Dependencies | Gameplay | 0% |
| Error Handling | High |  | Most Systems | 30% |

### Objective
**main.cpp**:
```cpp
int main() {
    // Parse config
    INIParser config;
    config.load("config/engine.ini");
    
    // Initialize backend
    auto backend = createBackend();
    WindowConfig wc = { "LaMancha", 1920, 1080, false, true, 60 };
    backend->init(wc);
    
    // Main loop
    while (!backend->shouldClose()) {
        backend->pollEvents();
        
        // Clear to blue (proof of life)
        glClearColor(0.2f, 0.3f, 0.8f, 1.0f);
        glClear(GL_COLOR_BUFFER_BIT);
        
        backend->swapBuffers();
    }
    
    backend->shutdown();
    return 0;
}
```

- 🔲 Builds on Windows, Linux, R36S
- 🔲 >60 FPS empty loop on R36S
- 🔲 Logs to file (logs/engine.log)
- 🔲 Reads .ini configs
- 🔲 Allocates 100 MB across zones without fragmentation

### Validation
Empty loop boots on all platforms with memory zones functional

## Core Engine

| Task | Priority | Dependencies | Blocks | Progress |
|:----:|:--------:|:------------|:------:|:--------:|
| ECS System (Lightweight) | Medium | Memory | Gameplay, Rendering | 0% |
| Rendering Pipeline (2D) | Critical | Backend, Memory | Visuals | 0% |
| Texture Loading (stb_image) | Critical | Rendering | Sprites | 0% |
| Sprite Rendering | Critical | Rendering, ECS | Visuals | 0% |
| Asset Manager (Basic) | Critical | Memory, Multithread | Assets | 0% |
| Lua Integration (VM) | Critical | Memory | Scripting | 0% |
| Lua Bindings (Core) | Critical | Lua VM, ECS | Gameplay | 0% |
| Audio System (OpenAL) | High | Assets Manager | Sound | 0% |
| Event System | High |  | Decoupling | 0% |
| Scene Manager | High | ECS | Level Loading | 0% |
| Simple 2D Physics | High* | ECS | Gameplay | 0% |
| Project Structure Generator | High* | CMake | User Projects | 0% |

> * May vary if other needs arise

### Objective

**scripts/player.lua**:
```lua
function onUpdate(dt)
    local entity = getEntity("player")
    local transform = getComponent(entity, "Transform")
    local velocity = getComponent(entity, "Velocity")
    
    -- Input handling
    if isPressed(Button.Right) then
        velocity.vx = 200
    elseif isPressed(Button.Left) then
        velocity.vx = -200
    else
        velocity.vx = 0
    end
    
    -- Physics
    transform.x = transform.x + velocity.vx * dt
    
    -- Play audio
    if wasPressed(Button.Space) then
        playSound("sfx/jump.wav")
    end
end
```

- 🔲 Renders 500 sprites at 60 FPS (R36S)
- 🔲 Runs Lua scripts with <1ms overhead
- 🔲 Loads assets asynchronously (no frame stalls)
- 🔲 Plays audio without crackling
- 🔲 Correct collision detection
- 🔲 Can create new projects via CLI

### Validation
Pong clone playable (one of the example projects) with Lua scripting and audio

## Main Features

| Task | Priority | Dependencies | Blocks | Progress |
|:----:|:--------:|:------------|:------:|:--------:|
| Particle System | High | Rendering, ECS | VFX | 0% |
| Shader System | High | Rendering | Custom Effects | 0% |
| Custom Lighting System | High | Rendering | Visuals | 0% |
| Animation System | High | ECS | Character Animation | 0% |
| Camera System | High | Rendering | Viewport | 0% |
| Font Support | Medium | Lighting | 2.5D Effects | 0% |
| GUI / Widget System | High | Rendering, Input | Menus, HUD | 0% |
| AI: State Machines | High | ECS | Entity AI | 0% |
| AI: Behaviour Trees | Medium | State Machines | Entity AI | 0% |
| Template Objects | High | Memory | Gameplay | 0% |
| Object Pools | High | Memory, Template Objects | Performance | 0% |
| Profiler | High | Logging | Optimization | 0% |
| Scene Serialization (.ini) | High | ECS, INI Parser | Level Editing | 0% |
| Garbage Collector | Medium | Memory | Automatic Clean-up | 0% |
| Hot Reloading (Lua) | Medium | Lua VM | Development | 0% |
| Hot Reloading (C++) | Medium | Build System | Development | 0% |
| PAK Archive System | Medium | Compression | Distribution | 0% |
| Loading Manager (Batch/Preload) | High | Asset Manager | Performance | 0% |
| Normal Map Support | Medium | Lighting | 2.5D Effects | 0% |
| Delta Patching | Medium | PAK System | Updates | 0% |
| Scene Editor | High | ImGui, ECS | Level Design | 0% |
| Sprite Editor | Medium | ImGui, Rendering | Art Pipeline | 0% |
| Widget Editor | Medium | GUI System | UI Design | 0% |
| MIDI Editor | Medium | Audio System | Music | 0% |
| Particle Editor | Low | Particle System | VFX Design | 0% |
| Game Terminal | Medium | Lua VM | Debug Console | 0% |
| Project Manager | High | CMake | User Onboarding | 0% |
| Project Configurator | Medium | INI Parser | Settings | 0% |
| PAK Builder (CLI) | Medium | PAK System | Distribution | 0% |
| Profiler (GUI) | High | Profiler Backend | Visualization | 0% |
| Sequence Maker | Medium | Event System | Cutscenes | 0% |
| Complete Tool Suite | Medium | Every Tool | Development | 0% |

### Objective
**scenes/level1.ini**:
```ini
[Scene]
name=Level 1
ambient_color=0.2,0.2,0.3
gravity=0,-980

[Entity_0]
name=player
components=Transform,Sprite,Rigidbody,PlayerController
transform=100,200,0,1
sprite=textures/player.png,64,64
script=scripts/player.lua

[Entity_1]
name=enemy_spawner
components=Transform,AIStateMachine
transform=500,200,0,1
ai_state=patrol
ai_behavior=behaviors/enemy.tree

[Lighting]
type=point
position=400,300
color=1.0,0.9,0.8
intensity=2.0
```

- 🔲 Dynamic lighting with normal maps
- 🔲 Custom shaders (palette swaps, distortion)
- 🔲 Particle effects (smoke, explosions)
- 🔲 Enemy AI with behavior trees
- 🔲 Animated sprites (8-frame walk cycle)
- 🔲 UI system (menus, buttons, text)
- 🔲 Game bundles into `.pak` file
- 🔲 Hot-reload Lua scripts without restart
- 🔲 Profiler shows frame breakdown

### Validate
Platformer prototype complete (one of the example projects) with custom shaders and PAK file loading

## Polish & Optimization

### Optimization & Polish

| Task | Priority | Dependencies | Blocks | Progress |
|:----:|:--------:|:------------|:------:|:--------:|
| Cross-Platform Build Scripts | High | CMake | Distribution | 0% |
| R36S-Specific Optimization | High | All Systems | Performance | 0% |
| Memory Leak Detection | High | Profiler | Stability | 0% |
| Crash Reporter | High | Error Handling | Support | 0% |
| Batch Rendering | High | Rendering | Performance | 0% |
| Multithreaded Asset Loading | High | Asset Manager | Loading Times | 0% |
| Occlusion Culling | Medium | Rendering | Performance | 0% |
| Texture Streaming | Medium | Asset Manager | Memory | 0% |
| Audio Mixing/DSP | Medium | Audio System | Quality | 0% |

### QA

| Task | Priority | Dependencies | Blocks | Progress |
|:----:|:--------:|:------------|:------:|:--------:|
| Unit Tests (Core Systems) | High | All Systems | Stability | 0% |
| Performance Benchmarks | High | Profiler | Marketing | 0% |
| R36S Hardware Testing | High | All Systems | Launch | 0% |
| Integration Tests | Medium | All Systems | Stability | 0% |
| Stress Tests (10k Entities) | Medium | ECS | Limits | 0% |

### Documentation & Examples

| Task | Priority | Dependencies | Blocks | Progress |
|:----:|:--------:|:------------|:------:|:--------:|
| Tutorial Game (Pong) | High | All Systems | Onboarding | 0% |
| Tutorial Game (Platformer) | High | All Systems | Onboarding | 0% |
| API Documentation | High | All Systems | Users | 0% |
| Sample Assets Pack | Medium | None | Users | 0% |
| Tutorials | Low | Documentation | Marketing | 0% |

### Objective

**Scene Editor**:
```
┌───────────────────────────────────────────────────────┐
│ File  Edit  View  Tools                               │
├───────────┬───────────────────────────────┬───────────┤
│ Hierarchy │        Scene View             │Properties │
│           │                               │           │
│ □ Level1  │   [Visual entity placement]   │ Entity: 1 │
│  ├□ Player│                               │ Name: ... │
│  ├□ Enemy │                               │ Transform │
│  └□ Coin  │                               │  x: 100   │
│           │                               │  y: 200   │
│ [+] Add   │                               │ [Save]    │
└───────────┴───────────────────────────────┴───────────┘
```

#### Rendering
- 🔲 60 FPS with 2000 sprites
- 🔲 100 dynamic lights
- 🔲 10 particle emitters
- 🔲 ≤16ms frame time

#### Memory
- 🔲 <80 MB total engine footprint
- 🔲 ~100 asset loads/sec

#### Audio
- 🔲 16 - 32 simultaneous channels
- 🔲 <10ms mixing latency

#### General
- 🔲 Ships on Windows, Linux, R36S
- 🔲 Documentation for all user related systems and general engine inner workings
- 🔲 No critical bugs
- 🔲 Testing suite
- 🔲 Runs 8h without crashes/leaks

### Validate
Third party expands platformer example with extra level and creates build for all supported platforms 

# Possible Risks

<!--
## Possible Performance Bottlenecks (R36S-Specific)

| Bottleneck | Threshold | Solution |
|:--------:|:---------:|:--------:|
| Draw calls | >500/frame | Batch rendering |
| Texture swaps | >50/frame | Atlas packing |
| Lua calls | >10k/frame | C++ fast paths |
| Asset loading | >100ms | Async loading |
| Memory allocation | >1000/frame | Frame allocator |

## Possible Problems
-->

- DRM/EGL Backend should work for most (non-clone) R36S, but some systems may not support it
- Hot Reloading (C++) may be too complex for what is worth (Lua-only initially)
- Sprite Rigging will be a sprite assembled into parts and then it might expand into a live2D style mesh deformation
- Delta Patching need further research into how binary diff algorithms work (may not happen at all)
- Garbage Collector maybe needs a toggle to run automatically or on demand to avoid unexpected spikes
- Lua FFI Performance on ARM is a bit tight so it may be better to use C API instead of FFI if it becomes too slow
- OpenAL-Soft binary size (1 MB) might be a bit big for a library on the embedded target
- ImGui should never be exported to R36S. Editors desktop-only and runtime ships separately; headless mode for R36S (no editor)
- Multi-threaded adds complexity since synchonization bugs are hard to reproduce
- Cross-Platform CMake maintenance -> Three toolchains (MSVC, GCC, ARM) = 3x testing

