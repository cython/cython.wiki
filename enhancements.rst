This is a list of some of the stuff that we'd may like to see in Cython, and many make good starting points for [[Google Summer of Code|http://wiki.python.org/moin/SummerOfCode|Google Summer of Code]] projects.

CEPs are isolated ideas and concepts. They do not need to be full specifications; once it is believed that a concept is understood in enough detail that it won't be refactored into other pieces it is a good candidate for a CEP. However as CEPs are implemented they should develop towards a higher level of specificity (and eventually serve as documentation of the feature).
Collections of more general enhancement ideas, especially if they are not specific enough to determine what "done" means, should usually be linked under [[Exploring new concepts|#explore|Exploring new concepts]].

.. contents::

CEP 1xx - User experience
^^^^^^^^^^^^^^^^^^^^^^^^^

Improvement for specific usecases or libraries. These are bigger end-goals driving the development priorities and depends on other CEPs for the details.

 * CEP 101 - Full Python 2.x syntax support (this is a 1.0 goal)
 * [[ CEP 102 - Full Python 3000 support|enhancements/3000| CEP 102 - Full Python 3000 support]]
 * [[ CEP 103 - Improved C++ support|enhancements/cpp| CEP 103 - Improved C++ support]]
 * [[ CEP 104 - Better NumPy support|enhancements/numpy| CEP 104 - Better NumPy support]] (Done)
 * [[ CEP 105 - Syntax highlighting for common editors|enhancements/syntaxhighlighting| CEP 105 - Syntax highlighting for common editors]]
 * [[ CEP 106 - Package pxds for common libraries with Cython|declaration| CEP 106 - Package pxds for common libraries with Cython]]
 * [[ CEP 107 - a special compilation mode that adds safety checks at various places|enhancements/safetymode| CEP 107 - a special compilation mode that adds safety checks at various places]]
 * [[ CEP 108 - better handling of string literals in Python 3|enhancements/stringliterals| CEP 108 - better handling of string literals in Python 3]] (Done)
 * [[ CEP 109 - Runtime invocation similar to weave.inline|enhancements/inline| CEP 109 - Runtime invocation similar to weave.inline]] (Done)

CEP 2xx - Frontend
^^^^^^^^^^^^^^^^^^

Build system, command-line interface, library interface

 * CEP 201 - [[Distutils Preprocessing|enhancements/distutils_preprocessing|Distutils Preprocessing]]
 * CEP 202 - Plugin framework

CEP 3xx - Pure Python support
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Supporting more features for pure Python code (without Cython syntax extensions)

 * [[ CEP 301 - from blah import *|enhancements/import| CEP 301 - from blah import *]] (Done)
 * [[ CEP 302 - with statements|enhancements/with| CEP 302 - with statements]] (Done)
 * [[ CEP 303 - closures|enhancements/closures| CEP 303 - closures]] (Done)
 * [[ CEP 304 - decorators|enhancements/decorators| CEP 304 - decorators]] (Done)
 * [[ CEP 305 - semantically correct scope|enhancements/scope| CEP 305 - semantically correct scope]] (Done)
 * [[ CEP 306 - better local variable handling|enhancements/locals| CEP 306 - better local variable handling]]
 * [[ CEP 307 - native support for generators and PEP 342 coroutines (yield)|enhancements/generators| CEP 307 - native support for generators and PEP 342 coroutines (yield)]] (Done: 0.15)

CEP 4xx - Support for wrapping existing C/C++/Fortran/... libraries
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Improved support for features in C/C++/Fortran code that is wrapped, often through extensions in the Cython declaration language.
 * [[CEP 401 - Fortran support|enhancements/fortran|CEP 401 - Fortran support]] (Rejected)
 * [[CEP 402 - Passing Python buffers to external code|enhancements/buffer_external|CEP 402 - Passing Python buffers to external code]]

CEP 5xx - Cython language features
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Development of Cython as a language that is not covered by the 3xx or 4xx series.
 * [[ CEP 501 - Embedding Cython language extensions in valid Python syntax|enhancements/pure| CEP 501 - Embedding Cython language extensions in valid Python syntax]]
 * [[ CEP 502 - Function overloading|enhancements/overloading| CEP 502 - Function overloading]]
 * [[ CEP 503 - Compile-time operator overloading|enhancements/operators| CEP 503 - Compile-time operator overloading]]
 * [[ CEP 504 - Easier pickling of cdef classes|enhancements/pickling| CEP 504 - Easier pickling of cdef classes]]
 * [[ CEP 505 - Type inference|enhancements/typeinference| CEP 505 - Type inference]]
 * [[ CEP 506 - Parametrized types|enhancements/typeparameters| CEP 506 - Parametrized types]] (Rejected in this form)
 * [[ CEP 507 - Typing variables as Python builtin types|enhancements/builtins| CEP 507 - Typing variables as Python builtin types]] (Done)
 * [[ CEP 508 - Compile-time computation/unrolling of functions|enhancements/inlining| CEP 508 - Compile-time computation/unrolling of functions]]
 * [[ CEP 509 - Method templates|enhancements/methodtemplates| CEP 509 - Method templates]]
 * [[ CEP 510 - Inlineable code in .pxd-files|enhancements/inlineable| CEP 510 - Inlineable code in .pxd-files]] (Done)
 * [[ CEP 511 - Metaprogramming support|enhancements/metaprogramming| CEP 511 - Metaprogramming support]]
 * [[ CEP 512 - C arrays as first class types|enhancements/arraytypes| CEP 512 - C arrays as first class types]]
 * [[ CEP 513 - pxd overlays on Python modules|enhancements/overlaypythonmodules| CEP 513 - pxd overlays on Python modules]]
 * [[ CEP 514 - Native buffer interface syntax support|enhancements/buffer| CEP 514 - Native buffer interface syntax support]] (Done)
 * [[ CEP 515 - Compiler directives|enhancements/compilerdirectives| CEP 515 - Compiler directives]] (Done)
 * [[ CEP 516 - Division Semantics|enhancements/division| CEP 516 - Division Semantics]] (Done)
 * [[ CEP 517 - Array type|enhancements/array| CEP 517 - Array type]] (Not voted for yet)
 * [[ CEP 518 - SIMD operations on Cython arrays|enhancements/simd| CEP 518 - SIMD operations on Cython arrays]] (Not voted for yet)
 * [[ CEP 519 - Signal handling|enhancements/signals| CEP 519 - Signal handling]]
 * [[ CEP 520 - None checks for extension type arguments|enhancements/argumentnonechecks | CEP 520 - None checks for extension type arguments]]
 * [[ CEP 521 - Const support|enhancements/const | CEP 521 - Const support]]
 * [[ CEP 522 - Fused types|enhancements/fusedtypes | CEP 522 - Fused types]] (Implementation wanted)
 * [[ CEP 523 - Native dispatch through Python wrappers around C functions|enhancements/nativecall | CEP 523 - Native dispatch through Python wrappers around C functions]] (Implementation wanted)
 * [[ CEP 524 - prange: Parallel loops|enhancements/prange | CEP 524 - prange: Parallel loops]] (mostly done)
 * [[ CEP 525 - OpenCL Support|enhancements/opencl | CEP 525 - OpenCL Support]]
 * [[ CEP 526 - Less annotations/Cython ABI|enhancements/lessannotations | CEP 526 - Less annotations/Cython ABI]]
 * [[ CEP 527 - Cython methods for C/C++ types|enhancements/ctypemethods | CEP 527 - Cython methods for C/C++ types]]

CEP 6xx - Optimizations
^^^^^^^^^^^^^^^^^^^^^^^

Generating smarter output C code.

 * [[ CEP 601 - Generate C switch statements|enhancements/switch| CEP 601 - Generate C switch statements]] (Done)
 * [[ CEP 602 - Optimizing various for..in-constructs|enhancements/forin| CEP 602 - Optimizing various for..in-constructs]]
 * [[ CEP 603 - Cython Library|enhancements/libcython| CEP 603 - Cython Library]]

CEP 8xx - Backends
^^^^^^^^^^^^^^^^^^

Different backends: C, C++ and others

 * [[ CEP 801|enhancements/pypy| CEP 801]] - a backend for [[PyPy|http://pypy.org|PyPy]]

CEP 9xx - Cython internals
^^^^^^^^^^^^^^^^^^^^^^^^^^

Changes in the internal Cython implementation.

 * [[ CEP 901 - Separate code tree transforms|enhancements/parsetreetransforms| CEP 901 - Separate code tree transforms]]
 * [[ CEP 902 - Build parser from grammar file|enhancements/Parser| CEP 902 - Build parser from grammar file]]
 * [[ CEP 903 - Abstract syntax treeAST|enhancements/Ast| CEP 903 - Abstract syntax treeAST]]
 * [[ CEP 904 - Control flow graph|enhancements/FlowGraph| CEP 904 - Control flow graph]]
 * [[ CEP 905 - Separate phases|enhancements/phaseseperation| CEP 905 - Separate phases]]
 * [[ CEP 906 - Refnanny|enhancements/refnanny| CEP 906 - Refnanny]]

CEP 10xx - Cross-project specifications
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * [[ CEP 1000 - Convention for native dispatches through Python callables|enhancements/cep1000| CEP 1000 - Convention for native dispatches through Python callables]]

<<Anchor(explore)>>

Exploring new concepts
^^^^^^^^^^^^^^^^^^^^^^

 * [[ Common tree visitor APIs for different trees|enhancements/treevisitors| Common tree visitor APIs for different trees]]
 * [[ The uneval psuedo-function (unifying metaprogramming approaches)|enhancements/uneval| The uneval psuedo-function (unifying metaprogramming approaches)]]
 * [[ An approach to ctypes/types in numpy|enhancements/runtimectypes| An approach to ctypes/types in numpy]]
 * [[ Assumptions|enhancements/assumptions| Assumptions]]
 * [[ Vtab optimizations|enhancements/vtab_optimizations | Vtab optimizations]]

 * [[ If and how to intregrate stuff from PEX|enhancements/pex| If and how to intregrate stuff from PEX]]
 * [[ - build system|enhancements/build| - build system]]

 * [[ Parallel execution support|enhancements/parallel| Parallel execution support]]
 * OpenCL support (since cython compiles into c and OpenCL is a subset of c99)

 * Supporting C-level conditional compilation (e.g. emitting #ifdef)

 * Bound C methods and functions (e.g. supporting cdef closures). This could be done by via a struct holding "self" and the function pointer. The issues are coercion to/from unbound and raw C methods.
 * [[ Better C++ Exception Support|enhancements/cppexceptions| Better C++ Exception Support]]
