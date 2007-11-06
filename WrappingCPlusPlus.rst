
Recipes for Wrapping C++ Clases
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This page aims to get you quickly up to speed so you can wrap C++ interfaces with a minimum of pain and 'surprises'.
In the past, Pyrex only supported wrapping of C APIs, and not C++. To wrap C++, one had to write a pure-C shim, containing functions for constructors/destructors and method invocations. Object pointers were passed around as opaque void pointers, and cast to/from object pointers as needed.
This approach did work, but it got awfully messy and error-prone when trying to wrap APIs with large class hierarchies and lots of inheritance.
These days, though, Pyrex offers an adequate bare minimum of C++ support, which Cython has inherited.
This approach will help you wrap a lot of C++ code with only moderate effort. There are some limitations, which we will discuss at the end of the document

Procedure Overview
^^^^^^^^^^^^^^^^^^

 * Specify C++ language in setup.py script
 * Create cdef extern from blocks and declare classes as ctypedef struct blocks
 * Create constructors and destructors
 * Add class methods as function pointers
 * Create Pyrex wrapper class

An example C++ API
^^^^^^^^^^^^^^^^^^

Specify C++ language in setup.py
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Create cdef extern from block
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Declare class as a ctypedef struct
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Add constructors and destructors
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Add class methods
^^^^^^^^^^^^^^^^^

Create Pyrex wrapper class
^^^^^^^^^^^^^^^^^^^^^^^^^^

Caveats and Limitations
^^^^^^^^^^^^^^^^^^^^^^^

