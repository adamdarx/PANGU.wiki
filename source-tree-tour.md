**English** | [中文](zh-source-tree-tour)

# Source-tree tour

PANGU runtime code is in `src/`, official plugins in `plugins/`, canonical inputs in `input/`, and tests in `tst/`. Parthenon is a separate submodule.

```text
src/
├── main.cc                 CLI and ParthenonManager
├── app/                    input compatibility and registries
├── driver/                 task assembly and extension interfaces
├── estimator/              build-time timestep models
├── geometry/               static, dynamic, and synchronized geometry
├── hydro/, mhd/            fluid packages and task contributions
├── reconstruct/, riemann/  numerical-method registries
├── relativity/, z4c/       relativistic physics and dynamical spacetime
├── pgen/                   core problem generators and boundaries
├── plugin/                 discovery, dependency checks, registration
├── pangu/plugin_api/       public plugin interface
├── srcterms/, eos/, units/ source terms, EOS, and units
plugins/                    six official source plugins
```

A run passes from `main.cc` through parameter normalization, problem lookup, package initialization, and task assembly; Parthenon owns Mesh, MPI, AMR, output, and restart lifecycle. Reconstruction and Riemann algorithms are declared in central registries rather than repeated branches.
