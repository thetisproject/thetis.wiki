[PR312](https://github.com/thetisproject/thetis/pull/312) introduces a [``CoordinateSystem``](https://thetisproject.org/thetis.html#thetis.coordsys.CoordinateSystem) object that is now passed to all forcing classes such as [``TPXOTidalBoundaryForcing``](https://thetisproject.org/thetis.html?highlight=tpxo#thetis.forcing.TPXOTidalBoundaryForcing). Previously the `coord_system` argument was a `proj` object, now it is replaced by a `CoordinateSystem` instance. For example, in the case of a UTM coordinate system one would do
```
import coordsys
coord_system = coordsys.UTMCoordinateSystem(utm_zone=30)
```
The new usage is demonstrated in the [North Sea tidal model demo](https://thetisproject.org/demos/demo_2d_north_sea.py.html).