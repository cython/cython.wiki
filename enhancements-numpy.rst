
NumPy integration
^^^^^^^^^^^^^^^^^

 * Author: DagSverreSeljebotn (though the ideas seems to have been around a long time)
 * Status: Idea

Accessing through the Python API is too slow, so with Cython one would like an additional API for NumPy access so that C code can be generated that operates directly on the internal NumPy structure.

Description
^^^^^^^^^^^

The exact names for arguments, constants etc. used are only suggestions and will probably change. The c_numpy module represents the current state of Cython module imports, being able to write "numpy" instead belong to a seperate document.

NumPy arrays are very flexible -- each array object can have any number of dimensions, the data can be ordered in different ways, and the array can contain data of many different types. In order to be able to compile efficient C code the properties of an array must however be known compile-time.

The solution to this is using [:enhancements/typeparameters: type arguments] to specify a "subtype" of a c_numpy.ndarray, like this:

::

    c_numpy.ndarray(c_numpy.uint64, 3) # three-dimensional unsigned 64-bit int
    c_numpy.ndarray(dtype=c_numpy.float, nd=1) # one-dimensional float array
    c_numpy.ndarray(c_numpy.int32, mode=numpy.FORTRAN) # 32-bit int, number of dimensions not known compile-time, Fortran-contigous style

Possible type arguments:

**dtype**: The type of the data in the array. This is mandatory, as one cannot otherwise know the type of the data to be put into/retrieved from the array. (In time, C++-style template programming might be supported in Cython, but from the perspective of NumPy integration the type would still be strictly specified.) If dynamic type knowledge is needed, one should either code manually against the NumPy data structures or use the Python API for access.

 If an array object containing a different runtime dtype is assigned to a variable declared with a mismatching dtype then a TypeError is raised:

::

    cdef c_numpy.ndarray(c_numpy.float, 2) x
    x = numpy.zeros([10, 10], dtype=numpy.int) # Raises an exception

**mode**: Access mode, which specifies how data is ordered. Default value is c_numpy.ND, making no assumptions about how the data is ordered. Other possible values are c_numpy.C and c_numpy.FORTRAN specifying that the data is C or FORTRAN contiguous.

If there is a mismatch between the mode of the declared variable and the object assigned to it, an exception will be raised runtime. Often a function will then fall back to copying the array instead, or reorder the array. (If needed, a "copy" argument could be added.)

**nd**: The number of dimensions. Can be any positive integer if **mode** is numpy.ND, *must* be 1 otherwise.

If access mode is c_numpy.ND then access of the data happens by passing one coordinate for each dimension:

::

    arr[3, 4, 5] = 10 # nd parameter of arr is 3, mode is c_numpy.ND

If the access mode is C or FORTRAN then only one coordinate should be passed, ie the buffer is accessed directly.

Experiments
^^^^^^^^^^^

Some discussion of the kind of code GCC will generate for multi-dimensional array access is [:enhancements/numpy/gcc: here].

Current access method
^^^^^^^^^^^^^^^^^^^^^

The following code manipulates a single pixel in a 2-D array with bounds checking, allowing negative indices.

::

    def invert_grayscale_pixel(c_numpy.ndarray img, int i, int j):
      if img.nd != 2:
        raise ValueError("Array is not 2-dimensional")
      if img.dtype != numpy.dtype(numpy.uint8):
        raise ValueError("Array does not contain numpy.uint8 elements")
      cdef int d_i, d_j, len_i, len_j, i, j
    
      d_i = arr.strides[0] / sizeof(c_numpy.npy_uint8)
      d_j = arr.strides[1] / sizeof(c_numpy.npy_uint8)
      len_i = arr.dimension[0]
      len_j = arr.dimension[0]
    
      if i < 0:
        i = len_i + i
        if i < 0: raise IndexError("Array index out of bounds")
      elif i >= len_i:
        raise IndexError("Array index out of bounds")
    
      if j < 0:
        j = len_j + j
        if j < 0: raise IndexError("Array index out of bounds")
      elif j >= len_j:
        raise IndexError("Array index out of bounds")
    
      cdef c_numpy.npy_uint8* buf = <c_numpy.npy_uint8*>img.data
      buf[i * di + j * dj] = 255 - buf[i * di + j * dj]
    

For contrast, the corresponding (must less efficient) Python code is this:

::

    def invert_grayscale_pixel(img, i, j):
     img[i, j] = 255 - img[i, j]

The goal is automated translation of the **easy to read and write** code to the **fast code** above when a little bit of typing information is provided.

(of course this is not entirely fair - most of the code is a constant overhead for accessing the array, so accessing more than one pixel would even it out a little bit.)
