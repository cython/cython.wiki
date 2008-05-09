
Improved NumPy integration
^^^^^^^^^^^^^^^^^^^^^^^^^^

 * **Status:** Wanted
 * **Comments:** This is part of [:DagSverreSeljebotn]'s GSoC 2008 project proposal

Accessing through the Python API is too slow, so with Cython one would like an additional API for NumPy access so that C code can be generated that operates directly on the internal NumPy structure.

Description
^^^^^^^^^^^

The exact names for arguments, constants etc. used are only suggestions and will probably change. The c_numpy module represents the current state of Cython module imports, being able to write "numpy" instead belong to a seperate document.

NumPy arrays are very flexible -- each array object can have any number of dimensions, the data can be ordered in different ways, and the array can contain data of many different types. In order to be able to compile efficient C code the properties of an array must however be known compile-time.

The solution to this is using [:enhancements/typeparameters: type arguments] to specify a "subtype" of a c_numpy.ndarray, like this:

::

    #!python
    c_numpy.ndarray(c_numpy.uint64, 3) # three-dimensional unsigned 64-bit int
    c_numpy.ndarray(dtype=c_numpy.float, nd=1) # one-dimensional float array
    c_numpy.ndarray(c_numpy.int32, mode=numpy.FORTRAN) # 32-bit int, number of dimensions not known compile-time, Fortran-contigous style

Possible type arguments:

**dtype**: The type of the data in the array. This is mandatory, as one cannot otherwise know the type of the data to be put into/retrieved from the array. (In time, C++-style template programming might be supported in Cython, but from the perspective of NumPy integration the type would still be strictly specified.) If dynamic type knowledge is needed, one should either code manually against the NumPy data structures or use the Python API for access.

 If an array object containing a different runtime dtype is assigned to a variable declared with a mismatching dtype then a TypeError is raised:

::

    #!python
    cdef c_numpy.ndarray(c_numpy.float, 2) x
    x = numpy.zeros([10, 10], dtype=numpy.int) # Raises an exception

**mode**: Access mode, which specifies how data is ordered. Default value is c_numpy.ND, making no assumptions about how the data is ordered. Other possible values are c_numpy.C and c_numpy.FORTRAN specifying that the data is C or FORTRAN contiguous.

If there is a mismatch between the mode of the declared variable and the object assigned to it, an exception will be raised runtime. Often a function will then fall back to copying the array instead, or reorder the array. (If needed, a "copy" argument could be added.)

**nd**: The number of dimensions. Can be any positive integer if **mode** is numpy.ND, *must* be 1 otherwise.

If access mode is c_numpy.ND then access of the data happens by passing one coordinate for each dimension:

::

    #!python
    arr[3, 4, 5] = 10 # nd parameter of arr is 3, mode is c_numpy.ND

If the access mode is C or FORTRAN then only one coordinate should be passed, ie the buffer is accessed directly.

*Comment*: One should think a bit about the "mode" parameter; enforcing dimension ordering is potentially useful outside of a 1-D context. An alternative:

 * Drop **mode** as described above. Instead, add **ndindexing**, defaulting to True -- if False, the [] operates one-dimensionally. This only aids code generation (no requirement on array content).
 * Add **order** -- a tuple containing a requested/enforced ordering of the dimensions. This can be used in a lot of situations to speed up things -- for instance, consider the following example:

::

    #!python
    cdef ndarray(dtype=float64, order=(0, 1, 2)) a = ...
    # Implement arr[i,j,k] = i + j ** k in for-loop
    for idx, value in ndenumerate(arr):
       arr[idx] = idx[0] + idx[1] ** idx[2]

Now, the for loop could at least in theory (see advanced iteration below) be expanded into multiple per-dimension for-loops in C. And then **order** could determine in what order the for-loops are nested to get the optimal code. (GCC might take care of this though so that we don't need to bother -- not sure.). When combined with templates this could be very useful, as each different array ordering could generate a new template instantiation and a new optimal for-loop ordering.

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
