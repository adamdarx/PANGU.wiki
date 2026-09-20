**English** | [中文](zh-glossary)

# Glossary

| Term | Definition |
|---|---|
| AMR | Adaptive Mesh Refinement |
| CFL | Explicit timestep condition from wave speed and cell scale |
| Conserved | Density, momentum density, total energy, or another updated conserved quantity |
| CT | Constrained Transport using face B and edge EMFs |
| Derived | Field recomputed from independent state |
| EOS | Equation of State |
| EMF | Electromotive force, related to `-v×B` in ideal MHD |
| FOFC | First-Order Flux Correction using DC and LLF near bad candidates |
| Ghost zone | Extra cells around a block for stencils and boundary exchange |
| Independent | State advanced, communicated, and restored from restart |
| MeshBlock | Parthenon's unit of scheduling, communication, and AMR |
| Package | Runtime registration of fields, parameters, metadata, and callbacks |
| PHDF | Parthenon HDF5 analysis output (`.phdf`) |
| Primitive | Density, velocity, pressure, and related physical variables |
| Reconstruction | Estimation of left/right face states from cell averages |
| Restart/RHDF | Checkpoint state used to resume (`.rhdf`) |
| Topology | Cell, Face, Edge, or another discrete data location |
