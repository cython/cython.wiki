
Cython 0.15
^^^^^^^^^^^

 * Release date: August 2011
 * Release candidate: http://cython.org/release/Cython-0.15rc2.tar.gz
 * Download:

Major Features
^^^^^^^^^^^^^^

 * Generators (yield) - Cython has full support for generators, generator expressions and [[PEP 342|http://www.python.org/dev/peps/pep-0342/|PEP 342]] coroutines.

 * The ``nonlocal`` keyword is supported.

 * Re-acquiring the gil: ``with gil`` - works as expected within a ``nogil`` context.

 * OpenMP support: [[enhancements/prange]]

 * Control flow analysis prunes dead code and emits warnings and errors about uninitialised variables. (is it always enabled?)

 * The ``with`` statement has its own dedicated and faster C implementation.
 * Debugger command ``cy set`` to assign values of expressions to Cython variables and ``cy exec`` counterpart ``$cy_eval()``.

General improvements and bug fixes
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The bug tracker has not been as heavily used this release cycle, but is still a useful  [[list of improvements and fixes|http://trac.cython.org/cython_trac/query?status=closed&group=component&order=id&col=id&col=summary&col=milestone&col=status&col=type&col=priority&col=owner&col=component&milestone=0.15&desc=1|list of improvements and fixes]]

Incompatible changes
^^^^^^^^^^^^^^^^^^^^

 * Uninitialized variables are no longer initialized to None

 * globals() now returns a read-only dict of the Cython module's globals, rather than the globals
   of the first non-Cython module in the stack

Known regressions
^^^^^^^^^^^^^^^^^

 * The inlined generator expressions (introduced in Cython 0.13) were disabled in favour of full generator expression support. This induces a performance regression for cases that were previously inlined.

Contributors
^^^^^^^^^^^^

----

CategoryReleaseNotes
