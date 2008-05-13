
Why I Like Simple Grammars
^^^^^^^^^^^^^^^^^^^^^^^^^^

Sometimes when syntax is discussed, I like to propose things in line with this (this is an example, there probably won't be a type arguments feature as such?):

::

    #!python
    cdef class A:
        __typearguments__ = ["T", "N"]

And this is shot down as not being as nice, while presumably

::

    #!python
    cdef class A:
        cdef typeargument T
        cdef typeargument N

has the nice quality. Well, here's why I like the former: It doesn't change the language grammar.

1. Guido does it!
^^^^^^^^^^^^^^^^^

Take metaclasses as an example. They are a very fundamental (every class uses one), very cool (=you can do crazy stuff with it :-) ) feature that changes Python in many ways.

And what is the syntax for setting the metaclass of a class in Python? Is it this?:

::

    #!python
    class B(A; metaclass=mymeta): ...

Is it this?:

::

    #!python
    class B(A) {metaclass=mymeta} : ...

No, it is the almost insultingly simple

::

    #!python
    class B(A):
        __metaclass__ = mymeta

As a result:
 * Syntax highlighters don't have to change
 * Code analysis tools in Python IDEs don't have to change (unless they care very much about metaclasses)
 * Code prettifiers don't have to change
and so on. If Cython is as popular as we hope, Cython might have all of the above -- and any effort to keep the grammar simple has the same benefits.

2. Parser
^^^^^^^^^

A simpler grammar gives a simpler parser. (Of course, the contents must still be interpreted somehow, but can happen much higher and in a more flexible way; making the parser component smaller and more easily interchangeable).

Having a very simple parser is *very* Pythonic by the way.

3. Python compatability
^^^^^^^^^^^^^^^^^^^^^^^

There is an outspoken wish and direction (though when nobody knows) that Cython can eventually have a mode where Cython code can (mostly for interactive testing purposes) run in pure Python. Special Cython fields might not do anything when that happens, but at least it is rendered into noops rather than syntax errors.

This in itself (which we, at the present stage, don't even know for sure if will happen) shouldn't override other considerations, but if two syntaxes seem about equally good then I think this can be considered.

4. Flexibility for macros
^^^^^^^^^^^^^^^^^^^^^^^^^

This is based on a common argument against this; which goes like this: If you write

::

    #!python
    class A:
        __typearguments__ = ["T", "N"]

then you are really "lying", since this. The first answer is that I don't care :-) Raise a compiler error telling the user that any argument. Perhaps this is a matter of taste.

However, it does leave the way open for compile time macros. We don't have to do it, but we don't have to change the Cython language if we do! I.e., perhaps the Cython compiler in some time really can detect at compile-time that this:

::

    #!python
    common_typeargs = ["N"]
    def construct_typeargs(custom):
       return custom + common_typeargs
    
    class A:
        __typearguments__ = construct_typeargs(["T"])
    
    class B:
        __typearguments__ = construct_typeargs(["T", "meh"])

...is compile-time evaluatable. This doesn't seem completely impossible. You need much better (explicit) macro support to do that with a more custom syntax.

Counter-arguments
^^^^^^^^^^^^^^^^^

One is name collision. Simple: Have all our special fields and special methods start with "cython". The odds of collision then are probably zero.

Another is that in some cases, forcing something into "special fields" or "special methods" might seem cumbersome or lack clarity. That is ok, but please then refer to the cumbersomeness or lack of clarity in the discussion, not a dislike of special fields in general.

More? Please add yours :-)
