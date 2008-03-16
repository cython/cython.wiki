
Discussing operator overloading...
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * Author: DagSverreSeljebotn
 * Status: Ehhrmm...essay?

What could one want to do with operator overloading in Cython?
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The cases I can think of:
 1. Simply declare that an operator is available C/C++ side so that one can "let" an operator on the type through. Declaring the type is important so that coercion can happen Cython-side.
 2. Add a thin layer of syntax candy around C functions that does the operation.
 3. Writing new types in Cython itself that supports operator overloading. I haven't checked whether this is already supported.
 4. Do something more complicated Cython-side. For instance, to support negative indices, bounds checking, slices, variable number of arguments etc., quite complicated argument parsing is needed. This is the NumPy case -- first off, the number of arguments will vary, second off, the expression will contain lookups and divisions which are not cached/optimized by GCC on -O3 and thus optimization *must* happen Cython-side (see GCC experiment below).

In order to make things clearer, I propose that seperate mechanisms are needed for
 * letting through operators from C into Cython on the one hand, and
 * overriding an operator with a Cython expression on the other hand

The former is about declaring the capabilities of the type C-side while the latter will be about declaring what Cython-code should be generated when hitting operators.

The idea for the former is (syntax is NOT important, but I wanted something that stands out from the Python to seperate the two cases):

::

    cdef extern from "Rectangle.h":
        ctypedef struct Rectangle:
            Rectangle operator+(Rectangle)
            Coordinate& operator[](Corner corner) # & means result is assignable

So, the expression level of this syntax is

Basically, the proposal is to use the same syntax as in Python. Any cdef-ed or def-ed function carrying the Python operator overloading method names is used for carrying through operators if they exist; also on extension types like NumPy (ctypedef class... are subject to having operators declared in them).

For complex types like NumPy, the operator code is required to parse a complex tuple structure, check it, do calculations etc., however most of this (especially all the loops, see below) can be evaluated at compile-time using [:enhancements/inlining]. As long as that is implemented, and one make sure to decorate the operator function with @cython.inline, this should be ok.

Pros
^^^^

Consistent with Python syntax in every way.

Cons
^^^^

How to instruct it to actually generate C [] or similar?

But this might probably better be in a seperate transform anyway.

GCC performance
^^^^^^^^^^^^^^^

Experimentation shows that when the below C code is put inside a tight for-loop and run with GCC -O3:

::

      ((int*)arr.buf)[i*arr.strides[0]/sizeof(int) + j*arr.strides[1]/sizeof(int)] = val;

then division operations are inserted within the loop:

::

    .L2:
    ...
    .L3:
    ...
            shrq    $2, %rdx
            shrq    $2, %rax
            addq    %rax, %rdx
    ...
            cmpl    $100, %ecx
            jne     .L3
            addq    $1, %rbx
            cmpq    $100, %rbx
            jne     .L2
    ...

Attached the C file: attachment:test.c

Simple example
^^^^^^^^^^^^^^

The simple example is a simple function forwarding to C code:

::

    cdef extern from "mytype.h":
        ctypedef class mytype.mytype [object MyTypeObject]:
            cdef char *foo
            cdef char __getitem__(mytype self, int index): return mytype_instance_getitem(self, index)

NumPy example
^^^^^^^^^^^^^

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
    
            @cython.inline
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
    

Note that while GCC might be able to do lots of smart things, there is absolutely no chance that it will roll out that entire function converted to generic Python object-dependant code into a simple "i * a.strides[0]//16".

After compile time calculation and optimization with loop unrolling etc., with datatype and number of dimensions known, it might look like the following in the parse tree (at the point of inlining of the [] operator):

::

    (<c_numpy.int64*>self.data)[self.strides[0] // 8 * index[0] + self.strides[1] // 8 * index[1]]

Question/answers
^^^^^^^^^^^^^^^^

Q: So what about index argument checking?

A: If it is compile-time-evaluatable that the function will always result in an exception then raise a compile-time exception. Otherwise it is considered legal.

Q: And what about the return type of the expression?

A: If the return type is not compile-time evaluatable then it is a Python object that must be converted accordingly on both ends and throw a run-time exception if failing. Of course, a simple way of making it compile-time evaluatable is to declare it.

Rationale
^^^^^^^^^

One could envision a more declarative approach, however I believe that as both Python and C++ uses imperative methods for doing this it might be most intuitive to simply follow in the footsteps.
