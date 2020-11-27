Date/time of meeting 2020-11-27 11:00 UTC (11:00 BST)

[Previous meeting minutes](./Thetis-meeting-agenda-2020-10-30)

# Minutes

Present: John Hill, David, Simon, Joe, Stephan, Mariana, Tuomas (minutes)

## Support for BDM2-DG1 discretization (Tuomas)

PR #227 adds `'bdm-dg'` element family to the 2D and 3D models; it gives BDM(n+1)-DG(n) velocity-pressure pair. At the moment, this does not work for quads as Firedrake's BDMCF element support is under development. It's also a bit unclear whether we want to use BMDCF velocity space on quads. The safe choice is `'rt-dg'` for quads and `'bdm-dg'` for triangles.

## Shallow water equations on the sphere (Tuomas)

Tuomas has been working on extending the 2D model on the sphere. With small modifications to the equations, seems to work with Hdiv velocity spaces, i.e. `'rt-dg'` or `'bdm-dg'`. Equal order DG, `'dg-dg'`, does not work. The spherical mesh must be embedded in 3D space, and one must use a coordinate space with degree >= 2. A PR is coming.

## 3D bottom friction parametrization (Tuomas)

The 3D bottom friction formulation can lead to incorrect results near the bottom with coarse mesh resolution.
Due to the way the bottom stress is implemented it can lead into a spurious velocity sign change near the bed.
Tuomas has a idea of a new bottom drag formulation which would fix this.

## SIPG parameter (Stephan)

For the diffusion operator we use the SIPS interior penalty method by Epshteyn and Riviere (2007). It involves a penalty term of the form sigma/L, where L is a length scale. Epshteyn and Riviere use the edge length which leads to complex definition of the correct penalty factor sigma. Stephan says one could use L=cell volume/facet area instead which is much simpler to compute.

## Automatic wetting and drying parameter (Joe)

PR #200 extends the 2D wetting-drying method to use automatically-computed, spatially-variable wetting-drying parameter.
John Hill reports that it has been working well in practice, and can therefore be merged.

## Jenkins status (Tuomas)

Github is currently rejecting Jenkins https certificates, and Firedrake/Thetis tests are not working. Tim is looking into it.

## Mariana's morphodynamics paper has been published

https://doi.org/10.1016/j.cageo.2020.104658

## Date of next meeting

[2020-12-11 11:00UTC (11:00BST)](./Thetis-meeting-agenda-2020-12-11)