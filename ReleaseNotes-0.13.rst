
Cython 0.13
^^^^^^^^^^^

 * Release date: __TO BE DETERMINED__
 * Download: [[Cython-0.13.tar.gz|http://cython.org/release/Cython-0.13.tar.gz|Cython-0.13.tar.gz]] [[Cython-0.13.zip|http://cython.org/release/Cython-0.13.zip|Cython-0.13.zip]]

The Cython project is happy to announce the release of Cython 0.13.

This release is another major step on the path towards Python compatibility that brings major new features and improvements for the usability of the Cython language.

New Features
^^^^^^^^^^^^

 * Closures have (hopefully) landed. Cython supports inner functions and lambda expressions.

 * Proper C++ support. Cython knows about C++ classes, templates and overloaded function signatures, so that Cython code can interact with them in a straight forward way.

 * Type inference is enabled by default for safe C types (e.g. double, bint, C++ classes) and known extension types. This reduces the need for explicit type declarations and can improve the performance of untyped code in some cases.

 * Cython's for-in-loop can iterate over C arrays and sliced pointers. The type of the loop variable will be inferred automatically in this case.

 * The ``Py_UNICODE`` integer type for Unicode code points is fully supported, including for-loops and 'in' tests on unicode strings. It coerces from and to single character unicode strings. Note that untyped for-loop variables will automatically be inferred as ``Py_UNICODE`` when iterating over a unicode string. In most cases, this will be much more efficient than yielding sliced strings, but can also have a negative performance impact when the variable is used in a Python context multiple times, so that it needs to coerce to a unicode string more than once. If this happens, typing the loop variable as ``unicode`` or ``object`` will help.

 * The built-in functions ``any()`` and ``all()`` are inlined when used on generator expressions. Note that generator expressions are not generally supported apart from this feature. Also note that the current scoping rules for the loop variables in the generator expressions do not follow the scoping rules in CPython yet, i.e. they currently leak into the surrounding scope. This is a bug that will be fixed in a later release version, do not rely on it!

Python compatibility
^^^^^^^^^^^^^^^^^^^^

 * Pure Python mode no longer disallows non-Python keywords like 'cdef', 'include' or 'cimport'.

 * Parsing has improved for Python 3 syntax in Python code.

 * ``from __future__ import print_function`` is supported in Python 2.6 and later.

 * ``print >> stream``
