A simple tutorial about what was done for C++ in Cython.

What we have:

C++ classes declarations
^^^^^^^^^^^^^^^^^^^^^^^^

It's very simple. For that, a new statement (cppclass) is used. It's important to know that C++ classes need to be exern. For example:

We have a file "a.h" with the following:

::

    #ifndef _A_H_
    #define _A_H_
    
    class A
    {
    public:
        int getNumber();
    private:
        int number;
    };
    
    #endif

Now we want to use it in Cython. Just do:

::

    cdef extern from "a.h":
        cdef cppclass A:
            int getNumber()
            int number

As you can see, we don't use "cdef" statement to declare the class attributes.

Inheritance
^^^^^^^^^^^

C++ supports multiple inheritance, and that is fully supported in Cython.
For example, if we have tha class C that inherits from A and B, we write:

::

    cdef extern from "cpp_classes.h":
        cdef cppclass A:
            ...
    
        cdef cppclass B:
            ...
    
        cdef cppclass C(A, B):
            ...

new and del operators
^^^^^^^^^^^^^^^^^^^^^

To instanciate a C++ class, we need to use the "new" operator.

::

    cdef extern from "foo.h":
        cdef cppclass Foo:
            Foo(int) #constructor
            int getNumber()
            int number
    
    cdef Foo *foo = new Foo(10)
    ...

We also may declare without a contructor. When this is done, a default constructor is declared:

::

    cdef extern from "foo.h":
        cdef cppclass Foo:
            int number
            int getNumber()
    
    cdef Foo *foo = new Foo()
    ...

Now, when we don't need an object anymore, we want to delete it from memory, to free memory. For this, we use the statement "del":

::

    ...
    cdef Foo *foo = new Foo(10)
    cdef int n = foo.getNumber()
    ...
    del foo

The statement "del" can be used with more than one argument (e. g. "del foo1, foo2, foo3").

Namespace
^^^^^^^^^

It's very simple the use of namespaces. If we have the file "foo.h" with the following:

::

    namespace foo
    {
        ...
    }

And now we want to use it in Cython:

::

    cdef extern from "foo.h" namespace foo:
        ...

Polymorphism
^^^^^^^^^^^^

As Cython supports inheritance, it also needs to support polymorphims. Polymorphic functions work normally:

::

    cdef extern from *:
        cdef cppclass A:
            int a
            int getA()
        cdef cppclass B(A):
            int b
            int getB()
    
    cdef void print_a(A a):
        print a.getA()
    
    cdef A *a = new A()
    cdef B *b = new B()
    
    print_a(a)
    print_a(b) #works fine
    
    del a, b

Operators overloading
^^^^^^^^^^^^^^^^^^^^^

For now, we are using a C++ syntax for overloading operators. We use the keyword "operator" followed by the operator to overload. For example:
