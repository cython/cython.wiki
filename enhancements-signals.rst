
::

    cimport cython
    
    try:
       ...
    except cython.signals.SIG_XXX:
       ...

and

::

    with cython.signals.?:
       ...

::

    with cython.signals.?
       try:
          with cython.signals.?:
             ...
       except cython.signals.SIG_YYY:
          ...
       except RuntimeError:
          ...

