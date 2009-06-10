
Proposal: Cython array type
^^^^^^^^^^^^^^^^^^^^^^^^^^^

** This is a draft! Please do not read! ;-) **

This is a proposal to add a new array type to Cython. It is not quite like conventional arrays though, in that it is much more flexible regarding storage format and storage container.

Arrays can
 * be allocated by Cython: ``cdef int[:] arr = int[:100]()``
 * access data in C pointers: ``cdef int[:] arr = int[:clen](some_c_int_ptr)``
 * access data in PEP 3118-supporting Python objects: ``cdef int[:] arr = obj``
 * they are reference counted, but are not full Python objects (custom reference counting)
 * they convert to the Python 3 memoryview type (or possibly a subclass thereof) when converting to object
 * supports any memory layout supported by PEP 3118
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

Features that is now made possible, but may not be done so soon:
 * Efficient arithmetic (``a + b`` turned into a loop on the arrays a and b)
 * Making cdef classes available as array dtype
 * To achieve better array calculation speed, being able to (optionally!, as plugins to Cython) plug in e.g. Blitz++ to generate Blitz++ C++ code for the arrays, or other plugins to do the computations in parallell or using a GPU.

Example scenarios
^^^^^^^^^^^^^^^^^

Getting array data in and out of external libraries
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Any current support here relies on first converting to/from a NumPy array, then using the NumPy C API. This is tedious, verbose, and can in some cases mean an extra array copy.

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

If CMatrix is using the ``double**`` format instead, i.e. pointers to rows, we can accomodate that as well:

::

    from cython.array import ptr
    import numpy
    cdef CMatrix_to_numpy(CMatrixRowPointers mat):
        cdef double[[:ptr,]] cythonarr = double[:mat.nrow, :mat.ncol](<double**>mat.data)
        return numpy.array(cythonarr)

Numerical calculations
^^^^^^^^^^^^^^^^^^^^^^

The current support for accessing buffers, like NumPy arrays, is very convenient, but inherently can't be pushed much further within the current design constrains (e.g. no explicit NumPy support). While I expect this mode to continue to be useful, Cython arrays can be a "next step" when more speedups are needed.

1) In particular arrays will allow efficient slicing:

::

    cdef np.float64_t[[,]] arr = np.arange(100**2, dtype=np.float64).reshape(100,100)
    cdef np.float64_t[:] row
    for i, row in enumerate(arr[startrow:endrow, ...]):
        for j in row[10:30]:
            row[j] = i * j
    arr *= arr**2 # In time, this could be allowed, being turned into a loop directly
    arr = np.sin(arr)
    # Python call overhead, but PEP 3118 can ensure interopability with
    # NumPy builtins. If NumPy wishes, at any rate.

2) Automatic loops over arrays must be dealt with in further detail, but it seems clear that arrays make this a possible extension of the language.

3) Being

Pros and cons
^^^^^^^^^^^^^

Pros:
 * The sky is the limit with regards to how convenient/optimized numerical programming can be made, it opens up a way to add all the features people have wished for (efficient slicing, more efficient arithmetic than NumPy and so on all cannot be done within the existing framework).
 * Allows conveniently writing methods that do reasonably complex things on any Python object or C buffer (i.e. don't have to convert things back and forth to NumPy to do operations on memory living in non-NumPy Python objects)

Cons:
 * Cython-specific API
 * Isn't the main thought of Cython to only speed up Python code or wrap C code? This feels too much like adding something entirely new to the language.
 * Isn't it better to just use Fortran or Blitz++ than reimplementing them?

Some details
^^^^^^^^^^^^

The memory layout model is modelled after PEP 3118, which conveniently is a superset of any kind of C or Fortran arrays.

The full PEP 3118 makes for very slow access though (one if-test per dimension per access). Because of this it is possible to arbitrarily restrict the memory layouts an array variable supports.

Assume ``from cython.buffer import *``. Then:
||**Array data source**||**Making the Cython array**||
||C: ``int c_arr[40][40]``||``cdef int[:,::1] arr = int[:40,:40](c_arr)``||
||C: ``int** foo`` (pointers to contiguous rows)||{{{cdef int[:ptr,::1] arr = int[:nrow:ptr,:ncol:1](c_arr)||
||Any NumPy array||{{{cdef int[[,]] arr = np_arr||
||Faster access for NumPy array which is contiguous in one of the dimensions||{{{cdef int[:,::1] arr = np_arr||
||Access NumPy array but ensure it is fully contiguous, for passing to external code||{{{cdef int[::contig,::1] arr = np_arr||

The API
^^^^^^^

 * ``arr.shape`` contains shape
 * ``arr.strides`` contains strides
 * ``arr.data`` contains a pointer to the buffer
 * ``arr.object`` contains a reference to the Python object backing up the storage for the array, or None if the storage is a C pointer. **Note** that the array can be a sub-slice of such an object; arr.object[3] is not == arr[3] in general.
 * In NumPy ``arr[i]`` is the same as ``arr[i, ...]`` (in more than one dimension, i.e. ``arr[i]`` takes a slice), this would likely be disabled at first (easier to add than to remove)
