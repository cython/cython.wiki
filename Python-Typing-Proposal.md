# Introduction

Cython is a powerful addon to Python. However, one major disadvantage of Cython is that it is a superset of existing Python syntax, rendering some Cython modules less reusable than they otherwise could be.  A first attempt to address this was done with Cython's [Pure Mode](http://cython.readthedocs.io/en/latest/src/tutorial/pure.html).  Since then, Python 3 has gained syntax and conventions for type annotations ([PEP 484](https://www.python.org/dev/peps/pep-0484/), [PEP 526](https://www.python.org/dev/peps/pep-0526/)).
This proposal
aims to enable use of this Python syntax to write Cython modules, enabling greater re-usability and simplicity
of code.  Decorators would continue to be used to distinguish between `cdef`/`cpdef`/`def` methods and classes. 

The syntax is generally of the form

    def function(argument: TYPE_NAME):
       ...

and similarly for return types, variable annotations, and stub files.  There are two primary issues to be resolved: how to interpret TYPE_NAME as a Cython type and what the runtime implications, if any, would be.

# Type declaration syntax

There are varying syntaxes that can be used to declare C types.
Python contains the builtin types and typing module, which allows typing variables.
In addition, Python contains the ctypes module which already defines many C types.
Finally, C also has it's own well-known (and copyable from header files) syntax for declaring types.

## Interpreting Python types as C types

This alternative proposes replacing cdef typing with the builtin Python types. 

```python
# Before
def feeder(char* c_string):
    ...

# After
def feeder(c_string: str) -> None:
    ...
```
There are several problems with this proposal, mainly that a c string and a python string would be confused.  Python's arbitrary-sized int vs. C's fixed-size ints are another point of confusion.  Also many types in the typing module have not Cython equivalent, and visa-versa. 

## Using types from cython

```python
from cython import c_char

# Before
def feeder(c_string):
    cdef char* c_string = NULL

# After
def feeder(c_string: c_char) -> None:
    pass
```

This requires some kind of Cython module (e.g the shadow module) to be available if running in interpreted mode.

## Using ctypes

This alternative proposes replacing cdef typing with the builtin Python type syntax, but using the ctypes.
This is the preferred alternative.

```python
from ctypes import c_char, POINTER

# Before
def feeder(c_string):
    cdef char* c_string = NULL

# After
def feeder(c_string: POINTER(c_char)) -> None:
    pass
```

This should have complete coverage of C types and is available at runtime on every system, but quite verbose and different than C.

# Static vs Runtime-dependent declarations

The typing annotation syntax allows arbitrary valid Python expressions to occur on the right hand side. This can be quite powerful, but may require executing arbitrary code to interpret the types.  For example, it'd be good to support

```
from ctypes import c_char, POINTER
char_ptr = POINTER(c_char)

def feeder(c_string: char_ptr) -> None:
    pass
```

but clearly there's a limit to how much we can do here (especially as the compile time environment might not be the same as the runtime environment).  Note that any tool seeking to use these annotations for static type analysis suffers from these same issues.

