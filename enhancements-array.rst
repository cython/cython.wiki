
Proposal: Cython array type
^^^^^^^^^^^^^^^^^^^^^^^^^^^

** This is a draft! Please do not read! ;-) **

This is a proposal to add a new array type to Cython. It is not quite like conventional arrays though, in that it is much more flexible regarding storage format and storage container.

Arrays can
 * be allocated by Cython: ``cdef int[:] arr = int[0:100]()``
 * access data in C pointers: ``cdef int[:] arr = int[0:clen](some_c_int_ptr)``
 * access data in PEP 3118-supporting Python objects: ``cdef int[:] arr = obj``
 * they are reference counted, but are not full Python objects (custom reference counting)
 * they convert to the Python 3 memoryview type (or possibly a subclass thereof) when converting to object

The last point in turn allows PEP 3118-smart Python types to convert from them, e.g. ``numpy.array(cythonarray)`` and ``mpi4py.MPI.Scatter(cythonarray)`` will work when NumPy and mpi4py supports PEP 3118.

Features proposed right away (by the end of the year, hopefully summer):
 * Fast item access (``arr[obj]`` for a Python object ``obj`` would coerce the Python object to Py_ssize_t).
 * Fast slices: ``cdef int[:] onedee = twodee[4,10:15]``
 * Automatically making copies when needed on function calls (see example below)
 * Member fields:
   * shape, strides, suboffsets gives the obvious information; most users will use shape a lot but not the others
   * data return a C pointer to the data buffer
   * object returns a reference to the object owning the memory (None in the case of a converted C pointer). Note that the array may be a sub-slice out of this memory!

::

    cdef somefunc(inout int[::1] arr): # arr is contiguous
        ...
    
    cdef int[:] arr = int[0:100]()
    # arr[::2] is strided, so copy is made in and out of contiguous temporary copy
    somefunc(arr[::2])

This is especially useful for getting contiguous buffers to pass to external C or Fortran libraries.

In time, we could look at:
 * Efficient arithmetic (``a + b`` turned into a loop on the arrays a and b)
 * Making cdef classes available in arrays

Also possible:
 * To achieve full array manipulation speed, being able to (optionally, as plugins to Cython) plug in e.g. Blitz++ to generate Blitz++ C++ code for the arrays, or other plugins to make transparent parallell computations or arithmetic using a GPU.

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
