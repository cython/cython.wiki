C arrays deserve better language support.

Original proposal by [http://comments.gmane.org/gmane.comp.python.cython.devel/984?set_lines=100000 Brian Granger].

Things that could be improved:

 * dynamically allocated and deallocated arrays. Example:

   {{{#!python
   def func(size):
       cdef int a[size]
   }}}

   The generated code would call malloc() internally to allocate an array of the requested size and call free() at function exit.

 * array iteration and Python type coercion. Example:

   {{{#!python
   cdef int a[10]
   # fill a
   l = list(a)
   }}}

   This might require some kind of generic iteration support, possibly an extension class that coerces each array entry to the respective Python type.

Optimisations:

 * in functions that hold the GIL (i.e. that are not declared "nogil") this could use Python's own malloc functions instead of a plain system malloc(), as it is usually faster for small amounts of memory.
