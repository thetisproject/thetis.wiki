Date/time of meeting 2021-07-23 11:00 BST

[Previous meeting minutes](./Thetis-meeting-agenda-2021-07-02)

participants: Clara, Than, Joe, Stephan, Tuomas (minutes)

## Deprecate `solve_tracer` (Joe)

With new generic 2d tracer functionality the option `solve_tracer` is becoming redundant and should be removed in the future.
We could also remove options `tracer_source_2d` and `horizontal_diffusivity_2d` by moving them to the tracer options. Joe will work on this.

## Allow different timesteppers for 2D model (Joe)

Currently the same time stepper is used for all the tracers and shallow water equations.
[PR251](https://github.com/thetisproject/thetis/pull/251) allows to set them separately.
Implies some changes to the options API. There's some discussion on the solver parameters should be treated in the timestepper class.

## netCDF outputs for 2D fields [PR#255](https://github.com/thetisproject/thetis/pull/255)

Implemented a draft of 2D netCDF outputs. Supports P0, P1 and P1DG. Needs some changes to the way Firedrake is installed, looking into a generic fix. Also would need to decide the final netCDF metadata format, could perhaps adhere to the specification of some other model (e.g. MPAS, FESOM, SCHISM, FVCOM, Delft3D) although most of them only support FV fields.

## Coupling (Than)

Anastasia has been working with Thetis-SWAN coupling: Getting SWAN to work with the same mesh as Thetis (mesh format conversion) and building data structures to allow offline coupling. Preliminary results look good. For online coupling, has been looking into the BMI coupler (https://bmi.readthedocs.io/en/latest/) which supports C/Fortran/Python codes. Would need some changes in the Thetis time iteration interface. Ensuring the same parallel decomposition in both SWAN and Thetis would probably also need some work. Joe pointed out the [preCISE coupler](https://precice.org/index.html) which has already been coupled with FEniCS (c.f. this [paper](https://arxiv.org/abs/2103.11191)) as another possible option.

## EuroHPC call (Tuomas)

For this Academy of Finland call, Tuomas has looked into layered shallow water formulation for 3D modeling. Fully explicit DG formulation could bring significant speed-up, provided that strong scaling is sufficiently good.
 
## Date of next meeting

[2021-08-06 11:00 BST](./Thetis-meeting-agenda-2021-08-06)