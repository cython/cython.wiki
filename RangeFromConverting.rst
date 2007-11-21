Imagine this simple file:

::

    $ cat testt.pyx
    a = 0
    for i in range(1, dim):
        a += i
    for i in range(2, dim - 1):
        a *= i
    for i in range(x, dim):
        a -= i
    for i in range(dim):
        a -= i
    for i in range(5):
        a -= i
    for i in range(dim - 1):
        a -= i
    for i in range(2*dim - 1):
        a -= i
    for i in range(2*(dim - 1)):
        a -= i
    for i in range(3, 2*(dim - 3*(a+ fn(b)))):
        a -= i
    for i in range(3, 2*(dim - 3*(a+ fn(a,b)))):
        a -= i
    $

The generated code is slow though, because range() is slow. I can either manually change all ranges to the "from 1 <= i <= dim -1" idiom, but that's annoying. I prefer Cython to do it automatically (for example by providing a switch "--convertrange" or something, it doesn't have to be default).

Here is a simple script which does that:

::

    $ cat t.py
    from pyparsing import Word, alphas, alphanums, Literal, delimitedList, \
            Suppress, Forward, Group, OneOrMore, Combine, Optional
    import sys
    
    def processfor(s, l, t):
        if len(t) == 3:
            i, min, max = t
        else:
            i, max = t
            min = 0
        return "for %s from %s <= %s < %s:" % (i, min, i, max)
    
    ident = Word(alphanums + "_")
    term = Forward()
    term << Word(alphanums + "_ +-*/") + Optional("(" + OneOrMore(term + Optional(",")) + ")")
    for_statement = Literal("for").suppress() + ident + Literal("in").suppress() + Literal("range").suppress() + Suppress("(") + delimitedList(Combine(term)) + Suppress(")") + Suppress(":")
    for_statement.setParseAction(processfor)
    
    f = open(sys.argv[1])
    print for_statement.transformString("".join(f.readlines()))
    $

It opens a file, changes all range(..) to from ..., and prints the result to stdout. You need [http://pyparsing.wikispaces.com/ pyparsing] to run it:

::

    $ python t.py testt.pyx
    a = 0
    for i from 1 <= i < dim:
        a += i
    for i from 2 <= i < dim - 1:
        a *= i
    for i from x <= i < dim:
        a -= i
    for i from 0 <= i < dim:
        a -= i
    for i from 0 <= i < 5:
        a -= i
    for i from 0 <= i < dim - 1:
        a -= i
    for i from 0 <= i < 2*dim - 1:
        a -= i
    for i from 0 <= i < 2*(dim - 1):
        a -= i
    for i from 3 <= i < 2*(dim - 3*(a+ fn(b))):
        a -= i
    for i from 3 <= i < 2*(dim - 3*(a+ fn(a,b))):
        a -= i
    $

