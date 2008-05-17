
Compiled duck typing
^^^^^^^^^^^^^^^^^^^^

Lately, we were tied into, and then a simpler solution without using types was presented (by Robert).

This is my attempt to do the same for overloaded functions and methods, treating the question of Cython inlining at the same time.

The problems
^^^^^^^^^^^^

 * Using a (partially) strongly typed language naturally lends itself to wanting overloaded methods for speedups etc. One wants to be able to call "max" for finding the maximum both of two ints and two floats, without having to convert the ints and floats to slow Python objects first.
 * There are issues like the ``__getitem__`` operator; which depending on the parameters will either return a slice (new array/list) or a specific item (preferably of a native type). Strongly typing it is still wanted for speed...
 * An equivalent to C macros would be nice. Inline functions has the typing restriction. The C++ solution is a "templated inline function", this requires sophisticated template support though.

(Will write about the solution after my dinner :-) )
