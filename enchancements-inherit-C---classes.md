## CEP 529: Allow Python Extension Types to Auto Inherit from C++ Classes

>  * **Status:** Open
>  * **Implementation status:** Not started

## Motivation

Provide support for interfacing with C++ polymorphic frameworks, note this can be done manually by writing a C++ Interface class, however with a small amount of extra information (i.e. if a method is virtual, pure virtual, or not virtual) on C++ class Definition, Cython can autogenerate this interface class and a base extension type that links with the interface class.

