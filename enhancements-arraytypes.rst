C arrays deserve better language support.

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
