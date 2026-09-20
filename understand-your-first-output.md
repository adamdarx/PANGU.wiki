**English** | [中文](zh-understand-your-first-output)

# Understand the first output

After completing the Sod tutorial, there is a history file over time and a final state CSV in `run-sod/`. The two answer different questions: history is used to observe global quantities and running trajectories, and CSV is used to view spatial structures.

## History file

Open the file header:

```sh
head -n 4 sod.out1.hst
```

A typical header is:

```text
# [1]=time [2]=dt [3]=cycle [4]=nbtotal [5]=hydro_mass ...
```

| Column | Meaning |
|---|---|
| `time` | Current simulation time |
| `dt` | The time step at which this row was written |
| `cycle` | Time step number |
| `nbtotal` | Current total number of MeshBlocks; AMR may change during operation |
| `hydro_mass` | Volume weighted total mass |
| `hydro_momentum_1..3` | Total momentum in three directions |
| `hydro_energy` | Total energy under ideal EOS |
| `hydro_fofc_cells` | Number of units triggering first-order flux correction in this statistics |

`dt = 0.02` of `<parthenon/output1>` in the input means requesting history output according to physical time intervals. The actual row time may be slightly later than an integer multiple because normal output occurs after completing one time step.

## Final state CSV

```sh
head -n 5 pangu-hydro-final.csv
wc -l pangu-hydro-final.csv
```

The CSV header is:

```text
x,y,z,density,velocity1,velocity2,velocity3,pressure
```

The total number of rows should be 129: a row header plus 128 cells. `x` is the cell center, not the cell face. The Sod problem only varies along x, so `y=z=0`, the lateral velocity is zero.

The final state CSV is a lightweight analysis file produced by the problem callback of PANGU, not the general Parthenon output. Multidimensional fields, arbitrary variables, and intermediate moments should be output using HDF5; see [Field Output File](field-output-files) for details.

## How to read warnings in logs

The run may prompt that a "desired field" is not given, for example, `numlevel` is missing from a non-AMR input. This type of warning does not equal failure. True failures usually have a `PANGU fatal error`, `PARTHENON_FAIL`, or non-zero exit code. Don't judge the result just by whether a warning occurs. You should also check the final `Driver completed`, target time/cycle and output file.

## Next step

- Want to see a spatial profile: [Plot 1D results](plot-one-dimensional-results).
- Want to understand each paragraph of input: [Input file structure](input-file-anatomy).
- Want to keep multiple field snapshots: [Output and history](outputs-and-history).
- Want to check mass and energy: [Check conserved quantities](checking-conservation).
