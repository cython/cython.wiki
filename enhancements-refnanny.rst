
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

runtests.py has the --refnanny flag to turn on the refnanny (I expect this to be the default shortly). What this does is loading the hook module and compiling modules with CYTHON_REFNANNY defined.

If you want to run it on your own project:

 * Cython generates code that can always be run with or without the refnanny -- to run it with, compile the C code with CYTHON_REFNANNY defined.
 * When running with it, certain symbols must be available. An implementation for these are present in Cython/Runtime/refnanny.pyx. This module must be a) compiled, b) loaded with the ``RTLD_GLOBAL`` flag, c) immediately imported into the Python process the normal way (so that module initialization can take place). *After* this is done, modules compiled using Cython and ``CYTHON_REFNANNY`` can be loaded the normal way.

**Note** that ``refnanny.pyx`` must be built without CYTHON_REFNANNY in order to avoid infinite loops :-)
