We are now working to write the created C++ classes on the code.
Also, some features are being implemented, like allow two different object, but from the same type or inherited type to be attributed, and  also declare the inherited attributes on the type.

An example file is being used to test this. It contains:

::

    cdef extern from "foo.h" namespace something:
    
        cdef cppclass Foo:
            int do_something(int)
    
        cdef cppclass Foo2(Foo):
            pass
    
        cdef Foo *make_Foo()
        cdef Foo2 *make_Foo2()
    
    cdef Foo *a = make_Foo()
    cdef Foo2 *b = make_Foo2()
    
    a.do_something(5)
    b.do_something(5)
    
    a = b

When Cython compiles this with no errors (which it does in the http://hg.cython.org/gsoc-danilo/ branch), this point may be finished, and we may work on other stuffs.
