WORK IN PROGRESS

Implementation plan: Developing Cython for easy NumPy integration
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Support for external C libraries, and for accessing the internals of Python extensions for quicker access, is in Cython done by shipping a pxd-file containing the necesarry declarations for accessing the C code. Accessing numpy using for instance [http://new.scipy.org/Wiki/Cookbook/Pyrex_and_NumPy: this pxd] is not difficult (see below), however it does require cumbersome code to be written.

The plan is to increase the power of pxd files so that it is possible to ship a more powerful numpy.pxd that contains the necesarry syntax candy and inlineable functions to make NumPy access convenient for the end-user (concept code provided further down).

The end user experience for somebody using this hypothetical numpy.pxd is [enhancements/numpy: schetched here] (TODO).

The plan is to implement the following wishlist items in Cython, which should make the new pxd possible. Note that after step 3 it is possible to break development and go to plan B (more below) if time gets short (but this is not expected).

 *
 * [:enhancements/inlineable Inlineable code in pxd files]

1. Work on parse tree transforms and split type analysis and type coercion
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

I have contributed a patch to Cython to be able to work on the code tree by defining standalone transform classes: [:enhancements/parsetreetransforms: Code tree transforms]. This patch has already got wide accept on the Cython mailing list.

Currently, Cython operation is to first parse the text into a tree, and then call recursive methods in the tree that gradually takes it to the state that is finally serial. Thus every kind of node (for instance a EqExprNode (TODO: Find proper name) containing a comparison happening with ==) contains code for figuring out if there is a compile-time value, finding out which type the resulting expression is, dumping C code, and so on.

Two important examples of such actions that happen on the tree is this:
 * A node figure out what type it is
 * Coercion nodes are inserted if an automatic conversion is needed

When writing new transforms the best place is usually in-between these two: You want to know the types of the variables etc. on which you are operating, but you also want coercion to happen on the code that you insert in the tree yourself (and avoid having to deal with already inserted coercion nodes cluttering the tree).

The problem is that these two changes in the tree currently happen in the same recursive chain of function call on the nodes. There is no need for these to happen in the same chain, they just do for historic reasons.

So this subproject is about refactoring the code split the two phases up - probably by creating a new transform using the new transform framework doing the coercion and remove the coercion from the original source. There is virtually no disagreement on this needing to happen within the Cython community, it seems that most people have reached the same conclusion that this refactoring needs to be done in order to move the project forward.

For NumPy implementation it is crucial, as one must some way or another attach the functionality to the type of the variable, while the information extracted from and put into the array must be coerced.

Since this is potentially very dangerous, good regression tests are essential. As the output shouldn't change, this can be done simply by checking that Cython produces the same output for lots of code before and after the change (preferably code with lots of automatic conversion in it).

1. [:enhancements/typeparameters: Types with arguments]
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Currently Cython doesn't support the ``numpy.ndarray(numpy.uint8, 2)`` syntax mentioned in the [enhancements/numpy: NumPy/Cython-spec]. For NumPy, the type attributes will be used as a convenient way to make assumptions about the type of the contents in the array and its number of dimensions (which is dynamic for NumPy arrays); this is needed in order to generate efficient C code.

However this can also benefit other work, see the spec.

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
    
    

