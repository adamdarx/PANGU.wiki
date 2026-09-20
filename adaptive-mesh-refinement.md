**English** | [中文](zh-adaptive-mesh-refinement)

# Adaptive mesh refinement (AMR)

AMR uses finer cells to cover areas of severe change, while retaining the coarse grid in other areas. PANGU Hydro/MHD provide density gradient marking, Parthenon manages trees, block migration, ghost, restriction/prolongation and coarse-fine flux corrections.

## Enable AMR

```ini
<parthenon/mesh>
refinement = adaptive
numlevel = 2
```


`numlevel=2` means the root layer plus a refinement layer. Each refinement increases the linear resolution by a factor of 2 in the active dimension.

Set the threshold in the physical block:

```ini
<hydro>
refine_tolerance = 0.15
derefine_tolerance = 0.02
```

The current criterion is the maximum directional component of the normalized center density gradient: if it exceeds the refine threshold, it is refined, if it is lower than the derefine threshold, it is recommended to refine, and it is maintained between the two. Hysteresis between the two thresholds reduces repetitive jitter.

## Learn from blast

`input/hydro/blast.in` uses 32×32 root grid, 16×16 block, and two layers of AMR. The canonical run is refined from four root blocks to 16 blocks. It also outputs HDF5 and restart, so the HDF5 build is required; without HDF5, the related output can be disabled on the command line:

```sh
build-serial/src/pangu -i input/hydro/blast.in \
  parthenon/output1/dt=-1 \
  parthenon/output2/dt=-1
```

## MHD Special Request

CT MHD In addition to the cell conserved quantity, there are also face B and edge EMF. The implementation uses average limits, MinMod shared prolongation, Tóth–Roe internal prolongation and edge EMF correction to maintain consistency with the coarse-fine interface. When evaluating MHD AMR you must also monitor `mhd_max_abs_divb`.

## Usage suggestions

1. First verify the problem and boundaries on a uniform grid.
2. Use the field map to check whether the refined area covers the target structure.
3. Scan the threshold to avoid permanent maximum refinement or frequent refine/derefine in the entire domain.
4. Compare the quantity of interest to a high-resolution uniform grid.
5. Record `nbtotal` and constraints over time.

For configuration steps, see [Configuration AMR](configure-amr).
