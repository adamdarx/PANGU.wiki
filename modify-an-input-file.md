**English** | [中文](zh-modify-an-input-file)

# Tutorial: Modify an input file

This tutorial copies the Sod input, increases the resolution from 128 to 256, and changes the reconstruction from DC to PLM. The goal is to learn controlled modifications rather than blindly changing parameters.

## 1. Copy the official sample

Execute in the repository root directory:

```sh
mkdir -p run-sod-plm
cp input/hydro/sod.in run-sod-plm/sod-plm.in
```

Edit `run-sod-plm/sod-plm.in` and modify three items:

```ini
<parthenon/mesh>
nx1 = 256

<parthenon/meshblock>
nx1 = 64

<hydro>
reconstruct = plm
```

The global grid has 256 cells, and each MeshBlock has 64 cells, so four blocks will be established. PLM uses limited linear reconstruction, which has lower dissipation in the smooth area than DC, and requires at least two ghost cells; the original input `nghost=2` has been satisfied.

## 2. Verify before running

```sh
build-serial/src/pangu --check-input -i run-sod-plm/sod-plm.in
```

Don't skip this step. If mistakenly written as `recontruct`, strict parameter mode will give `Unknown parameter <hydro>/recontruct` instead of silently using the default value.

## 3. Run the modified version

```sh
cd run-sod-plm
../build-serial/src/pangu -i sod-plm.in
```

The Mesh structure in the log should show four MeshBlocks. The final CSV has 257 rows: a header row and 256 cells.

```sh
wc -l pangu-hydro-final.csv
```

## 4. Predict and observe differences

Higher resolutions and PLM generally result in sharper edges at contacts, shocks, and rarefaction waves, but are still limited by the limiter near the discontinuities and do not achieve the ideal second-order accuracy on smooth functions. The time step will also become smaller because the cell width is halved; the total cycle will increase significantly.

## 5. Don’t change too many factors at the same time

Only change one major factor at a time when doing numerical comparisons, preserving: input files, PANGU/Parthenon commits, build options, and run commands. If you change the resolution, reconstruction, Riemann, CFL and bounds at the same time, you won't be able to tell where the difference comes from.

## Further practice

- Keep 256 cells and change `rsolver` to `hllc`;
- Increase `nghost` to at least 3 when using `ppm`;
- Change `tlim` to 0.1 and observe that the wave system has not yet reached the original final state position.

For algorithm limitations, see [Numerical Methods Reference](numerical-method-reference).
