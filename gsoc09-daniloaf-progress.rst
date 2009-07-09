
TODO
^^^^

 * If new constructors are declared, the old ones are not inherited.
 * Figure exactly what the specs for "promotion" are for function overloading.

We have an issue about the choose of the syntax for C++ operators.
We have some pros/cons for each one:

C++ Syntax:

::

    Pros:
    -Less work for parsing methods, more work for parsing references.
    -Readability for C++ users (operator+, operator[], etc., instead of __add__, __getitem__, __setitem__, etc.)
    -C++ feature, C++ syntax (for some)
    
    Cons:
    -Cython users should be more familiar with Python syntax
    -Python users are not familiar with C++ style overloading methods and operators, so, this may cause some difficulty for them
    -Requires adding references to Cython

Python Syntax:

::

    Pros:
    -Easier for Python users
    -Can use same syntax for non-C++ operator overloading.
    
    Cons:
    -Create weird stuff like __inc__, __deref__, etc.

Anyway, the work should be the same (or something close to this).

For example, the following code generates the first 100 elements of fibonacci, in python:

::

    L = [1] * 100
    
    for i in range(2, len(L)):
       L[i] = L[i-1] + L[i-2]
    
    for a in L:
       print a

Using the C++ vector, we have this:

::

    #include <vector>
    #include <iostream>
    
    int main()
    {
        std::vector<int> L;
    
        L.push_back(1);
        L.push_back(1);
    
        for (int i = 2; i < 100; i++)
        {
            L.push_back(L.[i-1] + L.get[i-2]);
        }
    
        for (int i = 0; i < 100; i++)
        {
            std::cout << L.at(i) << std::endl;
        }
        return 0;
    }

Wrapping vector to Cython:

C++ Syntax:

::

    cdef extern from "<vector>" namespace std:
    
        cdef cppclass vector[type]: #wrapping the class vector, with template. For now, we'll use []'s to get the type
            vector() # a simple constructor
            void push_back(type)
            type& operator[](int) #overloading the [] operator. Same as __getitem__ and __setitem__ (together) on Python
            vector operator=(vector&) #assingment operator
            bool operator==(vector&)
            bool operator!=(vector&)
            iterator begin() #iterator introduced
            iterator end()
            ...
    
    #So, we may use the wrapped methods
    cdef vector[int] L #bracket syntax
    vector.push_back(1)
    vector.push_back(2)
    ...
    
    vector[2] = 20 #assignment is valid
    
    print vector[0]
    print vector[1]

Python Syntax:

::

    cdef extern from "<vector>" namespace std:
    
        cdef cppclass vector[type]: #wrapping the class vector, with template. For now, we'll use []'s to get the type
            __init__() # a simple constructor
            void push_back(type)
            type __getitem__(int) #overloading the [] operator. Same as __getitem__ on Python
            type __setitem__(int, type) #assignment of an element in a specific index (e. g. L[0] = 10)
            vector __new__(vector&) #assingment operator
            bool __cmp__(vector&)
            iterator __iter__()
            ...
    
    #The use will be the same as C++ Syntax
    cdef vector[int] L #bracket syntax
    vector.push_back(1)
    vector.push_back(2)
    ...
    
    print vector[0]
    print vector[1]

On

::

            iterator __iter__()

there is an issue.
How to get "begin" or "end" iterators?
My idea is passing a string as arg, like "begin" and "end". (L.tp_iter("begin"))
Other suggestion is returning only the begin iterator, and instead using something like

robertwb: They're just ordinary methods, so we can just call them.

::

    vector[int] L
    cdef iterator iter = L.tp_iter("begin")
    while iter != L.tp_iter("end"):
        ...

Use:

::

    vector[int] L
    cdef iterator iter = L.tp_iter()
    while iter.next(): #we could have something like iter.has_next()
        ...

The exactly Python syntax is not defined. But I think it will be this way, or something like it. I think "def" or "cdef" statements won't be necessary (or allowed).
