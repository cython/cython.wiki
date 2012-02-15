
PyPy backend support
^^^^^^^^^^^^^^^^^^^^

The goal of this CEP is to find ways to make Cython code run in the [[PyPy|http://pypy.org|PyPy]] Python runtime environment.

Relevant discussions on the ``PyPy`` mailing list:

http://thread.gmane.org/gmane.comp.python.pypy/9437/focus=9452

The current state of the discussion seems to be that ``PyPy`` provides ways to talk to C code, but nothing as complete as CPython's C-API in the sense that it allows efficient two-way communication between C code and Python objects. However, in order to accommodate for different needs of externally written software in general and Cython code in particular, a two-way interface is required.

Approaches
^^^^^^^^^^

There are different ideas about approaches that would bring Cython and ``PyPy`` closer:

 * interfacing at the C level
 * interfacing at the assembly level
 * generating Python code that uses ctypes
 * generating (R)Python code that uses a new FFI

Interfacing at the C level
^^^^^^^^^^^^^^^^^^^^^^^^^^

This would require ``PyPy`` to gain a usable C-API in order to let external code talk to its object layer. Given that there is a partial implementation of this C-API already ([[cpyext|http://morepypy.blogspot.com/2010/04/using-cpython-extension-modules-with.html|cpyext]]), this originally appeared to be the easiest approach. However, Armin Rigo [[stated|http://thread.gmane.org/gmane.comp.python.pypy/9437/focus=9470|stated]] that this would be harder to do than it seems and also inefficient because it would require ``PyPy`` to restrict itself in the way it a) handles objects and b) is being designed internally. Basically, different ``PyPy`` configurations may require a different view on their internals, which renders a common C-API infeasible.

It is not clear yet if this would really be infeasible (or just inefficient) for Cython, because the generated C code could do different things when compiled for different ``PyPys``, just as it currently does different things for different CPython versions. Reconfiguration of internals at runtime would, however, clearly represent a problem.

Interfacing at the assembly level
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Armin Rigo [[proposed|http://thread.gmane.org/gmane.comp.python.pypy/9437/focus=9471|proposed]] to compile Cython code to C and down to assembly (potentially using the MIPS instruction set). This could then be interpreted by ``PyPy``.

It is unclear if this can solve the problem. For one, assembly is an extremely low-level interface that provides almost no higher-level code semantics, which makes it hard to run such code efficiently. Also, this approach does not lift the requirement for an interaction with the CPython C-API, which means that this API still needs to be implemented completely, in one way or another.

Generating Python code that uses ctypes
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This is what was initially tried in Romain's summer of code project. The problem is that ctypes is restricted in two ways. It is not capable of expressing Cython specific code semantics, and it is designed to work at an ABI level instead of an API level (which is used by Cython).

Extending the ctypes implementation in ``PyPy`` may be an option. Providing a dedicated (R)Python module in ``PyPy`` for the specific use by Cython code would be another.

Generating (R)Python code that uses a new FFI (like rffi)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This is a variant of the ctypes approach above. ``PyPy`` currently has two ``FFIs``: ctypes and [[rffi|http://doc.pypy.org/en/latest/rffi.html|rffi]]. According to the core developers, rffi is a layer on top of ctypes that works more or less for RPython code but is not designed to be used by anything else.

More work needs to be done to design a foreign function interface that could be used by a Cython backend and potentially other code.

Open Questions
^^^^^^^^^^^^^^

RPython code generation
^^^^^^^^^^^^^^^^^^^^^^^

Could Cython generate RPython code instead of Python code? This would require arbitrary Python code to be transformable into RPython code, e.g. using variable renaming, templating, code specialisation or other compiler techniques.
