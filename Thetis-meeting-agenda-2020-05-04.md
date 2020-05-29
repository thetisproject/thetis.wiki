Date/time of meeting 2020-05-04 12:00 UTC (13:00 BST)

[Previous meeting minutes](./Thetis-meeting-agenda-2020-04-17)

## Present
Tuomas Karna, David Ham, Stephan Kramer, Simon Warder, Joe Wallwork.

## MPE Firedrake tutorial

David, Joe and Mariana involved in organising and running a Firedrake tutorial for MPECDT students on 13th May.
Mariana has ported one of the Thetis demos to [Jupyter](https://github.com/thetisproject/thetis/tree/tutorial).

DH asked for suggestions for exercises to set the attendees.

TK: Could start with the case of no boundary forcings and a flat bathymetry. Then introduce a sloping bathymetry so that shoaling can be observed. Finally, the time dependent boundary forcing could be introduced.

TK: Is it possible to do time-dependent plotting in Jupyter?

## Time integration of diagnostic variables.

JW created [PR 209](https://github.com/thetisproject/thetis/pull/209) to update `AccumulatorCallback` to time integrate functionals using other time integrators than Crank-Nicolson.

TK proposed that instead of creating new callbacks to time integrate diagnostics it would be better to use coupled timeintegrator objects and use Thetis' time integrators directly. If the diagnostic is a scalar then we could use the R space to integrate it.

DH: Setting up finite element infrastructure for the R space will come with an additional cost, but it may well be negligible compared to the cost of Thetis solves.

## [PR 205](https://github.com/thetisproject/thetis/pull/205) - tracer example and test

TK: It would be good to do time integration using a coupled time integrator rather than using `update_forcings`, if this is to become a generic tool.

SK: Creating a generic coupled time integrator for sediment transport model could be difficult.

TK: Would it be useful as a generic tool or better left as an example?

## Time/date of next meeting:
[2020-05-15 13:00 UTC (14:00 BST)](./Thetis-meeting-agenda-2020-05-29)