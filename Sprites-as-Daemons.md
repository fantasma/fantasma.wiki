If a puzzle is trusted or sufficiently rate limited, the sprites within it should be allowed to request & solve and provide & verify their own puzzles.

For this to be feasible, they shouldn't have to implement many features in code. Can this be simplified?:

1. Request puzzle from address.
1. Check until promised puzzle is received.
1. Initialize any daemon constants.
1. Provide daemon variables on links, possibly from neighbors.
1. Load puzzle into executable buffer. It'll run every step.
1. Check if puzzle is still running at every step.
1. If successful, send simulation to address.
1. Check until promised reply is fulfilled.
1. Do something with that.

For serving a puzzle:

1. Make puzzle with certain address.
1. Possibly tell someone about the address.
1. Possibly make more to keep buffer full. There can be multiple.

For verifying:

1. Declare verifier on address.
1. Check if request comes in.
1. Verify.
1. If good, fill in any unspecified promised data.
1. If bad, no reply?

To avoid busy waiting, the runtime should detect when sprites do nothing and what they are waiting for. In such a scenario, the runtime should disable the sprite until one of the events happens. We can do this for links too (i.e., if a sprite does nothing, then disable it until one of its links changes).