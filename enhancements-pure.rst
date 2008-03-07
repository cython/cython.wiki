It would be nice to be able to express Cython semantics (i.e. everything the cdef keyword is used for) in such a way that the resulting code is valid Python. The most obvious way of doing this is with decorators (I would like to avoid hiding stuff in comments and/or strings).

There are three increasingly attractive levels of doing this.
 1. It is syntactically valid but won't run.
 2. It runs, but ignores all type declarations.
 3. It runs, using ctypes to do exactly what it would when compiled.

Perhaps one would want to alternate between 2 and 3.

Pros
^^^^

 * Lots of Python development tools (profiling, lint, etc)
 * Faster debug cycle (no c compile step)
 * Possibly easier code conversion

Cons
^^^^

 * Violate the "one way" of doing things mantra of Python
 * May be harder to express some things
 * What we have works well

Another idea:

What if there were a @cython decorator such that one places it in a pure Python file which takes the function, compiles it, and returns the resulting compiled function.
