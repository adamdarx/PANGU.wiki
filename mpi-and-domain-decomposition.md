**English** | [中文](zh-mpi-and-domain-decomposition)

# MPI and zone decomposition

Parthenon assigns MPI work by MeshBlock. The physical kernel of PANGU is calculated within the block, and Parthenon is responsible for ghost, flux correction and cross-rank communication.

## The number of blocks determines the basic parallelism

For a uniform two-dimensional grid, the number of root blocks is roughly:

```text
(mesh nx1 / meshblock nx1) × (mesh nx2 / meshblock nx2)
```

128×64 global grid, 64×32 block size results in four blocks. Two ranks can each get about two blocks, and four ranks can each get about one block. Having more ranks than blocks does not produce effective strong scaling.

AMR will dynamically increase/decrease blocks, and load balancing can change ownership. The `nbtotal` history column and the Mesh structure in the log can help observe the number of blocks.

## Build consistency

Compile using MPI wrapper:

```sh
cmake -S . -B build-mpi \
  -DCMAKE_CXX_COMPILER=mpicxx \
  -DPANGU_ENABLE_MPI=ON \
  -DPANGU_ENABLE_HDF5=OFF
```

If you use HDF5 simultaneously, you must ensure that HDF5 is compatible with the MPI ABI used for compilation/launching. Serial HDF5 may link, but is not suitable for the intended parallel I/O.

## Startup and coverage

```sh
mpiexec -n 4 build-mpi/src/pangu -i input/mhd/field_loop.in
```

On the cluster, use `srun` recommended by the scheduler instead. Command line overrides are passed to all ranks, do not provide different inputs for different ranks.

## Correctness and performance are checked separately

First compare the time/cycle, fields and constraints of the same input with 1 or 2 ranks to confirm that the decomposition does not change the results, and then test the strong/weak expansion. Performance testing should record rank number, threads/rank, block layout, compilation type, CPU binding and whether output is on.

## FAQ

- Launcher different from compilation MPI: initialization failed or hung.
- Insufficient number of blocks: process is idle or program refuses layout.
- Each block is too small: ghost/communication accounts for too high a share.
- MPI+HDF5 mismatch: Output stage failed.
- Overwriting of dense snapshots in network file systems: calculations appear to be "stuck".

For the introductory operation, see [MPI Tutorial](run-with-mpi).
