
Reference count nanny
^^^^^^^^^^^^^^^^^^^^^

The "refnanny" is a system used while testing Cython, to make sure that no refcount errors happen through the execution path the Cython testcases takes. *It only tests the correct operation of Cython itself*, not user code.

The basics
^^^^^^^^^^

 * Many calls to ``Py_INCREF`` etc. are replaced with ``__Pyx_INCREF`` etc. (but not in utility code which is in general trusted and doesn't use the nanny)
 * New calls are added: ``__Pyx_GOTREF, __Pyx_GIVEREF, __Pyx_XGIVEREF, __Pyx_XGOTREF`` which are called after getting a reference from another function and before giving away a reference to a function/array/struct field. I.e:

::

    __Pyx_GIVEREF(obj)
    PyList_SET_ITEM(..., obj, ...)
    
    and
    
    obj = Py_Get...
    if (!obj) { ... }
    __Pyx_GOTREF(obj)

(Also, ``XGIVEREF`` is called on ``__pyx_r`` prior to returning.)

One can get reference count errors (which are raised as an exception from the function) for two reasons:
 * The required calls to ``__Pyx_GOTREF`` and ``__Pyx_GIVEREF`` is missing in a given situation. This is also a "breach of contract" and should be fixed, but there's no need to i.e. make new releases if such bugs are discovered, as they don't impact running code.
 * There's a genuine reference counting problem.

Running with the nanny
^^^^^^^^^^^^^^^^^^^^^^

 * Cython generates code that can always be run with or without the refnanny -- to run it with, compile the C code with CYTHON_REFNANNY defined.
 * Some boilerplate code is added when entering and exiting all functions (which should compile into nothing when not using the nanny)
 * There's a hook module in Cython/Runtime/refnanny.pyx. For now this is manually compiled with a Linux-only shell script, this must of course be
 done something about. See [1] for more plans for this module.
 * runtests.py has the --refnanny flag to turn on the refnanny (when it is done, I expect this to be the default). What this does is loading the hook module and compiling modules with CYTHON_REFNANNY defined.
