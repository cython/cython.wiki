
Differences between Cython and Pyrex
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

List Comprehensions
^^^^^^^^^^^^^^^^^^^

 (please elaborate)

In-place operators
^^^^^^^^^^^^^^^^^^

 (please elaborate)

Conditional expressions "x if b else y" (python 2.5)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 (please elaborate)

cdef inline
^^^^^^^^^^^

 (please elaborate)

Assignment on declaration (e.g. "cdef int spam = 5")
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 (please elaborate)

'by' expression in for loop (e.g. "for i from 0 <= i < 10 by 2")
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 (please elaborate)

Boolean int type (e.g. it acts like a c int, but coerces to/from python as a boolean)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 (please elaborate)

Improved error reporting (e.g. syntax error on non-existant builtin)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 (please elaborate)

Many optimizations (e.g. list indexing, tuple unpacking, caching of builtin names and integer constants)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 (please elaborate)

Some stuff that used to be new is now incorporated into Pyrex (e.g. using fast c/api functions rather than builtins for stuff like len, and importing c functions across modules.
