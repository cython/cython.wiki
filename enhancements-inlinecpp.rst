
Supporting C++ interfaces through inline C++ code
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**This is just Dag's more or less private draft, perhaps it will end up in something usable**

C++ and Cython semantics doesn't match in lots of areas (operator overloading, references, ``f() = 3``...).

As the semantics doesn't match anyway, why try to support 90% of it by wedging C++ into Cython?

This is a very different approach: Do not support C++ semantics, but use inline C++ code and "overlay methods" in order to tell Cython which C++ code should be generated from case to case.

Inline C++ methods
^^^^^^^^^^^^^^^^^^

Example, using a simple container storing floats at integer indices.

::

    #!python
    from cython import c
    
    cdef extern "C++" from "mylib.h":
        cdef class MyIterator:
            cdef void move_next(self):
                c("++self")
            cdef void move_prev(self):
                c("--self")
            cdef float get(self):
                return c("*self")
            cdef float __eq__(self, MyIterator other) # defaults to c("self == other")
            cdef float __ne__(self, MyIterator other) # defaults to c("self != other")
            cdef float __le__(self, MyIterator other) # defaults to c("self < other")
            ...
    
        cdef class MyContainer:
            cdef MyIterator begin(self) # present in C++
            cdef MyIterator end(self)   # present in C++
    
            cdef float __getitem__(self, int key):
                # this is probably default, but being explicit to show it
                return c("self[value]")
    
            cdef void __setitem__(self, int key, float value):
                # this is probably default, but being explicit to show it
                c("self[key] = value")
    
            cdef MyContainer __add__(self, MyContainer other) # defaults to c("self + other")
    
            cdef bint is_empty(self):
                return self.begin() == self.end() # Cython code is allowed too

Notes:
 * This is *not* creating a Python type; instead it is merely telling Cython how to deal with a C++ type, by adding additional methods as syntax candy for a custom wrapper.
 * In many cases, there's no need to resort to inlining, the defaults will suffice.
 * Also the (though

Implementation
^^^^^^^^^^^^^^

The Cython code ``iter.move_next()`` would be transformed into ``mangled_MyIterator_move_next(iter)``, which would look like

::

    void mangled_MyIterator_move_next(MyIterator* __pyx_self) {
        ++(*__pyx_self);
    }

It seems to me that implementing the ``c`` command can be done pretty reliable through string substitution.

Note: C support
^^^^^^^^^^^^^^^

There is no reason to keep this to C++, perhaps somebody would think this is convenient for OO-style C code:

::

    cdef extern:
        struct my_type:
            cdef void operation(self): my_type_operation(self)
        cdef void my_type_operation(my_type* obj)

Note: OpenMP support
^^^^^^^^^^^^^^^^^^^^

The ``c`` command could be used to get rudimentary very-low-level OpenMP support, but that's another story...
