
Cython and Python 3
^^^^^^^^^^^^^^^^^^^

Synopsis
^^^^^^^^

This project will improve the support of Python 3 in Cython, and use the new features in Python 3 to improve Cython's user-friendliness in its pure Python mode. This includes several bug fixes and use Python 3 function annotation and class decorator to provide type information for Cython's pure Python mode.

Deliverables
^^^^^^^^^^^^

  * Clear the Python 3 related bugs on Cython issue tracker
  * Implementation of pure Python mode with function annotation and decorator support
  * Documentation of the pure Python mode

Project Details
^^^^^^^^^^^^^^^

Cython already has mature support for Python 3. However, there are still tickets related to Python 3 lay on the issue tracker. Some of the issues are related to the new syntax in Python 3, and some others are about the transition from Python 2 to 3.

On the other hand, we want to utilize the Python 3 new features in Cython. A promising idea is to make use of the function annotation to declare type for function parameters and return value. In addition, we could use class and function decorator to provide further information for Cython. With these enhancements, Cython's pure Python mode would be more convenient to use, and the using of Python 3 features will attract more people switching to Python 3.

Fix Python 3 related bugs
^^^^^^^^^^^^^^^^^^^^^^^^^

Regarding Python 3 support, currently Cython has the following minor flaws: (Cython trac ticket number is noted in the bracket accordingly)

  * Need a ``cython3`` command, and corresponding directives for Python 3
    Cython need this to know it is parsing Python 3 code or Python 2 code, as ambiguous exists (eg. ``print()`` )

  * Support for exception chaining (#423)

  * Both the syntax and the behavior should be supported.

  * Change of scoping for catch exception in Python 3

  * Emulate Python 3 ``print()`` for Python <2.6 (#69)

  * Support 'nonlocal' and the behavior (#490)
    With upcoming closure support in Cython, this could be implemented.

  * ``with`` with multiple managers (#487)
  * Proper binding behavior for list comprehension (#465)
  * The variable binding behavior should conform with Python 3.

  * ``from __future__ import division`` is not respected by C int (#259)
  * support for Ellipsis ('...') (#488)

Besides the above listed flaws, any Python 3 related bug emerged during the project will be also get fixed.

Pure Python mode with Python 3 features
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Cython supports a pure Python mode 1 that can compile Python code, meanwhile keeps the code highly optimized. Instead of Cython-specific syntax, type information for variables and function is provided in the form of decorator and function call. For example:

::

    import cython
    
    @cython.locals(foo=cython.int, bar=cython.p_char)
    def myfunc(foo, bar):
        another_var = cython.declare(cython.int)
        ...

Now with Python 3 function annotation 5, myfunc could be declared in a more convenient way:

::

    import cython
    
    def myfunc(foo: cython.int, bar: cython.p_char) -> cython.double:
        another_var = cython.declare(cython.int)
        ...

Note that with this annotation, we could also provide the return type of ``myfunc``. Mixed use of ``cython.locals``, ``cython.declare`` and function annotation will be supported.

As other tools may also want to use function annotation for documentation or type checking. To provide interoperability, we propose a convention that uses tuple to put multiple annotation together. For example, if you want to declare Cython variable, and document the function the same time:

::

    def myfunc(foo: (cython.int, "This is foo")) -> (cython.double, "return value of myfunc"):
        ...

The second enhancement is to use decorator as an equivalent of Cython keywords ``cdef`` and ``cpdef`` for class and function. The Cython community agreed that to use ``@cython.cclass`` as class decorator, and ``@cython.cfunc`` and ``@cython.ccall`` for ``cdef`` and ``cpdef`` respectively 2 . Note that class decorator is supported from Python 2.6. Thus, this piece of Python code:

::

    import cython
    
    @cython.cfunc
    def myfunc():
        ...
    
    @cython.cclass
    class Foo:
        n = cython.declare(cython.int)
        @cython.ccall
        def bar():
            ...

Will be equivalent to the following Cython code:

::

    cdef myfunc():
        ...
    
    cdef class Foo:
        cdef int n
        cpdef bar():
            ...

Put them together, we could have a complete example for the features will be implemented:

::

    import cython as C
    from cython import cfunc, ccall, cclass
    
    @cfunc
    def myfunc(a:C.int) -> (C.double, "return value of myfunc"):
        ...
    
    @cclass
    class Foo:
        @cfunc
        @C.locals(a=C.int, b=C.double)
        def __init__(self):
            ...
    
        @ccall
        def bar(self, x:C.p_char):
            y = C.declare(C.p_char)
            ...

The code is more clear and we no longer need a ``.pxd`` file to annotate the code. In the future, with a complete type-inferencer, the power of Cython could be fully exploited in pure Python!

Get the pure Python mode documented will be part of this project. Currently, the pure Python mode is only described in the Cython wiki. With in this project, the existing features and newly implemented features will be documented in Cython documentation.

Schedule
^^^^^^^^

The detailed project schedule is listed below. In case these tasks finished earlier, I will help with other pure Python mode related features of Cython.

Clear the minor issues related to Python 3 (3 weeks)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

  * Week 1:
    * Support ``nonlocal`` keyword (#490)
    * ``with`` with multiple managers (#487)
    * ``from __future__ import division`` is not respected by C int (#259)
    These are relative easy but important tickets. Get them done earlier could improve my understanding of Cython.

  * Week 2:
    * Add a ``cython3`` command, and corresponding directives for Python 3
    * Support for exception chaining (#423)
    * Change of scoping for catch exception in Python 3

  * Week 3:
    * Proper binding behavior for list comprehension (#465)
    * Support for Ellipsis ('...') (#488)
    * Emulate Python 3 ``print()`` for Python <2.6 (#69)

Function annotation support (3 weeks)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

  * Week 4: Export the ``__annotations__`` slot via ``C-API PyFunction_SetAnnotations()``
    Currently the annotation information is parsed and saved in the Cython parse tree, but code need to be written to propagate them to the generated extension module.

  * Week 5: Write tests and code for using annotation to declare type of argument and return value

  * Week 6: Write code and document for annotation support

Enhancement of the decorator support (3 weeks)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

  * Week 7: Write test cases for decorator support, and write tests to assure the namespace of the ``cython`` module is compatible between pure Python and Cython. Then start coding.

  * Week 8: Coding for decorator support

  * Week 9: Get pure Python mode fully documented

Final clean up (1 week)
^^^^^^^^^^^^^^^^^^^^^^^

Clean up code, document and test cases. Make sure the work is merge-ready.

Personal Information
^^^^^^^^^^^^^^^^^^^^

Cython and Me
^^^^^^^^^^^^^

I am a graduate student currently study in National University of Singapore. I have more than 4 years experience with Python and I really love this language. My experience includes Python 3 related development in previous GSoC, by helping SWIG and Boost.Python for Python 3 support. Thus I should familiar enough with Python internals to do this project.

I like the idea of Cython that write program as fast as in C using the lovely Python language. So I'd like to push the compatibility and convenience of using Cython with Python 3. Hopefully one day we can compile every piece of Python code and gain amazing speedup!

To understand Cython codebase, I started to fix some easy Cython bugs. Two patches produced so far [[#3]] [[#4]]. The code of Cython is very clear and nice for me to understand. It really demonstrates the power of Python.

Contact Info
^^^^^^^^^^^^

E-mail: [mailto:baihaoyu@gmail.com baihaoyu@gmail.com]

IRC: haoyu on freenode.net

Blog: (Will setup one for this project)

Thanks!
^^^^^^^

Thanks for the encouragement and suggestion from the Cython community, especially Craig Citro, Stefan Behnel, Robert Bradshaw, Dag Sverre Seljebotn and Ondrej Certik!

http://wiki.cython.org/pure

http://codespeak.net/pipermail/cython-dev/2008-November/002925.html

<<Anchor(3)>> http://trac.cython.org/cython_trac/ticket/399

<<Anchor(4)>> http://trac.cython.org/cython_trac/ticket/422

PEP 3107. http://www.python.org/dev/peps/pep-3107/
