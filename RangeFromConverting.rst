Imagine this simple file:

::

    $ cat matrix.pyx
    cdef extern from "arrayobject.h":
    
        ctypedef int intp
    
        ctypedef extern class numpy.ndarray [object PyArrayObject]:
            cdef char *data
            cdef int nd
            cdef intp *dimensions
            cdef intp *strides
            cdef int flags
    
    def DD(ndarray r, ndarray phi):
        """
        Differentiates the function phi(r) twice.
    
        r ..... the grid (doubles)
        phi ... function values on the grid (doubles)
        """
        dphi_real = phi.real.copy()
        dphi_imag = phi.imag.copy()
        DDc(r, phi.real.copy(), dphi_real)
        DDc(r, phi.imag.copy(), dphi_imag)
        return dphi_real + 1j*dphi_imag
    
    cdef DDc(ndarray r, ndarray phi, ndarray out):
        cdef double *rp = <double *>r.data
        cdef double *phip = <double *>phi.data
        cdef double *outp = <double *>out.data
        assert r.dimensions[0] == phi.dimensions[0]
        assert out.dimensions[0] == phi.dimensions[0]
        cdef int dim = r.dimensions[0]
        assert dim == len(phi)
    
        cdef int i
        for i in range(1,dim-1):
            outp[i] = (phip[i+1] - 2*phip[i] + phip[i-1])/(rp[i+1] - rp[i])**2
        outp[0] = outp[1]
        outp[dim-1] = outp[dim-2]
    $

This is my direct translation from Python to Cython. The generated code is slow though, because range() is slow. I can either manually change all ranges to the "from 1 <= i <= dim -1" idiom, but that's annoying. I prefer Cython to do it automatically (for example by providing a switch "--convertrange" or something, it doesn't have to be default).

Here is a script which does that:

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
    
    test_data = """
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
    """
    # this works:
    #print test_data
    #print for_statement.transformString(test_data)
    
    f = open(sys.argv[1])
    print for_statement.transformString("".join(f.readlines()))

It opens a file, changes all range(..) to from ..., and prints the result to stdout. The ``test_data`` variable contains all things, that this simple script can parse. You need [http://pyparsing.wikispaces.com/ pyparsing] to run it.
