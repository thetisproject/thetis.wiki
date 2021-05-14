Date/time of meeting 2021-04-16 11:00 BST

[Previous meeting minutes](./Thetis-meeting-agenda-2021-03-19)

# Minutes

## Jenkins permissions issue

Thetis tests have been failing due to user permission issues in the Firedrake container. Outlined a fix, Joe will test.

## Goal-oriented mesh adaptation eCSE project (Joe/Matt)

Joe discussed his eCSE project that got funded. Will implement adaptive mesh in Firedrake using X library.

## Previously discussed possible Thetis adjoint paper

We discussed the possible content and timeline of the Thetis adjoin paper. Stephan leads.

## Add Thetis to firedrake-zenodo?

Discussed possibility to support Thetis in firedrake-zenodo. Could add e.g. `--with-thetis` flag to bundle Thetis release in the Firedrake Zenodo record.

## Writing parallel netCDF with Firedrake

Tuomas is interested in writing parallel netCDF outputs. At the moment it seems that the netCDF4 library build by PETSc does not have parallel flag enabled. Plausibly just a matter of passing in the right configuration flags, Tuomas will look into it.

## Date of next meeting

[2021-05-14 11:00 BST](./Thetis-meeting-agenda-2021-05-14)