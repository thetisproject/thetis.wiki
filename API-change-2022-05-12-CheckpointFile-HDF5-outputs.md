In [PR316](https://github.com/thetisproject/thetis/pull/316) Thetis HDF5 outputs were updated to use Firedrake's [`CheckpointFile` output format](http://firedrakeproject.org/checkpointing.html#checkpointing-with-checkpointfile). These files contain the mesh and function space information and, unlike the old `DumbCheckpoint` files, can be read in with any number of processes.

All `*.h5` files in the repository have been migrated to `CheckpointFile` format. For the time being `solver_obj.load_state` method can still read in old `DumbCheckpoint` files by setting the `legacy_mode=True`. `DumbCheckpoint` format will be deprecated after 2023-01-01.

In addition, it is now possible to read in model state with `solver_obj.load_state` and reset all solver counters:

```
# load export 40 from directory 'outputs_spinup'
# start iteration from zero time/iteration/export
solver_obj.load_state(40, outputdir='outputs_spinup', iteration=0, t=0, i_export=0)
```