
C arrays deserve better language support
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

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

   One could also support the array type as a more integral part of the language, with
   {{{#!python
   def foo(L)
       cdef int a[len(L)]
       a = L         # unpacking code generated
       for x in a:   # for loop and indexing generated
           print a
       L = a         # python list created and filled
   }}}

Optimizations:

 * in functions that hold the GIL (i.e. that are not declared "nogil") this could use Python's own malloc functions instead of a plain system malloc(), as it is usually faster for small amounts of memory.

Cons:
 * Arrays declared in this manner are allocated at declaration time (which currently means not inside a block) and cannot be resized.
 * The behavior of such arrays is as if they were allocated on the stack. This makes life much simpler, and is consistent with constant-sized arrays, but means they cannot be returned, assigned, etc.

See discussion at http://codespeak.net/pipermail/cython-dev/2008-April/000411.html and http://codespeak.net/pipermail/cython-dev/2008-April/000385.html
