Date/time of meeting 2021-06-11 11:00 BST

[Previous meeting minutes](./Thetis-meeting-agenda-2021-05-14)

# Minutes

participants: Joe, Anastasia, Stephan, Lucas, Than, Tuomas (minutes)

## Thetis how to (Lucas and Anastasia)

- Would be good to involve more people, especially feedback from people who are just starting to use Thetis. Several potential students were proposed.
- Major updates:
  - remove options to separate file (lead: Lucas and Anastasia)
  - file IO management (lead: Lucas and Anastasia)
  - programming style PEP8 (lead?)
  - commenting (lead?)
- We discussed on how the examples will be maintained. The main ones should be maintained and follow Thetis master. But others will likely become obsolete over time. Users can update them when needed. Frequently used functionality, such as routines for diagnostics, should be pushed to Thetis so they can be maintained and tested.
- Lucas and Anastasia will draft updates and propose changes.

## Update on wave-current interactions coupling and question about update of forcing term (Anastasia)

Anastasia asked how time-dependent forcings should be implemented in a consistent way. Tuomas said that forcing.py has some examples of space/time interpolation. If interpolation routine takes the simulation time as an argument and it is embedded within the `update_forcings` routine, it should be consistent with the time stepper. Anastasia will make a PR for a review when a draft is ready.

## User-defined diagnostic fields (Tuomas)

PR [#242](https://github.com/thetisproject/thetis/pull/242) introduces `add_new_field` method that can be used to define new diagnostic fields. See [#147](https://github.com/thetisproject/thetis/issues/147) for an example. 

## Thetis on the sphere

Stefan asked what's the status of getting Thetis 2D to work on the sphere. Tuomas said he has a working prototype for North/Baltic Sea with BDM2-DG1. He'll make a PR shortly. Also discussed a possibility of writing the equations in strereographic coordinates as a possible alternative.

## Funding

Tuomas said that Academy of Finland as an EuroHPC call in the fall for which Thetis/Firedrake might be a good fit. Than said that a H2020 project about "Digital twin of the oceans" got funded and Than's part involves Thetis. Discussed some prospects for other future calls.

## Date of next meeting

[2021-06-25 11:00 BST](./Thetis-meeting-agenda-2021-06-25)