
Proposal: Type arguments
^^^^^^^^^^^^^^^^^^^^^^^^

 * Author: DagSverreSeljebotn
 * Status: Prototype patch supplied (parsing only)

Description
^^^^^^^^^^^

Parametrizing types has lots of potential uses:

 * C++ template compatability
 * Declare "variable-wide" modifications to how code should be generated for a type. This includes declaring expectations of NumPy arrays as being of a certain type and dimension, or even more obscure parameters like (contrived example warning) declaring in what way a float should be automatically rounded.
 * Easy implementation of a more Pythonic syntax for arrays and pointers: ``carray(int, 4) foo``, ``ptr(int) my_ptr``

Syntax user side
^^^^^^^^^^^^^^^^

Type name with parenthesis containing the arguments. Each argument must be *either* a compile-time expression as documented on the Pyrex website, resolving to a value of a primitive type, *or* a Cython type.

All arguments are named and have an order (this is forward-compatible with keyword-only arguments etc.), and can be optional or mandatory.

::

    DEF ND = 4
    def foo(numpy.ndarray(float, ND) bar1):
        cdef cpp.map(str, int) my_cppmap

Syntax declarator side
^^^^^^^^^^^^^^^^^^^^^^

By simply adding new keywords etc liberally one can end up with something like this, although it is only a suggestion. The main point is that it is declarative. Also this is supposed to be specified in the .pxd file-part of the declaration. Any declaration that leads to declaring new C types (ie not simply an "object") can take arguments.

::

    cdef class Foo:
        cdef int objectvar
    
        typearguments:
            # Providing defaults make the arguments optional
            cython.type dtype
            int strategy = 0
    
    ctypedef Foo Bar # Bar takes same arguments

Subclasses can only append arguments, not remove or override anything in the parent list. This restriction might be made milder in time if needed (like it may become possible to change the ordering and make any new arguments come first etc.)

Effect
^^^^^^

The effect is that the parser expects any mandatory arguments to be specified or raises an error. The arguments are stored in the type (which will be a subtype of a special "unparametrized" root type) and can be retrieved in different way throughout Cython's compilation process. In particular, see the below syntax for calling methods. Also any custom/plugin transform can use the embedded information.

Template member functions
^^^^^^^^^^^^^^^^^^^^^^^^^

Member functions should have some way of accessing the type arguments. This can be dealt with in a number of ways, like accessing run-time objects containing the information by calling a special function etc.

Another suggestion is to allow the following syntax for any kind of member function within a type that takes type arguments:

.pxd-file:

::

    cdef class Foo:
    
        typearguments:
            int kind
    
        @cython.passtypeargs("kind")
        cdef int what_kind(self, kind)

.pyx-file:

::

    cdef class Foo:
        cdef int what_kind(self, kind): return kind

If no pxd-file is used then the decorator can be written in the pyx file instead.

Then at compile-time a transform is included that will take any code like the following:

::

    Foo(4) a
    print a.what_kind()

and turn it into

::

    Foo(4) a
    print a.what_kind(4)

This doesn't seem to be too strange; it is already a known idiom that the "a" will be passed as the self parameter.

Discussion
^^^^^^^^^^

*Stefan Behnel:* Why not use Py3k type annotations instead of introducing yet another new syntax?

http://www.python.org/dev/peps/pep-3107/

*Dag Sverre:* The two are seperate things. In fact, if anything this proposal is a prerequisite for a good use of that PEP in Cython. It specifies what constitutes a type, not in what position the type is declared. It would not make sense to try to cram every possible future feature into this spec, and so I use example code with the currently supported syntax - one spec per change, and PEP-3107 belong to another spec (in fact the code lines needed to change for the two won't overlap at all).

I totally agree with making use of PEP-3107 (while keeping the old syntax for backwards compatability).

Hierarchy
^^^^^^^^^

Robertwb:
Note that there are different levels of type specification. For example, if I have a numpy array, I may know just the type, or the type and dimension, or the type and dimension and size at compile time. We should be able to handle all of these cases.
(Essentially, we can think of this as ``numpy.ndarray(numpy.uint8)``, ``numpy.ndarray(numpy.uint8, dim=2)``, and ``numpy.ndarray(numpy.uint8, 2, 10)`` are distinct types.)

DagSverreSeljebotn:
It might be possible to somehow have an hierarchy of specifity (see NumPy discussion below), so that instead of having (in the PyrexTypes.py type info object hierarchy)
 * Foo
   * Foo(int, 0)
   * Foo(int, 1)

one would have
 * Foo
   * Foo(int)
     * Foo(int, 1)

Anyway, having a flat list of arguments that are either set or remain at default values should be forward-compatible with any more complex approach like this. However, it is simply to come up with a declarative syntax for levels of specificity...perhaps simply nested typearguments blocks, each level being a new level of specificity.

Perhaps we would express the hierarchy using the subtyping mechanism that is already part of Cython?

Before seeing a concrete use-case one should simply leave it though?

Work so far
^^^^^^^^^^^

A primitive patch can be downloaded on http://heim.ifi.uio.no/dagss/cython-typeargs1.diff , it does some small change to the parser etc:
 * Pulls in type arguments after types (for any and all types), and set the ``typeargs`` attribute of the corresponding CSimpleBaseTypeNode in the parse tree.
 * In the type inference phase, the default behaviour of CSimpleBaseTypeNode is to complain loudly if the argument list isn't empty (so that a compiler error will be given on the above example, because int doesn't take arguments.

Known issues:
 * *Note*: This only does the parsing and leaves the info in the parse tree -- probably, the type hierarchy in PyrexTypes.py should also be modified to export the parameters. This should be done in the type inference phase of CSimpleBaseTypeNode.
 * There are syntax errors in the existing code base that I don't have time to fix that come into play now and then.
