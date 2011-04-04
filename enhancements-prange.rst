
prange
^^^^^^

Introduction
^^^^^^^^^^^^

This spec is the result of a number of discussions at Cython workshop 1.
Quite a few different ways of expressing parallelism was looked
at, at finally we decided to split the problem in two:

 * A simple and friendly solution that covers, perhaps, 80% of the
   cases, based on simply replacing ``range`` with ``prange``.

 * Less friendly solutions for the remaining cases.
   These cases may well not even require language support in Cython,
   or only in indirect ways (e.g., ``cdef`` closures).

This document focuses exclusively on the former solution and does
**not** intend to cover all use-cases for parallel programming,
only the most common ones.

Threading technology
^^^^^^^^^^^^^^^^^^^^

The first implementation will use (a small subset of!) OpenMP, simply
in order to get somewhere quickly.  But we do keep the door open for
changing that (since OpenMP is only a frontend to the OS threads), or
using other backends.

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

 * ``prange`` can only be used in a for-loop while not holding the
   GIL, and takes the same arguments as ``range`` + some keyword
   args (more below)
 * The body will execute in parallel
 * *Thread-shared*: Variables that are only read and not written are
   shared across threads
 * *Thread-private*: Variables that are assigned to are thread-private.
   In each thread they are initialized to the values they have before
   a thread enters the loop the first time (OpenMP ``firstprivate``),
   and after the loop they have the value of the thread that executed
   the last iteration (above, ``i == x.shape[0] - 1``, IOW, OpenMP
   ``lastprivate``).
 * *Reduction*: Variables that *only* used on the LHS of an inplace
   operator, such as ``s`` above, are marked as targets for reduction.
   If the variable (LHS of assignment or in an expression) it does
   instead turn into a thread-private variable.
    * DS: Is this too subtle? We could for instance disable inplace
      operators on thread-private variables, so that inplace is only
      used for reduction.
 * The ``else`` block is executed by the thread that executes the
   iteration through the loop corresponding to the final value
   ``i`` would take.

In the first implementation one would perhaps not support ``break``,
``continue`` and ``raise``. (``yield is likely never supported?``).
But when they get implemented:

 * Flags may have to be used instead of using goto statements for
   ``continue`` and ``break``.
 * ``raise`` can be used inside ``with gil`` blocks. When an
   exception is raised by any thread, the semantics is to terminate
   any other thread running the same loop at a random point.
 * After entering ``with gil``, one does an OpenMP flush and check a
   thread termination flag (one can do one before as well to improve
   performance in some cases, but the one within must still be
   present).  This ensures only one thread gets to raise an exception.
 * For more responsive threads (make sure they don't go on computing
   for 10 minutes before exception finally propagates), one may want
   to also have guards in other places. The cost of doing a flush and
   whether a flush is strictly needed is an open question.

It is likely OK to sacrifice a little bit of performance (on the order
of 10-20%) in order to have threads be responsive and terminate quickly
on an exception.  If one needs top performance one can always
avoid raise/continue/break and use flags manually.

Further utilities
^^^^^^^^^^^^^^^^^

We introduce ``cython.parallel.threadid()`` and
``cython.parallel.numthreads()``, which can be called *from within
the for-loop only*. ``prange`` takes a subset of the OpenMP flags,
such as static vs. dynamic scheduling, chunksize, and the preferred
number of threads (with more backends, a backend honors the flags it
knows and ignores the rest).

Dynamic number of threads
^^^^^^^^^^^^^^^^^^^^^^^^^

A problem is that one does not know before the loop is executing
how many threads will be executing. [TODO check this!]

In OpenMP this is solved by having a parallel block being seperate
from the loop block. We do not want to adopt this.

Instead, we support a multithreading context:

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

Comments
^^^^^^^^

Dag: Are we sure we really need this? Perhaps it would be
possible to manually call ``numthreads`` right before the
function?

http://openmp.org/wp/openmp-specifications/openmp-specifications/

Section 2.4.1

Open issues
^^^^^^^^^^^

 * Above, ``threadbuf`` is computed multiple times. It would be nice
   with a per-thread initialization/finalization sections. Perhaps
   such things can be pulled out automatically, or perhaps we can add
   support for this through a cdef closure in time.
