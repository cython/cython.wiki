
Discussing operator overloading...
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * Author: DagSverreSeljebotn
 * Status: Idea

What could one want to do with operator overloading in Cython?
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The cases I can think of:
 1. Simply declare that an operator is available C/C++ side so that one can "let" an operator on the type through. Declaring the type is important so that coercion can happen Cython-side.
 2. Add a thin layer of syntax candy around C functions that does the operation.
 3. Writing new types in Cython itself that supports operator overloading. I haven't checked whether this is already supported.
 4. Do something more complicated Cython-side. For instance, to support negative indices, bounds checking, slices, variable number of arguments etc., quite complicated argument parsing is needed. This is the NumPy case -- first off, the number of arguments will vary, second off, the expression will contain lookups and divisions which are not cached/optimized by GCC on -O3 and thus optimization *must* happen Cython-side (see GCC experiment below).

In order to make things clearer, I propose that seperate mechanisms are needed for
 * letting through operators from C into Cython on the one hand (tackles 1), and
 * overriding an operator with a Cython expression on the other hand (tackles 2,3,4)

The former is about declaring the capabilities of the type C-side while the latter will be about declaring what Cython-code should be generated when hitting operators.

The idea for the former is (syntax is NOT important, but I wanted something that stands out from the Python to seperate the two cases):

::

    cdef extern from "Rectangle.h":
        ctypedef struct Rectangle:
            Rectangle(int) # constructor takes an int
            Rectangle operator+(Rectangle)
            Coordinate& operator[](Corner corner) # & means result is assignable

So, the expression level of this syntax is exactly that of the underlying C/C++. On this level, only plain arguments to operator[] is supported, no variable number of arguments, slices etc.

On the other hand, one might want syntax candy Cython-side. That's where Python syntax come in:

::

    cdef class Foo:
        cdef Foo __add__(self, Foo other):
            return add_foo(self, other)

add_foo might here be either a declared C function. On this level, any kind of fancy parameters for [] is supported, by writing the obvious Cython code to interpret the argument list.

I feel that this gives a natural resolution of all the usecases (dropping thoughts about efficiency for now).

However, we here have a potential problem: There will be a "namespace" conflict with the following:

::

    pxd:
        ctypedef struct Rectangle:
            Rectangle operator+(Rectangle)

::

    pyx:
        ctypedef struct Rectangle:
            def __add__(self, other): ....

I see three solutions:
 * struct shouldn't allow the Cython operator overloads, only describe the C type. This means wrapper classes or something if you want to provide Cython syntax candy, which might be good or bad depending on your stance. This is a favorite with me.
 * Allow Cython operator overloads in structs too, but raise compiler error if both types are defined.
 * Make the Cython operator shadow the C one, however add a special syntax or function call to call the c one, like _``self.__c_getitem__(...)``.

robertwb: I like option 2. The ``operator+`` will require a bit of changes to the parser. There is also the question of polymorphism (this is, of course, a more general issue).

Notes on performance and NumPy
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The implementation of NumPy's operator will require extensive loops etc. . Hence the performance really depends on smart Cython compile-time unrolling&calculation and some variable caching. See GCC experiment.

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
