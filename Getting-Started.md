<p align=center> 🛑 The content described in this section has not yet been implemented 🛑 </p>
<p align=center> ⚠️ _The following content it's still under construction._ ⚠️ </p>

## Getting Started

**Clone the repository:**
```bash
git clone https://github.com/ph0nsy/LaMancha-Engine.git
cd LaMancha-Engine
```

**Build the engine (Makefile-based) by running:** 
| **Pure <img alt="_C++_" align=center src="https://img.shields.io/badge/C++-%2300599C.svg?logo=c%2B%2B&logoColor=white"/>** | **<img alt="_C++_" align=center src="https://img.shields.io/badge/C++-%2300599C.svg?logo=c%2B%2B&logoColor=white"/> & <img alt=_Lua_ align=center src='https://img.shields.io/badge/Lua-2C2D72?logo=lua&logoColor=white'/>** | 
|:--------------:|:----------------:| 
| `cmake` | `cmake USE_LUA=1` | 
> This is not correct

**Test installation by running a demo project:**
```bash
./LaManchaProjects/ExampleProject/ExampleProject
```

## Technical Information
### Features
* Lightweight & fast, with minimal heap allocations and event-driven architecture
* Event-driven input & gameplay
* Asynchronous tasks via _thread-pool_ (asset loading, logging, profiling)
* Custom STL-free Entity-Component System (ECS)
* Optional _Lua_ 5.4 scripting support
<!--* Cross-platform rendering via OpenGL ES 2.0+ (_GLAD_ + _GLM_)-->

### Requirements
| **OS** | **CPU** | **GPU** | **RAM** | **Storage** |
|:------:|:-------:|:-------:|:-------:|:-----------:| 
| <img alt="Linux" align=center src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black"> <img alt="Windows" align=center src="https://img.shields.io/badge/Windows-0078D6.svg?style=for-the-badge&logo=data:image/png%2bxml;base64,iVBORw0KGgoAAAANSUhEUgAAAgAAAAIACAQAAABecRxxAAAABGdBTUEAALGPC/xhBQAAACBjSFJNAAB6JgAAgIQAAPoAAACA6AAAdTAAAOpgAAA6mAAAF3CculE8AAAAAmJLR0QA/4ePzL8AAAAHdElNRQfoBh4XDC5gTxF1AAAEt0lEQVR42u3dsQ2DMBCG0TNiJXaApSiyR+YwO6TMDJnjWIAC0lg6vddf88v6WrfMoLqjbc+PssdquuomE4AAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIAjDHH2wjlff+6OuJnOgAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAACA+1p2I5T3afvzo3zFYrrq5liNwKXF26jP78AgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAIgAlAAAABAAQAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQABAAQAAAAQAEABAAQAAAAQAEABAAQAAAAQAEABAAQAAAAQAEABAAQAAAAQAEABAAQAAAAQAEABAAQAAAAQAEABAAQAAAAQAEABAAQAAAAQAEABAAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQABAAQAAAAQAEABAAQAAAAQAEABAAQAAAAQAEABAAQAAAAQAEABAAQAAAAQAGOQHLshFV6K14LgAAACV0RVh0ZGF0ZTpjcmVhdGUAMjAyNC0wNi0zMFQyMzoxMjo0NiswMDowMOA+OTsAAAAldEVYdGRhdGU6bW9kaWZ5ADIwMjQtMDYtMzBUMjM6MTI6NDYrMDA6MDCRY4GHAAAAAElFTkSuQmCC&logoColor=white"> | Quad-core minimum | OpenGL ES 2.0+<br>OpenGL 3.2+ | Minimum 1 GB | Sufficient for engine and assets |

<!--
### Expected Performance

#### CPU & FPS

