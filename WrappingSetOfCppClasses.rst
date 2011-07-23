
Wrapping a set of C++ classes
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

----

The C++ code
^^^^^^^^^^^^

The C++ API we want to wrap is given below. We will assume it is kept in the header file ``classes.h``.

::

    class BaseClass{
      public:
        BaseClass(BaseClass *parent);
        ~BaseClass();
    };
    
    class MainClass: public BaseClass{
      public:
        MainClass(BaseClass *parent);
        ~MainClass();
    };
    
    class SubClass: public MainClass{
      public:
        SubClass(BaseClass *parent);
        ~SubClass();
    };

Note that the constructors all take a pointer to an instance of the base class. This means an instance of *any* sub-class can be used as the parent of another, so we can chain different sub-classes together in an arbitrary fashion. If an instance is an orphan (i.e., it has no parent), the ``parent`` argument to the constructor will be a null pointer.

For the purposes of the example, we will use the following dummy implementation which prints out various bits of information. This will be kept in ``classes.cpp``.

::

    #include "classes.h"
    #include <iostream>
    
    SubClass::SubClass(BaseClass *parent): MainClass(parent)
    {
      std::cout << "   C++: creating SubClass at " << this;
      if(parent) std::cout << " with parent at " << parent;
      std::cout << std::endl;
    }
    
    SubClass::~SubClass()
    {
      std::cout << "   C++: destroying SubClass at " << this << std::endl;
    }
    
    MainClass::MainClass(BaseClass *parent): BaseClass(parent)
    {
      std::cout << "   C++: creating MainClass at " << this;
      if(parent) std::cout << " with parent at " << parent;
      std::cout << std::endl;
    }
    
    MainClass::~MainClass()
    {
      std::cout << "   C++: destroying MainClass at " << this << std::endl;
    }
    
    BaseClass::BaseClass(BaseClass *parent)
    {
      std::cout << "   C++: creating BaseClass at " << this;
      if(parent) std::cout << " with parent at " << parent;
      std::cout << std::endl;
    }
    
    BaseClass::~BaseClass()
    {
      std::cout << "   C++: destroying BaseClass at " << this << std::endl;
    }

Cython definition
^^^^^^^^^^^^^^^^^

The first step is to create a Cython definitions file, ``classes.pxd``, to tell Cython what the C++ API looks like:

::

    cdef extern from "classes.h":
        cdef cppclass BaseClass:
            BaseClass(BaseClass *parent)
    
        cdef cppclass MainClass:
            MainClass(BaseClass *parent)
    
        cdef cppclass SubClass:
            SubClass(BaseClass *parent)

Wrapping the base class
^^^^^^^^^^^^^^^^^^^^^^^

Next, we start our wrapper file - imaginatively named ``wrapper.pyx`` - by importing the definition file. We then define an extension class which will wrap the base class; this requires it to have a ``cdef`` pointer to an instance of the C++ ``BaseClass``.

The ``__cinit___`` method will take one parameter, ``parent``, which must either be an instance of the extension class (or a future sub-class), or be ``None`` if there is no parent. By limiting the parameter to these choices, we can extract the pointer to the underlying C++ instance from the Python object, and use that to create the C++ instance for this class.

The ``__dealloc__`` method is simpler - it simply checks that a C++ instance was successfully constructed and, if so, destroys it to avoid a memory leak.

With the appropriate error checking (and continuing to print status messages), the wrapper for the base class is as follows:

::

    cimport classes
    
    cdef class BaseClass:
        cdef classes.BaseClass *wrapped
    
        def __cinit__(self, BaseClass parent=None):
            print "Cython: running BaseClass.__cinit__ with parent =", parent
    
            # Create a C++ pointer to the base class, and initialise it to null.
            cdef classes.BaseClass *base = NULL
    
            # If we have a parent, retrieve the pointer to the wrapped base class.
            if parent is not None:
                base = parent.wrapped
    
            # Try to create an instance of the wrapped class.
            self.wrapped = new classes.BaseClass(base)
    
            # If we couldn't create one, we're out of memory.
            if self.wrapped is NULL:
                raise MemoryError()
    
        def __dealloc__(self):
            print "Cython: running BaseClass.__dealloc__ on", self
            if self.wrapped is not NULL:
                del self.wrapped

Having compiled this, we can test it in a Python session:

::

    >>> import wrapper
    >>> bc1 = wrapper.BaseClass()
    Cython: running BaseClass.__cinit__ with parent = None
       C++: creating BaseClass at 0x922d540
    >>> bc2 = wrapper.BaseClass(bc1)
    Cython: running BaseClass.__cinit__ with parent = <wrapper.BaseClass object at 0xb770a090>
       C++: creating BaseClass at 0x921b638 with parent at 0x922d540
    >>> quit()
    Cython: running BaseClass.__dealloc__ on <wrapper.BaseClass object at 0xb770a090>
       C++: destroying BaseClass at 0x922d540
    Cython: running BaseClass.__dealloc__ on <wrapper.BaseClass object at 0xb770a080>
       C++: destroying BaseClass at 0x921b638

----

CategoryCythonDoc
