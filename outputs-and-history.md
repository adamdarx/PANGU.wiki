**English** | [中文](zh-outputs-and-history)

# Output and History

Each `<parthenon/outputN>` block is an independent output stream. You can write history, field data and restart at the same time and set different frequencies for them.

## Output type

| `file_type` | Suffix | Purpose | Whether HDF5 is required |
|---|---|---|---|
| `hst` | `.hst` | Few global statistics change over time | No |
| `hdf5` | `.phdf`, often accompanied by `.xdmf` | Block field data analysis | Yes |
| `rst` | `.rhdf` | Full independent-state recovery | Yes |

OpenPMD is explicitly disabled in the PANGU build, so this wiki does not describe Parthenon's OpenPMD capabilities as currently available output for PANGU.

## A complete example

```ini
<parthenon/output1>
file_type = hdf5
dt = 0.01
variables = hydro.cons,hydro.prim,hydro.fofc

<parthenon/output2>
file_type = rst
dt = 0.05

<parthenon/output3>
file_type = hst
dt = 0.005
```


`dt` is triggered by simulation time, `dn` is triggered by cycle, and only one of the same block is selected. Setting `dt` and `dn` to negative numbers disables an output block that remains in the template.

## History content

Hydro automatically registers mass, three-dimensional momentum, energy at ideal EOS and number of FOFC units. MHD additionally registers up to `|divB|`. History is a small number after volume weighting or global reduction, suitable for monitoring, but not enough to reconstruct the spatial structure.

## HDF5 variable selection

`variables` uses the registration field name:

```ini
variables = mhd.cons,mhd.prim,mhd.b_cell,mhd.divb
```

If you are not sure about the field name, check [Output Field Reference](output-field-reference). Field output can contain derived fields; restart forces Independent/Restart fields to be saved and uses simulated native precision.

## Cost of output frequency

Overdense output increases storage and I/O waits, especially for 3D MPI calculations. First estimate the size of a single snapshot and the number of snapshots; the restart frequency is determined by the acceptable recalculation time, the analysis snapshot is determined by the scientific time scale, and the history can be denser.

## Temporary triggering and final output

Parthenon supports creating `output_now` in the running directory to trigger an immediate output; when receiving a wall clock limit signal or `-t HH:MM:SS`, it will try to write `final` output and exit. The `now`/`final` tag may be overwritten when triggered subsequently and cannot replace the regular checkpoint strategy.

See [Output File Overview](output-file-overview) for file details.
