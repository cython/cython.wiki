
Proposal for a new buffer syntax
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * Author: Dag Seljebotn

What is the problem?
^^^^^^^^^^^^^^^^^^^^

The current syntax is e.g.

::

    cdef object[int, mode="fortran"] x
    cdef np.ndarray[double, ndim=2] y

This comes from viewing the buffer syntax as an optimization of the Python [] operator in certain special cases. Any non-optimizable operations are passed to the underlying object. In addition, the typename controls the default access mode ("strided" vs. "indirect").

Advantages:
 * It allows Python/NumPy syntax (except for in variable declaration), so one can simply add types to existing code

Disadvantages:
 * Often one forget to type the indices, or indices in the wrong way (arr[i][j]) or similar without a warning at all that the code will be slowed down by a factor of hundreds
 * The mechanism itself is rather crude (only optimizes one specific case), yet the syntax doesn't show this, and so one gets a "magic" feel to it.

Proposed solution
^^^^^^^^^^^^^^^^^

The proposed solution would be introducing buffers as a first class native type with a new syntax.

::

    cdef int[:] buf = obj
    print buf[2] # fast access
    print obj.some_method()
    print buf.some_method() # NOT ALLOWED!

The syntax would embed everything needed to know for optimizing PEP 3118 buffer access without knowing anything about the underlying object type (like NumPy arrays) at all, or allowing operations on the object owning the buffer directly.

PEP 3118 allows for a very wide class of buffer layouts; restricting this is possible in a lot of ways and almost any restriction can give a lot of speedup.

It could work like this. Assume ``from cython import strided, contig, full, ptr``:

 * ``int[[,:,]]`` is 3D strided mode.
 * ``int[::strided, ::strided, ::strided]`` is the same written out in full
 * ``int[:,:,::1]`` is 3D mode with last index contiguous (knowing this can speed up loops a lot)
 * ``int[::contig, ::contig,::1]`` is 3D C-contiguous mode
 * ``int[::1,::contig,::contig]`` is 3D Fortran-contiguous mode
 * ``int[::strided, ::strided, ::strided(1)]`` is again the same in full
 * ``int[::full, ::full]`` is generic 2D buffer supporting *any* layout (adds lots of branches...)
 * ``int[::ptr, ::1]`` is a strided array of pointers to contiguous arrays.
 * ``int[::ptr(1), ::1]`` is a contiguous array of pointers to contiguous arrays.

Of course, all this mustn't be supported at once.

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
