
Cython 0.17
^^^^^^^^^^^

 * Release date: TBD
 * Downloads: -
 * Git: -

The bug tracker has a [[list of the major improvements|http://trac.cython.org/cython_trac/query?status=closed&group=component&order=id&col=id&col=summary&col=milestone&col=status&col=type&col=priority&col=component&milestone=0.17&desc=1|list of the major improvements]]

Features
^^^^^^^^

 * Alpha quality support for compiling Cython generated extension modules ``PyPy`` (through cpyext). Note that this requires a recent developer build of ``PyPy`` > 1.8 and in many cases also adaptations in user code, especially to avoid borrowed references when no owned reference is being held directly in C space (a reference in a Python list or dict is not enough, for example). See the documentation on [[porting Cython code to PyPy|https://sage.math.washington.edu:8091/hudson/job/cython-docs/doclinks/1/src/tutorial/pypy.html|porting Cython code to PyPy]].
 * "yield from" is supported (PEP 380) and a couple of minor problems with generators were fixed.
 * Fast dict iteration is now enabled optimistically also for untyped variables when the common iteration methods are used.
 * The unicode string processing code was adapted for the upcoming CPython 3.3 (PEP 393, new Unicode buffer layout).
 * Buffer arguments in Python functions can be declared "not None" to raise a ``TypeError`` on None input.
 * c(p)def functions in pure mode can specify their return type with "@cython.returns()".

General Improvements and Bug Fixes
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * Old-style Py2 imports did not work reliably in Python 3.x and were broken in Python 3.3. Regardless of this fix, it's generally best to be explicit about relative and global imports in Cython code because old-style imports have a higher overhead.
 * ``locals()`` properly ignores names that do not have Python compatible types (including automatically inferred types).
 * Some garbage collection issues of memory views were fixed.
 * User declared ``char*`` types are now recognised as such and auto-coerce to and from Python bytes strings.
 * ``libc.string`` provides convenience declarations for ``const uchar`` in addition to ``const char``.
 * numpy.pxd compiles in Python 3 mode.
 * ``callable()`` and ``next()`` compile to more efficient C code.
 * ``list.append()`` is faster on average.
 * Several C compiler warnings were fixed.
 * T766, T767?

Contributors
^^^^^^^^^^^^

Many thanks to all people who contributed to this release:

 * Stefan Behnel
 * Robert Bradshaw
 * Mark Florisson
 * Bradley M. Froehle
 * Vitja Makarov
 * Peinthor Rene
