WORK IN PROGRESS

Integrating NumPy with Cython
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This is my plan for my proposed summer of code project to integrate NumPy with Cython so that the combination can become a powerful tool for numerical programming.

Overview
^^^^^^^^

The code snippet given in my application was this:

::

    import numpy
    
    def negative_grayscale_image(numpy.ndarray(numpy.uint8, 2) img):
      cdef int i, j
      for i in range(arr.shape[0]):
        for j in range(arr.shape[1]):
          img[i, j] = 255 - img[i, j]

In order for this to work with Cython, I plan to plug in standalone transforms to Cython that operate on Cython's code tree
and transform it to something like the following, which is legal with the current Cython:

::

    import numpy
    cimport c_numpy
    
    def negative_grayscale_image(c_numpy.ndarray img):
      if img.nd != 2:
        raise ValueError("Array is not 2-dimensional")
      if img.dtype != numpy.dtype(numpy.uint8):
        raise ValueError("Array does not contain numpy.uint8 elements")
    
      cdef int di, dj, i_len, j_len, i, j
      di = arr.strides[0] / sizeof(c_numpy.npy_uint8)
      dj = arr.strides[1] / sizeof(c_numpy.npy_uint8)
      cdef c_numpy.npy_uint8* buf = <c_numpy.npy_uint8*>img.data
      for i in range(arr.shape[0]):
        for j in range(arr.shape[1]):
          buf[i * di + j * dj] = 255 - buf[i * di + j * dj]

There

Plan
^^^^

 *
