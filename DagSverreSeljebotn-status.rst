
Dag Sverre's status
^^^^^^^^^^^^^^^^^^^

Worklog, my blockers, todos, what I'm working on...

The full plan is [:DagSverreSeljebotn/soc/details: here], but I plan to keep a shorter, more updated plan below.

Mercurial Repository
^^^^^^^^^^^^^^^^^^^^

http://hg.cython.org/cython-dagss/

Plans for next week(s)
^^^^^^^^^^^^^^^^^^^^^^

 * Rework visitor/transform base classes etc.
 * Work on getting my code accepted
 * Try to make and get accepted refactorings in Main.py to have the process driven by a top-level pipeline list/specification
 * (Read for my exams!)

Done:
^^^^^

 * TreeFragment -- use Cython parser module with strings, and use resulting trees in transforms and unit tests
 * Started CodeWriter to serialize trees back to Cython code (will work on it on as-needed basis)
 * Transform unit test framework

Ideas here and there
^^^^^^^^^^^^^^^^^^^^

 * [:enhancements/scope/transformimpl: Scope solved by transforms]
 * Calling known generators in the context of a "for-in" construct could be reversed; turning the body of the for-loop into a callback closure that is passed to a (different instantiation of) the generator; then the callback is called for every yield, and finally the end variable state is updated with the result of the last yield. (I can describe this in further details). This could be used to create *very* efficient ``ndenumerate`` using only standard Cython features and a pxd file.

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
 * Seperating phases somewhat: Code whatever I can be efficient about and bug people about the things I cannot be efficient about (though likely not a part of my GSoC as such)
 * Inlineable code in pxd files ("final" keyword?)
 * Support custom non-tuple-packed overloading of ``__getitem__`` (or ``__getsingleitem__``); perhaps some more generic compile-time operator overloading
 * Assumptions

Once that is done, I suggest looking at efficient generators and ``ndenumerate``.
