**English** | [中文](zh-plot-one-dimensional-results)

# Tutorial: Plotting 1D results

This tutorial uses the Python standard library to read a CSV and plot the density, velocity, and pressure of Sod using Matplotlib. The PANGU ontology does not depend on Matplotlib; it is used only for post-processing.

## Preconditions

You have completed the Sod tutorial and there is `pangu-hydro-final.csv` in the current directory `run-sod/`. Check Python:

```sh
python3 --version
python3 -c "import matplotlib; print(matplotlib.__version__)"
```

If the second step fails, install Matplotlib in your own Python environment; do not create the environment directory in the source tree.

## Create drawing script

Create a new `plot_sod.py` in `run-sod/` with the following content:

```python
import csv
import matplotlib.pyplot as plt

with open("pangu-hydro-final.csv", newline="", encoding="utf-8") as stream:
    rows = list(csv.DictReader(stream))

x = [float(row["x"]) for row in rows]
density = [float(row["density"]) for row in rows]
velocity = [float(row["velocity1"]) for row in rows]
pressure = [float(row["pressure"]) for row in rows]

fig, axes = plt.subplots(3, 1, sharex=True, figsize=(7, 8))
axes[0].plot(x, density)
axes[0].set_ylabel("density")
axes[1].plot(x, velocity)
axes[1].set_ylabel("velocity1")
axes[2].plot(x, pressure)
axes[2].set_ylabel("pressure")
axes[2].set_xlabel("x")
fig.tight_layout()
fig.savefig("sod.png", dpi=160)
```

run:

```sh
python3 plot_sod.py
ls -lh sod.png
```

## How to read pictures

The density curve contains rarefaction waves, contact discontinuities, and shock waves; velocity is positive after the wave; pressure is continuous across contact discontinuities. If the entire curve is still the initial left and right constants, the initial state file may have been read or the run ended at `t=0`. In the event of NaN, negative density, or negative pressure, you should first check whether the run completed normally.

## Compare two runs

Change the file name in the script to a command line parameter, or read in the CSV from another run and use different line styles to overlay it. When comparing different grids, do not directly subtract row by row because the number of coordinates is different; first interpolate to common coordinates or calculate the error separately from the analytical solution.

The HDF5 field data has a different structure, see [Reading output using Python](reading-output-with-python).
