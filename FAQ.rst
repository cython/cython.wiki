
Cython FAQ
^^^^^^^^^^

QUESTION: Is it possible to make a cdef'd class that derives from a builtin Python type such as list?

ANSWER: [:/cdef_derive: Yes it is]

QUESTION: Can I place the output (some bindings for another library in my case) under the BSD licence, or does it have to be the python-licence as well?

ANSWER:
The Python License is different from the GPL used for GCC, for example. GCC requires a special exception clause for its output as it is *linked* against the library part of GCC, i.e. against GPL software, which triggers the GPL restrictions.

Pyrex doesn't do anything similar, and linking against Python is not restricted by the Python License, so the output belongs to the User, no other rights or restrictions involved.

Also, all of the copyright holders of Pyrex/Cython stated in mailing list that people are allowed to use the output of Pyrex/Cython however they would like.

-------------------------------------------------------------------------

QUESTION:
       *My understanding is/was that SageX is a fork of Pyrex.  I also see mention
       of something called lxml-Pyrex which is different in some ways as well,
       though how, I couldn't tell from the couple posts I saw that referenced it.
       All these forks make it confusing.  Do I install Pyrex?  SageX?  lxml-Pyrex?
       What do I gain/give up with each one?  I'm investigating this for adoption
       at work.  I can hardly recommend one over the others at this point.*

         * lxml's Pyrex version has mainly two advantages over the standard Pyrex distribution: it supports Python 2.5 on 64-bit machines and a module API at the C level, i.e. external Pyrex modules can call into other modules through fast C function calls.

         * Cython has support for Python 2.5 already and there is an intention to merge the C-API code into cython, so that the lxml fork of Pyrex can go away.

         * Currently, cython is an advanced version of Pyrex that has several additions already integrated that never made it into mainline Pyrex, including:
           1. Conditional expressions (a if blah else b)
           2. List comprehensions
           3. Optimized looping (for blah in blah: is much faster in Cython)
           4. Better support for module imports: import a.b.cython_module
           5. 64-bit Python 2.5 support (thanks to Stefan Behnel)
      Some of these may be GCC specific, however, so work needs to be done to make it a) more portable and b) more compatible again, so that people can use it as a drop-in replacement for their existing Pyrex code.

      So I think the current status is: if you need (or want to benefit from) any of the features in cython, use it. Otherwise, stay with Pyrex for now, to make it easier for your users to build your software. Pyrex is available on many platforms and is easily installed with easy_install.

      If you want to provide a public C-API for your Pyrex modules, you currently need the lxml fork of Pyrex, but things will get going quickly here, so that cython will soon support it, too.

  **Update** lxml and SageX have been merged into Cython, and all gcc-specific code has been removed.

-------------------------------------------------------------------------

QUESTION: *Why does ** on int literals not work (as it seems to do in Pyrex)?*

The fact that a binary operation on two integer types returned a float was counter-intuitive (both compared to every other kind of binary op in C, and the "expected" behavior from python). We discovered it because it was causing errors (e.g. in functions that were expecting an integer value but getting a float) and after much
discussion decided that disabling this behavior was better than letting it go. Also a**b will (silently) overflow as an int/be inexact as a double except for very small values of b. If one *wants* the old behavior, one can always do, e.g, 13.0**5, where it is much clearer what's going on. One would have to do <int>(13**5) in pyrex anyway, which looks kind of strange.

This is the only case I can think of that valid Pyrex is not valid Cython.

----

Does anyone have a good FAQ format to suggest for this page?
 * http://www.scipy.org/FAQ (uses Headlines + Table-of-Contents macro)
