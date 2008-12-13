## page was renamed from docs/compilerdirectives

Compiler directives
^^^^^^^^^^^^^^^^^^^

Compiler directives are instructions which affect which kind of code Cython generates.

Available directives
^^^^^^^^^^^^^^^^^^^^

||**Directive**||**Values**||**Default**|| ||
||``boundscheck``||True/False||True||If set to False, Cython is free to assume that indexing operations ([]-operator) in the code will not cause any IndexErrors to be raised. Currently this is only made use of for buffers, but lists and tuples could be affected in the future. Conditions which would normally trigger an IndexError may instead cause segfaults or data corruption if this is set to False.||
||``nonecheck``||True/False||False||If set to False, Cython is free to assume that native field accesses on variables typed as an extension type, or buffer accesses on a buffer variable, never occurs when the variable is set to ``None``. Otherwise a check is inserted and the appropriate exception is raised. This is off by default for performance reasons.||
||``embedsignature``||True/False||False||If set to True, Cython will embed a textual copy of the call signature in the docstring of all Python visible functions and classes. Tools like IPython and epydoc can thus display the signature, which cannot otherwise be retrieved after compilation.||

How to set directives
^^^^^^^^^^^^^^^^^^^^^

Globally
^^^^^^^^

One can set compiler directives through a special header comment at the top of the file, like this:

::

    #!python
    #cython: boundscheck=False

The comment must appear before any code (but can appear after other comments or whitespace).

One can also pass a directive on the command line by using the -X switch:

::

    $ cython -X boundscheck=True ...

Directives passed on the command line will override directives set in header comments.

Locally
^^^^^^^

For local blocks, you need to cimport the special builtin ``cython`` module:

::

    #!python
    cimport cython

Then you can use the directives either as decorators or in a with statement, like this:

::

    #!python
    @cython.boundscheck(False) # turn off boundscheck for this function
    def f():
        ...
        with cython.boundscheck(True): # turn it temporarily on again for this block
            ...

**Note:** These two methods of setting directives are *not* affected by overriding the directive on the command-line using the -X option.
