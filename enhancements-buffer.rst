
Buffer syntax support
^^^^^^^^^^^^^^^^^^^^^

 * Status: Draft

It is proposed to add a feature to Cython that will facilitate using the buffer API found in Python 2.6/3 in a convenient way. This will make it possible to easily write very fast code towards popular Python libraries such as NumPy and PIL (the Python Imaging Libary).

For Python versions who do not support any buffer API directly, the same end-result will be faked in some way; perhaps through explicitly shipping an implementation for the buffer API that knows about NumPy and Imaging and so on (either in the C file or shipped as a seperate C extension to Python that is automatically imported).

There's a seperate [:enhancements/buffer/syntax: syntax discussion page]. In this document, a bracket syntax on the type will be used.

See also the [http://www.python.org/dev/peps/pep-3118/: Python buffer API].

Overview
^^^^^^^^

A new syntax will allow somehow specifying that variables (both local and class attributes) will be accessed through the buffer API. At the same time one specifies the any parameters that is necesarry to do this, including:
 * **ndim** -- The number of dimensions. If > 1, the PyBUF_ND flag is set for buffers access.
 * **dtype** -- The datatype that the indexing operator will work with. This is not passed to the buffer API, but the acquired buffer is checked for type information in order to check if this matches. At first we'll only support native datatypes and Python objects, although support for pure struct support can be added at a later point (as the buffer API supports storing structs).
 * **contiguous** -- Can be set to either 'C', 'F', or 'ANY', and has the meaning of PyBUF_X_CONTIGUOUS. Strides will not be used. 'ANY' is accessed Cython side as 'C', but it doesn't raise an exception if the underlying data is really 'F' (this is ok for algorithms that want to work fast and can work without change on the transposed data).

The writable flag is not set explicitly -- if the function that acquires the buffer only uses the read version of the indexing operator, read only access is all that is asked for, whereas if the buffer is ever written to in the function scope then PyBUF_WRITABLE is assumed.

Once the buffer access is set up on a variable, it is used for indexing operators which has exactly the right number of integer indices. If the number of integer indices are different, or slices or non-integer objects are involved, one falls back to normal Python behaviour.

The buffer is always acquired within local function scope (upon entering and whenever the buffer variable is reassigned). Also, when exiting function scope (calling another function) all buffers in global variables or that are accessed as object attributes are re-acquired if the pointer to their objects has changed. For local variables no such check is needed (though checking them for None may still be needed, see below).

Gotchas
^^^^^^^

When a variable is declared as a buffer, negative integer indices won't work (bounds-checking will complain, or if that is turned off one will get a segfault at best). This is not nice, but we haven't found a way to get around it without sacrificing performance (when bounds-checking is turned on it wouldn't cost anything extra, however one should be able to turn bounds-checking off and one should be consistent).

Outstanding problems
^^^^^^^^^^^^^^^^^^^^

If one assigns "None" to a buffer variable, no buffer can be acquired. It is unnatural to raise an exception for code like this after the None assignment

::

    cdef object[int, 2] x = None
    x = someobj
    x[2,3] = 4

but too expensive to check on every operation using the buffer. However some limited control flow analysis could get us far here.

The right syntax (something else than the [] type decoration) could potentially solve this. ("with buffer(...):...).

Examples
^^^^^^^^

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

