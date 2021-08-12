If a puzzle is trusted or sufficiently rate limited, the sprites within it should be allowed to request & solve and provide & verify their own puzzles.

For this to be feasible, they shouldn't have to implement many features in code. Can this be simplified?:
0. Request puzzle from address.
0. Check until promised puzzle is received.
0. Initialize any daemon constants.
0. Provide daemon variables on links, possibly from neighbors.
0. Load puzzle into executable buffer. It'll run every step.
0. Check if puzzle is still running at every step.
0. If successful, send simulation to address.
0. Check until promised reply is fulfilled.
0. Do something with that.

For serving a puzzle:
0. Make puzzle with certain address.
0. Possibly tell someone about the address.
0. Possibly make more to keep buffer full. There can be multiple.

For verifying:
0. Declare verifier on address.
0. Check if request comes in.
0. Verify.
0. If good, fill in any unspecified promised data.
0. If bad, no reply?

To avoid busy waiting, the runtime should detect when sprites do nothing and what they are waiting for. In such a scenario, the runtime should disable the sprite until one of the events happens. We can do this for links too (i.e., if a sprite does nothing, then disable it until one of its links changes).