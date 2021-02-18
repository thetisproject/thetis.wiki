Date/time of meeting 2021-02-05 11:00 UTC

[Previous meeting minutes](./Thetis-meeting-agenda-2021-01-22)


# Minutes

present: David, Stephan, Mariana, Simon, Joe, Lawrence

## Joe: Point discharge with diffusion example #230

Tuomas: Looks good, will review the PR.

## Mariana: Meander branch PR

Tuomas will take another look. Mariana will rebase on current master.

## Firedrake performance optimizations

Firedrake performance is likely to improve in the near future due to various performance optimizations so it's adviced to update frequently.
Especially assembly time is expected to go down which should impact the explicit 3D solver.

## New PETSc profiling tool

PETSc will shortly have new profiling tool which generates nice performance overview visualizations. Connor is working on it. More timers will be added to Firedrake to annotate all expensive operations.

## Jack Betteridge et al (2020) HDG [paper](https://doi.org/10.1016/j.jcp.2020.109948) [[arXiv](https://arxiv.org/abs/2004.09389)]

HDG discretization and AMG preconditioner for the shallow water on the sphere looks interesting for Thetis 2D. Extending the DG-DG discretization to sphere is an alternative development path to using the Compatible FE spaces. Would be interesting to implement and compare. It was suggested that we'd go through the paper in Firedrake's reading group in the near future (Lawrence is the point-of-contact).

## Stephan: Extending P1DG-P2 to 3D (non-hydrostatic)

Stephan is wondering what's the right 3D extension of the 2D P1DG-P2 velocity-pressure pair. Several issues: Finding the right 3D tensor product spaces, ensuring that horizontal velocity is strictly horizontal, and (later?) extending to spherical geometry. Discussion to be continued.

## Date of next meeting

[2021-02-19 11:00UTC](./Thetis-meeting-agenda-2021-02-19)