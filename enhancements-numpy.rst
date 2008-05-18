
Improved NumPy integration
^^^^^^^^^^^^^^^^^^^^^^^^^^

 * **Status:** Wanted/planning
 * **Assigned to:** Dag Sverre Seljebotn (as a Google Summer of Code 2008 project)

NumPy support is already present in Cython, however one currently has to make a choice between an interface that is easy to use but lacks runtime performance, and an interface that performs as well as C but is much harder to learn and use. The proposal below tries to describe how this can be solved (from a user's perspective in order to recieve feedback).

Basic example
^^^^^^^^^^^^^

In Python one can write code like this:

::

    #!python
    import numpy as np
    def myfunc(n):
        result = np.zeros((n,n), dtype=np.float64)
        for i in xrange(n):
            for j in xrange(n):
                result[i, j] = 2.4 * i ** 2 + 3.2 * i * j
        return result

However, the loops and the access to the array will be very slow (also when compiled in Python). In order

Typing the variables is a first step. However, knowing that ``result`` is a NumPy ``ndarray`` doesn't help that much, because without knowing the number of dimensions and datatype it's impossible to generate efficient.

On proposal for the syntax will make the above example look like this (the syntax under discussion here is the brackets after ``ndarray``, everything else is existing Cython syntax):

::

    #!python
    import numpy as np
    def myfunc(int n):
        cdef np.ndarray[ndim=2, dtype=np.float64] result = np.zeros((n,n), dtype=np.float64)
        cdef int i, j
        for i in range(n):
            for j in range(n):
                result[i, j] = 2.4 * i ** 2 + 3.2 * i * j
        return result

Basically, this makes sure that anything assigned to ``result`` will . It's perfectly ok to do this:

::

    #!python
    cdef np.ndarray[ndim=2, dtype=np.float64] arr = np.zeros((n,n), dtype=np.float64)
    arr = arr ** 2 / 3.4 + another_arr

and so on, however something like this:

::

    #!python
    cdef np.ndarray[ndim=2, dtype=np.float64] arr = np.zeros((n), dtype=np.float64)

will fail with a *run-time* exception, stating that the assumptions placed upon ``arr`` fails to hold.

So:
 * First, assumptions are placed on the NumPy arrays. These are checked at run-time.
 * Then, code is generated (compile-time) which make use of those assumptions in order to

Possible ``ndarray`` assumptions can be added as needed. At least, ``ndim``, ``dtype`` and probably also ``shape`` will be added. In addition, dimension ordering information and contiguous information could be useful for optimal loop placement in ``ndenumerate`` and friends (see below on that).

What will be optimized?
^^^^^^^^^^^^^^^^^^^^^^^

The goal of this project is optimizing single-item array indexing. All NumPy indexing operations will be supported as usual, but slicing etc. will be handled differently and fall back to regular NumPy code rather than any direct buffer access. Figuring out whether one indexes a single item or not will of course happen compile-time.

This is the important case; and more than this is unlikely in the short run. On the "idea" account, it could be possible to optimize this:

::

    #!python
    for (x, y, z), value in ndenumerate(arr[n:m, p:q, r:s]):
        ...

at compile-time into a triple for-loop in C going from n to m, p to q, and r to s. If contiguous-information/dimension ordering was provided one could even figure out the optimal nesting of the loops at compile-time.

Slices, picking etc.
^^^^^^^^^^^^^^^^^^^^

It is proposed that indexing operations that return new array objects (slicing, picking) doesn't try to do anything smart -- they simply construct new ndarray objects (full Python objects). One can either fall back to the Python implementation of the indexing operators, or reimplement them by calls to the appropriate internal NumPy code (in the latter example one might be able to do some tricks to avoid the tuple packing and unpacking, I'm not sure and it's not a big issue).

The alternative to this would be to provide for generating plain C for loops to create from examples like this:

::

    #!python
    for cols in A[,:]:
        for cell in cols:
            print cell

but it seems to be beyond our reach for some time. Once automatic type inference is in place, one can return a subclass of ndarray containing compile-time information about the slicing one is performing, but this is very advanced. (Of course, a manual parse tree transform doing this specific case is possible but hardly worth it either.)

Functions
^^^^^^^^^

One should probably start having a set of more easily inlineable function available. For instance, if one is already in a tight inner for-loop then calling ``dot`` rather than writing the loop manually *does* have a significant overhead (I certainly noticed the Python function call overhead when it was called within a 2000^2 loop).

So one could for instance provide a template like this (using [] template syntax for demonstration purposes):

::

    cdef dot(ndarray(dtype=T nd=1) a, ndarray(dtype=T, nd=1) b) [T]:
        # implement 1-D loop yielding dot product

and have a nicely inlineable C function rather than a Python function.

Some sort of convention should be found so that NumPy and SciPy functions that are implemented in Cython can be called directly from Cython code (cdef rather than def), potentially with template-based code. This is simply a matter of exporting the functionality in pxd files.

Advanced iteration
^^^^^^^^^^^^^^^^^^

ndenumerate
^^^^^^^^^^^

It would be nice to have support for turning this:

::

    #!python
    ndarray(3, numpy.int) arr = ...
    cdef int i, j, k, value
    for i, j, k, value in ndenumerate(arr):
        ...

into

::

    #!python
    ndarray(3, numpy.int) arr = ...
    cdef int i, j, k, value
    for i in range(arr.shape[0]):
        for j in range(arr.shape[1]):
            for k in range(arr.shape[2]):
                value = arr[i,j,k]
        ...

which can be compiled to very efficient C.

Another option is to generate a different order automatically when the array is not C-ordered, but this either requires a combinatorial explosion in the generated code according to the number of dimensions or a while-loop with some if-tests to create the right indices for each iteration. Depending on CPU caching some if-tests might be faster than jumping too much around in memory, but it really is a border case. So I'll leave this aside for now.

Anyway, this can only be performed by a parse tree transform for now. Looking ahead, one could (very hypothetically) implement something like compile-time optimization of generators: Functions using the yield keyword are when iterated directly in a for loop (and only then) turned into functions taking a callback closure, and the whole thing is then unrolled and inlined, basically replacing the original for-statement with the called function and the body of the original for-loop at every yield. Then something like this might work, doing the transformation above by compile-time unrolling and inlining (but I am really pushing it here and this is years ahead, if ever):

::

    #!python
    @cython.unroll(recursively=True)
    cdef object ndenumerate_helper(indices, ndarray(nd=ND) arr) [ND]:
        if len(indices) == ND:
            yield tuple(indices + [arr[*indices]])
        else:
            for i in arr.shape[len(indices)]:
                for x in ndenumerate_helper(indices + [i], arr): yield x
    
    cdef inline object ndenumerate(ndarray(nd=ND) arr) [ND]:
        return ndenumerate_helper([], arr)

Current access method
^^^^^^^^^^^^^^^^^^^^^

The following code manipulates a single pixel in a 2-D array with bounds checking, allowing negative indices.

::

    #!python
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

    #!python
    def invert_grayscale_pixel(img, i, j):
     img[i, j] = 255 - img[i, j]

The goal is automated translation of the **easy to read and write** code to the **fast code** above when a little bit of typing information is provided.

(of course this is not entirely fair - most of the code is a constant overhead for accessing the array, so accessing more than one pixel would even it out a little bit.)

Experiments
^^^^^^^^^^^

Some discussion of the kind of code GCC will generate for multi-dimensional array access is [:enhancements/numpy/gcc: here].
