
Proposal for new buffer syntax
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

*I will launch a discussion of this after 0.11 is released -- Dag*

The primary goal of a new syntax for buffers (either in addition or by deprecating the old one long term) is to allow a natural syntax for the various *possible new features* listed below.

I cannot commit to implement it all right now :-), but knowing a general direction will allow me to code fixes in the parser in the right way, perhaps slowly facilitating the contents of this document over the course of the coming year.

It comes from doing some real-world usage of the buffer support, some inspiration from Fortran (an important background for many numerical users).

The *main difference* is that rather being a magic incantation to introduce optimizations on existing Python syntax, buffers become a first-class native type. Because of the buffer PEP I personally think this is natural; it means that we allow a "native type" that only exists in the CPython API, but not in Python or C; that seems ok to me but is certainly debatable.

The existing usecase
^^^^^^^^^^^^^^^^^^^^

The existing functionality would look like this instead:

::

    from cython import shape # or cython.buffer
    def mysum(int[:] arr):
        cdef int s
        for i in range(shape(arr, 0)):
            s += arr[i]
        return s

Here ``int[[]`` replaces ``object[int, ndim=1]``. ``int[:,]]`` is two-dimensional and so on.

``int[:]`` works pretty much like an ancestor type of the Python object above. arr can be coerced to Python object to get back the original Python object passed to the function.

Up for discussion: Attribute lookups on arr, and non-optimized indexing, could either be disallowed or passed through to the underlying object. (Looking at it as an ancestor type is a rationale for the latter).

Other options that are currently passed:
 * Read-only vs. read-write is automatic like today
 * contiguous-mode is passed as a string, e.g. ``int[:,:,"fortran"]`` for a 2D array with Fortran contiguous ordering. Default mode is "strided", one can pass "indirect" to get indirect indexing.
 * Negative indices or not can be done by ``int[[,0]]``, this is slightly more featureful than today (disallowing negative wraparound on second dimension only)

New usecases
^^^^^^^^^^^^

