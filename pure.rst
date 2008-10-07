
Pure Python Mode
^^^^^^^^^^^^^^^^

Cython provides language constructs to let the same file be either interpreted or compiled. This is accomplished by the same "magic" module ``cython`` that directives use and which must be imported. This is available for both ``.py`` and ``.pyx`` files.

This is accomplished via special functions and decorators and an (optional) augmenting ``.pxd`` file. The currently supported decorators are:

 * **declare** declares a typed variable in the current scope, which can be used in place of the ``cdef type var [= value]`` construct. This has two forms, the first as an assignment (useful as it creates a declaration in interpreted mode as well)

 {{{
x = cython.declare(cython.int)             # cdef int x
y = cython.declare(cython.double, 0.57721) # cdef double y = 0.57721

 and the second mode as a simple function call

 {{{
 cython.declare(x=cython.int, y=cython.double) # cdef int x; cdef double y

 * **locals** is a decorator that is used to specify the types of local variables in the function body (including, any or all of the argument types)

 {{{
 @cython.locals(a=cython.double, b=cython.double, n=cython.p_double)
 def foo(a, b, x, y):
     ...
 }}}
