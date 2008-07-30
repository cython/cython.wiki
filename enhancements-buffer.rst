
Buffer syntax support
^^^^^^^^^^^^^^^^^^^^^

 * Status: In Dag Sverre's Google Summer of Code 2008

Overview
^^^^^^^^

It is proposed to add a feature to Cython that will facilitate using the buffer API found in Python 2.6/3 in a convenient way. This will make it possible to easily write very fast code towards popular Python libraries such as NumPy and PIL (the Python Imaging Libary).

For Python versions who do not support any buffer API directly, the same end-result will be faked in some way; perhaps through explicitly shipping an implementation for the buffer API that knows about NumPy and Imaging and so on (either in the C file or shipped as a seperate C extension to Python that is automatically imported).

There's a seperate [:enhancements/buffer/syntax: syntax discussion page]. In this document, a bracket syntax on the type will be used.

See also the [http://www.python.org/dev/peps/pep-3118/ Python buffer API].

Details
^^^^^^^

A new syntax will allow somehow specifying that variables (both local and class attributes) will be accessed through the buffer API. At the same time one specifies the arguments that are necesarry to do this. The arguments can be given by order or by name just like a Python function call, the "prototype" is currently

::

    cdef object[dtype, ndim, mode] buf

 * **dtype** -- The datatype that the indexing operator will work with. This is not passed to the buffer API, but the acquired buffer is checked for type information in order to check if this matches. At first we'll only support native datatypes and Python objects, although support for pure struct support can be added at a later point (as the buffer API supports storing structs).
 * **ndim** -- The number of dimensions. Default value is 1. If set to 1, Cython can acquire non-ND access if wanted (but currently ND access is always required).
 * **mode** -- Can currently be set to either "full" or "strided", with "full" being the default. If strided then the PyBUF_INDIRECT is not set in the flags and only the stride information is used to access the data.

The writable flag is not set explicitly -- if the function that acquires the buffer only uses the read version of the indexing operator, read only access is all that is asked for, whereas if the buffer is ever written to in the function scope then PyBUF_WRITABLE is assumed.

Once the buffer access is set up on a variable, it is used for indexing operators which has exactly the right number of integer indices. If the number of integer indices are different, or slices or non-integer objects are involved, one falls back to normal Python behaviour.

When a variable is reassigned, the old buffer is released and a new one acquired.

The buffer is always acquired within local function scope (upon entering and whenever the buffer variable is reassigned). Also, when exiting function scope (calling another function) all buffers in global variables or that are accessed as object attributes are re-acquired if the pointer to their objects has changed. For local variables no such check is needed (though checking them for None may still be needed, see below).

Bounds checking
^^^^^^^^^^^^^^^

There will be an optional bounds-checking mode, in which each access to a buffer will be checked. For performance reasons it will be possible to turn this off; illegal indexes will then either corrupt/return wrong data or (if you have better luck) segfault the process. Bounds checking can be switched on or off globally through command-line switches and top-of-file comment pragmas; other more local pragmas will be considered as well.

Negative indices
^^^^^^^^^^^^^^^^

Negative indices will be supported; through a check for whether the index is negative or not. This has almost no extra cost if bounds checking is turned off; otherwise this has a real performance penalty.

Short term, one will be able to explicitly disable the negative index check by explicitly using an ``unsigned`` data-type for indexing.

Long term, general compiler smartness can remove the need for the check in some cases (by tracking whether variables will be known to be positive).

Buffers on "None" references
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If one assigns "None" to a buffer variable, no buffer can be acquired. In that case the buffer access will segfault in most cases. (This is the same behaviour as for accessing fields in cdef classes -- we can add support for safer&slower modes of access, some limited control flow etc., but this question is orthogonal to the buffer interface).

Examples
^^^^^^^^

General demo
^^^^^^^^^^^^

::

    #!python
    def inplace_negative_grayscale_image(ndarray[unsigned char, 2] image):
        cdef int i, j
        for i in range(image.shape[0]):
            for j in range(image.shape[1]):
                arr[i, j] = 255 - arr[i, j]

Local variable example
^^^^^^^^^^^^^^^^^^^^^^

::

    #!python
    cdef ndarray[2, float] arr
    arr = x
    arr[3, 4] = 4

is turned into

::

    #!python
    cdef ndarray arr
    arr = x
    cdef float* _1 = # acquire a buffer view of x on assignment to arr
    _2 = # and unpack it into many variables
    _3 = ...
    # Then, do the [] operators using these variables
    _1[_2 * 3 + _3 * 4] = 4

Object attribute example
^^^^^^^^^^^^^^^^^^^^^^^^

Things become more complicated when attributes or global variables are used -- any call out of the local scope means that a check must be made if the object is reassigned afterwards.

::

    #!python
    cdef class A:
        cdef ndarray[2, float] arr
        ...
    
        def met1(self):
            self.arr[4,5] = 2
            some_function()
            self.arr[4,2] = 3
    
    A a = A()
    
    def some_function():
        a.arr = zeros((10, 10), float)

This is solved by storing a pointer to the Python object for which a buffer is acquired together with the buffer temporaries, and then do a check (and potentially reload) after every time control leaves the local scope.

Other stuff
^^^^^^^^^^^

Pure objects can also be used:

::

    #!python
    cdef object[2, float] bo = x
    bo[3, 5] = 23.2

