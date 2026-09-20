**English** | [中文](zh-history-files)

# History files

History is a plain-text time series with commented column names followed by one row per output time.

```python
import numpy as np
data = np.loadtxt("sod.out1.hst", comments="#")
time, dt = data[:, 0], data[:, 1]
cycle = data[:, 2].astype(int)
```

Parse the header rather than hard-coding long-lived column indices. Hydro commonly reports mass, three momentum components, ideal-EOS energy, and FOFC cells. MHD additionally reports `mhd_max_abs_divb`. Changes can arise from boundaries, sources, floors, FOFC, AMR, discretization, or bugs; derive the control-volume budget before declaring nonconservation. Text precision is insufficient for roundoff-level equality tests.
