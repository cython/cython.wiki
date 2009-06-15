
SIMD array operations
^^^^^^^^^^^^^^^^^^^^^

This proposal is about adding SIMD behaviour to the arrays proposed in [[CEP 517|enhancements/array|CEP 517]], mainly through arithmetic operators but also in function calls.

Noone stands ready to implement this at the moment, it mainly serves as a potential future development direction in order to discuss the merits of CEP 517. Discussing minute details in this proposal should therefore probably wait.

Basic example
^^^^^^^^^^^^^

::

    cdef extern from "math.h":
        double sqrt(double)
    
    cdef double[[] radius(double[]] x, double[:] y):
        return sqrt(x*x + y*y)

 * The operations are element-wise, so that the result is the same length as x and y. x and y must in general have the same length (but see "broadcasting" below).
 * All arithmetic operations have the same effect and is valid in the same situations as the corresponding Cython operation on the array base type, on each element; e.g. you cannot add two pointers.
 * For function calls like sqrt above, functions must have arguments typed as the base-type of the array. If they take ``object`` this is interpreted as the entire array coerced to an object, not element-wise behaviour.

Broadcasting
^^^^^^^^^^^^

The NumPy broadcasting rules will apply. This deals with how situations
