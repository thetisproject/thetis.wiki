PRs #254 and #258 introduce a number of API changes, which mainly affect the 2D model.

### 2D timestepper options

The timestepping scheme for each component of the 2D model should now be specified separately. This is done by setting 

```
ModelOptions2d.swe_timestepper_type
ModelOptions2d.tracer_timestepper_type
```

for the shallow water and tracer components. Associated with these timestepper types are options objects

```
ModelOptions2d.swe_timestepper_options
ModelOptions2d.tracer_timestepper_options
```

which hold parameters defining the timestepper, such as solver parameters, implicitness and whether to use an automatic timestep.

The same is true for the sediment and non-hydrostatic models, although the timestepper types and options are accessed via `ModelOptions2d.sediment_model_options` or `ModelOptions2d.nh_model_options`.

If the same timestepper is required for all components, then `ModelOptions2d` now has a `set_timestepper_type` method, which sets them all to be the same. The user may optionally pass keyword arguments, which will be passed through to the associated timestepper options, provided they are well defined. For example,

```
solver_obj.options.sediment_model_options.solve_suspended_sediment = True
solver_obj.options.sediment_model_options.solve_exner = True
solver_obj.options.set_timestepper_type('CrankNicolson', implicitness_theta=1.0)
```

will activate the full hydro-morphodynamic model with Implicit Euler timestepping for each component.

### 3D timestepper options

The options associated with each component of the 3D model now have their own sub-timestepper options within `ModelOptions3d.timestepper_options`. They are named

```
ModelOptions3d.timestepper_options.swe_options
ModelOptions3d.timestepper_options.explicit_momentum_options
ModelOptions3d.timestepper_options.implicit_momentum_options
ModelOptions3d.timestepper_options.explicit_tracer_options
ModelOptions3d.timestepper_options.implicit_tracer_options
```

and again contain parameters defining the associated scheme.


### 2D tracer model

The `ModelOptions2d.solve_tracer` switch is now deprecated. Instead, use the `ModelOptions2d.add_tracer_2d` method. For example usage, see the 2D tracer demos. This method allows for the specification of different diffusivity coefficients and source terms for each tracer. It also allows for different tracers to be solved using non-conservative and conservative forms. By consequence, `ModelOptions2d.horizontal_diffusivity`, `ModelOptions2d.tracer_source_2d` and `ModelOptions2d.use_tracer_conservative_form` are all deprecated.

For sediment modelling applications, the diffusivity should now be set via `SedimentModelOptions.horizontal_diffusivity`.