| **Operation** | **Duration** | **Notes** |
|:--------------|:-------------|:---------:|
| Input Poll | 50–100 µs | Direct memory read or ioctl |
| [ECS](## "Entity-Component System") Update (1k entities) | 1.5–2.0 ms | Optimized SoA layout |
| Lua Poll | 0.2–0.4 ms | Depends on script complexity |
| Render Submit (100 draw calls) | 4–6 ms | OpenGL ES 3.2 calls |
| Frame Allocator Reset | <0.1 ms | O(1) pointer reset |
| Logging Write (async) | <0.05 ms | Fully buffered |
| Garbage Collector | 0.5–1 ms (background) | Fully Asynchronous |
| Asset Streaming (IO Thread) | Background | Non-blocking |

If the total frame budget for 60 fps is 16.6 ms and the average frame time is between 9 and 12 ms, this means the theoretical max fps ranges from 85 to 95 fps (VSync-off, GPU-bound).

#### Memory Footprint

| **Subsystem** | **Allocated** | **Notes** |
|:--------------|:--------------|:---------:|
| Core Engine | 1–2 MB | Includes [ECS](## "Entity-Component System"), logging, configs |
| Renderer (OpenGL ES buffers) | 3–5 MB | Framebuffers, shaders, meshes |
| Assets (Arena) | 20–40 MB | Textures, models, audio (varies) |
| Garbage Collector | 1–2 MB | Metadata, handle tables, <img alt=_Lua_ align=center src='https://img.shields.io/badge/Lua-2C2D72?logo=lua&logoColor=white'/> [VM](## "Virtual Machine") |
| Temporary (Frame allocator) | 1–2 MB | Per-frame buffers |
| Total Typical Runtime | 30–50 MB RAM | - |

> The lightweight [GC](## "Garbage Collector") is an engine-wide incremental garbage collector that reclaims memory from [ECS](## "Entity-Component System"), Lua [VM](## "Virtual Machine"), and asset handles without introducing stalls.

#### Memory Bandwidth & Cache Utilization

| **Metric** | **Expected** | **Notes** |
|:-----------|:-------------|:---------:|
| L1 Hit Rate | >90 % | Small working sets ([ECS](## "Entity-Component System"), input) fit easily |
| L2 Hit Rate | 70–80 % | Slight contention between 4 threads |
| Memory Bandwidth | <200 MB/s | Below LPDDR3 limit (~2.1 GB/s) |
| [GC](## "Garbage Collector") / Logging | <1 % frame time | Mostly background activity |

> This section is purely theoretical until there is enough implemented to actually test for benchmarks.

-->
### Miscellaneous Information
* Engine builds are Makefile-based
* Logging is handled **asynchronously** via _spdlog_
* `.ini` files are used for project and input configuration
* Thread-local memory zones reduce heap contention and improve performance
* Asset streaming is asynchronous to prevent frame stalls

## Working with R36S

> AeolusUX's [Starter Guide](https://ko-fi.com/Post/R3XS-Comprehensive-Guide-X8X6UJY00)

> Team XNL's [Wifi Guide](https://www.teamxnl.com/installing-cheap-wifi-on-your-r36s-or-r36h/)

> [u/dovgro](https://www.reddit.com/user/dovgro/)'s [R36S Programming Guide](https://www.reddit.com/r/R36S/comments/1fds3ey/native_programming_of_the_r36s/?share_id=AmJSU48_SPUpEEWZEFFEn&utm_content=1&utm_medium=android_app&utm_name=androidcss&utm_source=share&utm_term=1)


### Recommended practices
* Minimize heap allocations, use Arena/Pool/Frame allocators
* Keep asset sizes small and stream asynchronously
* Limit CPU usage per thread to avoid throttling
* Use event-driven input to reduce polling overhead
* Lua scripting is optional but should be lightweight

### Streaming Builds to R36S
There are multiple ways to get your builds running on the R36S device:

#### Via SSH or USB Cable

1. **Enable SSH on the device**: Connect to the **R36S** via Wi-Fi or USB and enable SSH in the _ArkOS_ settings and note down the device’s IP address.
2. **Connect to the R36S terminal**: Use Putty or a similar tool to access the R36S terminal (by default user and password are _"ark"_).
3. **Copy build files**: Transfer your compiled binary and asset folders:
```bash
scp -r ./Builds/Demo user@<R36S_IP>:/home/ark/LaManchaDemo/
```
> Replace <R36S_IP> with the device’s actual IP and user with your username (usually _"ark"_).

4. **Set execution permissions**:
```bash
ssh user@<R36S_IP>
chmod +x /home/ark/LaManchaDemo/Demo
```

5. **Run the build**:
```bash
./LaManchaDemo/Demo
```

#### Using ArkOS Integrated OS

1. Copy the build to the **R36S** MicroSD or internal storage.
1. Navigate to the **_ArkOS_ Applications menu**.
1. Place the binary in a folder recognized by _ArkOS_ (for example `/home/ark/ports/` or `/home/ark/roms/homebrew/`).
1. Use the _ArkOS_ launcher to execute the binary.

> This approach allows you to launch builds like a native application, using the console interface and controller input directly.

#### Using _PortMaster_
_PortMaster_ is _ArkOS_’s management tool for custom executables and ports:

1. Copy your build folder to a location visible to _PortMaster_ (e.g., `/home/ark/ports/LaManchaDemo/`).
1. Open _PortMaster_ on the **R36S**.
1. Add a new entry pointing to the Demo executable.
1. Launch your game directly from the _PortMaster_ interface.

> _PortMaster_ provides a convenient menu and metadata support (icon, description) for easier testing of multiple builds.

#### Tips
* For frequent iteration, _SSH_ is fastest as you can update files without removing SD cards.
* Always match architecture: **R36S** uses _ARMv8-A (AArch64)_; ensure your cross-compilation target is compatible.
* If you enable Lua scripting, ensure all `.lua` files are included in the streamed build.
* Use a small SD card copy for quick tests and only push large assets when necessary.