It would be nice to be able to express Cython semantics (i.e. everything the cdef keyword is used for) in such a way that the resulting code is valid Python. The most obvious way of doing this is with decorators (I would like to avoid hiding stuff in comments and/or strings). [:enhancements/typeinference: Type inference] should make this easier.

StefanBehnel: Part of this can be achieved with [http://www.python.org/dev/peps/pep-3107/ PEP 3107]. The exceptions I see are: "cdef class" and "cdef type variable". Class decorators would work (and could even express better semantics than the current "C, but Python visible"). Variable decorators do not exist anyway.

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
 * Lower learning curve for Python users who wants to type a few parts of their code for speed but doesn't want to know anything about the C part? Also simply higher consistency in general for anybody using Cython primarily as a language in it's own right rather than for wrapping. (DagSverreSeljebotn, 2008-03-07)

Cons
^^^^

 * Violate the "one way" of doing things mantra of Python
 * May be harder to express some things
 * What we have works well

Another idea:

What if there were a @cython decorator such that one places it in a pure Python file which takes the function, compiles it, and returns the resulting compiled function.
