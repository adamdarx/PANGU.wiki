**English** | [中文](zh-run-an-mhd-example)

# Tutorial: Running Brio–Wu MHD Shock Tube

Brio–Wu is a one-dimensional magnetic fluid shock tube. It evolves the fluid conservation quantity and the face-center magnetic field at the same time, and is the shortest path into PANGU CT MHD. Minimal Serial build to run history and final state CSV.

## 1. Verify configuration

Execute in the repository root directory:

```sh
build-serial/src/pangu --check-input -i input/mhd/brio_wu.in
```

Input uses ideal EOS, `gamma=2`, PLM, HLLE, CFL 0.3 and RK2. The initial longitudinal magnetic field is `B1=0.75`, and the transverse magnetic field jumps from `+1` on the left to `-1` on the right.

## 2. Do a short run first

```sh
mkdir -p run-brio-wu
cd run-brio-wu
../build-serial/src/pangu -i ../input/mhd/brio_wu.in \
  parthenon/time/tlim=0.01 \
  parthenon/output1/dt=1.0
```

Verified configuration arrives at `t=0.01` at approximately 16 cycles. After success, `pangu-mhd-final.csv` is generated; the history interval in the input is temporarily overwritten to 1.0, so you only need to pay attention to the final state.

## 3. Check magnetic field divergence

```sh
head -n 2 pangu-mhd-final.csv
```

The MHD CSV contains, in addition to density, velocity, and pressure, `B1`, `B2`, `B3`, and `divB`. You can check the maximum absolute divergence with the following Python single line:

```sh
python3 -c "import csv; r=list(csv.DictReader(open('pangu-mhd-final.csv'))); print(max(abs(float(x['divB'])) for x in r))"
```


`divB` for the one-dimensional CT problem should be close to the machine rounding error. Don't misunderstand that `divB` is small to mean that the entire solution must be correct, it only verifies part of the divergence-free constraint.

## 4. Run full input

Remove the short override of the command line to advance to `t=0.1`:

```sh
../build-serial/src/pangu -i ../input/mhd/brio_wu.in
```

New runs will overwrite lightweight output with the same name. To preserve short runs, create different `run-*` directories for different experiments.

## 5. Further selection

- `input/mhd/cpaw.in`: Smooth circularly polarized Alfvén wave, suitable for convergence testing;
- `input/mhd/field_loop.in`: Two-dimensional magnetic field ring advection, suitable for checking CT and multi-block communication;
- `input/mhd/orszag_tang.in`: Two-dimensional nonlinear vortex interaction with shock waves.

Next step: [Magnetohydrodynamics Module](magnetohydrodynamics) and [Confined Transport CT](constrained-transport).
