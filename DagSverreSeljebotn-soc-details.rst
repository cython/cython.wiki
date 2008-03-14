WORK IN PROGRESS

Developing Cython for easy NumPy integration: Details
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This is my plan for my proposed Summer of Code project.

Plan
^^^^

If one looks at the examples below it is possible to see right away what lines of code that must be generated for the wanted examples.

Cython has (like it's ascendant Pyrex) quite a set of extra keywords intended for convenient C library wrapping. However these are usually only used within seperate ``pxd``-files specific to the libraries one wants to use. In other words

Types with attributes
^^^^^^^^^^^^^^^^^^^^^

Currently Cython doesn't support the ``numpy.ndarray(numpy.uint8, 2)`` syntax I use. For NumPy, the type attributes will be used as a convenient way to make assumptions about the type of the contents in the array and its number of dimensions (which is dynamic for NumPy arrays), this is needed in order to generate efficient C code.

If somebody wants to support convenient C++ template wrapping in Cython then this work will be a good fit.

I already started investigating this and I will be surprised if it takes more than two days. A draft specification is written at [enhancements/typeparameters].

Subtasks:
 * Modify the parser so that it puts information about the type parameters in the source tree
 * Modify the internal Cython type management system so that the information is available through it
 * Add a syntax in ``pxd`` files to declare possible type argument, and add code to raise compiler errors if the restrictions are not met.
 *

Extending the Cython parser and type system so that declaring parametrized types is possible, since the NumPy types needs parameters.

 * Implement type-wide operator overloading, so that types can specify custom behaviour when instances of given types are operated on. This includes support for the NumPy array indexing that must happen.
 * In a similar way, implement hooks for types to introduce custom behaviour for when objects of the given type enters or leaves scope.
 * Currently the Cython native types and Python types live in seperate namespaces which is confusing to new users, make an effort to merge the two (optional).
 * Split the type analysis and type coercion phases in the compiler so that parse tree operations can be run in-between.

[#examples]

Example code
^^^^^^^^^^^^

(These examples are of course a bit contrived and would all be done directly with NumPy in reality.)

The code snippet given in my application was this:

::

    import numpy
    
    def negative_grayscale_image(numpy.ndarray(numpy.uint8, 2) img):
      cdef int i, j
      for i in range(arr.shape[0]):
        for j in range(arr.shape[1]):
          img[i, j] = 255 - img[i, j]

The corresponding code that will work within current Cython is this:

::

    import numpy
    cimport c_numpy
    
    def negative_grayscale_image(c_numpy.ndarray img):
      if img.nd != 2:
        raise ValueError("Array is not 2-dimensional")
      if img.dtype != numpy.dtype(numpy.uint8):
        raise ValueError("Array does not contain numpy.uint8 elements")
    
      cdef int d_i, d_j, i, j
      d_i = arr.strides[0] / sizeof(c_numpy.npy_uint8)
      d_j = arr.strides[1] / sizeof(c_numpy.npy_uint8)
      cdef c_numpy.npy_uint8* buf = <c_numpy.npy_uint8*>img.data
      for i in range(arr.dimension[0]):
        for j in range(arr.dimension[1]):
          buf[i * d_i + j * d_j] = 255 - buf[i * d_i + j * d_j]

If the indices isn't known to be valid (which they at least in principle could be in a for-loop) things get a bit more complicated, so here's another example, also allowing for negative indices. See in the Overview section above.

Wanted Cython code:

::

    def invert_grayscale_pixel(c_numpy.ndarray(numpy.uint8, 2) img, int i, int j):
      buf[i, j] = 255 - buf[i, j]

Usage:

::

    invert_grayscale_pixel(img, 0, 0) # Invert upper-left corner
    invert_grayscale_pixel(img, -1, -1) # Invert lower-right corner

Cython code needed now:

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

