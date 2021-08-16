## Constants

* name: optional
* id: implicit from index in array
* oneof:
  * finat: size_t
  * truth: bool
* expression: optional expression metadata

## Types

Like constants, types are defined in an array up front. A type's index is its id.

* name: optional
* id: implicit from index in array
* oneof:
  * size_type: max
  * integer_in_range: min, max
  * float32: 32-bit float
  * array
    * element_type_id
    * dynamic: bool
    * capacity: constant_id
  * link
    * exposes[]
    * remotes[]
      * name
      * type_id

## Daemon Constants

* name: optional
* id: implicit
* type_id

## Sprite

### Variable

* name
* id: not implicit
* type_id
