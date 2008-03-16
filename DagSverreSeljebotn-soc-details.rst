WORK IN PROGRESS

Developing Cython for easy NumPy integration: Details
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This is my plan for my proposed Summer of Code project.

Plan
^^^^

If one looks at the examples below it is possible to see right away what lines of code that must be generated for the wanted examples.

Cython has (like it's ascendant Pyrex) quite a set of extra keywords intended for convenient C library wrapping. However these are usually only used within seperate ``pxd``-files specific to the libraries one wants to use. In other words

The following proposals will be implemented. In sum they will allow easy NumPy integration; concept code for integrating NumPy through a standard .pxd-declaration-file is included at the bottom of this document.

1. Types with attributes
^^^^^^^^^^^^^^^^^^^^^^^^

Description: [:enhancements/typeparameters: Type arguments]

Currently Cython doesn't support the ``numpy.ndarray(numpy.uint8, 2)`` syntax. For NumPy, the type attributes will be used as a convenient way to make assumptions about the type of the contents in the array and its number of dimensions (which is dynamic for NumPy arrays); this is needed in order to generate efficient C code.

Implementing this will also provide a generic Cython language feature that can be used for many things. Also it will provide a good start towards convenient C++ template wrapping through Cython.

I estimate about a week for a solid implementation of this, including the "template member methods" suggestion if that is accepted.

2. Work on parse tree transforms and split type analysis and type coercion
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

I have already contributed a patch to Cython that makes it possible to introduce new functionality through reasonably independent code tree transforms (http://wiki.cython.org/enhancements/parsetreetransforms). Currently the operation of Cython is this:
 * The code is parsed and put in a parse tree
 * The nodes of the parse tree contains methods for everything that must happen (type detection, outputting C code, etc.).
 * These nodes are called in a recursive fashion for everything that must happen.

todo...

Specifically, any changes

To implement the remaining features, it is necesarry to extend this approach

This change has already got wide accept on the Cython mailing list.

3. Operator overloading for types + enter/leaving scope
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

4. Polish NumPy integration
^^^^^^^^^^^^^^^^^^^^^^^^^^^

Much of this will be done in parallel with the other tasks as test code and examples, but there's sure to be some polishing left. Basically, make sure that a ``numpy.pxd`` can be written.

If a surprise turns up and some unforeseen features are needed for NumPy integration, and I cannot quickly work out a nice general approach to them, then I might take a short-cut by introducing a custom, pluggable NumPy transform in the Cython compilation pipeline that does the necesarry changes directly only for NumPy. While not an ideal approach, and I hope it can be avoided, it would meet the goal of NumPy integration and can be refactored and polished later.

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

NumPy pxd file
^^^^^^^^^^^^^^

In the end, NumPy support should be possible by declaring something similar to the following pxd file.

::

    cdef extern from "numpy/arrayobject.h":
        ctypedef class numpy.ndarray [object PyArrayObject]:
            cdef char *data
            cdef int nd
            cdef Py_intptr_t *dimensions
            cdef Py_intptr_t *strides
    
            typearguments:
                cython.types.type dtype
                int nd = 1
                bool checkbounds = True
    
            @cython.passtypeargs("dtype", "nd", "checkbounds")
            def __getitem__(self, index, dtype, nd, checkbounds):
                cdef int bufidx = 0
                if len(index) != nd: raise ValueError("...")
                if not isinstance(index, list):
                    if checkbounds:
                        if index < 0: raise ValueError("...")
                        ...etc...
                  bufidx = index
                else:
                    for subindex, dim in zip(index, range(len(index)):
                        if len(subindex) > 1: raise ValueError("slices not supported")
                        if checkbounds:
                            if subindex < 0: raise ValueError("...")
                            ...and so on...
                        bufidx += self.strides[dim] // sizeof(dtype) * subindex
                return (<cython.types.ptr(dtype)>self.data)[bufidx]
    
    

