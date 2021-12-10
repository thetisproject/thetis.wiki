Date/time of meeting 2021-12-10 11:00 GMT

[Previous meeting minutes](./Thetis-meeting-agenda-2021-11-26)

## Minutes

Present: Than, Stephan, David, Majdi, Mariana, Tuomas (minutes)

### Water level inversion (Tuomas)

Tuomas gave an update on Baltic Sea water elevation inversion. The default solver options (gmres with multiplicative fieldsplit) did not work for the adjoint solves, switched to gmres + ilu. Computation of the derivative takes about 4x the time of the forward run which is consistent with previous results. The L-BFGS-B optimization method from scipy does not seem very robust, David suggested trying the ROL or IPOpt interfaces of `pyadjoint`.

### Tsunami example (Joe)

Joe is preparing an example of inverse modeling of the Tohoku 2011 tsunami. Discussed including the bathymetry and tide gauge data in the Thetis repository.
 
### Mesh adaptation (Joe)

Joe has made progress with 2D mesh adaptation in PETSc side. Seems to work through the Firedrake pipeline as well. Largest outstanding issue is parallelization of the 2D adaptation method.

### Error estimators/indicators (Joe)

Joe is planning to include some a-posteriori error estimators in Thetis to be used as diagnostics as well as the target metric in mesh adaptation.

### Majdi's project

Majdi gave an overview of his plans on modeling the Bay of Bangladesh and the influence of mangrove trees on hydrodynamics and erosion.

## Date of next meeting

[2022-01-07 11:00 GMT](./Thetis-meeting-agenda-2022-01-07)