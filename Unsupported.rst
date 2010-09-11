See also the relevant section of [[enhancements]].

Unsupported Python Features
^^^^^^^^^^^^^^^^^^^^^^^^^^^

One of our goals is to make Cython as compatible as possible with standard Python. This page lists the things that work in Python but not in Cython.

Generators
^^^^^^^^^^

Using the ``yield`` keywords. (work in progress) This relies on functional closures

http://trac.cython.org/cython_trac/ticket/83

http://trac.cython.org/cython_trac/ticket/84

definitions in control structures
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Class and function definitions cannot be placed inside control structures.

http://trac.cython.org/cython_trac/ticket/87
