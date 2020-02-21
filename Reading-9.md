# Refactoring
* Try to write pure functions, which are functions that return the same result if given the same arguments and do not cause any side-effects.
* Any function that relies on a random number generator can not be a pure function. 
* Mutability is discouraged in functional programming.
* Pure functions are stable, consistent, and predictable. Given the same parameters, pure functions will always return the same result.
* When data is immutable, its state cannot change after it’s created. If you want to change an immutable object, you can’t. Instead, you create a new object with the new value.
* pure functions + immutable data = referential transparency.
