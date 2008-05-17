
Dag Sverre's status
^^^^^^^^^^^^^^^^^^^

Worklog, my blockers, todos, what I'm working on...

The full plan is [:DagSverreSeljebotn/soc/details: here], but I plan to keep a shorter, more updated plan below.

Pingqueue
^^^^^^^^^

Documents I have written and intend to ping people about when the time is ripe:
 * [:enhancements/scope/transformimpl: Scope solved by transforms]
 * [:enhancements/compiledducktyping: Compile-time duck typing]

Plans for next week(s)
^^^^^^^^^^^^^^^^^^^^^^

 * Continue work on transform utilities and niceties -- get test framework polished and accepted.
 * Small refactorings in Main.py to have it pipeline-driven (with one or none phases though)
 * Perhaps a "class-construction-time-snippet-parser" which could allow you to do this for super-easy transform writing:

::

    #!python
    class A(VisitorTransform):
        snippet = """
    if $x: print "Hello"
    elif $y: print "Other"
    """
    
        def process_Foo(node):
            return self.snippet.substitute(x=node.lhs, y=node.rhs)

Log
^^^

 * 2008-05-14: Today I did 80% working transform test framework. Also an 80% ``for ... in enumerate``-optimization, but that was mostly to test the test framework...

Future
^^^^^^

 * My last exam is June 12th but I think I'll have some time for coding in-between.
 * Robert's general exam is May 20th
 * June 12th to 23rd I'll be attending SAGE dev1 in Seattle.
 * Last week of June I'll be more or less unavailable.
 * Then I can mostly work until end of GSoC in August (with some days off in-between)

Blockers for my GSoC project
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * Seperate type analysis and type coercion phases. Hopefully this will be done by end of dev1. Not doing this first would be like cutting my available time in half...
 * Finish discussion: Type argument features.
 * Finish discussion: Type of visitors to use.

Blockers I can do something about myself
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * Should start discussion of [:enhancements/runtimectypes: this] when things settle down.
 * Should n-ail down semantics of "inlineable code in pxd" (probably easier in person on dev1)

Things which are not blocked and which I can start on
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * Hmm...

Plan
^^^^

This section is TODO too.
 * Seperating phases: Code whatever I can be efficient about and bug people about the things I cannot be efficient about (though likely not a part of my GSoC as such)
 * Inlineable code in pxd files
 * Make sure type arguments in some form are working
 * Make sure compile-time operator overloading
 * Work towards the necesarry minimum of inlining and unrolling to make ``ndarray.__getitem__`` efficient.
