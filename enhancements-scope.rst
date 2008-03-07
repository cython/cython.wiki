Currently in Cython, one can do

::

    f(1)
    
    def f(x):
        print x

This doesn't work in Python. Also, if one does

::

    def f(x):
        return x
    
    f = math.sin
    print f(10)

it doesn't do the same things as Python either.

We should probably at least simulate the correct behavior, without sacrificing the compile-time linking of module-level functions.
