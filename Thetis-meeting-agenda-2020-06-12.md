Date/time of meeting 2020-06-12 13:00 UTC (14:00 BST)

[Previous meeting minutes](./Thetis-meeting-agenda-2020-05-29)

# Present

David Ham, Lawrence Mitchell, Stephan Kramer, Joe Wallwork, Tuomas Kärnä

# Minutes

## Fixing Interpolate annotation for adjoint (Stephan)

* Stephan has a proof-of-concept fix ready. Will make a PR once fully tested.

## Fixing CG VTK outputs and coordinate function cache (Tuomas)

* Currently CG outputs are broken in Thetis due to a bug in coordinate cache (issue [#208](https://github.com/thetisproject/thetis/issues/208))
* Draft PR [#214](https://github.com/thetisproject/thetis/pull/214) fixes the caching in Thetis
* David suggests that such caching could be implemented in Firedrake instead
* Cached coordinate functions should be stored in a dict (weakref) in Mesh object
* User sets a flag to indicate dirty cache (e.g. when changing mesh coordinates)
* Tuomas will implement

## Next meeting

Date/time of meeting 2020-06-26 13:00 UTC (14:00 BST)

[Wiki page](./Thetis-meeting-agenda-2020-06-26)