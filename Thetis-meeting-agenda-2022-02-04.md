Date/time of meeting 2022-02-04 11:00 GMT

[Previous meeting minutes](./Thetis-meeting-agenda-2022-01-21)

## Minutes

Present: Tuomas, Joe, Stephan

### Thetis 2D on the sphere vs. UTM coordinates

Tuomas made comparison of bdm-dg North Sea/Baltic Sea run using either flat UTM coordinates or 2D mesh on the sphere. There are non trivial differences especially with tidal waves on the Danish waters, suggesting that in large domains one should use spherical mesh. However, the inverse modeling application shows that the discrepancy in tidal signal can be alleviated by tuning the bottom friction. 

### Point evaluation on the sphere (Tuomas)

At the moment, Firedrake's VertexOnlyMesh point evalution does not work on the sphere. An alternative is to evaluate station time series with suitable kernel functions but that gets costly if there are many stations. One could plausibly also manually implement sparse interpolation operators (and their adjoint).

### Tohoku inversion demo

Joe presented his Tohoku tsunami inversion example, see [PR295](https://github.com/thetisproject/thetis/pull/295).

## Date of next meeting

[2022-02-18 11:00 GMT](./Thetis-meeting-agenda-2022-02-18)