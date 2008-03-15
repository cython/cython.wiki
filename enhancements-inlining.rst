
Compile time evaluation and inlining
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * Author: DagSverreSeljebotn
 * Status: Suggestion/brainstorming

This is a proposal for creating a code tree transform that will take a normal code-tree and perform compile-time inlining, unrolling, calculations etc.

Why?
^^^^

 * It leaves the way open for a hassle-free operator overloading syntax - use the same operator overloading conventions that Python use even for wrapped C library types without worrying about performance.
 * A convenient tool for doing compile-time calculations and having parametrized code written at compile-time. The creative use C++'s template syntax has gotten over the years should demonstrate that the inlining the GCC compiler does is not sufficient for advanced use cases (see http://ubiety.uwaterloo.ca/~tveldhui/papers/Expression-Templates/exprtmpl.html, Blitz++ etc., basically using the C++ template system to inline vector multiplications etc. that's written dynamically according to vector sizes).
 * Some places where Python objects are used temporarily, the inlining might eliminate the conversion back and forth (but must be careful to preserve all semantics, so this will probably not be in the first version).
 * Possibly (see bottom) it can make it possible to write code for always doing bounds-checking on array access, but have that bounds-checking automatically removed if it is not needed (like is often the case within loops).

How?
^^^^

I'll introduce an example:

::

    t = False
    cdef int s = 0
    if t:
      a = [3, -2, 7]
    else:
      a = [1, 3, 2]
    for i in range(1, len(a)+1):
      s += a[i-1] ** 2
    a = "something else"

The chances of the C translation of the above to be effectively inlined by GCC is effectively none at all: There will be loads of Python objects created, dictionary accesses and so on. Still the code can in principle be inlined to:

::

    cdef int s = 14
    a = "something else"

(This seems useless -- the really useful cases are when you have code that cannot be inlined at code-writing-time but can be inlined at code-compilation-time - because it gets different type arguments, or is simply in a "compile-time library" like mentioned above.)

This might seem like magic, but in reality I don't believe it is all that difficult. One important principle first: Everything that happens happen on a best-effort basis. I.e., if a case turns out to be difficult, simply leave it non-inlined!

This basically requires a "Python interpreter" transform that can be run on any fragments of our parse tree, and evaluates any compile-time-evaluateable expressions using the full Python machinery while leaving run-time-only expressions alone. This simplistic interpreter will:

 * Keep a current scope of variables in a dictionary. Each variable can either be in a RUNTIME state, meaning that their value cannot be resolved at compile-time, or a COMPILETIME state meaning that their value can be known and is resolved.
 * Recursively process nodes, always returning clones of the nodes instead of just passing them through, even if they don't change (this is so that the old syntax tree isn't destroyed when iterating through loops for instance, then it is needed many times).
 * Handle each type of node in obvious and not-so-obvious ways. For instance for-loops one must first determine if they should be unrolled (see bottom), and if so they would repeatedly call the interpreter on the contents while setting the iterator variables to COMPILETIME but with different values.
 * Functions are a bit tricky:
   * For functions compiled in the same phase the compiler might simply proceed into them under certain conditions (or drop the conditions but make sure to memoize the results, also keying on the RUNTIME/COMPILETIME flags).
   * For calls into Python libraries, a whitelist (of the full module name of the function) is checked. Functions on the whitelist are the common ones without side-effects (len, range, etc.); these can be called directly from the compiler itself to get the compile-time results. Functions that are not on the whitelist are deferred to runtime.
 * Statement lists must be processed in two passes: First process subnodes, then a seperate pass afterwards checks for redundant/combinable assignments/augmented arithmetic operations (taking care to not replace augmented aritmethic operations on Python objects as ``__iadd__`` and friends might be overloaded in nontrivial ways, however on C types it is safe to replace many += with a = and many +).

In the example above, one would:
 * The whole block is a statement list, enter first pass
   * The assignment to t is cloned and t put into the symbols list with COMPILETIME status and its value recorded.
   * The cdef instruction does about the same
   * if t: Recursively enter the condition expression...it returns (COMPILETIME, False), so the if statement recurses into the else: part and returns it (replacing itself with the else-block). If RUNTIME was returned it would simply recurse but return itself.
   * And so the story goes... at the for-loop things get interesting:
      * range is resolved to __builtin__.range, which is whitelisted, so the interpreter calls range itself with the parameters (since they are COMPILETIME), then once for each variable sets i to COMPILETIME and the index in the scope ... etcetera
   * I'm sure you can imagine the rest.
 * Finally, one is left with one big statement list with lots of += to s. Since s is of a native int type we know that these can be replaced with s = ... + ... instead, so that is done; the interpreter is then invoked on the chain in order to sum it up, and we are effectively done.

How much time?
^^^^^^^^^^^^^^

A week of hard work? All the cases that should be handled are already nicely declared as node types in our tree, it's just about writing a small piece of interpretive action for each of them (in a Transform descendant of course, not in the nodes themselves). A day or so for the basic structure that will simply pass things through

More if it is found that the code tree of Cython relies heavily on "cross-references", which the cloning approach would break. But this will tend to break many transforms anyway and must be dealt with.

Challenges
^^^^^^^^^^

The real challenge I think will be tuning the inliner; which cases to take? A few are obvious, like when the result you end up with is smaller in instruction. Unrolling loops will often tend to generate larger code though, so one might have tunable limits to the maximum loop unroll length, both in iterations and number of instructions.

Also tuning the inliner with respect to compilation time might be a problem - if you create a program to compute PI to great precision and start dumping it then everything might be hard-coded without any user input, so everything is determinable compile-time, and so everything runs in a slow compiler (possibly for ever) which was not the intent.

A more serious problem is that this kind of thing easily leads into the halting problem. Some ways out of the halting problem (ie, inlining program calculating infinite precision of PI problem):
 * Either only jump into functions declared "inline", if they are infinitely recursive then let the user shoot him/herself in the foot.
 * Or, skip inlining once a memoized function is called with more than 10 different parameters or something like that.

Also loops must be restricted (while: loops should probably just be left for runtime and never unrolled)

Additional possible features
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This would also probably be a good place to introduce "range-knowledge" of variables. This can be used to automatically remove array index checking within for-loops. (Perhaps it is easier to not insert them in the first place, I'm not sure...)

A way to do this is to, when a variable is in RUNTIME state in the inlining interpreter, also keep the set of possible values. Only tracking min and max should cover most cases. Example:

::

    for i from 0 <= i < n:
      if i < 0 or i >= n:
        raise IndexError(...)
      ...

So here, the ">="-node in the tree can compare an expression stored for max of the i variable. Hmm, knowing that "<n" is not ">= n" will in principle require knowing stuff like "a + b == b + a"...ie comparing expression trees. One would prefer not to have to invoke SAGE for this kind of thing :-) but like always, doing the trivial cases is probably all that is needed.

If this functionality can be added, then any [] operator within a loop can simply spit out bounds-checking, and then they will be removed by the inliner afterwards only if they are not needed.

(Good example for this would be code for doing discrete convolution; lots of simple calculations done one the indices but they are all known to be inside the bounds, at least if one uses the method of restraining the indexing vars with min and max beforehand...I'll post it later...).

There might be an NP-complete (satisfiability...) problem buried in this, but I don't know enough about this stuff to know about it immedeately. (Proof that it is solvable: Interpret the code for every value of i).
