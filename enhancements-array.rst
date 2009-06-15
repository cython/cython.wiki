
CEP 517: Cython array type
^^^^^^^^^^^^^^^^^^^^^^^^^^

This is a proposal to add a new, multidimensional array type to Cython. It is not quite like conventional arrays though -- it is much more flexible regarding storage format and storage container.

Arrays can
 * be allocated by Cython: ``cdef int[[,]] arr = int[:100,:100]()``
 * access data in C pointers: ``cdef int[[,]] arr = int[:nrow, :ncol](some_c_int_ptr)``
 * access data in any PEP 3118-supporting Python objects: ``cdef int[[,]] arr = obj``.

Arrays can be indexed, or taken sub-slices of.

What does this make possible that can't be done otherwise?
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

It would be nice to have some mechanism for accessing PEP 3118 buffers and C array data in the same way, and conveniently pass handles to array data between Python and C.

This can be done through a library though. The reason it is proposed to build it in is:
 * A convenient syntax, which also allows being more explicit about buffer access than [[the current solution|enhancements/buffer|the current solution]].
 * It facilitates efficient slices. (Not very important.)
 * It is strictly required for [[SIMD operations|enhancements/simd|SIMD operations]], which can then be supported in the future.

Details
^^^^^^^

Arrays
 * represent seperate views to the same underlying buffer (refcounted etc.)
 * convert to the Python 3 memoryview type (or possibly a subclass thereof) when converting to object -- this in turn facilitates interopability with Python libraries
 * supports any memory layout supported by PEP 3118 (though typically a subset of the memory layouts is selected on a variable for speed reasons; e.g. ``int[:,::1]`` could be contiguous on second dimension)

Features proposed:
 * Fast item access
 * Fast slices: ``cdef int[:] onedee = twodee[4,10:15]``
 * Automatically making copies when needed on function calls (see example below)
 * Member fields:
   * shape, strides, suboffsets gives the obvious information; most users will use shape a lot but not the others
   * data return a C pointer to the data buffer
   * object returns a reference to the object owning the memory (None in the case of a converted C pointer). Note that the array may be a sub-slice out of this memory!
 * A copy method (taking an optional parameter for which memory layout to use)
 * A new magic module, ``cython.array``, which may contain some special methods for use with these arrays:
   * ``ndenumerate`` etc., for constructing efficient loops over the arrays
   * Perhaps ``cat``, ``rcat``, ``ccat``... -- Respectively concatenation of 1D arrays, and row/column concatenation of 2D arrays
   * Possibly some compiler directives
 * Possibly one could declare ``int[...]`` (e.g. ellipsis instead of slices), which would be an array for which ndim is not known. Such an array *can* be efficiently enumerated (``ndenumerate``) and be subject to SIMD operations etc.. However direct item access/indexing would be disallowed.

See [[SIMD operations|enhancements/simd|SIMD operations]] for ideas on arithmetic operator behaviour.

Slices follow the NumPy syntax (pass ... for "the rest of the dimensions", pass ``None`` to create a new, 1-length dimension).

*Resizing* might never happen, as PEP 3118 does not support it (though we could make custom extensions to the API...). But we could provide utility functions to concatenate arrays etc. into new buffers.

Example scenarios
^^^^^^^^^^^^^^^^^

Getting array data in and out of external libraries
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Any current support here relies on first converting to/from a NumPy array, then using the NumPy C API. This is tedious and verbose.

With this proposal, and Kurt's work on the "copy-side" of it over summer, one can simply do

::

    #!python
    from cython.array import *
    cdef wrapperfunc(inout int[::contig, ::1] arr):
        clibfunc(arr.data, arr.shape[0], arr.shape[1])
    

Here, wrapperfunc is declared to accept C-contiguous arrays (::1 marks the contiguous dimension, which can be any one of them). Arrays that has such properties are passed straight through; otherwise data is copied both in and out (due to the inout specifier). Other possible specifiers are "in", "out" and "direct" (with direct, copies are disallowed, useful e.g. for "set_output_buffer"-type functions).

In the other direction, support for many styles of external arrays would be made more easy. Coerce a contiguous C matrix to memoryview and then a NumPy array:

::

    #!python
    import numpy
    cdef CMatrix_to_numpy(CMatrixContiguous mat):
        return numpy.array(double[:mat.nrow, :mat.ncol](<double*>mat.data))

*Note* that in this example, modifying the resulting NumPy array would also modify the given CMatrixContiguous object.

If CMatrix is using the ``double**`` format instead, i.e. pointers to rows, we can accomodate that as well:

::

    #!python
    from cython.array import ptr
    import numpy
    cdef CMatrix_to_numpy(CMatrixRowPointers mat):
        return numpy.array(double[:mat.nrow:ptr, :mat.ncol](<double**>mat.data))

This relies on numpy.array making copies if it cannot accomodate the memory layout. But we could introduce a copy method to make explicit copies; using mock syntax:

::

    #!python
    ...
        return numpy.array(double[:mat.nrow:ptr, :mat.ncol](<double**>mat.data).copy(double[:,::1]))

While the notation might seem complex, it should be quite obvious to power users, and ``ctypedef``s can save the rest.

Numerical calculations
^^^^^^^^^^^^^^^^^^^^^^

The current support for accessing buffers, like NumPy arrays, is very convenient, but inherently can't be pushed much further within the current design constrains (e.g. no explicit NumPy support in the Cython compiler). While I expect this mode to continue to be useful, Cython arrays can be a "next step" up the performance vs. non-Python-ness ladder (dropping Cython and calling external Fortran code instead is certainly a bigger step!)

::

    #!python
    cdef np.float64_t[[,]] arr = np.arange(100**2, dtype=np.float64).reshape(100,100)
    cdef np.float64_t[:] row
    cdef int i, j
    with nogil:
        row = arr[3, :] # No Python operations here
    
        # Perhaps in time:
        for i, row in enumerate(arr[startrow:endrow, ...]):
            for j, value in enumerate(row[10:30]):
                row[j] = i * j * value

Pros and cons
^^^^^^^^^^^^^

Pros:
 * The sky is the limit with regards to how convenient/optimized numerical programming in Cython can be made
 * Provides an array type, which has been requested now and then
 * Convenient shuffling around of array data between C and any appropriate Python object

Cons:
 * New, Cython-specific API (which however will look awfully familiar to NumPy users...)
 * Isn't the main thought of Cython to only speed up Python code or wrap C code? This feels too much like adding something entirely new to the language.

Appendix: Pure Python mode
^^^^^^^^^^^^^^^^^^^^^^^^^^

While being Cython-specific, making them available in pure Python mode shouldn't be that hard -- at least if one allow for the ``cython.array`` shadow-submodule to be written in Cython (then compiled and installed as part of Cython installation). Writing a "run-time" version of the above array object would not be hard (and if it is, just use NumPy), and the shadow types can be made to construct array types on ``__getindex__``.
