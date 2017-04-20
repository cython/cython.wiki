# Introduction

Cython is a powerful addon to Python. However, one major disadvantage of Cython is that it is a superset of existing Python syntax, rendering some Cython modules less reusable than they otherwise could be.  A first attempt to address this was done with Cython's [Pure Mode](http://cython.readthedocs.io/en/latest/src/tutorial/pure.html).  Since then, Python has gained syntax and conventions for type annotations ([PEP 484](https://www.python.org/dev/peps/pep-0484/), [PEP 526](https://www.python.org/dev/peps/pep-0526/)).
This proposal
aims to enable use of this Python syntax to write Cython modules, enabling greater re-usability and simplicity
of code.

# Background

Python contains the builtin types module, which allows typing variables. In addition, Python contains the ctypes
module which already defines many C types.

# Variable declarations

For all alternatives, this proposal suggests replacing cdef with the standard type syntax.

# Using existing types

This alternative proposes replacing cdef typing with the builtin Python types. 

```python
# Before
def feeder(c_string):
    cdef char* c_string = NULL

# After
def feeder(c_string: str) -> None:
    pass
```
There are several problems with this proposal, mainly that a c string and a python string would be confused.

# Using types from cython

```python
from cython import c_char

# Before
def feeder(c_string):
    cdef char* c_string = NULL

# After
def feeder(c_string: c_char) -> None:
    pass
```


# Using ctypes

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

# Function declarations

All `cdef` and `cpdef` functions would be replaced with a `@cdef` and `@cpdef` decorator, respectively. This
comes from Python's use of the `@staticmethod` decorator, which actually modifies the variables that methods 
receive.  See http://cython.readthedocs.io/en/latest/src/tutorial/pure.html#extension-types-and-cdef-functions


