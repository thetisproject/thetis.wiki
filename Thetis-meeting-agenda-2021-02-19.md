Date/time of meeting 2021-02-19 11:00 UTC

[Previous meeting minutes](./Thetis-meeting-agenda-2021-02-05)

# Minutes

* Using bendy co-ordinates in thetis (Tuomas)
  - Using bendy elements reduces discretization error at boundaries in meander test
  - Using curved elements increases assembly cost. Does not appear to matter for implicit 2D
  - Coastline should be discretized with splines? Bathymetry should also use p>1? Needs to be investigated further
  - Curved elements would require support for reading in gmsh(?)-generated curved meshes
  - Currently CellDiameter is not implemented for bendy elements, affects time step estimation

* Updated interior penalty factor for diffusion [PR231](https://github.com/thetisproject/thetis/pull/231) (Tuomas)
  - new formulation uses length scale h=CellVolume/FacetArea which works with bendy
  - Stephan will review

* Mesh adaptation eCSE proposal (Joe)

Joe is planning a eCSE proposal to couple mesh adaptivity [Mmg library](https://www.mmgtools.org/) to PETSc and Firedrake. Would be interfaced directly with PETSc and also work in parallel.

* Question about adjoint BCs (Joe)

Joe asked how Dirichlet boundary conditions are treated in pyadjont. David explained that having no boundary condition for adjoint equations is essentially the right approach, and the BCs should just work. Weak boundary conditions do not require any special treatment.

* Updated publications on website [PR232](https://github.com/thetisproject/thetis/pull/232) (Tuomas)

Two recent publications added to the website. Also adds Columbia River plume animation. Please add more papers (if any).

## Date of next meeting

[2021-03-05 11:00UTC](./Thetis-meeting-agenda-2021-03-05)