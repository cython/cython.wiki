
Compiled duck typing
^^^^^^^^^^^^^^^^^^^^

Lately, we were tied into, and then a simpler solution without using types was presented (by Robert).

This is my attempt to do the same for overloaded functions and methods, treating the question of Cython inlining at the same time.

The problems
^^^^^^^^^^^^

 * Using a (partially) strongly typed language naturally lends itself to wanting overloaded methods for speedups etc. One wants to be able to call "max" for finding the maximum both of two ints and two floats, without having to convert the ints and floats to slow Python objects first.
 * There are issues like the ``__getitem__`` operator; which depending on the parameters will either return a slice (new array/list) or a specific item (preferably of a native type). Strongly typing it is still wanted for speed...
 * An equivalent to C macros would be nice. Inline functions has the typing restriction. The C++ solution is a "templated inline function", this requires sophisticated template support though.

A solution
^^^^^^^^^^

I have a very definite proposal for syntax that I'm going to be persistent about, but that is a seperate discussion which should be dealt with seperately. For the sake of the discussion I'll therefore introduce the keyword **duckdef**.

``duckdef`` operates the same way as ``def``, except that *the parameters or return type cannot be typed*. Rather, the parameters and return values gets the exaact types of the *caller*.

This is implemented by creating a duplicate of the method (and mangle the names) for each combination of parameter types and return values. It would be possible to inline the contents of the function instead, however I strongly believe this is a seperate issue that should be treated orthogonally to this one (ask for a full explanation; I did think this through.)

Example:

::

    !python
    
    duckdef max(a, b): return a if a > b else b
    
    cdef clientcode():
        cdef float x = ..., y = ..., z
        cdef int i = ..., j = ..., k
    
        z = max(x, y)      # float, float, float
        k = max(i, j)      # int, int, int
        max(x, j)          # void, float, int
        print max(x, i)    # object, float, int

This will have more or less the behaviour of the code below:

::

    #!python
    
    cdef float max_1(float a, float b): return a if a > b else b
    cdef int max_2(int a, int b): return a if a > b else b
    cdef void max_3(int a, int b):
        # Discarded return type is a bit special; we will make modifications
        # to the function then (ie not raising error, but changing behaviour).
        # Any expressions in return statements will be evaluated but discarded.
        a if a > b else b
        return
    
    cdef object max_4(float a, int b): return a if a > b else b
    cdef char* max_5(int a, int b): return a if a > b else b
    cdef char* max_6(object a, object b): return a if a > b else b
    
    ...
    cdef clientcode()
        cdef float x = ..., y = ..., z
        cdef int i = ..., j = ..., k
    
        z = max_1(x, y)
        k = max_2(i, j)
        max_3(i, j)
        print max_4(x, i)

Errors
^^^^^^

Let's do this:

::

    #!python
    duckdef max(a, b): return a if a > b else b
    
    cdef clientcode():
        cdef int i = 1, j = 2
        cdef object o = 1, p = 2
        cdef char* r1 = max(i, j) # char*, int, int
        cdef char* r2 = max(o, p) # char*, object, object

Now, the first line obviously will raise a compile-time error. Specifically, it will complain about the possibility of returning "a" (an int) as a char*. However, the real problem is in the calling function (the writer of "max" didn't intend for "char*" to be a possible return type).

One crucial part of a nice implementation of this scheme is therefore to give this error message in a nice way, indicating that the problem could both be in the callsite and function definition site.

The appropriate analogy at this time is how this would happen with Python code -- a run-time error would have happened somewhere, and if that was deep in a chain and happened because an object of wrong type was passed in a long way up, one has the call stack to look at. So, compile-time errors in duckdef's should return the entire "instantiation stack" that led to the error. (There might be several such stacks in a program in principle, but one of them will be compiled first and stop the compiler.)

The second line use of max will not raise a compile-time error of course, but a run-time error will result because the objects passed to max

With nested duckdef calls, one might have to print a typed version of the entire "call stack" since the problem could be anywhere. (This is no worse challenge for the programmer than Python though! But in Python the problem would come run-time instead; and one gets a call stack.)

Obviously, one could allow ``inline`` keywords etc. on the duckdef which would then be propagated to the corresponding cdefs.

More complicated duckdef functions
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

In C++ one might write code such as:

::

    boolean file_exists(int handle) {
        return check_handle_exists(handle)...
    }
    
    boolean file_exists(const std::string& filename) {
        return file_exists(get_file_handle(filename));
    }

for *convenient*. This kind of overloading can be had simply by regular *instanceof* (or an equivalent but compile-time-safe function, though I hope we can call this instanceof :-) ):

::

    #!python
    duckdef file_exists(x):
        if instanceof(x, str):
            x = get_file_handle(x)
        return check_handle_exists(handle)

Of course, when this is instantiated into "boolean

This means that the *combinatorial effect in the parameter will work recursively*. Still I believe it should be manageable because C++ compilation works, and C++ has had this kind of combinatoric effects with templates for ages (which has slowed down compiling times, but it's still very far from an unmanageable problem -- people *do* compile C++ code; and time is better spent on creating compiler caches than worry about this I think).

Combinatorial explosions?
^^^^^^^^^^^^^^^^^^^^^^^^^

There are obviously problems here.

There are probably ways

How many functions could be made by this?

Basically, I think the feature should be so use

Complicating it: Assumptions
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**Note**: With this addition, ``duckdef`` is probably Turing-complete, because one can create looping constructs etc.

