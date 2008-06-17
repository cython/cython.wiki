
Buffer syntax support
^^^^^^^^^^^^^^^^^^^^^

 * Status: Draft

A feature will be added to Cython that will facilitate using the buffer API found in Python 2.6/3 in a convenient way (for Python <= 2.5, the same end-result will be faked in some way; perhaps through explicitly shipping an implementation for the buffer API that knows about NumPy and Imaging and so on).

There's a seperate [:enhancements/buffer/syntax: syntax discussion page]. In this document, a bracket syntax on the type will be used.

See the [:http://www.python.org/dev/peps/pep-3118/: Python buffer API].

Overview
^^^^^^^^

This is involved:
 * One can somehow specify that variables (both local and class attributes) should support the buffer API. At the same time one specifies the any parameters that should be passed to the buffer API. E.g. something like

::

    cdef class A:
        cdef object[dtype=float, ndim=3] myattr
        cdef myfunc(self):
            cdef Image[dtype=unsigned char, ndim=2, c_contiguous=True] img
            ...
    }}}.
    
     * Whenever the indexing operator with and ``ndim`` number of integer indices are used on a bufferized variable in a function, a buffer is acquired whenever assigning to said variable (including storing quite a few support variables for this in the local scope transparently). The buffer is in the same way released when exiting from the scope.
    
     *
    
    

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

Things become more complicated when attributes are used -- any call out of the local scope means that a check must be made if the object is reassigned afterwards.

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

This is solved by something like this:

::

    #!python
    $origattribute = self.arr
    ...
    some_function()
    if self.arr is not $origattribute:
        # release buffer view and acquire new one
    ...

Other stuff
^^^^^^^^^^^

Pure objects can also be used:

::

    #!python
    cdef object[2, float] bo = x
    bo[3, 5] = 23.2

