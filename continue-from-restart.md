**English** | [中文](zh-continue-from-restart)

# Tutorial: Resume from restart

The restart file saves the grid, time, input, and independent variables labeled Restart. HDF5 restart of PANGU uses `.rhdf` and needs to enable HDF5 when building.

## 1. Build HDF5 version

The following example closes MPI to facilitate local learning; your HDF5 installation must be found by CMake.

```sh
cmake -S . -B build-hdf5 \
  -DCMAKE_BUILD_TYPE=Release \
  -DPANGU_ENABLE_MPI=OFF \
  -DPANGU_ENABLE_HDF5=ON
cmake --build build-hdf5 -j2
```

If HDF5 is at a non-standard path, add `-DHDF5_ROOT=/path/to/hdf5`.

## 2. Generate a restart

`input/hydro/blast.in` already contains HDF5, restart, and history output. To shorten the tutorial, overlay the grid and terminate the time:

```sh
mkdir -p run-blast-restart
cd run-blast-restart
../build-hdf5/src/pangu -i ../input/hydro/blast.in \
  parthenon/mesh/refinement=none \
  parthenon/mesh/nx1=16 parthenon/mesh/nx2=16 \
  parthenon/meshblock/nx1=16 parthenon/meshblock/nx2=16 \
  parthenon/time/tlim=0.01 \
  parthenon/output1/dt=0.01 \
  parthenon/output2/dt=0.01
```

Check after completion:

```sh
ls *.phdf *.rhdf *.hst
```

`.phdf` is used for analysis and `.rhdf` is used for recovery; the two cannot be mixed.

## 3. Continue from the last restart

First confirm the actual file name and then execute:

```sh
../build-hdf5/src/pangu -r blast.out2.final.rhdf \
  parthenon/time/tlim=0.02
```

Different Parthenon versions may have slightly different naming of final restart, so don't blindly copy the file name. `-r` reads the original input and status from restart, and the subsequent `parthenon/time/tlim=0.02` overwrites the new stop time.

The log should clearly identify restart and continue from the saved non-zero time/cycle rather than regenerating the initial value from `time=0`.

## 4. Security check

- Do not change the Mesh physical extent or MeshBlock size; restart reader will reject inconsistent meshes.
- Use physical package and variable layout compatible with writing files.
- Copy the critical restart before continuing; the output count of the same name is restored by the information in restart, but error overrides may still occur.
- For production calculations, compare the fields of "continuously running to the end" and "resuming to the end after interruption" with history.

For a more complete description, see [Restart and checkpoint](restart-and-checkpoint).
