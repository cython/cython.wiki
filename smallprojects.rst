
Small projects
^^^^^^^^^^^^^^

This attempts to list suggestions for smaller projects involving Cython, suitable for university assignments or similar.

(Currently this document is Dag Seljebotn's braindump; don't take anything here too seriously for now)

1. Test framework for directory tree compilation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * Difficulty: Normal
 * Type of task: Utility scripting, testing
 * Skills required: Good Python and basic operating systems, carefulness

Cython has lots of tests, but they focus on the Cython language and compiler themselves. Additions to the test framework must be made to regression test things that involve finding include files on the file system, doing compilation. Having such regression tests is especially important for a few features we'd like to add, like:
 * More efficient multiple file compilation (i.e. pass Cython multiple files to compile and the result of any common included files is cached)
 * Make the ``import`` statement ``cimport`` automatically.

Things such a test system should ensure is:
 * That Cython can find include files in their proper location (with directories searched in the appropriate order according to different sets of include paths).
 * That different compilation methods (single file vs. multiple file) all give correct results.
 * That cross-Cython-module APIs/calls work reliably.

The target objective is a test *framework*, meaning convenience utilities for writing the actual tests. Rather than constructing directory trees manually, one should be able to declare (in a single testcase file) a directory structure of files and scetch their contents (i.e. "I want two modules a and m/b, and one should test a calling a function in m/b"). The framework should then generate the appropriate ``pyx`` and ``pxd`` source files and run the Cython compiler in various ways to check the result.

Suggested tasklist:
 1. Think about and describe how tests should be written using the framework.
 1. Write such a test testing something simple.
 1. Write a script which generates an appropriate temporary directory structure with source files in them containing the right imports and some code for validating at run-time that the imports are working in the right way.
 1. Integrate this with the existing test runner (simply feed the directory structure to it, and it takes care of compilation, running the run-time doctests etc.)

2. Support for complex floating point datatype
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * Difficulty: Normal
 * Type of task: Integrating a new feature in a medium-sized program
 * Skills required: Good Python and C knowledge, ability to understand a large program structure without taking in all the details

Cython recently got [:tutorials/numpy: more features for numerical computations]. Unfortunately, there's a big hole in Cython's fetaure list: There's no convenient builtin support for complex datatypes (as in [http://en.wikipedia.org/wiki/Complex_number complex numbers). (One can use the Python complex objects, but they are way too slow for numerical purposes.)

The end-goal is that code like this:

::

    cdef complex double x = 3.0 + 4j, y = 1 - 1j, z
    z = x * y

results in efficient C code.

Suggested tasklist:
 1. Write some very simple C code defining complex datatype structs (containing two floats) and some C macros for doing the arithmetic operations with these. Note that we want to support non-C99-compilers so you cannot use the C complex type (though you are welcome to add this in addition).
 1. Write a test-case (like the above code), using perhaps only + at first. It will of course fail to compile.
 1. Add a complex datatype to ``PyrexTypes.py``
 1. Add support for the ``complex`` keyword to ``Parsing.py``.
 1. Make sure that complex literals (like ``3 + 3j``) gets typed as this primitive complex type.
 1. Modify ``BinaryOpNode`` in ``ExprNodes.py`` so that the arithmetic
 1. Modify "type coercion" to correctly coerce the new complex types to Python complex float objects.

