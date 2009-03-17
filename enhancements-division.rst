
CEP 516 - Division Semantics
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * **Status:** Under debate
 * **Implementation status:** Easy, not yet started

Abstract
^^^^^^^^

Python and C have different semantics for division with signed integers. Python rounds towards infinity while C (in the C99 standard, and by convention before that) rounds towards 0. Thus ``-1 % 5`` yields ``4`` in Python and ``-1`` in C. The question is how should we handle this in Cython for ``cdef`` integers (including literals). The current implementation follows C, this proposal suggests changing the semantics to follow Python.

Both the division and modulo operator should be affected, as we wish to maintain ``(a//b) * b + (a % b) == a``.

Pros
^^^^

Cons
^^^^

Obtaining the original behavior
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Because of speed considerations, existing code, and people who prefer or need the original semantics, it is imperative we provide a way to get the original behavior. Some alternatives:

 * Do nothing, a sophisticated user can define their own macro.

 * Define a new operator like ``a %%b `` or ``a %- b``.

 * Modified operator ``a c(%) b`` or ``a c_op(%) b``.

 * Emulate a method ``a.cmod(b)``

 * Use a [[compiler directive|enhancements/compilerdirectives|compiler directive]] like ``cython.cdivision`` which would affect an entire block

 * Create a new set of types cint, clong, ... which have the different division semantics

 * A ``from __python__ import idiv, imod`` (and letting the default be C-style)

 * Functions ``cython.cmod`` and ``cython.cdiv``

 * Looking at the file extension, ``.py`` files would behave as in Python, ``.pyx`` files as in C.
