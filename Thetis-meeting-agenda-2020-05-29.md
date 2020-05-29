Date/time of meeting 2020-05-29 13:00 UTC (14:00 BST)

[Previous meeting minutes](./Thetis-meeting-agenda-2020-05-04)

# Present

David Ham, Stephan Kramer, Tuomas Karna, Matt Piggott, Athanasios Angeloudis, Mariana Clare, Joe Wallwork


# Minutes

## Portable HDF5 outputs (Tuomas)

* TK: Need 2 kinds: checkpoints to restart and to save state in native FS for postproc; binary which can be shared with users / used in model intercomparisons etc, e.g. netCDF or XDMF.
* TK: vtk uses a lot of memory (it includes mesh) and creates a lot of files.
* TK: HDF5 + metadata could look like ugrid, which ocean modelling community finds desirable.
* DH: XDMF is lossy, whereas we want lossless for the checkpointing side.
* SK: to reduce memory consumption of vtk, could save multiple fields to each file and/or project into low order spaces



## Adjoint related issues (Stephan)

* SK has been chasing bugs in pyadjoint. Asked about progress with adjoint for interpolate.
* DH: Firedrake `Interpolator` object already has interpolation matrix. You get it by passing an expression with an argument. The adjoint is just the transpose.
* SK: vector constants are not currently working as they due to an issue with the R space.


## Linear SW (Joe)

* Noticed `use_nonlinear_equations` option to Thetis shallow water solver doesn't actually give linear equations, but just drops the nonlinear advection term.
* SK: The `DepthExpression` is also modified under the hood, so the only nonlinearities come from additional terms such as quadratic drag.

# Next meeting

Date/time of meeting 2020-06-12 13:00 UTC (14:00 BST)

[Wiki page](./Thetis-meeting-agenda-2020-06-12)