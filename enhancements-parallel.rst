This page describes potential support for parallel execution of code blocks in Cython and unPython.

The idea is introduce parallel looping constructs similar to OpenMP but modified to suit a Python.

Usage scenario
^^^^^^^^^^^^^^

Parallel loops are important in most contexts but they are particularly important for numerical applications. Look at the following code

::

    for i in xrange(m):#loop body goes here

If the programmer wishes to parallelize the above loop, there are currently no mechanisms to do so short of writing C code by hand.

Design Constraints
^^^^^^^^^^^^^^^^^^

The design constraints are

 1. It should have a well defined serial semantics and implementation on CPython interpreter.
 1. Another design constraint is that the construct should be extensible to include future enhancements like threadlocal variables or reduction variables.
 1. Ideally we would like to take any iterator and loop in parallel over it.  A producer thread will iterate over an iterator and keep producing values. (This producer-consumer scenario was proposed by Stefan Behnel).  Multiple worker threads will consume them. Its also possible to have a more restricted proposal where we only have parallel C style for loops.
 1. Nested parallelism should be easy.
The following are proposals so far :

Proposal 1 :
^^^^^^^^^^^^

Due to Rahul Garg

::

    #!python
    "pragma parallel for"
    for i in xrange(m):#loop body goes here

The upside is that its easy to understand and use particularly for people familiar with OpenMP. Its also easy to extend. It also does not affect semantics when running on interpreter. The downside is that representing annotations as strings does not look very Pythonic and follows its own mini-grammar.

Proposal 2:
^^^^^^^^^^^

Due to Stefan vanderWalt on numpy-discussion.

::

    #!python
    #pragma: parallel for
    for i in xrange(m):#loop body follows

Easy to understand, use, extend. Not pythonic. Annotations should not be comments.

Proposal 3:
^^^^^^^^^^^

Adapted from Ipython1 and "with nogil" from Cython.

::

    #!python
    with parallel():
       for i in xrange(m):#loop body follows

Can also use nogil() ?

Easy to understand. Can be extended by introducing keyword arguments to parallel(). Downside is that it requires an implementation of parallel() which will return an object with empty __enter__, __exit__ methods. It also adds one level of nesting. If you want to parallelize n loop nests, you end up 2n the indentation.

Proposal 4:
^^^^^^^^^^^

Due to Rahul Garg

::

    #!python
    for i in prange(i):#loop body goes here.

Easy to use,understand. Extensible through keyword arguments. Implementation required. Will work only with xrange() style of loops and no consideration given to other iterators.

Proposal 5:
^^^^^^^^^^^

Due to Stefan Brehnel.

::

    #!python
    with thread_each(iterator,threadlocal=...):#loop body

Very elegant. But I do not see how to do serial implementation that runs as a loop on interpreter?

Proposal 6:
^^^^^^^^^^^

Due to Rahul Garg What about adapting proposal 5 to :

::

    #!python
    for i in thread_each(iterator,threadlocal=...):#loop body goes here

Proposal 7:
^^^^^^^^^^^

Look at pyprocessing. Does not seem applicable to the use case of numpy array iteration.
