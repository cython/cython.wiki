
Introduction
^^^^^^^^^^^^

There should be a way of specifying, in a C++ file, that certain types overload certain operators (for example, addition and indexing (with assignment). All types should be declared. These could be translated directly into operands in C++ code, or possibly an alternative function name could be specified (e.g. ``c=a+b`` would get translated to something like ``c=a+b`` or ``set_function(&c, add_function(a, b))`` . Syntax and semantics would need to be decided, perhaps we could look at C++ for inspiration (and compatibility).

DagSverreSeljebotn: (I was planning on writing more but time suddenly ran out...oh well, I'll just save it to the wiki for now):

Syntax
^^^^^^

::

    cdef extern from "Rectangle.h":
        ctypedef struct Rectangle:
            __init__(self, int w, int h) # gets translated to "new Rectangle(w,h)" unless another string is given
            __del__(self) # gets translated to "delete(self)" unless another string is given
            int __getitem__(int) # gets translated to self[i] in C
            __add__(self, Rectangle) # "a+b" preserved in C, verifying types on a, b
            __sub__ "my_sub" (self, Rectangle) # "a-b" turns into my_sub(a,b)
            ...

List of operators
^^^^^^^^^^^^^^^^^

Just listing some of the operators and their syntax in Python and C++ for some inspiration.

Assignment operator
^^^^^^^^^^^^^^^^^^^

::

    a = b
    o.a = b

The former case cannot be overloaded in Python, as = cannot have side-effects/"do something" other than copying a reference. In C++ the = operator doesn't means copying reference but copying contents, so it can be overloaded the usual way:

``ClassName& ClassName::operator=(ClassName& other)``

The latter might not be very relevant as accessor methods often are to be preferred in both Python and C++. (setting a field in an object) can be overloaded in Python by ``__setattr__``.

In C++ one would have to instead store a wrapper type with cast operators and assignment operator overloaded (so instead of storing a field with ``A&``, one should store ``Accessor<A>``, and ``Accessor<A>`` would overload automatic conversion to ``A`` and the assignment operator).

Conclusion: It might not be necesarry to support assignment overloading?

Binary operators
^^^^^^^^^^^^^^^^

Python: ``self.__add__``

C++: ``ClassName& ClassName::operator+(ClassName& other)``

Array indexing and slicing
^^^^^^^^^^^^^^^^^^^^^^^^^^

::

    a = b[i,j:k,l:m:n]
    print a[p]

The logic behind assignment and fetching are treated differently in C++ and Python (because of different assignment operator rules Python could not go the C++ way if it wanted).

Python: ``__getitem__, __setitem__, __delitem__, __getslice__, __setslice__``

C++: Only one hook,
``A& ClassName::operator[](const B& idx)``

Slices are not supported by direct syntax, however any kind of parameter can be passed to the indexing operator which can amount to the same thing with less syntax candy. Also a seperate overload for assigning to an index is not directly supported (instead the object should be returned by reference), however the same thing can be achieved by using the same trick as for assignment.

There are more, but these at least should give a starting point for thinking about it.

Questions
^^^^^^^^^

In C++ operators can be overloaded depending on parameter types. Is similar functionality (overloading by types) wanted in Cython for operators, or should one simply always generate the same code for the same operator? (Of course, that code can in turn trigger overloads in C/C++ code, that will be supported anyway.)
