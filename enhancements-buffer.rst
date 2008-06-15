
Buffer syntax support
^^^^^^^^^^^^^^^^^^^^^

 * Status: General approach agreed on for Dag Sverre's GSOC project during dev1

A feature will be added to Cython that will facilitate using the buffer API found in Python 2.6/3 in a convenient way (for Python <= 2.5, the same end-result will be faked in some way; perhaps through explicitly shipping an implementation for the buffer API that knows about NumPy and Imaging and so on).

There's a seperate [:enhancements/buffer/syntax: syntax discussion page].

Overview
^^^^^^^^

This is involved:
 * One can somehow specify that variables (both local and class attributes) should support the buffer API
 * The same variables gets information about at least number of dimensions and datatype, perhaps more (bounds checking etc.)
 * more comes later...

Example
^^^^^^^

Note: Syntax is not decided on.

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

