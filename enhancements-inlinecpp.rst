
Supporting C++ interfaces through inline C++ code
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**This is just Dag's more or less private draft, perhaps it will end up in something usable**

Typical Cython functions/classes and C++ functions/classes doesn't use the same semantics in a lot of cases. Some C++ concepts like ``f() = 4``, or ``f(a)`` changing the value of ``a``, would look strange when used from Cython. Also a lot of operators are present in Python which are not in C++ (``len`` and ``iter`` being important) and vice versa (pointer operators, assignment operators) and others don't work in the same way (indexing).

This is an attempt to introduce a simple mechanism to handle all of this, with the exception of declaring possible type conversions, which need an additional mechanism.

The approach taken is that rather than *bringing any C++ semantics into Cython*, one *makes it easy to write a Cython wrapper using C++ syntax*.

Inline C++ methods
^^^^^^^^^^^^^^^^^^

The idea is to allow code like this (mockup syntax):

::

    #!python
    from cython import c
    
    cdef extern "C++" from "mylib.h":
        cdef class MyClassIterator:
            cdef inline void move_next(self):
                c("++self")
            cdef inline void move_prev(self):
                c("--self")
    
        cdef class MyClass:
            cdef MyClassIterator begin()
    
            cdef inline float __getitem__(self, int key):
                return c("self[value]")
    
            cdef inline void __setitem__(self, int key, float value):
                c("self[key] = value")
    
            cdef inline MyClassIterator __iter__(self):
                return self.begin()

