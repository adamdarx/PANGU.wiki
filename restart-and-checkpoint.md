**English** | [中文](zh-restart-and-checkpoint)

# Restart and Checkpoint

Checkpoint is a recoverable state that is saved periodically during the run; restart is the process of rebuilding the mesh, variables, time, and input from that state and continuing to advance. PANGU uses Parthenon HDF5 restart file `.rhdf`.

## Write restart

`PANGU_ENABLE_HDF5=ON` must be used when building, add:

```ini
<parthenon/output2>
file_type = rst
dt = 0.1
```

restart automatically selects fields marked Independent or Restart metadata. Hydro saves at least `hydro.cons`; MHD saves both `mhd.cons` and the truly evolved face-centered `mhd.b_face`. The derived primitive, cell B and `divB` will be recalculated after recovery.

## Recovery command

```sh
build-hdf5/src/pangu -r /path/to/case.out2.00010.rhdf \
  parthenon/time/tlim=2.0
```

restart embeds the original input, so `-i` is not needed. You can overwrite the new `tlim` on the command line; if you give `-r` and `-i` at the same time, read the input in restart first, and then update/add parameters with the specified input.

## What content should not be changed at will?

- Mesh physical range and MeshBlock size;
- Physical package and independent variable layout;
- Precision, HDF5 format and incompatible code versions;
- Algorithm parameters that would change the semantics of the problem but are not documented.

Allowing change does not equate to being scientifically sound. It is generally safe to extend `tlim` and adjust the output frequency; it is generally unsafe to switch EOS or the number of variables.

## Verify recovery continuity

For important calculations, a shortened version of the test should be performed: path A runs continuously to the end; path B is restarted in the middle and reaches the same end after recovery. Compare final field, history, cycle/time and constraints. Even if the repository tests cover the representative paths, your own new physical and new versions will still need to be revalidated.

## Job Wall Clock Strategy

Set the restart interval to be less than a fraction of the queue wall clock, and use `-t HH:MM:SS` to reserve time for the program to write the final file. Don't just rely on the scheduler to force an instantaneous write to the file.

For the operation steps, see [Continue from restart](continue-from-restart).
