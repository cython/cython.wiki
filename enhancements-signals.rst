
::

    cimport cython
    
    try:
       ...
    except cython.signals.SIG_XXX:
       ...

and

::

    @cython.signals.???
    def foo(...):
        ...

and

::

    with cython.signals.ensure_signals(condition=True):
       ...

::

    with cython.signals.setup_signals(condition=True):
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

