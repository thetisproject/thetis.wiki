Date/time of meeting 2021-09-03 11:00 BST

[Previous meeting minutes](./Thetis-meeting-agenda-2021-08-20)

## Minutes

present: Than, David, Joe, Anastasia, Lucas, Mariana, Stephan, Tuomas (minutes)

### Pyadjoint block tagging (Joe)

* See [Thetis PR261](https://github.com/thetisproject/thetis/pull/261) and [Firedrake PR2199](https://github.com/firedrakeproject/firedrake/pull/2199).

PR looks good, Stephan and Tuomas will review.

### Papers

Tuomas will create an Overleaf document for the 2D model description paper. Stephan will initiate the Thetis adjoint paper.

### Firedrake wishlist

David is asking for input on Thetis related Firedrake updates

- Better IO. Already in progress. Will only have hdf5 output files, not XMDF so direct visualization is not supported.
- Faster adjoint
  - Some work is already in progress
  - Avoid re-generating solver objects
  - Implement proper checkpointing
- Better strong scaling, especially for explicit DG
- Lagrange multipliers at the boundary, coupled with a mixed solver

## Date of next meeting

[2021-09-17 11:00 BST](./Thetis-meeting-agenda-2021-09-17)