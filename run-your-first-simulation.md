**English** | [中文](zh-run-your-first-simulation)

# Run the first simulation

This tutorial uses `input/hydro/sod.in` to run a 1D Sod shock tube. This problem develops rarefaction waves, contact discontinuities, and shock waves after an initial discontinuity and is ideal for confirming that the compressible fluid solver is working.

## Preconditions

- [Installation and Build](install-and-build) completed.
- `build-serial/src/pangu --check-input -i input/hydro/sod.in` returns PASS.
- Currently located in the PANGU repository root directory.

## 1. Create an independent running directory

```sh
mkdir -p run-sod
cd run-sod
```

An independent directory can avoid outputting contaminated source code, and also prevent experiments with different parameters from covering each other. `run-*` has been ignored by the repository.

## 2. Start calculation

```sh
../build-serial/src/pangu -i ../input/hydro/sod.in
```

After startup, the registered variables will be displayed first, and then `Setup complete, executing driver...` will appear. The key quantities in each row's progress are:

```text
cycle=12 time=2.1144e-02 dt=1.5625e-03 ...
```

- `cycle`: Number of completed discrete time steps;
- `time`: current physical time;
- `dt`: current time step;
- `zone-cycles/wsec_step`: The throughput rate of this step is only used for performance observation.

This input should run to `time=0.2` on the canonical configuration, with a typical end of cycle 135. Different compilers and floating-point summation orders may make the performance numbers vary, but should not change the stopping target.

## 3. Confirm completion

Last appears on success:

```text
Driver completed.
time=2.00e-01 cycle=135
tlim=2.00e-01 nlim=10000
```

The exit code should be 0. Check the file using the following command:

```sh
ls -lh
```

You should see:

- `sod.out1.hst`: global mass, momentum, energy and number of FOFC units recorded over time;
- `pangu-hydro-final.csv`: One-dimensional coordinates of the final state, density, velocity and pressure.

## 4. Do a quick physical check

```sh
tail -n 1 sod.out1.hst
head -n 3 pangu-hydro-final.csv
```

The final state mass of history is about `0.5625`, the x-momentum is about `0.18`, and the total energy is about `1.375`. Since the x boundary is an outflow, the momentum can change due to the work done by the pressure on the boundary; mass and total energy are maintained in this test. The first line of CSV is the field name, and the subsequent 128 lines correspond to the 128 cell centers.

If the program does not complete, retain the terminal output and run directory, and go to [Diagnosis failed run](diagnose-a-failed-run).

Next step: [Understanding the first output](understand-your-first-output).
