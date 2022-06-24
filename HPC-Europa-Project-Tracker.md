@jwallwork23 is doing a HPC-Europa research visit with @tkarna from 2022-02-14 - 2022-03-25, with project name "Adjoint-Based Inversion and Data Assimilation for Modelling Coastal Dynamics in the North Sea and Baltic Sea".

This wiki page details the current state of this project, as well as future work to do.


## Done:

1. [PR #277](https://github.com/thetisproject/thetis/pull/277) (Tuomas) - Add various inversion tools and a simple inversion example in a 2D channel.
2. [PR #292](https://github.com/thetisproject/thetis/pull/292) (Tuomas) - Update forcings for the Baltic Sea application.
3. [PR #295](https://github.com/thetisproject/thetis/pull/295) (Joe) - Add a tsunami source inversion example for the 2011 Tohoku tsunami.
4. [PR #297](https://github.com/thetisproject/thetis/pull/297) (Joe) - Run the 2D channel inversion example on CI.
5. [PR #299](https://github.com/thetisproject/thetis/pull/299) (Joe) - Fix Tohoku example in parallel case.
6. [PR #300](https://github.com/thetisproject/thetis/pull/300) (Joe) - Cost function weighted by variance in timeseries.
7. [PR #302](https://github.com/thetisproject/thetis/pull/302) (Joe) - Add more source models for the Tohoku inversion.
8. [PR #303](https://github.com/thetisproject/thetis/pull/303) (Joe) - Add a simplified North Sea inversion example to Thetis.
9. [PR #306](https://github.com/thetisproject/thetis/pull/306) (Joe) - Subtract initial elevation from bathymetry for the Tohoku tsunami.
10. [PR #308](https://github.com/thetisproject/thetis/pull/308) (Joe) - Add Okada source model for the Tohoku inversion.
11. [PR #315](https://github.com/thetisproject/thetis/pull/315) (Joe) - Dual weighted residual error indicators

## Future work:

* Apply goal-oriented mesh adaptation to the Baltic Sea example.
* Invert for initial condition in North Sea/Baltic Sea.
* Annotate slope limiters and anything else in Thetis that uses `par_loop`s.
* Compare more source models in the tsunami source inversion example.
* Use wetting-and-drying in the tsunami source inversion example.