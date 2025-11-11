
## Startup Flow

```
→ Init Logger (async spdlog)
→ Init Memory Zones (Arena, Pool, Frame)
→ Init GC and register allocators
→ Init Input (event-driven, device scan)
→ Init Renderer (GL context + shaders)
→ Init ECS
→ Init Lua VM (if enabled)
→ Load Project (from project.ini)
→ Create Game Instance
→ Enter Main Loop
```

## Run Flow

## Shutdown Flow

```
→ Shutdown Game Instance
→ Shutdown ECS
→ Shutdown Garbage Collector
→ Release Allocators and Memory Zones
→ Flush and Free Logger
```