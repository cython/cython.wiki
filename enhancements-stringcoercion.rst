
Automated string type coercions
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

For the time being, this page is dedicated to collecting different use cases regarding string data handling that Cython may be able to support in a simpler way.

Binary data handling
^^^^^^^^^^^^^^^^^^^^

For handling binary data, the best way is to use the ``bytes`` data type, which is supported in CPython 2.x (str), 3.x (bytes) and Cython (bytes). The ``bytes`` type coerces freely from and to a C ``char*``.

The remaining use cases deal with non-binary data, i.e. text data, names, numbers, etc.

Wrapper around a C library handling text
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

It is expected that the C library only accepts text as a ``char*``.

For Python 2.x, the code needs to deal with both str (bytes) and unicode, whereas it would only accept unicode strings (str) in Python 3.

For input, the code needs to encode any unicode input (Py2/Py3) to a byte string (bytes) which can be converted to a ``char*``.

For output, the code must either convert the ``char*`` to a bytes object (in Py2, if applicable) or decode it to a unicode object (in Py2 and Py3).

The encoding is determined by the C library, often UTF-8 or plain ASCII.

Only C operations on strings
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

When strings are only operated on at the C level (usually as a ``char*``), byte strings are most useful for performance reasons, especially when using a single-byte encoding like ASCII or Latin-1. The same as above applies in this case.

Plain Python string handling
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Code that only uses Python operations on strings can work equally well with bytes and unicode strings. In Python 2, both types (bytes/unicode) must be supported, whereas in Python 3, only unicode (str) would be supported. No recoding is required on the way in or out, as both Python 2 string types have interfaces that are compatible with the Python 3 unicode type.

Mixed Python/C string handling
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If strings are treated with both Python and C operations, it is best to encode them as byte strings. However, this has the disadvantage in Python 3 that some Python operations on byte strings behave different from Python operations on unicode strings or Python 2 byte strings. This may or may not be a problem for code. The alternative is to use a unicode string instead and encode it to a byte string explicitly if needed.
