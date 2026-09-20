**English** | [中文](zh-where-to-go-next)

# Where to go next

You have been able to build PANGU, run Sod and identify the output. Next, you don't need to read from beginning to end according to the directory, choose the path according to your own goals.

## I want to get familiar with the input and results

Complete in order:

1. [Modify input file](modify-an-input-file): Copy the input, change the grid and algorithm and verify it.
2. [Plot 1D results](plot-one-dimensional-results): Convert CSV into density, velocity and pressure curves.
3. [Input file structure](input-file-anatomy): Understand the responsibilities of each block.
4. [Output and history](outputs-and-history): Configure HDF5, restart and multiple output streams.

## I want to run a fluid problem

Read [Fluid Mechanics Module](hydrodynamics) first, and then select from the repository example:

- `sod.in`: one-dimensional shock wave;
- `linear_wave.in`: Smooth sound waves and errors;
- `hydro_advection.in`: isothermal advection and passive scalar;
- `blast.in`: 2D explosion, AMR, HDF5 and restart;
- `kh.in`, `rt.in`: two-dimensional fluid instabilities.

## I want to run MHD

Complete [Run the MHD study](run-an-mhd-example), and read [Magnetic Hydrodynamics](magnetohydrodynamics) and [Restricted Transport CT](constrained-transport). `mhd.b_face` in MHD has different meanings from the cell-centered output. Be sure to understand both before production calculations.

## I want to use more computing resources

- Multi-process: [MPI tutorial](run-with-mpi);
- Adaptive Grid: [AMR User Guide](adaptive-mesh-refinement);
- NVIDIA GPU: [GPU execution](gpu-execution);
- Long-term calculation: [restart tutorial](continue-from-restart).

## I want to understand the algorithm

Start with [Finite Volume Methods](finite-volume-method), then read Reconstruction, Riemann, Explicit Integration, and CT. Each concept page links to the corresponding input parameters and source code location.

## I want to develop new features

Start from [Source Tree Navigation](source-tree-tour). Adding an issue generator is usually a better first contribution than adding a new package. Format, unit, and regression tests related to the change should be run before submission.
