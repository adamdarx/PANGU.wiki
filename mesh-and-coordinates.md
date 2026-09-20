**English** | [中文](zh-mesh-and-coordinates)

# Grid and coordinates

PANGU The current stable problem uses a uniform Cartesian grid of Parthenon. The global Mesh describes the physical domain, and the MeshBlock slices it into schedulable, communicable, and refinable chunks.

## How to determine the dimensions

When the number of global cells in a direction is greater than 1, this direction participates in spatial update. Typical one-dimensional input is still `nx2=1`, `nx3=1`; two-dimensional input is `nx1,nx2>1` and `nx3=1`.

```ini
<parthenon/mesh>
nx1 = 128
x1min = 0.0
x1max = 1.0
nx2 = 64
x2min = -0.5
x2max = 0.5
nx3 = 1
x3min = -0.5
x3max = 0.5
```

Uniform x1 cell width is `(x1max-x1min)/nx1`. `x,y,z` in CSV is the cell center; `mhd.b_face` of MHD is located in the corresponding cell face.

## Global grid and block size

```ini
<parthenon/meshblock>
nx1 = 64
nx2 = 32
nx3 = 1
```

The 128×64 global mesh in the above example will form 2×2=4 root MeshBlocks. Both MPI and the GPU work granularity are affected by block layout. When conducting performance experiments, first ensure that each rank has at least one block and keep the physical settings of the problem unchanged.

## Ghost zone

`nghost` is the number of ghost layers at the edge of each block. Currently DC and PLM of Hydro/MHD require at least 2, and PPM/PPMC require at least 3. More ghosts increase memory and communication and do not automatically improve accuracy.

## AMR level

```ini
refinement = adaptive
numlevel = 2
```


`numlevel=2` allows the root layer to be added to a finer layer. PANGU Hydro/MHD currently uses density gradient to determine refine/derefine, and Parthenon is responsible for tree structure, data migration, restriction/prolongation and flux correction. See [Adaptive Grid](adaptive-mesh-refinement) for details.

## Grid selection suggestions

1. Start with a coarse mesh to confirm input and physics behavior.
2. Check whether the quantity of interest converges using at least three resolutions.
3. Don’t just increase global cells while keeping a fixed single block, resulting in too large blocks and insufficient parallelism.
4. Synchronously increase `nghost` for PPM/PPMC.
5. Cell center, range, block layout sensitive options and initial value sampling must be unified when comparing different programs.

See [Initial and Boundary Conditions](initial-and-boundary-conditions) for boundary configuration.
