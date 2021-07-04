Date/time of meeting 2021-07-02 11:00 BST

[Previous meeting minutes](./Thetis-meeting-agenda-2021-06-11)


# Minutes

participants: Mariana, Lucas, Joe, Stephan, Tuomas (minutes)

## Picard iteration for tracers (Joe)

Joe proposed a new time integration scheme where tracer equations with reactive terms can be coupled and solved in the right order.
This implies generalizations to the way multiple tracers are  being handled. A new PR adresses tracer options. Next step is to write up generalized coupled time integrators.

* GitHub Actions (David et al.)

Thetis now uses GitHub Actions for CI. Seems to be working nicely!

* HLLC fluxes (Tuomas)

Tuomas would like to test HLLC (Harten-Lax-van Leer-Contact) for 2D shallow water equations. This implies that the equations would need to be defined in the flux form which is quite different to current `Equation` architechture.

* thetis_how_to - Thetis functionality regarding inputs/outputs (Lucas)

Lucas had a question on how fields defined in options could be exported easily. This could be supported via the new `add_new_field` mechanism. It would be useful to have an easy API to export, say, `options.horizontal_viscosity` without the need to define all the field metadata manually. Also, the user should be able to specify that certain fields are exported only at initial time.

## Date of next meeting

[2021-07-23 11:00 BST](./Thetis-meeting-agenda-2021-07-23)