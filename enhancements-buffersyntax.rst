
Proposal for a new buffer syntax
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * Author: Dag Seljebotn

(Under construction)

What is the problem?
^^^^^^^^^^^^^^^^^^^^

The current syntax is

::

    cdef python_container_type[contained_c_type, ndim=2, other options] x

Normally this is

::

    cdef np.ndarray[double, ndim=2] x

This comes from viewing the buffer syntax as an optimization of the Python [] operator in certain special cases. Any non-optimizable operations are passed to the underlying object. In addition, the typename controls the default access mode ("strided" vs. "indirect").

Intro
^^^^^

The primary goal of a new syntax for buffers is to allow a natural syntax for the various *possible new features* listed below. It can be in addition to or as a replacement for [[the old syntax|enhancements/buffer|the old syntax]] (in the latter case I'd argue to keep the old around until a 1.0 release).

I cannot commit to implement it all right now, but knowing a general direction will help me out still; there are a couple of [[issues in the tracker about buffers|http://trac.cython.org/cython_trac/query?status=new&status=assigned&status=reopened&order=priority&keywords=~numerics|issues in the tracker about buffers]] and most of them would be coded in a different fashion if the syntax below is a goal.

The main difference is that rather being a magic incantation to introduce optimizations on existing Python syntax, buffers become a first-class native type. Because of the buffer PEP I personally think this is natural; it means that we allow a "native type" that only exists in the CPython API, but not in Python or C; that seems ok to me but is certainly debatable.

The existing usecase
^^^^^^^^^^^^^^^^^^^^

An alternative to the existing syntax would be code like this:

::

    from cython import shape # or cython.buffer
    def mysum(int[:] arr):
        cdef int s
        for i in range(shape(arr, 0)):
            s += arr[i]
        return s

Here ``int[:]`` is an alternative to ``object[int, ndim=1]``.

``int[[,:,]]`` is three-dimensional and so on. This makes a clear distinction from the C array syntax and it looks more Pythonic. Also it is within the Python grammar.

``int[:]`` accesses only the buffer, not the corresponding Python object. Coercion from objects acquire a buffer view, while coercion to objects is disallowed in earlier Python versions and gives a standard Python memoryview in newer versions (backports could also be done, though likely e.g. a ``__frombuffer__`` operator in ``numpy.pxd`` for efficient ``numpy.ndarray(buf)`` construction works better with less efforts).

 * Read-only vs. read-write is automatic like today
 * Mode is passed as a string, e.g. ``int[:,:,"fortran"]`` for a 2D array with Fortran contiguous ordering. Default mode is "strided", one can pass "indirect" to get indirect indexing.
 * Negative indices or not can be done by ``int[[,0]]``, this is slightly more featureful than today (disallowing negative wraparound on second dimension only)

Main differences from today, in the context of NumPy:

::

    def f():
        cdef int[:] a = ..., b = ..., c
        c = a + b    # would not work before new features are implemented
        c = a[2:110] # would not work before new features are implemented
        print a.flags # nope

So, ``int[:]`` represents only the buffer and not the NumPy array object. Slicing and arithmetic on these buffers would be nice to have, and especially slicing would likely be done soon after, but they would not happen through NumPy.

New usecases
^^^^^^^^^^^^

Again, these serve as demonstrations of why it might be worth it introducing this syntax; they are not at all a prerequisite for it.

Cast from C pointers
^^^^^^^^^^^^^^^^^^^^

Most of the time, a C pointer comes with size information in seperate variables. This would allow one to bundle it up into one variable, allowing more high-level access to the data.

::

    cdef f(int nrow, int ncol, int* cptr):
        cdef int[[,]] buf = <int[:nrow,:ncol]>cptr
        # access buf like any 2D buffer
        print buf  # Coerces to memoryview
        return buf # Coerces to memoryview. This works pretty much like return <object>charptr,
                   # the user is responsible that the memory lives on as long as the Python object does

Cython array type
^^^^^^^^^^^^^^^^^

Keep one language feature for arrays/buffers, rather than introducing [[C arrays as seperate concepts from buffers|enhancements/arraytypes|C arrays as seperate concepts from buffers]]:

::

    cimport cython
    def f():
        cdef cython.int[[,]] arr = cython.int[:20,:20]() # or, cython.array(cython.int, (20,20))
        ... modify arr ...
        return c_func(arr) # coerce to int* if the buffer is C-contiguous,
                           # can be checked runtime or guaranteed/optimized by flow analysis

Buffers keep an object reference anyway, so the semantics of the array is like a refcounted Python object. However, control flow analysis can always optimize the implementation to keep it a pure C array all the way without any buffer things, without complicating the Cython language more. (I.e. if the arr variable is never reassigned, simply make it a simple C pointer and malloc/free the memory).

Friendly wrapping of external functions with array arguments
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

It is very common to have to write boilerplate code around external functions, copying the buffer if it is not contiguous and extracting and passing the right shape information. This can be automated:

::

    from cython cimport shape
    cdef extern:
        int my2dsum(int nrow=shape(buf,0), int ncol=shape(buf,1), int[[,]] buf)
    
    cdef f(int nrow, int ncol, int* cptr):
        cdef int[[,]] buf = <int[:nrow,:ncol]>cptr
        print my2dsum(nrow, ncol, cptr) # one way of calling
        print my2dsum(buf) # does the same thing; nrow and ncol is inferred ("default values")
        print my2dsum(buf[[:-2,]]) # needs to take contiguous copy
        print my2dsum(my_numpy_array) # This would be a 15-liner today

This *can* be done with the existing syntax as well; but having ``objet[int]`` mean ``int*`` in extern cdefs seems more odd than having ``int[:]`` mean it...

Fortran 90 has a builtin type very similar to buffers; so if wrapping Fortran ever becomes a reality then one could use the syntax there as well, i.e. something like this:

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

Recall from above that "0:" would disable negative indexing; which fits nice together with this.

ndim-generic code
^^^^^^^^^^^^^^^^^

It leaves open a very convenient syntax for declaring ndim-generic features:

::

    cdef int[...] buf # any number of dimensions

Optimize slicing, arithmetic etc.
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

With the current syntax, buffer objects behave mostly as objects, meaning that one cannot in a good way optimize slicing (http://trac.cython.org/cython_trac/ticket/178) in a natural fashion (what Python object should the result of the optimized slice operation give with the current syntax?)

Similarily, it leaves the way open for "a + b" to mean something else than "invoke ``a.__add__(b)``", that is, optimize arithmetic operations on buffers. Again, doing this within the current syntax would be hard (it would mean that the sum of two NumPy arrays would suddenly be a non-NumPy object when optimizing arithmetic; hardly intuitive).

An alternative is compile-time overloaded slicing and arithmetic operators; however this has certain limits (one would need to stay within a "one arithmetic operation at the time into a temporary buffer" way of thinking, one couldn't do things leading to less memory bandwidth usage; see Numexpr).
