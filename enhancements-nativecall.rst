
Au
^^

Introduction
^^^^^^^^^^^^

Consider:

::

    def square(double x):
        return x*x
    
    import scipy.integrate
    integrator = scipy.integrate.ode(square)
    ...
    integrator.integrate(10)

Now, this is efficient compiled code in Cython, and the (Fortran) code in SciPy calling the callback is also compiled, but because of the Python in the middle each callback pays a major penalty.

Steps
^^^^^

 1. Define a protocol for getting access to the underlying cdef function on a Cython def function.
 2. Allow using this from Cython by allowing casting of (callable) objects to C function pointers

After this, one can also optimize all calls -- see another CEP.

Example
^^^^^^^

::

    def double square(double x):
        return x*x
    
    cdef double (*fncptr)(double)
    fncptr = <double (*)(double)>square
    
    print square._native_signature
    # e.g., "d>d"
    print square._native_callptr
    # A Python capsule

