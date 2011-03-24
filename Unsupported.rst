See also the relevant section of [[enhancements]].

Unsupported Python Features
^^^^^^^^^^^^^^^^^^^^^^^^^^^

One of our goals is to make Cython as compatible as possible with standard Python. This page lists the things that work in Python but not in Cython.

See also the relevant tickets in the bug tracker:

[[Cython 1.0 tickets|http://trac.cython.org/cython_trac/query?status=assigned&status=new&status=reopened&order=priority&col=id&col=summary&col=milestone&col=status&col=type&col=priority&col=component&milestone=1.0|Cython 1.0 tickets]]

[[Issues with Python semantics|http://trac.cython.org/cython_trac/query?status=assigned&status=new&status=reopened&component=Python+Semantics&order=priority&col=id&col=summary&col=component&col=status&col=type&col=priority&col=milestone|Issues with Python semantics]]

[[Issues with Python 3 semantics|http://trac.cython.org/cython_trac/query?status=assigned&status=new&status=reopened&component=Python3+Semantics&order=priority&col=id&col=summary&col=component&col=status&col=type&col=priority&col=milestone|Issues with Python 3 semantics]]

Generators
^^^^^^^^^^

Using the ``yield`` keyword. (work in progress, scheduled for Cython 0.15)

http://trac.cython.org/cython_trac/ticket/83

Probably won't fix
^^^^^^^^^^^^^^^^^^

This is a list of things that fall more into the implementation details rather than semantics, and we may decide not to fix (or require a --pedantic flag to get).

 * Stack frames: Currently we generate fake tracebacks as part of exception propagation, but don't fill in locals and can't fill in co_code. To be fully compatible, we would have to generate these stack frame objects at function call time (with a potential performance penalty).

 * Identity vs. equality for inferred literals.

   {{{
a = 1.0        # a inferred to be double
b = c = None   # a inferred to be type object
if some_runtime_expression:
    b = a
    c = a
print b is c   # c double -> py float happened twice
   }}}
