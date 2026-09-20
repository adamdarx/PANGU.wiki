**English** | [中文](zh-plugins)

# Plugin overview

PANGU builds optional physics modules as source plugins. CMake discovers plugins, and startup resolves dependencies, capabilities, and conflicts. GPU kernels remain statically compiled; device code uses neither dynamic libraries nor virtual dispatch.

| Plugin | Capability | Required dependency | Main limitation |
|---|---|---|---|
| `diffusion` | Thermal diffusion and shared diffusion operator | None | Unsplit integration only |
| `ohmic` | Ohmic resistivity | `diffusion>=1.0,<2.0` | Requires MHD |
| `viscosity` | Isotropic kinematic viscosity | `diffusion>=1.0,<2.0` | Requires a fluid package |
| `electron` | Electron-entropy transport and dissipative heating | None | Requires relativistic MHD |
| `radiation_cooling` | Target-thickness radiation cooling | None | Requires GRMHD; conflicts with electron and radiation transport |
| `radiation_transport` | Discrete-angle radiation transport | None | Requires Minkowski Hydro; conflicts with radiation cooling |

## Enabling plugins

```ini
<plugins>
enabled = ohmic,viscosity
```

List only direct requirements. The registry adds `diffusion` and initializes `diffusion → ohmic/viscosity` in topological order. Startup logs distinguish `requested` plugins from transitive `dependency` entries.

```bash
build/src/pangu --list-plugins
```

## External plugins

```bash
cmake -S . -B build-plugin \
  -DPANGU_PLUGIN_PATHS="/path/to/plugin;/path/to/plugin-collection"
```

Each plugin contains `plugin.cmake`, a registration header, and the sources named by its manifest. CMake rejects duplicate names, missing or incompatible dependencies, dependency cycles, and incompatible Plugin API major versions. Plugins are portable source packages and must be rebuilt after changing the compiler, Kokkos backend, MPI implementation, or GPU architecture.

Conflicts are rejected before Mesh construction, preventing duplicate updates by plugins that own the same energy accounting or complete stage graph.
