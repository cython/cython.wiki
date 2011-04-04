
prange
^^^^^^

Introduction
^^^^^^^^^^^^

This spec is the result of a number of discussions at Cython workshop 1.
Quite a few different ways of expressing parallelism was looked
at, and finally we decided to split the problem in two:

 * A simple and friendly solution that covers, perhaps, 80% of the cases, based on simply replacing ``range`` with ``prange``.

 * Less friendly solutions for the remaining cases. These cases may well not even require language support in Cython, or only in indirect ways (e.g., ``cdef`` closures if normal closures are too expensive).

This document focuses exclusively on the former solution and does **not** intend to cover all use-cases for parallel programming, only the most common ones.

Threading technology
^^^^^^^^^^^^^^^^^^^^

The first implementation will use (a small subset of!) OpenMP, simply
in order to get somewhere quickly.  But we do keep the door open for
changing that.

The prange construct
^^^^^^^^^^^^^^^^^^^^

For the remainder of the document, assume

::

    from cython.parallel cimport *

Example:

::

    def f(np.ndarray[double] x, double alpha):
        cdef double s = 0
        cdef double tmp
        with nogil:
            for i in prange(x.shape[0]):
                tmp = alpha * i
                s += x[i] * tmp
            else:
                s += tmp * 10
        return s

Here, the body of the ``prange`` can be executed in parallel. ``prange`` can only be used in a for-loop while not holding the GIL, and takes the same arguments as ``range`` + some keyword args (more below).

The ``else`` block is executed by the thread that executes the "last" iteration, that is, the one corresponding to the final value ``i`` would take in the sequential case.

Variable handling
^^^^^^^^^^^^^^^^^

Rather than explicit declaration of shared/private variables we rely on conventions:

 * *Thread-shared*: Variables that are only read and not written in the loop body are shared across threads. Variables that are only used in the ``else`` block are considered shared as well.

 * *Thread-private*: Variables that are assigned to in the loop body are thread-private. Obviously, the iteration counter is thread-private as well.

 * *Reduction*: Variables that *only* used on the LHS of an inplace operator, such as ``s`` above, are marked as targets for reduction. If the variable is also used in other ways (LHS of assignment or in an expression) it does instead turn into a thread-private variable. **Note:** This means that if one, e.g., inserts ``printf(... s)`` above, ``s`` is turned into a thread-local variable. OTOH, there is simply no way to correctly emulate the effect ``printf(... s)`` would have in a sequential loop, so such code must be discouraged anyway.

How should the values of thread-private variables at the start of and at the end of the loop be handled?

Two options for initial values:

 * Make them "firstprivate", that is, their value before the loop is copied to each thread, but is overwritten after the first loop iteration.

 * Undefined at the beginning of each thread. This seems to be more friendly, in the sense of failing hard. To really make the point, perhaps we want to assign them to ``0xFFFFFFFF`` in the integer case and ``NaN`` in the float case before the loop.

Note that in the latter case the "Per-thread setup" section below can be used instead to get firstprivate variables in a more explicit way.

Two options for post-loop values:

 * It seems OK to make all variables "lastprivate" (in OpenMP jargon), that is, after the loop they take the values of the iteration corresponding to the last one in the sequential case. This offer most compatability with a sequential ``range``.

 * However, if we make the values undefined also here it would help guard against mistakes (by yielding ``NaN``s etc.) where a variable intended for reduction is accidentally made into a thread-private variable. In that case, one must explicitly copy variables to a non-thread-private variable in the ``else`` block.

Per-thread setup and teardown
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Perhaps some per-thread initialization is needed; such as scratch space pointers, or the problem is not trivially parallelizable but almost so. Here's a suggestion:

::

    cdef double alpha
    ...
    for i in prange(n):
        if firstiteration():
            buf = <char*>malloc(100) # scratch space
            alpha = compute_explicit_alpha(i) # some slower explicit formula
        else:
            alpha = 1 + alpha*alpha # faster
        ...something more expensive...
        if lastiteration():
            free(buf)

