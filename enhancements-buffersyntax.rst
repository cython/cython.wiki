
Proposal for new buffer syntax
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

*I will launch a discussion of this after 0.11 is released -- Dag*

The primary goal of a new syntax for buffers (either in addition or by deprecating the old one long term) is to allow a natural syntax for the various *possible new features* listed below.

I cannot commit to implement it all right now :-), but knowing a general direction will help me out still; there are a couple of [http://trac.cython.org/cython_trac/query?status=new&status=assigned&status=reopened&order=priority&keywords=~numerics issues in the tracker about buffers] and most of them would be coded in a different fashion if the below syntax is a goal.

It comes from doing some real-world usage of the buffer support to see what is needed, not needed, and slightly unclear/unhelpful in the real world, + some inspiration from Fortran (an important background for many numerical users).

The *main difference* is that rather being a magic incantation to introduce optimizations on existing Python syntax, buffers become a first-class native type. Because of the buffer PEP I personally think this is natural; it means that we allow a "native type" that only exists in the CPython API, but not in Python or C; that seems ok to me but is certainly debatable.

The existing usecase
^^^^^^^^^^^^^^^^^^^^

An alternative to the existing functionality would be code like this:

::

    from cython import shape # or cython.buffer
    def mysum(int[:] arr):
        cdef int s
        for i in range(shape(arr, 0)):
            s += arr[i]
        return s

Here ``int[:]`` is an alternative to ``object[int, ndim=1]``

``int[[,]]`` is two-dimensional and so on. This makes a clear distinction from the C array syntax and keeps it both Pythonic and the type itself legal Python.

``int[:]`` accesses only the buffer, not the corresponding Python object. Coercion from objects happen the obvious way, while coercion to objects is disallowed in earlier Python versions and gives a standard Python memoryview in newer versions. (Backwards-compatability hooks could be provided though, e.g. a ``__frombuffer__`` operator in ``numpy.pxd`` allowing efficient ``numpy.ndarray(buf)`` construction.)

Other options that are currently passed:
 * Read-only vs. read-write is automatic like today
 * contiguous-mode is passed as a string, e.g. ``int[:,:,"fortran"]`` for a 2D array with Fortran contiguous ordering. Default mode is "strided", one can pass "indirect" to get indirect indexing.
 * Negative indices or not can be done by ``int[[,0]]``, this is slightly more featureful than today (disallowing negative wraparound on second dimension only)

New usecases
^^^^^^^^^^^^

Optimize slicing, arithmetic etc.
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

With the current syntax, buffer objects behave mostly as objects, meaning that one cannot in a good way implement http://trac.cython.org/cython_trac/ticket/178 in a natural fashion (what Python object should the result of the optimized slice operation give with the current syntax?)

Similarily, it leaves the way open for "a + b" to mean something else than "invoke ``a.__add__(b)``", that is, optimize arithmetic operations on buffers. Again, doing this within the current syntax would be hard (it would mean that the sum of two NumPy arrays would suddenly be a non-NumPy object when optimizing arithmetic; hardly intuitive).

An alternative is compile-time overloaded slicing and arithmetic operators; however this has certain limits (one would need to stay within a "one arithmetic operation at the time into a temporary buffer" way of thinking, one couldn't do things leading to less memory bandwidth usage).

Cast from C pointers
^^^^^^^^^^^^^^^^^^^^

Most of the time, a C pointer comes with size information in seperate variables. This would allow one to bundle it up into one variable, pass it around in the program, perhaps extract it again, and have checked access, all without hitting Python level.

::

    def f(int nrow, int ncol, int* cptr):
        cdef int[[,]] buf = <int[:nrow,:ncol]>cptr
        # access buf like any 2D buffer
        print buf  # Coerces to memoryview
        return buf # Coerces to memoryview. This works pretty much like return <object>charptr,
                   # the user is responsible that the memory lives on as long as the Python object does

Friendly wrapping of external functions with array arguments
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

It is very common to have to write boilerplate code around external functions, copying the buffer if it is not contiguous and extracting and passing the right shape information

::

    from cython cimport shape
    cdef extern:
        int my2dsum(int nrow=shape(buf,0), int ncol=shape(buf,1), int[[,]] buf)
    
    def f(int nrow, int ncol, int* cptr):
        cdef int[[,]] buf = <int[:nrow,:ncol]>cptr
        print my2dsum(nrow, ncol, cptr) # one way of calling
        print my2dsum(buf) # does the same thing; nrow and ncol is inferred ("default values")
        print my2dsum(buf[[:2,]]) # needs to take contiguous copy
        print my2dsum(my_numpy_array) # This would be a 15-liner today

Fortran 90 has a builtin type very similar to buffers; so if wrapping Fortran is a reality then one could use the syntax there as well, i.e. something like this:

::

    cdef extern:
        fortran my2dsum(int[[,]] buf) # shape is part of Fortran's calling convention

Non-zero-based indexing
^^^^^^^^^^^^^^^^^^^^^^^

This is very useful and friendly to numerical programmers; but represents something which is not present in Python or NumPy (though writing a wrapper class doing this shifting in Python is very easy, while it is not in Cython/at C speed). I expect this to be a bit controversial?

::

    def f(int[-10:] buf):
        print buf[-10] # first element
        print buf[10] # 20th element
        print buf[-11] # not legal! Mixing wraparound and non-zero-based would be a mess.

Recall from above that "0:" would disabled negative indexing; so that is just a special case of this, and not providing a start means "Python wraparound behaviour".

ndim-generic code
^^^^^^^^^^^^^^^^^

It leaves open a very convenient syntax for declaring ndim-generic features:

::

    cdef int[...] buf # any number of dimensions

Implementation
^^^^^^^^^^^^^^

Just trust me that I've given it a thought and that the features scetched here can be done :-) The implementation would have to be very gradually, but it would give me a direction. Also [:codeprojects] could help out.
