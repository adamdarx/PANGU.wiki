**English** | [中文](zh-common-analysis-recipes)

# Common analysis recipes

To locate the first failure, sort snapshots by internal Time and track nonfinite values, minimum density/pressure, maximum speed, and constraints; correlate the first threshold crossing with log `dt`, cycle, and block count.

For two runs on the same grid, first match time, cycle, coordinates, and field semantics, then compute

```text
L1   = mean(|a-b|)
L2   = sqrt(mean((a-b)^2))
Linf = max(|a-b|)
```

Use volume weights on nonuniform or AMR grids and absolute errors near zero. Estimate convergence with at least three resolutions using `p = log(e_h/e_{h/2}) / log(2)`. Discontinuities reduce global order; the name PPM does not imply a measured fourth-order solution.

Correlate FOFC and floors with strong discontinuities and monitor the maximum and location of `divB`, especially at block and AMR interfaces. Compare divergence only when the same discrete definition is used.
