
CEP 517: Cython array type
^^^^^^^^^^^^^^^^^^^^^^^^^^

This is a proposal to add a new array type to Cython. It is not quite like conventional arrays though -- it is much more flexible regarding storage format and storage container.

Arrays can
 * be allocated by Cython: ``cdef int[:] arr = int[:100]()``
 * access data in C pointers: ``cdef int[:] arr = int[:some_len](some_c_int_ptr)``
 * access data in PEP 3118-supporting Python objects: ``cdef int[:] arr = obj``
 * they are reference counted, but are not full Python objects (custom reference counting)
 * they convert to the Python 3 memoryview type (or possibly a subclass thereof) when converting to object
 * supports any memory layout supported by PEP 3118 (contiguous, strided memory, indirect/pointer lookup, or any combination thereof on different dimensions)
 * because full PEP 3118 is very slow (one if-statement per dimension per access), it is possible to make a rich set of restrictions through the declaration syntax to fit the particular usecase, see examples below

The conversion to memoryview in turn allows PEP 3118-smart Python types to convert from them, e.g. ``numpy.array(cythonarray)`` and ``mpi4py.MPI.Send(...cythonarray...)`` will work when NumPy and mpi4py supports PEP 3118.

Features proposed right away (by the end of the year, hopefully summer):
 * Fast item access (``arr[obj]`` for a Python object ``obj`` would coerce the Python object to Py_ssize_t).
 * Fast slices: ``cdef int[:] onedee = twodee[4,10:15]``
 * Automatically making copies when needed on function calls (see example below)
 * Member fields:
   * shape, strides, suboffsets gives the obvious information; most users will use shape a lot but not the others
   * data return a C pointer to the data buffer
   * object returns a reference to the object owning the memory (None in the case of a converted C pointer). Note that the array may be a sub-slice out of this memory!

Features that are made possible syntax-wise, but require further discussion and available developer time:
 * Efficient arithmetic (``a + b`` turned into a loop on the arrays a and b)
 * Making cdef classes available as array dtype
 * To achieve better array calculation speed, make it possible to make numerical plugins for Cython. E.g. Blitz++ to generate Blitz++ C++ code for the arrays, or other plugins to do the computations in parallell or using a GPU. This would provide a high-level seperation between expression of calculation and execution method (which doesn't matter that much if you're using Python anyway, but when one goes to Cython for speed, let's give'em the whole package).

Example scenarios
^^^^^^^^^^^^^^^^^

Getting array data in and out of external libraries
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Any current support here relies on first converting to/from a NumPy array, then using the NumPy C API. This is tedious and verbose.

With this proposal, and Kurt's work on it over summer, one can simply do

::

    from cython.array import *
    cdef wrapperfunc(inout int[::contig, ::1] arr):
        clibfunc(arr.data, arr.shape[0], arr.shape[1])
    

Here, wrapperfunc is declared to accept C-contiguous arrays (::1 marks the contiguous dimension, which can be any one of them). Arrays that has such properties are passed straight through; otherwise data is copied both in and out (due to the inout specifier). Other possible specifiers are "in", "out" and "direct" (with direct, copies are disallowed, useful e.g. for "set_output_buffer"-type functions).

In the other direction, support for many styles of external arrays would be made more easy. Coerce a contiguous C matrix to memoryview and then a NumPy array:

::

    import numpy
    cdef CMatrix_to_numpy(CMatrixContiguous mat):
        cdef double[[,]] cythonarr = double[:mat.nrow, :mat.ncol](<double*>mat.data)
        return numpy.array(cythonarr)

*Note* that in this example, modifying the resulting NumPy array would also modify the given CMatrixContiguous object.
If CMatrix is using the ``double**`` format instead, i.e. pointers to rows, we can accomodate that as well:

::

    from cython.array import ptr
    import numpy
    cdef CMatrix_to_numpy(CMatrixRowPointers mat):
        cdef double[[:ptr,]] cythonarr = double[:mat.nrow, :mat.ncol](<double**>mat.data)
        return numpy.array(cythonarr)

While the notation might seem complex, it should be quite obvious to power users, and ``ctypedef``s can save the rest.

Numerical calculations
^^^^^^^^^^^^^^^^^^^^^^

The current support for accessing buffers, like NumPy arrays, is very convenient, but inherently can't be pushed much further within the current design constrains (e.g. no explicit NumPy support in the Cython compiler). While I expect this mode to continue to be useful, Cython arrays can be a "next step" up the performance vs. non-Python-ness ladder (dropping Cython and calling external Fortran code instead is certainly a bigger step!)

::

    cdef np.float64_t[[,]] arr = np.arange(100**2, dtype=np.float64).reshape(100,100)
    cdef np.float64_t[:] row
    cdef int i, j
    with nogil:
        row = arr[3, :] # No Python operations here
    
        # Perhaps in time:
        for i, row in enumerate(arr[startrow:endrow, ...]):
            for j, value in enumerate(row[10:30]):
                row[j] = i * j * value
    arr *= arr**2 # In time, this could be allowed, being turned into a loop directly
    arr = np.sin(arr)
    # The above would have a Python call overhead, but PEP 3118 can
    # at least ensure interopability with NumPy builtins.
    # If NumPy wishes, at any rate, it's up to them.

Pros and cons
^^^^^^^^^^^^^

Pros:
 * The sky is the limit with regards to how convenient/optimized numerical programming in Cython can be made
 * Convenient coding towards any array "backend", don't have to copy in and out of NumPy first
 * Provides an array type, which has been requested now and then
 * Can perhaps be justified on the grounds that it makes it easy to manipulate PEP 3118 memory, which is a likely reason for stepping from Python to compiled code in the first place. This doesn't have to be NumPy or science-related at all.

Cons:
 * New, Cython-specific API (which however will look awfully familiar to NumPy users...)
 * Isn't the main thought of Cython to only speed up Python code or wrap C code? This feels too much like adding something entirely new to the language.
 * Isn't it better to just use Fortran than reimplement it and bog down the Cython language?

Appendix: Pure Python mode
^^^^^^^^^^^^^^^^^^^^^^^^^^

While being Cython-specific, making them available in pure Python mode shouldn't be that hard -- at least if one allow for the ``cython.array`` shadow-submodule to be written in Cython (then compiled and installed as part of Cython installation). Writing a "run-time" version of the above array object would not be hard (and if it is, just use NumPy), and the shadow types can be made to construct array types on ``__getindex__``.
