# CLAUDE.md — Fluid Particles Codebase Guide

## Project Overview

**Fluid Particles** is a real-time SPH (Smoothed Particle Hydrodynamics) fluid simulation and rendering application developed as a Master's thesis at Technische Universität München. It demonstrates GPU-accelerated particle-based fluid dynamics using DirectX 9 and DirectX 10.

- **Language**: C++ (pre-C++11, circa 2008–2009 conventions)
- **Platform**: Windows only (Win32 API, DirectX)
- **Build System**: Visual Studio 2005 and 2008 (`.vcproj`/`.sln`)
- **License**: MIT

---

## Repository Structure

```
fluid-particles/
├── fp_app.cpp / fp_app.h              # Application entry point, DX init, main render loop
├── fp_global.h                        # Global constants and simulation parameters
├── fp_cpu_sph.cpp / fp_cpu_sph.h      # SPH physics engine (grid, neighbor search, forces)
├── fp_thread.cpp / fp_thread.h        # Multi-threaded job system for physics
├── fp_render_raytrace.cpp / .h / .fx  # GPU volume raytracing renderer
├── fp_render_marching_cubes.cpp / .h  # CPU marching cubes isosurface extraction
├── fp_render_marching_cubes.fx        # Shader for marching cubes rendering
├── fp_render_sprites.cpp / .h / .fx   # Point sprite renderer
├── fp_depth_peeler.cpp / .h / .fx     # Depth peeling (order-independent transparency)
├── fp_bounding_box.cpp / .h           # Bounding box geometry helper
├── fp_gui.cpp / fp_gui.h              # UI / settings dialogs
├── fp_util.cpp / fp_util.h            # Utilities (file I/O, random, effect loading)
├── DXUT/                              # DirectX Utility Toolkit (bundled external library)
│   ├── Core/                          # Device management, enumeration, input
│   └── Optional/                      # Camera, GUI, mesh, sound utilities
├── CoreDetection/                     # CPU topology detection for thread scaling
├── Media/
│   ├── CubeMaps/                      # Environment maps for raytracing
│   └── PointSprites/                  # Sprite textures
├── Fluid particles_2005.sln / .vcproj # VS2005 solution and project
├── Fluid particles_2008.sln / .vcproj # VS2008 solution and project
├── Fluid particles.rc / resource.h    # Windows resource file and header
└── README.md / license.txt
```

All application source files are prefixed with `fp_`. Shader files use the `.fx` extension (HLSL with DirectX Effects framework).

---

## Building

### Requirements

- Windows (XP or later)
- Visual Studio 2005 or 2008
- DirectX SDK (June 2010 or compatible)

### Build Steps

1. Open `Fluid particles_2008.sln` (recommended) or `Fluid particles_2005.sln` in Visual Studio.
2. Select configuration: **Debug** or **Release**.
3. Build the solution (F7 or Build > Build Solution).

There are no Makefiles, CMake, or shell scripts — all compilation goes through the Visual Studio IDE.

### Linker Dependencies

- `dxerr.lib`, `dxguid.lib`, `d3dx9d.lib`, `d3d9.lib` (DirectX 9)
- `dxgi.lib`, `d3d10.lib`, `d3dx10d.lib` (DirectX 10)
- `winmm.lib`, `comctl32.lib`

Precompiled headers are anchored on `DXUT.h`. Include paths: `DXUT\Core;DXUT\Optional`.

---

## Testing

There is **no automated test suite**. This is a thesis demonstration project. Correctness is verified by visual inspection of the simulation output.

---

## Key Configuration: `fp_global.h`

All global simulation and rendering constants live here. Key parameters:

| Constant | Value | Description |
|---|---|---|
| `FP_PARTICLE_COUNT` | 12×14×12 = 2,016 | Total particle count |
| `FP_SMOOTHING_LENGTH` | 3.0 | SPH kernel smoothing radius |
| `FP_VISCOSITY` | 0.0015 | Fluid viscosity coefficient |
| `FP_SURFACE_TENSION` | 0.00015 | Surface tension coefficient |
| `FP_MAX_LIGHTS` | 3 | Maximum scene lights |
| Volume texture size | 64×128×64 | Used for GPU raytracing |

When changing particle counts or simulation scale, update `FP_PARTICLE_COUNT` and re-verify the SPH grid sizing in `fp_cpu_sph.cpp`.

---

## Architecture

### Simulation: SPH Engine (`fp_cpu_sph.*`)

The SPH simulation runs on the CPU across multiple threads.

**Core data structures:**
- `fp_Particle` — position, velocity, density, pressure, force
- `fp_Grid` — uniform spatial grid for O(1) neighbor lookup; cells grow dynamically as needed

**Physics update loop (three parallel phases):**
1. **Density pass**: accumulate neighbor contributions using SPH kernel
2. **Force pass**: compute pressure, viscosity, and surface tension forces
3. **Integration**: Euler step to update positions and velocities

**Multi-threading** (`fp_thread.*`):
- `fp_WorkerThreadManager` distributes particle ranges to worker threads
- Each phase is a synchronization barrier — all workers complete before the next phase starts
- Thread count scales to detected CPU cores (via `CoreDetection/`)

