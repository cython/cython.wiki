
Generic tree visitors
^^^^^^^^^^^^^^^^^^^^^

Abstract
^^^^^^^^

In the future, we might have both an Abstract Syntax Tree (AST) and a bit later in the compilation phase, a tree that contains the (remains of the) current Cython compiler which I'll call the Pyrex tree (since it is mostly a legacy from the Pyrex implementation).

Common for both such trees (and perhaps other components in the program) is that it is often considered a good idea to seperate the data/structure representation from the algorithms operating on them. The leading paragraphs of http://en.wikipedia.org/wiki/Visitor_pattern contains some good philosophy on this.

This is then about what conveniences we should supply to make it easy to operate on trees (and possibly graphs) with algorithms that are external to data structure.

One might filter it (input and output have same basic format but some changes are made), make in-place modifications (same but doesn't make copies), do a conversion (input and output has different formats), build auxiliary data and so on, that's not important.

 * One has some tree or graph in one form or another that one wants to operate on.
 * In a lot of cases, it is natural to talk about input and output because they have different formats (like, Pyrex tree -> C source code, or AST -> control flow graph). In other cases, one might, but often it is cleaner and more easily testable to work with input and output.

Visitor pattern
^^^^^^^^^^^^^^^

This is a standard way of doing this in OOP.

::

    #!python
    
    class NameNode(Node):
       ...
       def visit(self, visitor, *args, **kwargs): return visitor.accept_NameNode(self, *args, **kwargs)

Accepting on superclasses
^^^^^^^^^^^^^^^^^^^^^^^^^

One can have an ``AbstractVisitor`` like this:

::

    class B(A): ...
    
    class AbstractVisitor:
        def accept_B(self, *args, **kwargs):
            # if not overriden, call accept_B
            self.accept_A(*args, **kwargs)

It is also possible to do stuff like this automatically by type introspection and getattr overloading but that is perhaps too convoluted...

Queries
^^^^^^^

More later...
