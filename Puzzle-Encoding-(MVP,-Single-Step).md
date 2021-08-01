work in progress

Let's say you're making a simple puzzle game whose solution has no concept of timesteps.

The goal of the puzzle is given as a boolean formula over a sprite's variables.

The player must provide values for those variables.

Questions:
* What does the player fill in?
  * NO: Direct sprite code that sets the variables?
    * Sprites shouldn't have half ownership between host and player.
  * Option: Inherited sprite code?
  * MAYBE Option: The goal variables directly?
    * Should goals be able to reference player inputs directly?
  * Option: A neighboring sprite.
