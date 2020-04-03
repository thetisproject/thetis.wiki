Date/time of meeting 2020-04-03 13:00 UTC (14:00 BST)

[Previous meeting minutes](./Thetis-meeting-agenda-20-03-2020)

# Minutes

## Present

David Ham, Tuomas Karna, Stephan Kramer, Athanasios Angeloudis, Mariana Clare, Simon Warder, Joe Wallwork

## Conservative tracer

Stephan, Mariana and Tuomas had a separate meeting about implementing a conservative version of the 2D tracer model. They have revamped the previous implementation and are currently working on tests, including a MMS test. Also need to modify boundary terms. Plan to make one PR for tracer and one PR for sediment example.

## Rossby soliton tests

Joe has been running a model comparison between Thetis shallow water and FVCOM and ROMS using SSPRK33 and all three FE pairs. From the results so far, Thetis and ROMS outperform FVCOM in preserving soliton peak heights, while Thetis and FVCOM outperform ROMS in matching the phase speed of the asymptotic solution. The mimetic rt-dg FE pair seems to do capture both peak height and phase speed particularly well.

## Adjoint tests

Joe created a branch which removes the xfails on adjoint tests which were previously applied as a temporary measure (https://github.com/thetisproject/thetis/tree/do-not-xfail-adjoint-tests). Triggered Jenkins during the meeting and found it to pass.

Action: make a PR.

## Firedrake

Upcoming Firedrake complex sprint: https://github.com/firedrakeproject/firedrake/wiki/MergeComplexSprint.

## MPE Wednesday

MPE Wednesday 13th May will no longer have a talk from Tuomas. However, there will still be a Firedrake tutorial.


## Date of next meeting
[2020-04-17 13:00UTC (14:00BST)](./Thetis-meeting-agenda-2020-04-17).