This is a list of some of the stuff that we'd like to see in Cython, and hopefully will be some of the coding sprints at [http://wiki.sagemath.org/dev1] or perhaps even as [http://wiki.python.org/moin/SummerOfCode Google Summer of Code] projects.

These are by no means mutually exclusive. One common theme is perhaps moving much of the code-generation logic into the type objects themselves.

 * Framework for writing [:enhancements/parsetreetransforms: encapsulated code tree transforms], to help with doing all the rest (prototype working, mostly done if wanted)
 * More automated [:enhancements/picking: picking]
 * Improved [:enhancements/cpp: C++ support]
 * Basic [:enhancements/typeinference: Type inference]
 * Support for [:enhancements/operators: operator overloading]
 * [:enhancements/typeparameters: Type arguments]
 * [:CodeGeneratorPluginArchitecture: Pluggable] type architecture
 * New Compiler's design
   * [:enhancements/Parser: Parser]([:enhancements/Parser/Status: Status])
      * [:enhancements/Parser/Grammar: Cython Grammar File]
   * [:enhancements/Ast: AST]([:enhancements/Ast/Status: Status])
      * [:enhancements/Ast/Visitor: Visitor Interface]
      * [:enhancements/Ast/Mutator: Mutator Interface]
   * [:enhancements/FlowGraph: FlowGraph]([:enhancements/FlowGraph/Status: Status])
 * Full Python syntax support (this is a 1.0 goal)
  * from blah [:enhancements/import: import *]
  * [:enhancements/with: with] statements
  * [:enhancements/closures: closures]
  * [:enhancements/decorators: decorators]
  * semantically correct [:enhancements/scope: scope]
  * more?
 * [:enhancements/pure: Pure] Python syntax support
 * [:enhancements/builtins: builtin types]
 * better [:enhancements/locals: local variable] handling
 * [:enhancements/build: build] system
 * [:enhancements/3000: Python 3000]
 * Distribution of [:declaration: declaration files]
 * [:enhancements/numpy: Better NumPy support]
 * [:enhancements/overloading: Function overloading]
 * [:enhancements/syntaxhighlighting: Syntax highlighting] of Cython code in wiki

Optimizations
^^^^^^^^^^^^^

 * [:enhancements/switch: Generate C switch statements]

Brainstorming
^^^^^^^^^^^^^

 * [:enhancements/inlining: Compile-time computation/unrolling of functions] - As a (simpler?) alternative to C++ template metaprogramming
 * [:enhancements/inlineable: Inlineable code in .pxd-files]
 * [:enhancements/methodtemplates: Method templates]
