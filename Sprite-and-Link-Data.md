Sprites are finite state machines that can share data through links.

Sprites have:
* Variables
  * These have types. More on this below.
* Links
  * Variable references marked as "expose" and "remote".
* Code
  * Runs every step. Maybe lol.
  * Links only share updated values at the end of a step, not during.

A variable can be a:
* Natural number with a predetermined bound.
* Link reference.
* Array of variables with a predetermined max size.