**Spatial neighbor search:**
- Particles sorted into grid cells based on position
- Neighbor pairs within the smoothing radius are cached per worker thread to avoid recomputation within a frame

**Glass container physics:**
- Cylindrical container with floor
- Elastic collision response when particles reach the boundary
- Glass density influences internal pressure computation

---

### Rendering: Three Techniques

All three renderers implement the same interface and can be switched at runtime from the GUI.

#### 1. GPU Raytracing (`fp_render_raytrace.*`)

The highest-quality technique:
- Splatted particles fill a 3D volume texture (64×128×64) with density values
- GPU shader (`fp_render_raytrace.fx`) raycasts through the volume
- Supports refraction (Fresnel term), environment mapping (cubemaps), and subsurface-like shading
- Requires DirectX 10

#### 2. Marching Cubes (`fp_render_marching_cubes.*`)

CPU-side isosurface extraction:
- Particle densities are stamped onto a voxel grid using a Gaussian kernel
- The marching cubes algorithm extracts the isosurface as a triangle mesh
- Vertex normals are computed and the mesh is lit with `fp_render_marching_cubes.fx`
- Works on DirectX 9 and 10

#### 3. Point Sprites (`fp_render_sprites.*`)

The cheapest technique:
- Each particle is rendered as a screen-space billboard quad
- Shader handles orientation and texture lookup
- No isosurface computation — useful for debugging particle distribution

#### Depth Peeling (`fp_depth_peeler.*`)

Used for order-independent transparency when rendering multiple transparent layers. Runs as a post-process pass over the main renderer output.

---

### Dual DirectX API Support

The codebase supports both DirectX 9 and DirectX 10:
- Device lifecycle is managed by DXUT callbacks (function pointers registered in `fp_app.cpp`)
- Renderers contain separate code paths for D3D9 vs D3D10 effects and resource management
- Shared physics and geometry generation is API-agnostic

---

### GUI (`fp_gui.*`)

Built on top of DXUT's optional GUI components. Controls allow runtime adjustment of:
- Rendering technique selection
- SPH parameters (viscosity, surface tension, etc.)
- Light positions and colors
- Camera reset

---

## Code Conventions

### Naming

- All project files and classes use the `fp_` prefix (e.g., `fp_Grid`, `fp_Particle`, `fp_WorkerThreadManager`)
- DXUT internals use the `DXUT` prefix — do not modify DXUT files
- Constants in `fp_global.h` use `FP_` uppercase prefix

### C++ Style

- Pre-C++11: no `auto`, range-based for, smart pointers, or lambdas
- `HRESULT` return values used throughout DirectX calls; always check with `FAILED()` or `V_RETURN()`
- RAII-style resource management: constructors allocate, destructors release
- Performance-critical math (kernel functions) is inlined in headers

### Shaders (HLSL `.fx`)

- Uses the DirectX Effects framework (`.fx` file format with `technique` blocks)
- Separate techniques for D3D9 and D3D10 within the same `.fx` file where needed
- Naming: `fp_<feature>` for variables/functions

### Commit Message Style

Short, imperative-mood messages. Examples from history:
```
Fixed: raytrace density instead of color field
Added VS2008 Project
Set particle count to 12*14*12
Optimized neighbor cache
```

---

## Important Files for Common Tasks

| Task | File(s) |
|---|---|
| Change simulation parameters | `fp_global.h` |
| Modify SPH physics | `fp_cpu_sph.cpp`, `fp_cpu_sph.h` |
| Change threading behavior | `fp_thread.cpp`, `fp_thread.h` |
| Modify rendering | `fp_render_raytrace.*`, `fp_render_marching_cubes.*`, `fp_render_sprites.*` |
| Edit shaders | `fp_render_*.fx`, `fp_depth_peeler.fx` |
| Add/change UI controls | `fp_gui.cpp` |
| Application startup / DX device setup | `fp_app.cpp` |
| Utility functions | `fp_util.cpp` |

---

## External Dependencies (Do Not Modify)

- **`DXUT/`** — DirectX Utility Toolkit, bundled verbatim. Do not modify these files.
- **`CoreDetection/`** — CPU topology detection library. Do not modify.
- **`Media/`** — Binary assets (textures, cubemaps). Update by replacing files.

---

## Notes for AI Assistants

- This is a **legacy Windows-only C++ codebase**. Do not suggest cross-platform abstractions, modern C++ features (C++11+), or non-Windows APIs unless explicitly asked.
- There is **no test suite** — changes must be validated by building and running the application.
- Do not modify files under `DXUT/` or `CoreDetection/`.
- When editing `.fx` shader files, be aware that DirectX Effects framework syntax differs from raw HLSL — both `technique` blocks and state objects are valid.
- Particle count and simulation scale are tightly coupled to voxel grid dimensions; changing one may require updating the other in `fp_global.h`.
- The development branch convention is `claude/<feature-name>`. All changes should be committed and pushed to the designated feature branch.
