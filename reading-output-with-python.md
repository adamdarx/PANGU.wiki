**English** | [中文](zh-reading-output-with-python)

# Reading output with Python

CSV files work with the standard library. For Parthenon HDF5, use `parthenon_tools.phdf`, which understands blocks, coordinates, ghosts, and topology.

```sh
export PYTHONPATH="$PWD/parthenon/scripts/python/packages/parthenon_tools:$PYTHONPATH"
```

```python
from parthenon_tools.phdf import phdf
data = phdf("run-blast/blast.out1.final.phdf")
print(data.Time, data.NCycle, data.NumBlocks, data.MaxLevel)
print(data.Variables)
rho = data.Get("hydro.prim", flatten=False, interior=True)
```

Read native face topology with:

```python
bface = data.Get("mhd.b_face", flatten=False, interior=True,
                 average_to_cell_centers=False)
```

Check file existence, time/cycle, variable names, finite values, and array shape before analysis. Sort time series by metadata, and locate AMR data with block bounds and levels rather than concatenating blocks.
