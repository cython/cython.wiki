
CEP 201 - Distutils Preprocessing
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * **Status:** Draft Concept
 * **Implementation status:** Much has been implemented in Sage's setup.py
 * **Discussion:**

Abstract
^^^^^^^^

Distutils is the standard way to build Cython extension modules for large projects. Typically one invokes setup(...) which then indirectly invokes Cython when a ``.pyx`` source file is encountered. This limits the control we have over the ``pyx->c`` compilation process. My proposal is to make a standard Cython method that "preparses" the list of Extension modules and converts all ``.pyx`` source files to ``.c(pp)`` before passing them off to distutils.

This will resolve other nuisances such as the difficulty in supporting parallel Pyrex and Cython installs, or relying on distutils to know about Cython at all. Disentangling the Cythonization phase from the compile process and using in-file directives will allow better support for other build systems as well.

Issues
^^^^^^

* We would still have to read and understand ``sys.argv`` to know whether or not to invoke Cython.
