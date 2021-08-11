**Sprite**: A computational entity whose state can change over time based on its internal rules. There are usually many of these in a puzzle.

**Daemon**: An entity that does not necessarily follow rules and lives outside of a puzzle's lifetime. Generally this is a single person that is solving the puzzle, but it could just as well be 2 cats on a keyboard or a group of microprocessors that likes to play chess.

**Variable**: A value that can change over time. These are generally what comprise a sprite's state, but some can be owned by daemons.

**Constant**: A value that does not change within a puzzle's lifetime.

## Types

**Boolean**: 

**Float32**: 32-bit IEEE 754 floating point. Must have reproducible calculations.

## Working Names

**Puzzle**: A problem instance. Looking for a better name.

**Goal**: Criteria for the puzzle to be complete.

**Rules**: The code that determines how sprites behave.

**idkey**: Key pair used to identify a client or host. It is only used to sign other public keys owned by the client or host (which subsequently are used to sign puzzles and verified values).

**Address**: Were to look for a puzzle. It's like a url with a timestamp(?), ttl, and idkey.

**Promise**: Code that runs at the end of a puzzle solution. It may update verified values.

**Verified**: A value or set of values with unique name(s) that persist across puzzle instances from the same host. These are always host-signed client-signed, meaning that the client signs it when proposing a puzzle solution, then the host signs overtop after checking the solution.

**Display**: Can identify sprites used for graphics. Not part of the puzzle itself.

**Clock**: If specified, it controls the actual frequency of timesteps used to stimulate a puzzle. I'd use 60 or 30 (or even 10 for testing). Code should reference the clock's ["delta time"](https://gafferongames.com/post/fix_your_timestep/) so Float32 display values can be smooth when framerate fluctuates.

**Stream**: Inputs from other players over time. These can come from other clients directly and must be signed (to prevent/detect lying).