
Possible coding projects within Cython
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

*Under construction*

This is a list of possible larger and reasonably isolated projects within Cython. These could be done either as a summer project (e.g. Google Summer of Code) or perhaps an undergraduate project or master thesis. Please contact the Cython development list if you are interested.

The [:enhancements: enhancement specification list] also contains some ideas.

Control flow analysis
^^^^^^^^^^^^^^^^^^^^^

What can we infer about the possible values of a variable at a given point in a program? Is it impossible for a variable to be ``None``; or will a given array access always access within the array bounds?

This project has big consequences for the user-friendliness of Cython. Currently, one has the choice between a fast program, or a program that segfaults when you do something wrong; this project would give the best of both worlds. Also, it would allow Cython variable scoping rules to behave like Python's without a speed penalty.

This project is mostly algorithmic in nature, and can be implemented as a "black box" with less interaction with other parts of the Cython code base than the other projects.

[:codeprojects/controlflow: Project details]

C++ support
^^^^^^^^^^^

Calling trivial C++ functions from Cython is currently well supported. Using some of the higher-level C++ features is also possible; but it involves some ugly work-arounds and only gets us half the way. The purpose of this project would be to make all of C++ easily callable from Cython.

This has immediate consequences for the usability of Cython. If C++ template classes were instantiable from Cython, one would immediatiely get access to high quality typed container classes etc. from the C++ standard library. One of the deficiencies of Cython today is that all available container classes only acts on Python objects.

This involves a fair amount of language design. A syntax for dealing with C++ objects from within Cython must be established. There's some differences in how Python and C++ programs "feel" which makes this non-trivial (in Python, objects are always heap-allocated; in C++ they can be stack-allocated). (We have some ideas though.)

Supporting some high-level features like C++ templates and C++ exceptions in a nice manner makes this task more fun and less mundane than it could have been.

[:codeprojects/cpp: Project details]

FORTRAN support
^^^^^^^^^^^^^^^

