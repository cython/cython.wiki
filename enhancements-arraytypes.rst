C arrays deserve better language support.

Original proposal by [http://comments.gmane.org/gmane.comp.python.cython.devel/984?set_lines=100000 Brian Granger].

Things that could be improved:

 * dynamically allocated and deallocated arrays. Example:

   {{{#!python
   def func(size):
       cdef int a[size]
   }}}

 * array iteration and Python type coercion. Example:

   {{{#!python
   cdef int a[10]
   # fill a
   l = list(a)
   }}}
