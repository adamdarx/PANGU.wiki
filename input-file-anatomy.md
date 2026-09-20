**English** | [中文](zh-input-file-anatomy)

#Input file structure

The PANGU input consists of `<block>` and `key = value`. Blank lines and content starting with `#` are used for reading and do not change the value. The most common blocks are explained below using Sod input.

## Jobs and PANGU Behavior

```ini
<parthenon/job>
problem_id = sod

<pangu>
strict_parameters = true
compatibility_mode = native
```


`problem_id` decision problem generator and Hydro/MHD package. Strict mode will reject unknown PANGU block/key and can catch spelling errors. `native` means using the PANGU/Parthenon native block; `translate` is used for limited AthenaK legacy-input compatibility.

## Global Grid

```ini
<parthenon/mesh>
refinement = none
nghost = 2
nx1 = 128
x1min = -0.5
x1max = 0.5
ix1_bc = outflow
ox1_bc = outflow
```


`nx1` is the number of root-grid cells in the entire x1 direction, `x1min/x1max` is the physical range, and `i/o` represents inner/outer respectively. 2D and 3D use corresponding x2/x3 parameters. Even if there is only one cell in a certain direction, the canonical input also explicitly writes the range and boundaries for easy reading and compatibility.

## MeshBlock

```ini
<parthenon/meshblock>
nx1 = 64
nx2 = 1
nx3 = 1
```

MeshBlock is a computation and communication block. There are 128 cells globally and 64 cells in each block, resulting in two root blocks. The global size in each direction should generally be divisible by the block size; too small a block will increase ghost/communication overhead, and too large a block will reduce parallelism.

## time

```ini
<parthenon/time>
integrator = rk2
tlim = 0.2
nlim = 10000
ncycle_out_mesh = 20
```

Operation stops when one of `tlim` or `nlim` is reached. `ncycle_out_mesh` controls how many cycles the Mesh structure is printed, not the field output frequency.

## Physics package

```ini
<hydro>
eos = ideal
gamma = 1.4
reconstruct = dc
rsolver = hlle
cfl = 0.4
fofc = true
```

Hydro and MHD each have parameter block. Do not substitute `<hydro>` for `<mhd>` in the MHD input. Algorithm combinations have constraints, for example, isothermal Hydro does not support HLLC.

## Problem parameters

```ini
<problem>
x0 = 0.0
density_left = 1.0
pressure_left = 1.0
density_right = 0.125
pressure_right = 0.1
```

Legal keys under the same `<problem>` name are interpreted by the problem generator. Different `problem_id` will read different subsets.

## Output

```ini
<parthenon/output1>
file_type = hst
dt = 0.02
```

The number of output blocks is used to distinguish multiple independent output streams. `dt` is the simulation time interval; `dn` can be controlled by cycle, but only one frequency can be selected for the same block.

## Command line override

```sh
pangu -i case.in parthenon/time/tlim=0.05 hydro/cfl=0.2
```

The override only affects this run. The parameter name must be `block/key=value`, and block cannot be omitted. Formal experiments should save final input and complete commands.

See [Input Parameter Reference](input-parameter-reference) for the complete table.
