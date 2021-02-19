Date/time of meeting 2021-02-19 11:00 UTC

[Previous meeting minutes](./Thetis-meeting-agenda-2021-02-05)


# Agenda

* Using bendy co-ordinates in thetis (Tuomas)
  - Using bendy elements reduces discretization error at boundaries
  - Coastline should be discretized with splines?
  - Needs support for reading in gmsh(?)-generated curved meshes
  - Currently CellDiameter is not implemented for bendy elements
  - Bathymetry should also use p>1?

* Updated interior penalty factor for diffusion (Tuomas)
  - new formulation uses length scale h=CellVolume/FacetArea which works with bendy

* Mesh adaptation eCSE proposal (Joe)

* Question about adjoint BCs (Joe)

* Updated publications on website (Tuomas)

## Date of next meeting

[2021-03-05 11:00UTC](./Thetis-meeting-agenda-2021-03-05)