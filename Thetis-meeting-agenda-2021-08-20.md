Date/time of meeting 2021-08-20 11:00 BST

[Previous meeting minutes](./Thetis-meeting-agenda-2021-08-06)

## Minutes

Present: Joe, Stephan, Anastasia, Tuomas (minutes)

* [Advection-diffusion-reaction](https://github.com/thetisproject/thetis/pull/259) (Joe)

Joe presented his PR for doing coupled tracers. At the moment this only supports Crank-Nicolson time integrators, but other implicit methods could be supported in the future as well. Doing Picard iterations for the reaction terms requires some additional arguments to time integrator `advance` method - for this purpose we could overload the `advance` method.

* HLES/LES in 2D (Stephan)

Stephan was asking about Smagorinsky viscosity formulations for LES. Thetis currently implements the "geophysical" formulation with 2D deformation rate. In engineering LES applications, however, a more generic formulation is used. Tuomas will add the flow around cylinder example to the repository to be used as a test case. 

* Simple 2D adjoint examples (Tuomas)

Tuomas is planning to implement simple adjoint examples for friction and initial condition optimization. Firedrake's 0D mesh could be used to implement point evaluation (Joe has examples). The optimization probably needs some form of regularization, Simon has worked on that.

* Thetis-SWAN coupling (Anastasia)

Anastasia gave an update on coupling the SWAM wind wave model with Thetis. Currently investigating ways to call Fortan routines from Python. Parallel version of SWAN uses ADCIRC to handle the parallel decomposition.

## Date of next meeting

[2021-09-03 11:00 BST](./Thetis-meeting-agenda-2021-09-03)