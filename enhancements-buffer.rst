
Buffer syntax support
^^^^^^^^^^^^^^^^^^^^^

 * Status: In Dag Sverre's Google Summer of Code 2008

Overview
^^^^^^^^

It is proposed to add a feature to Cython that will facilitate using the buffer API found in Python 2.6/3 in a convenient way. This will make it possible to easily write very fast code towards popular Python libraries such as NumPy and PIL (the Python Imaging Libary).

For Python versions who do not support any buffer API directly, the same end-result will be faked in some way; perhaps through explicitly shipping an implementation for the buffer API that knows about NumPy and Imaging and so on (either in the C file or shipped as a seperate C extension to Python that is automatically imported).

There's a seperate [:enhancements/buffer/syntax: syntax discussion page]. In this document, a bracket syntax on the type will be used.

See also the [http://www.python.org/dev/peps/pep-3118/ Python buffer API].

Usage
^^^^^

A new syntax will allow somehow specifying that variables (both local and class attributes) will be accessed through the buffer API. At the same time one specifies the arguments that are necesarry to do this. The arguments can be given by order or by name just like a Python function call, the "prototype" is currently

::

    cdef object[dtype, *, ndim, mode] buf

The * signifies (like in Python 3) that the arguments after it must be given as keyword arguments. (This is done so that the best choice for second positional argument can be picked later).

 * **dtype** -- The datatype that the indexing operator will work with. This is not passed to the buffer API, but the acquired buffer is checked for type information in order to check if this matches. At first we'll only support native datatypes and Python objects, although support for pure struct support can be added at a later point (as the buffer API supports storing structs).
 * **ndim** -- The number of dimensions. Default value is 1. If set to 1, Cython can acquire non-ND access if wanted (but currently ND access is always required).
 * **mode** -- Can currently be set to either "full" or "strided", with "full" being the default. If strided then the PyBUF_INDIRECT is not set in the flags and only the stride information is used to access the data.

The writable flag is not set explicitly -- if the function that acquires the buffer only uses the read version of the indexing operator, read only access is all that is asked for, whereas if the buffer is ever written to in the function scope then PyBUF_WRITABLE is passed.

Once the buffer access is set up on a variable, it is used for indexing operators which has exactly the right number of integer indices. If the number of integer indices are different, or slices or non-integer objects are involved, one falls back to normal Python behaviour.

When a variable is reassigned, the old buffer is released and a new one acquired.

The buffer is always acquired within local function scope (upon entering and whenever the buffer variable is reassigned). Currently, only variables within local function scope can be buffers.

Bounds checking
^^^^^^^^^^^^^^^

Bounds checking happen by default and raises an IndexError like usual. This can be controlled using the ``boundscheck`` [:doc/compilerdirective: compiler directive].

Negative indices
^^^^^^^^^^^^^^^^

Negative indices will be supported; through a check for whether the index is negative or not. This has almost no extra cost if bounds checking is turned on; otherwise this has a real performance penalty.

If an ``unsigned`` index is used the check for negative indices is not performed. So for the fastest possible access one must turn off bounds checking and use unsigned indices.

Buffers on "None" references
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If one assigns "None" to a buffer variable, no buffer can be acquired. The buffer info is then set up so that 0 is always dereferenced on indexing, which should trigger a segfault.

Buffer exporters and Python 2 compatability
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Under Python 3, the bf_getbuffer and bf_releasebuffer slots are called and that is the only mechanism used. Objects assigned to buffer variables must have bf_getbuffer filled in or otherwise a run-time exception is raised. See [http://www.python.org/dev/peps/pep-3118/ PEP-3118].

For Python 2, the following method is used instead:
 * At compile-time, all known types (whether in the pyx file or in cimported pxd files) are scanned for ``__getbuffer__``. The implementation bodies must be present (an exception is made so that such method bodies can be provided in pxd files -- the exact syntax used for this is currently considered unstable and may change).
 * If it is present, the type is added to a list of buffer-supporting types.
 * When acquiring a buffer from an object, the type of the object is checked

**Gotcha:** Currently, inheritance may fail to work correctly for this mechanism. Don't rely on having more than one ``__getbuffer__`` in your hierarchy unless you are using Python 3.

Note that you can create your own buffer exporters in Cython by implementing ``__getbuffer__`` and ``__releasebuffer__`` (see tests/run/buffer.pyx).

For instance, the following pyx file works in Python 3 towards any buffer object, while it will not work for any parameters under Python 2:

::

    def f(object[unsigned char, ndim=2] a): print a[0,0]

By adding two cimports, under Python 2 the code will work with objects from PIL and NumPy, but no other objects. For Python 3 it of course still works with any buffer object.

::

    cimport numpy
    cimport Imaging
    def f(object[unsigned char, ndim=2] a): print a[0,0]

Here numpy.pxd and Imaging.pxd are assumed to have ``__getbuffer__`` defined *with an implementation body in the pxd file*.

Examples
^^^^^^^^

::

    #!python
    cdef object[float, 2] bo = x
    bo[3, 5] = 23.2

::

    #!python
    def inplace_negative_grayscale_image(ndarray[unsigned char, ndim=2] image):
        cdef int i, j
        for i in range(image.shape[0]):
            for j in range(image.shape[1]):
                arr[i, j] = 255 - arr[i, j]

