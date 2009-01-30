This is a list of some of the stuff that we'd may like to see in Cython, and hopefully will be some of the coding sprints at [http://wiki.sagemath.org/dev1] or perhaps even as [http://wiki.python.org/moin/SummerOfCode Google Summer of Code] projects.

CEPs are isolated ideas and concepts. They do not need to be full specifications; once it is believed that a concept is understood in enough detail that it won't be refactored into other pieces it is a good candidate for a CEP. However as CEPs are implemented they should develop towards a higher level of specificity (and eventually serve as documentation of the feature).

CEP 1xx - User experience
^^^^^^^^^^^^^^^^^^^^^^^^^

Improvement for specific usecases or libraries. These are bigger end-goals driving the development priorities and depends on other CEPs for the details.

 * CEP 101 - Full Python 2.x syntax support (this is a 1.0 goal)
 * [:enhancements/3000: CEP 102 - Full Python 3000 support]
 * [:enhancements/cpp: CEP 103 - Improved C++ support]
 * [:enhancements/numpy: CEP 104 - Better NumPy support]
 * [:enhancements/syntaxhighlighting: CEP 105 - Syntax highlighting for common editors]
 * [:declaration: CEP 106 - Package pxds for common libraries with Cython]
 * [:enhancements/safetymode: CEP 107 - a special compilation mode that adds safety checks at various places]

CEP 2xx - Frontend
^^^^^^^^^^^^^^^^^^

Build system, command-line interface, library interface

 * [:enhancements/build: CEP 201 - build system]
 * CEP 202 - Plugin framework

CEP 3xx - Pure Python support
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Supporting more features for pure Python code (without Cython syntax extensions)

 * [:enhancements/import: CEP 301 - from blah import *] (Done)
 * [:enhancements/with: CEP 302 - with statements] (Done)
 * [:enhancements/closures: CEP 303 - closures]
 * [:enhancements/decorators: CEP 304 - decorators] (Done)
 * [:enhancements/scope: CEP 305 - semantically correct scope]
 * [:enhancements/locals: CEP 306 - better local variable handling]

CEP 4xx - Support for wrapping C/C++ libraries
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Improved support for features in C/C++ code that is wrapped, often through extensions in the Cython declaration language.

CEP 5xx - Cython language features
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Development of Cython as a language that is not covered by the 3xx or 4xx series.
 * [:enhancements/pure: CEP 501 - Embedding Cython language extensions in valid Python syntax]
 * [:enhancements/overloading: CEP 502 - Function overloading]
 * [:enhancements/operators: CEP 503 - Compile-time operator overloading]
 * [:enhancements/pickling: CEP 504 - Easier pickling of cdef classes]
 * [:enhancements/typeinference: CEP 505 - Type inference]
 * [:enhancements/typeparameters: CEP 506 - Parametrized types]
 * [:enhancements/builtins: CEP 507 - Typing variables as Python builtin types]
 * [:enhancements/inlining: CEP 508 - Compile-time computation/unrolling of functions]
 * [:enhancements/methodtemplates: CEP 509 - Method templates]
 * [:enhancements/inlineable: CEP 510 - Inlineable code in .pxd-files]
 * [:enhancements/metaprogramming: CEP 511 - Metaprogramming support]
 * [:enhancements/arraytypes: CEP 512 - C arrays as first class types]
 * [:enhancements/overlaypythonmodules: CEP 513 - pxd overlays on Python modules]
 * [:enhancements/buffer: CEP 514 - Native buffer interface syntax support] (Done)
 * [:enhancements/compilerdirectives: CEP 515 - Compiler directives] (Done)

CEP 6xx - Optimizations
^^^^^^^^^^^^^^^^^^^^^^^

Generating smarter output C code.

 * [:enhancements/switch: CEP 601 - Generate C switch statements] (Done)
 * [:enhancements/forin: CEP 602 - Optimizing various for..in-constructs]

CEP 9xx - Cython internals
^^^^^^^^^^^^^^^^^^^^^^^^^^

Changes in the internal Cython implementation.

 * [:enhancements/parsetreetransforms: CEP 901 - Separate code tree transforms]
 * [:enhancements/Parser: CEP 902 - Build parser from grammar file]
 * [:enhancements/Ast: CEP 903 - Abstract syntax treeAST]
 * [:enhancements/FlowGraph: CEP 904 - Control flow graph]
 * [:enhancements/phaseseperation: CEP 905 - Separate phases]
 * [:enhancements/refnanny: CEP 906 - Refnanny]

Exploring new concepts
^^^^^^^^^^^^^^^^^^^^^^

 * [:enhancements/treevisitors: Common tree visitor APIs for different trees]
 * [:enhancements/uneval: The uneval psuedo-function (unifying metaprogramming approaches)]
 * [:enhancements/runtimectypes: An approach to ctypes/types in numpy]
 * [:enhancements/assumptions: Assumptions]

 * [:enhancements/pex: If and how to intregrate stuff from PEX]

 * [:enhancements/parallel: Parallel execution support]

 * Supporting C-level conditional compilation (e.g. emitting #ifdef)
