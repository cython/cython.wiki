
Cython for NumPy users
^^^^^^^^^^^^^^^^^^^^^^

 * Author: Dag Sverre Seljebotn

**Note:** This tutorial is currently work in progress.

This tutorial is aimed at NumPy users who have no experience with Cython at all. If you have some

Furthermore, the main scenario considered is NumPy end-use rather than SciPy development. The reason is that Cython is not (yet) able to support functions that are generic with respect to datatype and the number of dimensions in a high-level fashion. This restriction is much more severe for SciPy development than more specific, "end-user" functions. See the last section (The future) for more information on this.

Cython at a glance
^^^^^^^^^^^^^^^^^^

Cython is a compiler which compiles Python-like code files to C code. Still, *Cython is not a Python to C translator*. That is, it doesn't take your full program and "turns it into C" -- rather, the result makes full use of the Python runtime environment. A way of looking at it may be that your code is still Python in that it runs within the Python runtime environment, but rather than compiling to interpreted Python bytecode one compiles to native machine code.

This has two important consequences:
 * Speed. A typical NumPy program will normally not gain much speed at most of the time will be spend in functions which are written in C anyway. However low-level for-loop-style-programming can get C speed (whereas this style of programming is so slow in Python as to not be a realistic alternative). Informal tests indicate 30% saving for "typical" Python code, but numerical programs are not typical in this sense. (TODO: Find mailing list post))

 * Easy calling into C code. One of Cython's big purposes is to allow easy wrapping of C libraries. When writing code in Cython you can call into C code as easily as into Python code.

This is especially important for numerical work as the "speed of the for loops" is the main obstacle to using Python for algorithms that cannot be efficiently expressed using higher-level operations.

Some Python constructs are not yet supported, though making Cython compile all Python code is a stated goal (among the more important omissions are inner functions and generator functions).

The first Cython program
^^^^^^^^^^^^^^^^^^^^^^^^

The code below does 2D convolution and is both valid Python and valid Cython code.

::

    #!python
    
    

