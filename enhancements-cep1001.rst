CEP 1001 (pre-PEP) - Custom PyTypeObject extensions

Often Python extensions needs to communicate things between themselves about PyObject's they have, but in a flexible polymorphic way. In essence, one would like more slots in ``PyTypeObject`` for a custom purpose.

Advantages:

 * The solution today is often to rely on ``PyObject_TypeCheck``. However, this works against standardizing things across libraries, and creates one-to-many situations (only one implementor of an API, but many consumers), rather than many-to-many where there can be multiple implementors and multiple consumors.

 * To overcome this, the next step is usually to propose a PEP. However, that process is a) slow, b) not suitable for very domain-specific tasks, and c) the result is not backwards-compatible with earlier versions of Python.

As one example, PEP 3118 is a PEP that could probably have benefited from wide use before going through the Python standardization process, which was long-drawn and essentially left the PEP abandoned without implementation for some time. If the numerical libraries within the scientific Python ecosystem could have prototyped something similar outside of the Python standardization process, the outcome might have been better.

The **long term** plan is to make this a PEP. In the **short term**, the hack below is used to make this supported in currently released versions of Python.

Current implementation
----------------------

We hack type more information existing and future CPython
implementations in the following way: This CEP provides a C header
that for all Python versions define a macro
``Py_TPFLAGS_UNOFFICIAL_EXTRAS`` for a free bit in
``tp_flags`` in the ``PyTypeObject``.

If present, then we extend ``PyTypeObject`` as follows:

::

    typedef struct {
        long tpe_extension_id;
        void *tpe_data;
    } PyTypeExtension;
    
    typedef struct {
       PyTypeObject tp_main;
       int tp_extension_count; /* length of tp_extension_count array */
       PyTypeExtension tp_extensions[0]; /* variable size array */
    } PyExtendedTypeObject;

Consumers scan the ``tp_extensions`` list sequentially for IDs they recognize. The

 Although binary search is not expected to be efficient, we require extensions to be ordered by ID (to help optimize access for common combinations of extensions in some domains).
