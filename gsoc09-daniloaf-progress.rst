We have an issue about the choose of the syntax for C++ operators.
We have some pros/cons for each one:

C++ Syntax:

::

    Pros:
    -Less work for parsing methods, more work for parsing references.
    -Readability (operator+, operator[], etc., instead of __add__, __getitem__, __setitem__, etc.)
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
