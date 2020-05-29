Date/time of meeting 2020-05-29 13:00 UTC (14:00 BST)

[Previous meeting minutes](./Thetis-meeting-agenda-2020-05-04)

# Present

David Ham, Stephan Kramer, Tuomas Karna, Matt Piggott, Joe Wallwork


# Minutes

## Portable HDF5 outputs (Tuomas)

* Need 2 kinds: checkpoints to restart and to save state in native FS for postproc; binary which can be shared with users / used in model intercomparisons etc, e.g. netCDF or XDMF.
* vtk uses a lot of memory (it includes mesh) and creates a lot of files.
* HDF5 + metadata could look like ugrid, which ocean modelling community finds desirable.
* DH: XDMF is lossy, whereas we want lossless for the checkpointing side.
* SK: to reduce memory consumption of vtk, could save multiple fields to each file and/or project into low order spaces



## Adjoint related issues (Stephan)




## Linear SW (Joe)