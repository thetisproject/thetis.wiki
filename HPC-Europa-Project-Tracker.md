@jwallwork23 is doing a HPC-Europa research visit with @tkarna from 2022-02-14 - 2022-03-25, with project name "Adjoint-Based Inversion and Data Assimilation for Modelling Coastal Dynamics in the North Sea and Baltic Sea".

This wiki page details the current state of this project, as well as future work to do.


## Done:

1. [PR #277](https://github.com/thetisproject/thetis/pull/277) (Tuomas) - Add various inversion tools and a simple inversion example in a 2D channel.
2. [PR #292](https://github.com/thetisproject/thetis/pull/292) (Tuomas) - Update forcings for the Baltic Sea application.
3. [PR #295](https://github.com/thetisproject/thetis/pull/295) (Joe) - Add a tsunami source inversion example for the 2011 Tohoku tsunami.
4. [PR #297](https://github.com/thetisproject/thetis/pull/297) (Joe) - Run the 2D channel inversion example on CI.
5. [PR #299](https://github.com/thetisproject/thetis/pull/299) (Joe) - Fix Tohoku example in parallel case.

## In progress:

* [PR #300](https://github.com/thetisproject/thetis/pull/300) (Joe) - Cost function weighted by variance in timeseries.
* Add more source models for the Tohoku inversion - see branch [tohoku](https://github.com/thetisproject/thetis/tree/tohoku).
* Add a simplified North Sea inversion example to Thetis - see branch [north-sea](https://github.com/thetisproject/thetis/tree/north-sea).

## To do:

* Invert for initial condition in North Sea/Baltic Sea.
* Add error indicators for Thetis' shallow water model.
* Apply goal-oriented mesh adaptation to the Baltic Sea example.

Bonuses:

* Annotate slope limiters and anything else in Thetis that uses `par_loop`s.
* Compare more source models in the tsunami source inversion example.
* Use wetting-and-drying in the tsunami source inversion example.