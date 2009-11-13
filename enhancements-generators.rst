
Generators and PEP 342 Coroutines
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**Status:** in work, undecided

Coroutines (as defined in [[PEP 342|http://www.python.org/dev/peps/pep-0342/|PEP 342]]) are a major feature of the Python language, often considered a killer feature. Their support for suspending and resuming the execution at virtually any point supports various interaction patterns between function objects.

As of version 0.12, Cython does not support this feature. This CEP is designed to outline the path towards an efficient implementation.

Overview
^^^^^^^^

The implementation is expected to require the following major steps:

 1. finish up closure support
 2. refactoring to merge the implementation of Python (def) functions and C (cdef) functions
 3. support for writing utility code in Cython instead of C
 4. implement a generic, builtin ``generator`` type in Cython code
 5. implement generator functions based on the ``generator`` type and the ``yield`` keyword

Closure support
^^^^^^^^^^^^^^^

Closures enclose the state of a function, which usually involves local variables and potentially execution state. Closures are used to implement inner functions in Python which can refer to names in outer scopes.

**Implementation:** Closure support is mostly done in the [[cython-closures|http://hg.cython.org/cython-closures/|cython-closures]] branch. The generator implementation will be based on the code in that branch.

Python function refactoring
^^^^^^^^^^^^^^^^^^^^^^^^^^^

The major difference between Python functions and C functions is the calling convention, including the argument passing as argument tuple and keywords.

Currently, Cython has two partly separated implementations for both types of functions that have grown their own differences and specialties over time. The idea is to merge the two and to reduce Python functions to a Python wrapper around a C function. This has the additional advantage that the current argument unpacking code, which is rather lengthy, will get moved out into the Python wrapper function, thus leaving the real function body inside of the more readable C function.

**Implementation:** refactor def functions into a Python wrapper and a static C function

 * the Python wrapper
   * has a normal Python call signature (args/kwargs)
   * does all argument unpacking
   * calls the C function to execute the function body
   * passes the return value or a raised exception on to its caller
 * the C function
   * contains the complete body of the original function
   * has a signature as written in the Cython code

In functions that have a closure, the Python wrapper gets called with the closure in the ``self`` argument.

**Comments:** it can be argued that the additional call to the C function from within the Python wrapper might introduce a performance regression. Only benchmarking will allow a final decision here, but it can also be argued that the existing overhead for calling the Python function and unpacking/converting the arguments is high enough to render the additional C call overhead negligible.

------------------------

**Under construction ...**

Writing utility code in Cython
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

2) support writing utility code in Cython (does this work already?)
   * likely just compile ``TreeFragments`` inside of the utility_scope?
     (does the utility_scope actually have a unique mangling prefix
      or will it interfere with a user provided "utility" module?)

Implementing a custom 'generator' type
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

3) implement a generic 'generator' type in Cython code (see code below)
   * methods: ``__iter__``, ``__next__``, send, throw, close (as in [[PEP 342|http://www.python.org/dev/peps/pep-0342/|PEP 342]])
   * fields: closure, exception, ``__weakref__``, C function pointer

Implementing generator functions
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

4) implement generators as extension to 1b)
   * Python wrapper works mostly as in 1b), but
     * does not call the C function
     * creates and returns a generator instance instead and fills in the
       created closure and the pointer to the C function part of the
       generator function
   * generator functions become modified closure functions:
     * METH_O signature instead of METH_NOARGS to receive the send(x) value
       directly (note that ``gen.__next__()`` is defined as ``gen.send(None)`` and
       ``gen.throw(exc)`` could be implemented as ``gen.send(NULL)`` )
     * closures additionally contain function temps (I'm thinking of a
       union of structs, i.e. one struct for each set of temps that existed
       during the code generation for a yield node, but I guess storing
       all temps is just fine to start with - won't impact performance,
       just memory)
     * closures have an additional C field to store the execution state
       (void* to a function label, initially NULL)
     * ``sendval = (yield [expr])`` emits the following code:
       * store away all current temp values in the closure
       * set ``closure._resum-e_label`` to the resum-e label (see below, uses
         the C operator "&&")
       * return the expression result (or None) - return immediately
         without cleanup (the temp that holds the expression result must be
         unmanaged to prevent ``DECREF()``-ing on resum-e; ``INCREF()``-ing the
         return value will keep it alive for too long)
       * here goes the resum-e label ( ``__Lxyz_resum-e_from_yield:`` )
       * reset all saved temp values from the closure
       * if an exception is to be raised (gen.throw() was called, which has
         already set the exception externally), use normal exception path
       * set the result temp of the yield node to the send value argument
         that was passed (INCREF or not, as for parameters)
   * generator C function basically implements gen.send(x)
     * receives both the closure and the current send value as parameters
     * if "closure._resum-e_label" is not NULL, jump to the label;
       otherwise, check that 'x' is None (raise an exception if not) and
       execute the function body normally

So the main work that's left to be done in 4) will be the closure extension
to include the temps and the yield/resum-e implementation.

Here's the (trivial) generic generator type:

::

        cdef class generator:
            cdef object _closure
            cdef meth_o_func* _run
            cdef object __weakref__
    
            def __iter__(self):
                return self
    
            def __next__(self):
                return self._run(self._closure, None)
    
            def send(self, value):
                return self._run(self._closure, value)
    
            def throw(self, type, value=None, traceback=None):
                EXC_RESET(type, value, traceback)
                return self._run(self._closure, NULL)
    
            def close(self):
                try:
                    EXC_RESET(GeneratorExit, NULL, NULL)
                    self._run(self._closure, NULL)
                except (GeneratorExit, StopIteration):
                    pass
                else:
                    raise RuntimeError('generator ignored GeneratorExit')

I wonder if there is a way to make it inherit from CPython's ``GeneratorType``.
That would enhance the interoperability, but it would also mean that we add
some unnecessary instance size overhead and that we have to prevent that
base-type from doing anything, including initialisation and final cleanup.

The separation in 1a) has also been requested by Lisandro (and likely
others) a while ago to make the function setup code more readable.
Currently, the argument unpacking code takes so much space that it's easy
to get lost when trying to read the generated function code, especially in
short functions.

The refactoring for 1) actually conflicts a bit with cpdef functions, which
do the exact opposite: they create a ``DefNode`` for an existing C function. I
wonder if it makes sense to swap that while we're at it. That would reduce
some redundancy.
