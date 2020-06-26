Date/time of meeting 2020-06-26 13:00 UTC (14:00 BST)

[Previous meeting minutes](./Thetis-meeting-agenda-2020-06-12)

# Minutes

## Present

Stephan Kramer, Athanasios Angeloudis, Mariana Clare, Tuomas Karna

## Issue [208](https://github.com/thetisproject/thetis/issues/208): Broken CG outputs

- This is due to poorly implemented coordinate caching in `ExportManager`
- There's a Firedrake PR which implements the coordinate caching in Firerake instead: [1744](https://github.com/firedrakeproject/firedrake/pull/1744)
- which depends on a FD bugfix [1732](https://github.com/firedrakeproject/firedrake/pull/1732)
- In the meantime we could omit the caching in Thetis to fix the outputs (imposes efficiency cost) (Tuomas implements)

## 2D Sediment model

- Mariana has created a 2D sediment/bedload/morphology model in PR [205](https://github.com/thetisproject/thetis/pull/205)
- Will make a new cleaner PR for review

## Date of next meeting

We'll skip the meeting on June 10 due to summer holidays.

[2020-07-24 13:00UTC (14:00BST)](./Thetis-meeting-agenda-2020-07-24).