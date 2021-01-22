Date/time of meeting 2021-01-22 11:00 UTC

[Previous meeting minutes](./Thetis-meeting-agenda-2021-01-08)

# Minutes

Present: Simon, Mariana, Stephan, Than, David, Tuomas (minutes)

## 2D non-hydrostatic solver [PR225](https://github.com/thetisproject/thetis/pull/225)

The PR looks good, should be rebased and include a CI test but otherwise looks ready for merging.

## Sharing experimental data in the repository

We should check if we have the rights to share observation/experiment data as a part of Thetis examples/tests. Mariana's meander example has data that has been read off a figure in a publication which is OK as it does not violate copyright.

## Cost of the adjoint solver

At the moment, the adjoint solver needs to keep all the time steps in memory which consumes a lot of memory. People have been running 2D cases with ~1k to 100k triangles. We could apply for funds to fix pyadjoint checkpointing. pyadjoint is also slow to run at the moment due to suboptimal linear solver definitions. Meanwhile Tuomas will look into simple bottom friction optimization example.

## Date of next meeting

[2021-02-05 11:00UTC](./Thetis-meeting-agenda-2021-02-05)