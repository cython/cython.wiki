**Note:** I have an easier time expressing myself clearly when I am awake, so I'll go over this later if the general approach is what we go for.

WORK IN PROGRESS

Implementation plan: Developing Cython for easy NumPy integration
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Support for external C libraries, and for accessing the internals of Python extensions for quicker access, is in Cython done by shipping a pxd-file containing the necesarry declarations for accessing the C code. Accessing numpy using for instance [http://new.scipy.org/Wiki/Cookbook/Pyrex_and_NumPy: this pxd] is not difficult (see below), however it does require cumbersome code to be written.

The plan is to increase the power of pxd files so that it is possible to ship a more powerful numpy.pxd that contains the necesarry syntax candy and inlineable functions to make NumPy access convenient for the end-user (concept code provided further down).

The end user experience for somebody using this hypothetical numpy.pxd is [enhancements/numpy: schetched here] (TODO).

The plan is to implement the following wishlist items in Cython, which should make the new pxd possible. Note that after step 2 it is possible to break development and go to plan B (more below) if time gets short (but this is not expected).

1. Work on parse tree transforms and split type analysis and type coercion
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

[:enhancements/refactorcoercion: Details]

Some new features for Cython are best implemented as [:enhancements/parsetreetransforms: code tree transforms], essentially a stand-alone piece of code sits in a pipeline that modifies the code tree to get the desired effect.

While this is a very convenient way of introducing certain functionality, there's currently a showstopper: It is not possible to insert new transforms between type analyzis and type coercion.

For NumPy implementation (and, in fact, most interesting transformations) having a transform inserted between these two is crucial, as whatever one does:
 * One must some way or another attach the NumPy-specific functionality to the type of the variable being a NumPy array
 * The information extracted from and put into the array must have support for being coerced.

2. Types with arguments
^^^^^^^^^^^^^^^^^^^^^^^

[:enhancements/typeparameters: Details]

Currently Cython doesn't support the ``numpy.ndarray(numpy.uint8, 2)`` syntax mentioned in the [enhancements/numpy: NumPy/Cython-spec]. For NumPy, the type attributes will be used as a convenient way to make assumptions about the type of the contents in the array and its number of dimensions (which is dynamic for NumPy arrays); this is needed in order to generate efficient C code.

3. Operator overloading
^^^^^^^^^^^^^^^^^^^^^^^

[:enhancements/operators/ambitious: Details]

(
Note: C++ operators support NOT needed for this, only the Cython-side ones. I copied that info to the C++ support page and will remove it from the operators page.
)

This will be the main vehicle of making NumPy access convenient.

...more...

After this step, the correct numpy.pxd support can essentially be written and it should be working -- however each access to an array will happen by function call to a non-inlineable function (compiled in another module) that uses if-tests and for-loops to decipher the index operator argument, which is packed up as a full Python object. This makes it unusable so far for performance reasons.

4. Inlineable code in pxd files
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

[:enhancements/inlineable: Details]

This will remove a requirement that was present after step 3 that an additional module would have to be shipped with numpy.pxd, and also make it possible for GCC to inline the call in principle. The main performance problems still remains though, because the loops and packing/unpacking into Python objects of index operator arguments are still present.

5. Compile-time code unroller
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

[:enhancements/inlining: Details]

This is about creating a simplistic compile-time "interpreter" that executes the compile-time known bits of functions (the functions must be marked with the @cython.unroll decorator for this to happen). There are other and purer approaches to doing this kind of optimization, but this will provide just enough power to make methods with different behaviour depending on type arguments collapse into the right version already at compile-time; so it is just what is needed for NumPy.

This will provide some of the functionality of C++ templates into Cython, but without having a full template compiler or having to write functional code.

After this step, each array access will be about 3-4 assembler instructions slower than the hand-written optimal code, which is deemed acceptable for now. We know that further Cython compiler optimizations to removed this overhead is possible, but there will probably not be time for doing this (if there is then great!)

6. Polish NumPy pxd file and write tutorial for NumPy users
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The pieces needed for NumPy functionality will be used for testing out the other features underway and will probably be mostly done by now, but some polishing, extra features etc. may be needed to get the perfect numpy.pxd file.

Also, a tutorial should be written, making use of this new functionality and introducing Cython to numerical programmers that are used to Python and NumPy, but don't want to spend time learning about the exact semantics of how to wrap C code with it.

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
    
    

