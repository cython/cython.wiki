Let's show it on example.

Create ``matrix.pyx``:

::

    cdef extern from "arrayobject.h":
    
        ctypedef int intp
    
        ctypedef extern class numpy.ndarray [object PyArrayObject]:
            cdef char *data
            cdef int nd
            cdef intp *dimensions
            cdef intp *strides
            cdef int flags
    
    def mysum(numpy_matrix):
        cdef ndarray n
        cdef double *p
        cdef int dim
        n = numpy_matrix
        p = <double *>n.data
        dim = n.dimensions[0]
        cdef double s=0
        for i in range(dim):
            s += p[i]
        return s

Compile with:

::

    cython matrix.pyx
    gcc -O3 -I/usr/include/python2.4/ -I/usr/lib/python2.4/site-packages/numpy/core/include/numpy/ -c -o matrix.o matrix.c
    gcc -shared matrix.o -o matrix.so

use with

::

    >>> from numpy import array
    >>> from matrix import mysum
    >>> mysum(array([1., 2., 3., -8]))
    -2.0

Note: you can modify the array inplace and it will work. For example, you can add a line to ``mysum`` in ``matrix.pyx``:

::

    p[0] = 13.

and when you run the function in Python, the first element of the matrix will be 13.
