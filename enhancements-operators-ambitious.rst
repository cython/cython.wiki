
Ambitious operator overloading
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * Author: DagSverreSeljebotn
 * Status: Draft

This is my current proposal for operator overloading, however I do question the feasibility in a short time-frame myself.

Also, I'm getting tired of the NumPy example myself :-), but I think it is what will strain the syntax most so I use it.

What I propose is to simply let the user define ``__getitem__`` and friends, but try to be overly clever in how one processes them. Since this is doomed to fail as a first attempt, I go on to define ``__getitem_macro__``, a macro-based approach, which I believe will be a building block towards the first one.

BTW, of course this should be split into many different proposals:
 1. The parse tree API on the second proposal
 2. A simple convention to translate [] to ``.__getitem__(...)`` if available.
 3. A compile-time-known-expression optimizer (which perhaps has magic to treat any call to ``__getitem__`` as being "inline", or by some other mechanism is controlled on what to inline. It can try everything and weigh it according to some size/speed-rule...)
 4. If GCC doesn't cache local non-modified recalculated expressions well enough, then a LocalVarCacheTransform stage too.

Optimal syntax
^^^^^^^^^^^^^^

The simple example is a simple function forwarding to C code:

::

    cdef extern from "mytype.h":
        ctypedef class mytype.mytype [object MyTypeObject]:
            cdef char *foo
            cdef char __getitem__(mytype self, int index): return mytype_instance_getitem(self, index)

However NumPy will require more:

::

    cdef extern from "numpy/arrayobject.h":
        ctypedef class numpy.ndarray [object PyArrayObject]:
            cdef char *data
            cdef int nd
            cdef Py_intptr_t *dimensions
            cdef Py_intptr_t *strides
    
            # I need typeargs below so knocking up a quick syntax, this is not the point
            __typeargs__ = { # type, mandatory, default value
                'dtype' : (cython.types.type, True, None),
                'nd' : (int, True, None),
                'checkbounds' : (bool, False, True)
            }
    
    
            def __getitem__(self, index):
                cdef int bufidx = 0
                if len(index) != type(self).nd: raise ValueError("...")
                if not isinstance(index, list):
                    if typeof(self).checkbounds:
                        if index < 0: raise ValueError("...")
                        ...etc...
                  bufidx = index
                else:
                    for subindex, dim in zip(index, range(len(index)):
                        if len(subindex) > 1: raise ValueError("slices not supported")
                        if typeof(self).checkbounds:
                            if subindex < 0: raise ValueError("...")
                            ...and so on...
                        bufidx += self.strides[dim] // sizeof(typeof(self).dtype) * subindex
                return (<cython.types.ptr(typeof(self).dtype)>self.data)[bufidx]
    

So, what is this kind of code? Basically the ``__getitem__`` function is envisioned to be written as if it is called at run-time, but as much as possible of the code that is possible to evaluate at compile-time should be done at compile-time.

Note that while GCC might be able to do lots of smart things, there is absolutely no chance that it will roll out that entire function converted to generic Python object-dependant code into a simple "i * a.strides[0]//16".

What this basically requires is a Python interpreter that can be run on any fragments our parse tree (another transform...), and evaluates any compile-time-evaluateable expressions using the full Python machinery while leaving run-time-only expressions alone.

Such a thing isn't awfully difficult in principle:
 * For each type of node in our parse tree there's going to be some kind of action (there's should be about ~30-50 different kinds of nodes so this is doable). If all the arguments needed for the action are compile-time-known, then the operation itself can perhaps be evaluated compile-time (basically, an IfStatNode with a compile-time-known condition (recurse!) might replace itself with its content statement list (condition True) or nothing (condition False).
 * If the statement is however not compile-time-evaluatable (our Python "interpreter" is not implemented for this node type yet, it by nature will never be known (calling module function...), or the arguments are not compile-time-known, then simply leave the statement as is.
 * Function-calling-nodes (above made for len, zip, range etc.) will have a whitelist for library functions. If not whitelisted (getting current time will never be!...) they are assumed to be only run-time-evaluateable, if on the other hand whitelisted, and their arguments are compile-time-evaluatable, then their arguments passed directly to the function *in the Python interpreter that interprets the compiler*.

Of course, this serves as a convenient macro approach as well (perhaps one of many, there can be decorators saying python-function-to-macro).

Question/answers
^^^^^^^^^^^^^^^^

Q: So what about index argument checking?
A: If it is compile-time-evaluatable that the function will always result in an exception then raise a compile-time exception. Otherwise it is considered legal.

Q: And what about the return type of the expression?
A: If the return type is not compile-time evaluatable then it is a Python object that must be converted accordingly on both ends and throw a run-time exception if failing.

Q: Sure about that?
A: Perhaps the declaration might be ``cdef cython.types.ptr(type(self).dtype) __getitem__(self, index)`` instead. Making it cdef instead could be good anyway.

Q: Inlined or not inlined?
A: GCC might be able to do it anyway. On the other hand, there are a lot of temporary variables in that function (like the stride sizes divided by type size) that I hoped GCC would cache in a temporary variable. If it does not, another transform will be needed anyways (LocalVariableCacheTransform), but that is not terribly advanced.

A little less ambitious
^^^^^^^^^^^^^^^^^^^^^^^

If this looks like a good direction, the following code would make the demands much less, while I don't believe it would result in anything that is redundant when the above approach is implemented:

First, let cython.codetree be an advanced DOM API to our parse tree that overloads all possible operators, so that

::

    # a is always a code tree node
    a + b => t.add(a, b)
    a(b)  => t.call(a, b)
    a.b   => t.getattr(a, "b")
    a < 0 => t.lessthan(a, t.int(0))
    str(a) => t.str(a)
    str(t.inspect(a)) => 'VarExprNode'
    t.inspect(a).name => 'name'

Like for SAGE expressions...

(Well, it might take three days to "let" cython.codetree be exactly that, but I digress...)
Then:

::

    import cython.codetree as t
    
            def __getitem_macro__(self, index):
                result = []
                cdef int bufidx = 0
                if len(index) != typeof(self).nd: raise ValueError("...")
                if not isinstance(index, list):
                  if typeof(self).checkbounds:
                    result.append(t.if(index < 0, t.raise(t.call(ValueError, "..."))))
                    ..etc..
                  bufidx = index
                else:
                    bufidx = t.int(0)
                    for subindex, dim in zip(index, range(len(index)):
                        if len(subindex) > 1: raise ValueError("slices not accepted")
                        if typeof(self).checkbounds:
                            result.append(t.if(subindex < 0, t.raise(t.call(ValueError, "..."))))
                        bufidx += self.strides[dim] // sizeof(typeof(self).dtype) * subindex
                result.append(t.cast(typeof(self).dtype)[bufidx])
                return result

It is now explicit that ``__getitem_macro__`` is called compile time and passed a code tree fragment (ie "self" is IndexExprNode().base, and "index" will be an IntNode or an ExprNode descendant or TupleNode or... hmmm..the API must wrap those for each iteration etc. too...). Note that the final cast, and the bounds checking etc., has to be explicitly returned as run-time code constructed by calls to ``t`` and its operators.

Rationale
^^^^^^^^^

One could envision a more declarative approach, however I believe that as both Python and C++ uses imperative methods for doing this it might be most intuitive to simply follow in the footsteps.

BTW, Robert's usual suggestion to forward everything to a C function is easily achievable thus:

::

    def __index__(self, index): return some_c_func(self, index)

