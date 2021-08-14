work in progress

## Description
Let's say you're making a simple puzzle game whose solution has no concept of timesteps.

The goal of the puzzle is given as a boolean formula over a sprite's variables.
Well actually they would be constants because timesteps aren't necessary.

The player must provide values for these constants to satisfy the goal.
This mechanism is the same as how a game controllers input would be used, but it's a constant rather than a variable.

## Encoding

Todo: Relevant protobuf schema and example in json.

Pseudocode:

```
constant M = 5;
sprite Everything {
  daemon constant x Boolean[]{.#=M};
}

init {
  new Everything;
}

invariant {
  assert(Everything.# == 1);
}

goal {
  let x = Everything[0].x;
  assert(x[0] || x[1] || !x[2]);
  assert(!x[1] || x[2] || !x[3]);
}
```

## Notes

* What does the player fill in?
  * NO: Direct sprite code that sets the variables?
    * Player-coded sprites are outside the scope of this MVP.
    * We may want to forbid partially-defined player-coded sprites..
  * YES: The goal variables directly?
    * It's the only way to keep MVP simple.
    * Definitely has other uses after MVP.
* What to call the player-defined constants?
  * YES: Daemon constants.
    * The human plays the role of a daemon in this world.

