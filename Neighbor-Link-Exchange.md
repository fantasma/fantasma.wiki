# Moving
Alice (A) wants to move from Eagle Harbor (E) to Copper Harbor (C).

A: has link with E and C already, but primarily with E. In fact, A probably got the link to C from E.

## Step 1 of 2
A: decides to move.

* A: hey E, I'm moving to C.
* A: hey C, I'm coming over. pls accept me and let me know about your neighbors.
* A: hey other neighbors of E, bye!

## Step 2 of 2
A: i moved.

* C: hey A, glad you're coming over! here's my neighbor info.
* C: hey neighbors, here's a link to A.
* E: hey A, keep in touch.
* E's neighbors: hey E, here's a new link to me that opened up.

A: could start another move next step since C acked the move.

## Complexity
If a place can hold M people max, then each of it's N neighbors (or people there) will have M links to the place.

Places are connected too, so that's N+M+N*M links that a place must check each step.

E.g., If places hold 5 each and can have 4 neighbors, each place has 4+5+4*5=29 links.