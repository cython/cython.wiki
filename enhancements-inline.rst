
CEP 109 - Runtime compilation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * **Status:** Draft
 * **Implementation status:** partial
 * **Discussion:**

Concept
^^^^^^^

One very useful feature for fast prototyping of code is [[weave.inline|http://docs.scipy.org/doc/scipy/reference/generated/scipy.weave.inline.html|weave.inline]], which allows one to compile inline chunks of code on the fly. Specialized code is compiled based on the types of inline variables (pulled from the surrounding scope), and cached for later use. A simple usecase would be

::

    import cython
    
    cython.inline("print x*x", x=3)

Assuming we can get the source, accepting something like

::

    @cython.compile
    def f(x, y, z):
        ...

would be cool as well (potentially doing this lazily, to lump functions together, and also possibly specializing on types).