This could be used to support "firstprivate" semantics as well.

Thread ID and thread-local array storage
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

We introduce ``cython.parallel.threadid()``, which can, e.g., be used to get the right segment of a globally allocated scratch space allocated before the loop starts, rather than each thread doing a seperate allocation.

A question is how to figure out the needed size for the global scratch space, which requires that the number of threads are known. This depends on the scheduler and is often not known up-front.

Option A: Implement numthreads()
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

We could implement a ``cython.parallel.numthreads()`` that have the meaning "the number of threads that would have been instatiated if I used a ``prange`` right now". (*Note* that this is different from OpenMP, where it returns the number of threads currently running.). One must make sure to call this right before the ``prange``, because if one calls into external C code that calls ``omp_set_num_threads`` then the number changes.

::

    cdef char *buf, *threadbuf
    buf = <char*>malloc(100 * numthreads())
    # If you call external C code here that calls set_omp_num_threads then you're hosed
    for i in prange(n):
        threadbuf = buf + 100 * threadid()
        ...

Implementation: In OpenMP, one could enter a parallel section, grab the number of threads, and exit again right away. According to http://www.openmp.org/mp-documents/spec30.pdf , section 2.4.1, the number of threads is given by spec and does not depend on the body of the parallel section, so this should work (the one undefined case seems to be an error condition, or we could attempt to make it so).

 * Pros: Simple!
 * Cons: The constant overhead of an extra parallel section. Although, given these semantics, we could fuse code right before ``prange`` with the same parallel block (and a master block).

Option B: Context object
^^^^^^^^^^^^^^^^^^^^^^^^

A multithreading context:

::

    cdef class Context:
        cdef char* buf
        cdef initialize(int nthreads):
            self.buf = <char*>malloc(100 * nthreads)
        cdef finalize():
            free(self.buf)
    def f():
        cdef Context c = Context()
        cdef char *threadbuf
        with nogil:
            for i in prange(5, context=c):
                threadbuf = c.buf + 100 * threadid()
                get_data(i, threadbuf)
                ...

Then prange will call initialize with the number of threads
acquired.

with gil
^^^^^^^^

``with gil`` should be supported eventually, although it can be skipped in a first release. It can be implemented through using the master block in OpenMP. Of course, getting the GIL serializes the execution, so the likely usecase is for raising exceptions.

Break/continue/raise
^^^^^^^^^^^^^^^^^^^^

In the first implementation one would perhaps not support ``break``,
``continue`` and ``raise``. (``yield is likely never supported?``).
But when they get implemented:

 * Flags may have to be used instead of using goto statements for ``continue`` and ``break``.
 * ``raise`` can be used inside ``with gil`` blocks. When an  exception is raised by any thread, the semantics is to terminate any other thread running the same loop at a random point.
 * After entering ``with gil``, one does an OpenMP flush and check a thread termination flag (one can do one before as well to improve performance in some cases, but the one within must still be present). This ensures only one thread gets to raise an exception.
 * For more responsive threads (make sure they don't go on computing for 10 minutes before exception finally propagates), one may want to also have guards in other places. The cost of doing a flush and whether a flush is strictly needed is an open question.

It is likely OK to sacrifice a little bit of performance (on the order of 10-20%) in order to have threads be responsive and terminate quickly on an exception.  If one needs top performance one can always avoid raise/continue/break and use flags manually.

Scheduling hints
^^^^^^^^^^^^^^^^

``prange`` takes a number of keyword arguments. For now these would simply be a subset of the OpenMP scheduler flags. We may have a mix of arguments that are hints (backends that don't support them ignore them) and required (backends that don't support them can't be used).

Open issues
^^^^^^^^^^^

 * Nested parallel loops? Can perhaps drop this (that is, only support it if calling another function using a parallel loop). Biggest question is whether this would make ``numthreads()`` very unintuitive, as it would return the number of threads at the next level. One could introduce ``curnumthreads()`` as well, and have ``numthreads`` -> something shorter than ``num_threads_that_would_spawn``.
