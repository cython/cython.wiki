## CEP 529: Allow Python Extension Types to Auto Inherit from C++ Classes

>  * **Status:** Open
>  * **Implementation status:** Not started

## Motivation

Provide support for interfacing with C++ polymorphic frameworks, note this can be done manually by writing a C++ Interface class, however with a small amount of extra information (i.e. if a method is virtual, pure virtual, or not virtual) on C++ class Definition, Cython can autogenerate this interface class and a base extension type that links with the interface class.

## Concept 

Consider the following C++ Class

```.cpp
class Base {
    public:
        Base();
        ~Base();
        virtual int pvmethod(int a); // pure virtual
        virtual int vmethod(int a) { return a; } // virtual method
        int method(int a) { return 2*a+1; } // Normal method
}
```

and Cython Definition

```.pyx
cdef extern from ...:
    cdef cppclass Base:
        Base()
        pure virtual int pvmethod(int a)
        virtual int vmethod(int a)
        int method(int a)
```

we could declare a Extension type as

```.pyx
cdef PyBase(Base):
    pass
```

Code would be generate along the lines of cpdef functions as follows:
```.cpp
class pyxBase: Base {
    PyObject *py_this
    public:
        pyxBase(PyObject *obj): py_this(obj);
        ~pyxBase(PyObject *obj);
        virtual int pvmethod(int a) { return pyxBase_pvmethod(this, a); }
        virtual int vmethod(int a) { return pyxBase_vmethod(this, a); }
}
```

and a effective Cython along the lines of 

```.pyx
cdef int pyxBase_pvmethod(pyxBase *self, int a):
     if (hasattr(self.py_this,'pvmethod')):
          if self.py_this.pvmethod is not pyxBase_pvmethod_wrapper:
               return self.py_this.pvmethod(a)
      raise Error("Can't Call Pure Virtual Method 'pvmethod' of C++ class 'Base'") 
cdef int pyxBase_vmethod(pyxBase *self, int a):
     if (hasattr(self.py_this,'vmethod')):
          if self.py_this.vmethod is not pyxBase_vmethod_wrapper:
               return self.py_this.vmethod(a)
     return ((Base *)self).vmethod(a)
```

As for pyxBase_method_wrapper, it would work just call Base.method, of course it can be overridden in python from python, but this wouldn't affect C++ code.

Then if PyBase is passed to a C++ function expecting Base *, Cyhton would actually pass PyBase.thisptr, which would be a pointer to a pyxBase Object.

This can be auto-generated as the only dependency is the virtualness of the functions on the base C++ class.