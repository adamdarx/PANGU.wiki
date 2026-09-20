**English** | [中文](zh-launch-mpi-jobs)

# Launch MPI jobs

Confirm that `mpirun`, `h5pcc`, and PANGU use the same OpenMPI installation, then check the input before launching:

```bash
build/src/pangu --check-input -i case.in
mpirun -np 4 build/src/pangu -i case.in
```

Allocate enough MeshBlocks for useful rank-level parallelism and avoid oversubscription unless testing. Under a scheduler, request ranks and resources from the scheduler and use the site's recommended launcher. Multi-GPU jobs normally use one rank per GPU and require host communication buffers at build time.
