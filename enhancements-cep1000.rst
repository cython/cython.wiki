
CEP 1000: Convention for native dispatches through Python callables
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Many callable objects are simply wrappers around native code.  This
holds for any Cython function, f2py functions, manually
written CPython extensions, Numba, etc.

Obviously, when native code calls other native code, it would be
nice to skip the significant cost of boxing and unboxing all the arguments.
Early binding at compile-time is only possible
between different Cython modules, not between all the tools
listed above.

[[CEP 523|enhancements/nativecall|CEP 523]] deals with Cython-specific
aspects (and is out-of-date w.r.t. this CEP); this CEP is intended to be about a cross-project convention
only. If a success, this CEP may be proposesd as a PEP in a
modified form.

Motivating example (looking a year or two into the future):

::

    @numba
    def f(x): return 2 * x
    
    @cython.inline
    def g(x : cython.double): return 3 * x
    
    from fortranmod import h
    
    print f(3)
    print g(3)
    print h(3)
    print scipy.integrate.quad(f, 0.2, 3) # fast callback!
    print scipy.integrate.quad(g, 0.2, 3) # fast callback!
    print scipy.integrate.quad(h, 0.2, 3) # fast callback!
    

Binary descriptor
^^^^^^^^^^^^^^^^^

The core is a binary descriptor which contains a list of function specializations/overloads; function pointers and signatures. Callers can scan the list for a signature they support and then dispatch directly to that function pointer.

The descriptor is accessed through two different mechanisms, described in later sections. Here we discuss the binary format itself.

(TBD: Update with results from mailing list discussiong ...gtg)

The binary contents is mix of function pointers and ABI
specification strings, in order to get good spatial locality for
the data. Spec:

 * 1 byte: Version. 0 is reserved for debugging; 1 should be the first finished version of this CEP.

 * 1 byte: Number of function overloads. Each of these should correspond to calling ``__call___`` through Python, but one may, e.g., have one ``float`` and one ``double`` version

 * Zero-padding/reserved bytes to ``sizeof(void*)``-alignment. This probably means ``sizeof(void*) - 2`` bytes of padding (if we demand the descriptor is aligned). (TBD: Is caring about alignment really necesarry? Is it even counter-productive? Can we align in some other way, like just dropping the version and NULL-terminating the list?)

 * A sequential list of the function overloads, each containing:

    * A function pointer
    * A null-terminated format string (as described below)
    * Zero-padding to ``sizeof(void*)``-alignment, so that string comparison can happen in ``sizeof(void*)`` chunks

Slow access: The __nativecall__ attribute
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Callable objects supporting this CEP should provide the ``__nativecall__``
attribute, containing a capsule pointing to a binary descriptor.

Faster access
^^^^^^^^^^^^^

The above mechanism is fast enough if getting the pointer can be
done outside of a loop, but not otherwise (quoting robertwb:
"We're trying to get a 300ns dispatch down to 10ns; you do not want
a 50ns dict lookup").

The following additional mechanism can be used in speed critical cases; but needs additional support in both the callable object and the caller.
When supported, a dispatch can be done by only looking at the memory of the ``PyObject`` itself, and should so have very good cache behaviour.

Callable objects supporting this CEP *may* register themselves
using a type-based approach. To access the ABI, one checks if the
object type pointer matches exactly (by pointer equality) a registered
type. If so, the binary specification can be accessed directly.

To register, first ensure the presence of
``sys.modules['_nativecall']``, using code equivalent to:

::

    sys.modules.setdefault('_nativecall', {'types' : [], 'on_add_type' : []})

The ``types`` list will be a list of tuples
``(type, version, offset, should_dererefence``), where:

 * The type will be compared as a ``PyTypeObject*`` to the ``ob_type`` of the callable

 * The version is the same as in the slow mechanism

 * Offset is the offset from the ``PyObject*`` that contains the ABI information. By adding this to ``(char*)the_py_object``, one gets the descriptor.

 * ``should_dereference``: If True, the ABI information is a ``char*``; if False, the ABI information is stored verbatim in the object (which is then probably a variable-size object).

To register a new type, first append a new tuple to the ``types`` list,
and then call all the notification event handlers in ``on_add_type``
passing the tuple.

Listeners should first register in ``on_add_type``, and then scan
``types``. (TBD: Verify that this approach is thread-safe.)

Signature strings
^^^^^^^^^^^^^^^^^

Example: The function

::

    int f(double x, float y);

would have the signature string ``"df)i"``.

Fields would follow the PEP3118 extensions of the struct-module format
string, but with some modifications:

 * The format should be canonical and fit for ``strcmp``-like comparison: No whitespace, no field names (TBD: what else?)

 * TBD: Information about GIL requirements (nogil, with gil?), how exceptions are reported

 * TBD: Support for Cython-specific constructs like memoryview slices (so that arrays with strides and shape can be passed faster than passing an ``"O"``).
