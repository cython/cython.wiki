
Proposal: Type parameters
^^^^^^^^^^^^^^^^^^^^^^^^^

 * Author: DagSverreSeljebotn
 * Status: Prototype patch supplied (parsing only)

Description
^^^^^^^^^^^

Parametrizing types has lots of potential uses:

 * C++ template compatability
 * Declare "variable-wide" modifications to how code should be generated for a type. This includes declaring expectations of NumPy arrays as being of a certain type and dimension, or even more obscure parameters like (contrived example warning) declaring in what way a float should be automatically rounded.
 * Easy implementation of a more Pythonic syntax for arrays and pointers: ``carray(int, 4) foo``, ``ptr(int) my_ptr``

Proposed syntax
^^^^^^^^^^^^^^^

Type name with parenthesis containing the arguments. Each argument must be /either/ a compile-time expression as documented on the Pyrex website, resolving to a value of a primitive type, /or/ a Cython type.

Paranthesis is selected because it is most "Pythonic" compared to other syntax, and it is forward-compatible if one wants to put type information in Python argument decorators instead of before, to get valid Python code.

Named arguments might be an idea, but is not implemented in prototype.

NumPy
^^^^^

Note that there are different levels of type specification. For example, if I have a numpy array, I may know just the type, or the type and dimension, or the type and dimension and size at compile time. We should be able to handle all of these cases.
(Essentially, we can think of this as ``numpy.ndarray(numpy.uint8)``, ``numpy.ndarray(numpy.uint8, dim=2)``, and ``numpy.ndarray(numpy.uint8, 2, 10)`` are distinct types.)

Discussion
^^^^^^^^^^

*Stefan Behnel:* Why not use Py3k type annotations instead of introducing yet another new syntax?

http://www.python.org/dev/peps/pep-3107/

*Dag Sverre:* The two are seperate things. In fact, if anything this proposal is a prerequisite for a good use of that PEP in Cython. It specifies what constitutes a type, not in what position the type is declared. It would not make sense to try to cram every possible future feature into this spec, and so I use example code with the currently supported syntax - one spec per change, and PEP-3107 belong to another spec (in fact the code lines needed to change for the two won't overlap at all).

I totally agree with making use of PEP-3107 (while keeping the old syntax for backwards compatability).

Example
^^^^^^^

::

    DEF ND = 4
    def foo(numpy.ndarray(float, ND) bar1):
        cdef cpp.map(str, int) my_cppmap

Prototype
^^^^^^^^^

To scale down a little, use this example instead :) :

::

    def foo():
        cdef int(4,3) testvar
        # Note: This is not a 4x3 array, rather it should result be a syntax error!
        # I am pretty sure that arrays, if wanted, should be written like this:
        # cdef carray(int, 4, 3) myarray

and probably [:enhancements/parsetreetransforms:parse tree transforms] to have a look at the result.

A patch can be downloaded on http://heim.ifi.uio.no/dagss/cython-typeargs1.diff . How it works:

 * Pulls in type arguments after types (for any and all types), and set the ``typeargs`` attribute of the corresponding CSimpleBaseTypeNode in the parse tree.
 * In the type inference phase, the default behaviour of CSimpleBaseTypeNode is to complain loudly if the argument list isn't empty (so that a compiler error will be given on the above example, because int doesn't take arguments.

Known issues
^^^^^^^^^^^^

 * *Note*: This only does the parsing and leaves the info in the parse tree -- probably, the type hierarchy in PyrexTypes.py should also be modified to export the parameters. This should be done in the type inference phase of CSimpleBaseTypeNode.
 * There are syntax errors in the existing code base that I don't have time to fix that come into play now and then.
