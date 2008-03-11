
Enhancement proposal: Basic Type Inference
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Author: Robert Bradshaw

Status: Wishlist

Justification
^^^^^^^^^^^^^

Cython makes most of its speed gains, and derives it's ability to efficiently wrap external libraries, by explicitly declaring types. Many of these type declarations are redundant, and forgetting to declare a type can lead to drastic inefficiencies (e.g. converting back and forth between python objects and native C types). Reducing the volume of explicit type declarations will also bring Cython code closer to pure Python code.

Proposal
^^^^^^^^

I propose that undeclared variables be typed according to the union of the types of their assignments. Many objects (e.g. literal integers, lists, etc.) would already have types associated to them which would be propagated throughout the code. The most generic type would be a Python object. Thus for

::

    def foo(self, int x):
        a = x
        a *= 1.5
        b = x*x
        c = x*x
        c = "hi"

The type of ``a`` would be a c double, the type of ``b`` a c int, and the type of ``c`` a Python object.

This would probably require a new phase (specifically, splitting analyze_types into two distinct phases, with a type resolution step between them). It would also probably require more unification of the Python and non-python types, which should be looked at in the context of the other proposals.

Comments
^^^^^^^^

DagSverreSeljebotn:

[:enhancements/parsetreetransforms: tree transforms] can be used for this (and that also advocates a split of analyze_types). An implementation strategy would then be first applying a more generic "find usages" transform that records all usages of a symbol and links them together, and then have a seperate type inference transform afterwards (the find usages transform has a lot more uses).

Note that one may want to turn off any type inference if locals() is used anywhere within the scope:

::

    def foo():
        bar = 34
        s = "rab"
        locals()[s[::-1]] = "turning bar to a string"

StefanBehnel: How would you know that "locals()" is used?
Dag Sverre: Search the parse tree for the symbol within the function. If locals() is not called at all wi

::

    import __builtins__
    
    def locals():
        pass
    
    def foo():
        bar = 34
        s = "rab"
        __builtins__.locals()[s[::-1]] = "turning bar to a string"

Stefan: (does "locals()" even work at all in Cython??)

Dag Sverre: I don't know, probably not, but one shouldn't spec things basing on an assumption that it will never be supported? (But you are right - one would probably think of solving this anyway when locals() are implemented).

Robertwb: This is a moot point, ``locals()`` is read-only. See http://www.diveintopython.org/html_processing/locals_and_globals.html
