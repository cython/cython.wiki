
CEP 507 - Compile-time binding of Python types
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * See also: [:enhancements/unifiednamespace: CEP 513]

Currently, Cython does runtime checking for certain types (e.g. lists and tuples) for things like fast indexing. This speeds things up immensely. However, sometimes it would be nice to declare a type so the fast methods would always be used. With type inference, this could be especially useful (e.g. ``[]`` would know it's a list which would be propigated when one calls ``append``).

I (robertwb) propose that

``cdef list L = x``

be the syntax, and it would raise a type error if x were not **exactly** a list (or None?). Subclasses would be disallowed (one could not safely access their members through non-generic methods) and conversion would **not** happen (it could be prohibitively expensive and is easy to do explicitly).

How to name Python ints/longs is an interesting question.

One proposal:
^^^^^^^^^^^^^

(This is some suggestions from DagSverreSeljebotn, up for discussion).

This is probably a matter of taste, but what I personally prefer is if the language in itself at least feels like it treats builtins and user-defined types the same way. And I don't think it makes sense here either.
