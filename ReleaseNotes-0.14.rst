
Cython 0.14
^^^^^^^^^^^

 * Release date: December, 2010
 * Download:

The Cython project is happy to announce the release of Cython 0.14.

This release fixes several bugs in the previous 0.13 release and heavily improves Python compatibility in terms of supported features.

The bug tracker has a list of the major improvements:

http://trac.cython.org/cython_trac/query?status=closed&group=component&order=id&col=id&col=summary&col=milestone&col=status&col=type&col=priority&col=component&milestone=0.14&desc=1

New Features
^^^^^^^^^^^^

 * Python classes can now be nested and receive a proper closure at definition time
 * Redefinition is supported for Python functions, even within the same scope.
 * Metaclasses are supported for Python classes, both in Python 2 and Python 3 syntax. The Python 3 syntax (using a keyword argument in the type declaration) is preferred and optimised at compile time.
 * "final" extension classes prevent inheritance in Python space. In the future, these classes may receive further optimisations.
 * "internal" extension classes do not show up in the module dictionary. This feature is available through the new "cython.internal" decorator.
 * build system
 * inline
 * extension type inheritance from builtin types, i.e. "cdef class MyUnicode(unicode)" now works without further external declarations (which are also strongly discouraged now).
 * gdb
 * ...

General improvements and bug fixes
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * Large integer literals pass through the compiler in a safer way. To prevent truncation in C code, non 32-bit literals are turned into Python objects if not used in a C context. This context can either be a clear C literal suffix such as "UL" or "LL" (or "L" in Python 3 code), or it can be an assignment to a typed variable or a typed function argument, in which case it is up to the user to take care of a sufficiently large value space.

 * In parallel assignments, the right side was evaluated in reverse order in 0.13. This could result in errors if it had side effects.

 * In some cases, method calls on builtin types would raise a ``SystemError`` instead of an ``AttributeError`` when called on None.

 * Constant tuples are now cached over the lifetime of an extension module, just like CPython does. Additionally, constant argument tuples of Python function calls are also cached.

 * Typing a variable as type "complex" previously gave it the Python object type. It now uses the appropriate C/C++ double complex type.

 * Closures have tightened to include exactly the names used in the inner functions and classes. Previously, they held the complete locals of the defining function.

 * "nogil" blocks are supported when compiling pure Python code by writing "with cython.nogil".

 * The builtin "next()" function in Python 2.6 and later is now optimised and therefore available in all Python versions.

 * In addition to the previously supported inlined generator expressions in 0.13, "sorted(genexpr)" can now be used as well. Typing issues were fixed in "sum(genexpr)" that could lead to invalid C code being generated. Other known issues with inlined generator expressions were also fixed that make upgrading to 0.14 a strong recommendation for code that uses them. Note that general generators and generator expressions are not supported.

Python compatibility
^^^^^^^^^^^^^^^^^^^^

Incompatible changes
^^^^^^^^^^^^^^^^^^^^

Contributors
^^^^^^^^^^^^

Many people contributed to this release, including:

 * Corbin Simpson
 * Eric Huss
 * Haoyu Bai
 * Lisandro Dalcin
 * Mark Florisson
 * Ondrej Certik
 * Robert Bradshaw
 * Stefan Behnel
 * Vitja Makarov
