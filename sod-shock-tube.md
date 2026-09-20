**English** | [中文](zh-sod-shock-tube)

# Tutorial: Sod Shock Tube

This tutorial goes beyond just launching the program; it also takes you through connecting inputs, numerical methods, and results. Expect 10–15 minutes; just use a minimal Serial build.

## Learning Objectives

After completion you will be able to: identify the grid settings for a one-dimensional problem; understand the left and right states; know where DC, HLLE, RK2 and CFL are configured; judge whether the operation is reasonable from the history and CSV.

## 1. Verify input

Execute in the repository root directory:

```sh
build-serial/src/pangu --check-input -i input/hydro/sod.in
```


`Input validation: PASS` indicates that the block, parameter name, algorithm combination, and ghost zone requirements have been passed, but the simulation has not yet advanced.

## 2. Read key settings

`input/hydro/sod.in` defines:

- x range `[-0.5, 0.5]`, 128 cells, two 64-cell MeshBlocks;
- outflow at both ends of x, degenerate y/z direction periodic;
- Ideal gas `gamma=1.4`;
- Piecewise constant reconstruction `dc`, HLLE Riemann solver, RK2;
- The initial discontinuity is at `x0=0`; left state `(rho,p,v)=(1,1,0)`, right state `(0.125,0.1,0)`;
- Run to `tlim=0.2`, history interval is 0.02.

## 3. Run

```sh
mkdir -p run-sod
cd run-sod
../build-serial/src/pangu -i ../input/hydro/sod.in
```

Verified baseline runs 135 cycles to `t=0.2`. The running `dt` decreases from about `2.64e-3` to about `1.43e-3` due to the change in the maximum local characteristic velocity after discontinuous evolution, and the CFL condition adjusts the time step accordingly.

## 4. Explain the final state structure

Use text to first check the data range:

```sh
head -n 2 pangu-hydro-final.csv
tail -n 2 pangu-hydro-final.csv
```

From left to right, you should see: the undisturbed area on the left, the rarefaction fan propagating to the left, the contact discontinuity, the shock wave propagating to the right, and the undisturbed area on the right. Density jumps across contact discontinuities, while pressure and velocity are continuous across the contact; this distinction is key to identifying the structure of the Sod solution.

## 5. Check global variables

```sh
tail -n 1 sod.out1.hst
```

The total mass of the formally configured final state is about `0.5625`, the x-momentum is about `0.18`, the total energy is about `1.375`, and `hydro_fofc_cells` is 0. A FOFC of 0 indicates that this robust configuration does not require first-order flux replacement to repair candidate bad states.

## 6. Try command line override

Go back to the root directory of the repository and create a short study:

```sh
cd ..
mkdir -p run-sod-short
cd run-sod-short
../build-serial/src/pangu -i ../input/hydro/sod.in \
  parthenon/mesh/nx1=64 \
  parthenon/meshblock/nx1=64 \
  parthenon/time/tlim=0.05
```

The command line `block/key=value` overwrites the input file. It is suitable for ad hoc scans; production configurations should copy the input and incorporate it into version management.

Next step: [Plot 1D results](plot-one-dimensional-results) or [Modify input file](modify-an-input-file).
