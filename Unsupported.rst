See also the relevant section of [[enhancements]].

Unsupported Python Features
^^^^^^^^^^^^^^^^^^^^^^^^^^^

One of our goals is to make Cython as compatible as possible with standard Python. This page lists the things that work in Python but not in Cython.

from module import *
^^^^^^^^^^^^^^^^^^^^

This relies on at-runtime insertion of objects into the current namespace and probably will be one of the few features never implemented (as any implementation would be very slow). However, there is the ``--pre-import`` option with treats all un-declared names as coming from the specified module, which has the same effect as putting "from module import *" at the top-level of the code. Note: the one difference is that builtins cannot be overriden in this way, as the 'pre-import' scope is even higher than the builtin scope.

Nested def statements
^^^^^^^^^^^^^^^^^^^^^

::

    def make_func():
        def f(x):
            return x*x
        return f

(work in progress) This relies on functional closures

Generators
^^^^^^^^^^

Using the ``yield`` keywords. (work in progress) This relies on functional closures

Support for builtin types
^^^^^^^^^^^^^^^^^^^^^^^^^

Support for statically declaring types such as ``list`` and ``dict`` and ``sequence`` should be provided, and optimized code produced.

This needs to be well thought-out, and I think Pyrex has some plans along these lines as well.

Context blocks
^^^^^^^^^^^^^^

Using the ``with`` keyword as documented in [http://www.python.org/dev/peps/pep-0343/ PEP 343]

Modulo '%' operation on floats
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

::

    a = b%c

where b and c are floats will raise the error "Invalid operand types for '%' (float; float)"

This can currently be worked around by putting

::

    cdef extern from "math.h":
        double fmod(double x, double y)

somewhere is the source file and then using

::

    a = fmod(b,c)

See http://lists.copyleft.no/pipermail/pyrex/2007-May/002372.html
