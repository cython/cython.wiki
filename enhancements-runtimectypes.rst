
Mapping between runtime types and C/compile-time types
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * Status: Idea

*This is just Dag Sverre's draft for now; I'll start a discussion on the mailing list when it is a better time for it (type arguments should be resolved first).*

This aims to solve these problems:

 * There are situations where one would like to have run-time representations of C types available.
 * Some Python modules provide basic "primitive" types (as Python objects) that closely resembles C types, notably ``ctypes`` and ``numpy``. For user convenience it would be nice to allow this:

::

    cdef numpy.float64 x = 0.34
    cdef ctypes.c_float y = 0.43

 While the right typedefs in a pxd-file can solve this, relying on "name collisions" seems possibly fragile and confusing.
 * Providing a good and flexible enough way to pass types as type arguments

Description
^^^^^^^^^^^

cdef classes (or, cdef classes in pxd-files which overlay the names of Python counterpart classes?) can implement to new operator overloads, ``__tocvar__`` and ``__fromcvar__``.

ctypes.pxd:

::

    #!python
    cdef class c_uint:
        cdef inline unsigned int __tocvar__(object x):
            return <unsigned int>(c_uint(x).value)
        cdef inline object __fromcvar__(unsigned int x):
            return c_uint(x)

 * The functions should only be used if the *entire state of the object can be accurately represented by a variable of a native C type*. (This includes C++ classes used in "stack mode", i.e. not allocated on the heap).
 * These functions are considered static methods, and do not take the "self" parameter. Also they must be declared ``cdef`` (and, if implemented in a pxd file, ``inline``).
 * ``__tocvar__`` should have a native C type (or a typedef of such) as the return type, and take an ``object`` as first parameter.
 * ``__fromcvar__`` is symmetric to this, it takes the same native C type as the first parameter and must have ``object`` as return type.
 * Both or none of the functions must be provided.

**The most important point** is that when these functions are provided, ``cdef c_uint x`` no longer has the traditional meaning (declare the x variable as a reference/pointer to a ``c_uint`` object). Instead, the variable ``x`` is declared to be of the *return type of ``__tocvar__``*. Effectively a type alias is created so that in type context, ``c_uint`` means ``unsigned int``.

In addition the functions are called when doing conversion between the variable and Python objects. Such conversion is fully automatic and considered to be lossless.

Operator overloading is not considered. I.e. it is expected that normal C operations on the variable will provide the right results.

Finally, the run-time type is of course the class itself.

Examples build on the pxd file declared above.

Example 1
^^^^^^^^^

::

    #!python
    cdef c_uint x = 8
    c_func(x + 4)

This only uses ``c_uint`` as a convenient typedef, and is completely equivalent to

::

    #!python
    cdef unsigned int x = 8
    c_func(x + 4)

Note that the + operator is going to be handled C-side.

Example 2
^^^^^^^^^

::

    #!python
    o = 8
    cdef c_uint x = o
    print x
    print c_uint

This is equivalent to the following:

::

    #!python
    o = 8
    cdef unsigned int x = <unsigned int>(c_uint(o).value)
    print c_uint(x)
    print c_uint

In the latter representation, c_uint always refers to the Python c_uint class object.

Example 3
^^^^^^^^^

*This example is subject to change as the exact way type arguments will work is not decided yet.*

However, this is the context where some advantages of the above proposal really shows.

Define a class taking type arguments:

::

    cdef MyArray:
        cdef type dtype
        cdef __assume__(self, dtype):
            if dtype != self.dtype: raise AssumptionFailed(...)
            print "Assuming %r" % dtype
            return {"dtype" : dtype}

And then:

::

    #!python
    >>> cdef MyArray(dtype=c_uint) arr = MyArray(dtype=c_uint) # (a)
    Assuming <class 'ctypes.c_uint'>
    >>> cdef arr.dtype x = arr[34] # (b)
    >>> print arr.dtype # (c)
    <class 'ctypes.c_uint'>

c_uint can be used consistently but takes on different roles depending on both context and the compile-time definition of MyArray:
 * Left-hand side of (a): The compiler just notes a reference to c_uint, the meaning is not resolved yet.
 * Right-hand side of (a): It is a reference to a runtime Python object.
 * (b): "arr.dtype" is assumed to be "c_uint", which in this context is treated as typing the variable as "unsigned int"
 * (c): Again, "arr.dtype" is assumed to be "c_uint", however in this context that means a reference to a runtime object (like in (a))
