
Dag Sverre's status
^^^^^^^^^^^^^^^^^^^

Worklog, my blockers, todos, what I'm working on...

The full plan is [:DagSverreSeljebotn/soc/details: here], but I plan to keep a shorter, more updated plan below.

Mercurial Repository
^^^^^^^^^^^^^^^^^^^^

http://hg.cython.org/cython-dagss/

Plans for next week(s)
^^^^^^^^^^^^^^^^^^^^^^

 * (Read for and take my exams! If I actually do any work on Cython (which I will) it's pure procrastination...)
 * Start looking at how to implement "final"
 * Try to make and get accepted refactorings in Main.py to have the process driven by a top-level pipeline list/specification (can wait with this until dev1...)

Done:
^^^^^

 * TreeFragment -- use Cython parser module with strings, and use resulting trees in transforms and unit tests
 * Started CodeWriter to serialize trees back to Cython code (will work on it on as-needed basis)
 * Transform unit test framework

Ideas here and there
^^^^^^^^^^^^^^^^^^^^

 * [:enhancements/scope/transformimpl: Scope solved by transforms]
 * Calling known generators in the context of a "for-in" construct could be reversed; turning the body of the for-loop into a callback closure that is passed to a (different instantiation of) the generator; then the callback is called for every yield, and finally the end variable state is updated with the result of the last yield. (I can describe this in further details). This could be used to create *very* efficient ``ndenumerate`` using only standard Cython features and a pxd file.
 * Assigning to "arr.ndim" should not be allowed; assigning to "arr.shape" must always go through the Python assignment rather than any C struct fields, and so on. A way to do this might be to add a keyword readonly and declare the C fields as such. Any assignments (to the attribute itself or to any sub-items in the case of pointerarrays) would then be delegated to the Python layer, which can in turn raise a run-time exception if wanted.

Future
^^^^^^

 * My last exam is June 12th but I think I'll have some time for coding in-between.
 * June 12th to 23rd I'll be attending SAGE dev1 in Seattle.
 * Last week of June I'll be more or less unavailable.
 * Then I can mostly work until end of GSoC in August (with some days off in-between)

Blockers for my GSoC project
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * Seperate type analysis and type coercion phases. Hopefully this will be done by end of dev1.

Blockers I can do something about myself
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * Should start discussion of [:enhancements/runtimectypes: this] when things settle down.
 * Should n-ail down semantics of "inlineable code in pxd" (probably easier in person on dev1)

Plan
^^^^

Tentative plan of the contents of my GSoC project:
 1. Add "final" keyword to disable polymorphism
 1. Inline "final inline" methods directly in Cython and allow them in pxd files
 1. Assumptions!
 1. Also look into runtime types vs non-runtime types and whether we can have a duality between them with respect to assumptions...
 1. Support compile-time operator overloading, especially of ``__getitem__`` (probably through ``__getsingleitem1__``, ``__getsingleitem2__``).
 1. Start on a simple optimizer which can for now contain a single optimization: Drop unecesarry coercions from ``<int><object><int>x`` (especially useful when the result comes from a final, inlined method).
 1. (If there seems to be time for it, look into generic method overloading on function arguments and get rid of the number in the above methods)
 1. In order to lift lookups into the strides array out of loops, look into ways of optimizing it (in particular, one will have somehow declare/detect the strides array "nonoverlapping" with any other memory -- either a keyword, or build the fact that they don't change into the assumptions machinery somehow (a "can-be-cached"-result as a function of the assumptions made, i.e. if ndim and dtype is assumed then strides can be cached at object assignment time:

::

    #!python
    cdef class ndarray ... :
        # Allow ndarray[ndim=2, dtype=float64]; also
        # specify that "strides" is constant if operating
        # under the assumptions of ndim and dtype
        __cythoncanassume__ = [
            manual_attribute_assumption("ndim"),
            manual_attribute_assumption("dtype"),
            can_cache("strides", if_assumed=("ndim", "dtype"))
        ]

In addition, I'll likely bug people about using more transforms and relax the 1:1 dependency in structure between our parse tree representation of Cython source and the C output. Particularily work on seperating phases somewhat.

Further steps after this project may be looking at efficient generators and ``ndenumerate``.
