
CEP 1001 (pre-PEP) - Custom PyTypeObject extensions
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Often Python extensions needs to communicate things on the ABI level about ``PyObject``s. In essence, one would like more slots in ``PyTypeObject`` for a custom purpose.

The solution today is often to rely on ``PyObject_TypeCheck``. However, this works against standardizing things across libraries, and creates one-to-many situations (only one implementor of an API, but many consumers), rather than many-to-many where there can be multiple implementors and multiple consumors.

To overcome this problem, the usual approach is to propose a PEP. However, that process is a) slow, b) not suitable for very domain-specific tasks, and c) the result is not backwards-compatible with earlier versions of Python.

As one example, PEP 3118 is a PEP that could probably have benefited from wide use before going through the Python standardization process, which was long-drawn and essentially left the PEP abandoned without implementation for some time. If the numerical libraries within the scientific Python ecosystem could have prototyped something similar outside of the Python standardization process, the outcome might have been better.

The **long term** plan is to make this a PEP. In the **short term**, the hack below is used to make this supported in currently released versions of Python.

Current implementation
^^^^^^^^^^^^^^^^^^^^^^

We hack type more information existing and future CPython
implementations in the following way: This CEP provides a C header
that for all Python versions define a macro
``Py_TPFLAGS_HAS_EXTENSIONS`` for a free bit in
``tp_flags`` in the ``PyTypeObject``.

If present, then we extend ``PyTypeObject`` as follows:

::

    typedef struct {
        unsigned long tpe_extension_id;
        void *tpe_data;
    } PyTypeExtensionEntry;
    
    typedef struct {
       PyTypeObject tp_main;
       int tp_extension_count; /* length of tp_extension_count array */
       PyTypeExtensionEntry tp_extensions[0]; /* variable size array */
    } PyExtendedTypeObject;

Consumers scan the ``tp_extensions`` list for IDs they recognize. If an entry is found, ``tpe_data`` contains custom information about the type, and is project-specific, although it is expected to be similar to other type pointers such as ``tp_as_buffer``.

Although binary search is not expected to be efficient, we require extensions to be ordered by ID (to help optimize access for common combinations of extensions in some domains).

Partition of ID space
^^^^^^^^^^^^^^^^^^^^^

The ``unsigned long`` ID is expected to be at least 32 bits.

The most significant 8 bits (of a 32 bit uint) denote a "registrar". Each registrar determines the use of the remaining 24 bits, but a recommendation is to use 8 bits to denote which extension "idea", and leave the least significant 16 bits to the extension to denote version information and/or flags.

Registrar IDs:

 * 0-10: Reserved for code that is not released into the wild
 * 11: Cython
 * 12-30: Other languages/Python implementations that interoperate with CPython in some way
 * 31-40: Scientific Python
 * ...
 * 128-255: Reserved for PSF use
