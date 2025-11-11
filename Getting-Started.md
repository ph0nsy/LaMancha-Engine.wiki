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
| `make` | `make USE_LUA=1` | 

**Test installation by running a demo project:**
```bash
./Builds/Demo
```

**Create a new project** by using `/Tools/ProjectCreator` or **configure an already existing project** by using `/Tools/ProjectConfigurator` (or directly modifying `project.ini` and `input.ini` in `/Game/Config/`).

## Technical Information
### Features
* Lightweight & fast, with minimal heap allocations and event-driven architecture
* Event-driven input & gameplay
* Cross-platform rendering via OpenGL ES 2.0+ (_GLAD_ + _GLM_)
* Asynchronous tasks via _thread-pool_ (asset loading, logging, profiling)
* Custom STL-free Entity-Component System (ECS)
* Optional _Lua_ 5.4 scripting support

### Requirements
| **OS** | **CPU** | **GPU** | **RAM** | **Storage** |
|:------:|:-------:|:-------:|:-------:|:-----------:| 
| <img alt="Linux" align=center src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black"> <img alt="Windows" align=center src="https://img.shields.io/badge/Windows-0078D6.svg?style=for-the-badge&logo=data:image/png%2bxml;base64,iVBORw0KGgoAAAANSUhEUgAAAgAAAAIACAQAAABecRxxAAAABGdBTUEAALGPC/xhBQAAACBjSFJNAAB6JgAAgIQAAPoAAACA6AAAdTAAAOpgAAA6mAAAF3CculE8AAAAAmJLR0QA/4ePzL8AAAAHdElNRQfoBh4XDC5gTxF1AAAEt0lEQVR42u3dsQ2DMBCG0TNiJXaApSiyR+YwO6TMDJnjWIAC0lg6vddf88v6WrfMoLqjbc+PssdquuomE4AAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAgAAAAgAIACAAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIACAAAACAAgAIAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIAjDHH2wjlff+6OuJnOgAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAACA+1p2I5T3afvzo3zFYrrq5liNwKXF26jP78AgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAgAIAAAAIACAAIgAlAAAABAAQAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQABAAQAAAAQAEABAAQAAAAQAEABAAQAAAAQAEABAAQAAAAQAEABAAQAAAAQAEABAAQAAAAQAEABAAQAAAAQAEABAAQAAAAQAEABAAQAAAAQAEABAAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEABAAAABAAQAEAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQAEAAAAEABAAQABAAQAAAAQAEABAAQAAAAQAEABAAQAAAAQAEABAAQAAAAQAEABAAQAAAAQAGOQHLshFV6K14LgAAACV0RVh0ZGF0ZTpjcmVhdGUAMjAyNC0wNi0zMFQyMzoxMjo0NiswMDowMOA+OTsAAAAldEVYdGRhdGU6bW9kaWZ5ADIwMjQtMDYtMzBUMjM6MTI6NDYrMDA6MDCRY4GHAAAAAElFTkSuQmCC&logoColor=white"> | Quad-core minimum | OpenGL ES 2.0+ | Minimum 1 GB | Sufficient for engine and assets |

### Miscellaneous Information
* Engine builds are Makefile-based
* Logging is handled **asynchronously** via _spdlog_
* `.ini` files are used for project and input configuration
* Thread-local memory zones reduce heap contention and improve performance
* Asset streaming is asynchronous to prevent frame stalls

## Working with R36S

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

2. **Copy build files**: Use scp (Linux/macOS) or WinSCP (Windows) to transfer your compiled binary and asset folders:
```bash
scp -r ./Builds/Demo user@<R36S_IP>:/home/ark/LaManchaDemo/
```
> Replace <R36S_IP> with the device’s actual IP and user with your username (usually ark).

3. **Set execution permissions**:
```bash
ssh user@<R36S_IP>
chmod +x /home/ark/LaManchaDemo/Demo
```

4. **Run the build**:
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