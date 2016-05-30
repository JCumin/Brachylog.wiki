#Integers and Constraints

By default, and unlike Prolog, all integer operations use the [Constraint Logic Programming on Finite Domains (CLPFD) library of SWI-Prolog](https://github.com/triska/clpfd).

This allows for instance to write something like this:

    >.<100,.:2%0

which will unify the Output with an even number between the Input and 100. Backtracking will successively unify the Output with all of those numbers, in order of ascending magnitudes.

Variables with constraints that get in "contact" with floating point numbers (e.g. adding an integer to a float) will cause the constrained variable to get labeled before the operation.

Floating point operations do not use CLPFD.

You can force labelization of a variable or a list of variables using the built-in `=` - equals.