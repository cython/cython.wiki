
Towards Full Support of Python Syntax in Cython
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * Author Fabrizio Milo
[[TableOfContents(3)]]

Abstract
^^^^^^^^

::

    The Cython language make writing C extensions for the Python language as
    easy as Python itself, but it currently has some shortcomings.
    After studying and reading Cython's design, and Cython's enhancements suggested by its community,
    I propose to improve Cython's compiler design, developing and integrating:
    
     * a new Parser,
     * an Abstract Syntax Tree ,and
     * a Flow Graph
    
    with the goal to enable Cython's compiler to accept every Python 2.5 syntax-compliant code.
    
    This will allow full parsing of all valid Python 2.5 code (also facilitating an
    easier transition to Python 3000), easier support of new features, and better
    reasoning about the code for optimizations.
    
    This is not a from-scratch implementation.I have done this before and many of
    the proposed ideas have been already tested by pypy, a similar open source
    project (I participated to a pypy sprint in 2006 and worked on an Ast peephole optimizer)
    
    By modifying and adapting existing open source code and leveraging the author's
    experience, this project will be accomplished in the 12 weeks sponsored by the
    initiative.
    
    If we want to maintain Cython in the long term, this is the right way.
    
    For the suggested enhancements see: http://wiki.cython.org/enhancements
    For the complete application text see: http://wiki.cython.org/FabrizioM/soc2008
    For more on PyPy see : http://codespeak.net/pypy/dist/pypy/doc/home.html

Discussion
^^^^^^^^^^

::

    This document describes the complete proposal for this project.
    
    What is the Objective ?
        * Improve Cython's compiler design, enabling the generation of code for Python 2.5 syntax.
        * Pave the way for future improvements and optimizations.
    
    What is Cython ? How it is related to Python?
         The Cython language makes writing C extensions, for the Python language, as easy as Python itself.
    
         The Cython Compiler generates C code that makes full use of the CPython API, making it easy
         to mix compiled and non-compiled code. It does not convert Python code to a pure C programs.
    
         Cython is based on the well-known Pyrex, but supports more cutting edge functionality
         and optimizations.
    
         Other solutions exist, although generated code is ugly and poorly optimized.
    
    What about the proposal ?
         The current Cython implementation has some shortcomings.
         After studying and reading Cython's design and Cython's enhancements suggested by its community,
         I propose to improve the design Cython's compiler by developing and integrating:
    
        * a new Parser
        * an Abstract Syntax Tree
        * a Flow Graph
    
        with the goal to enable the Cython compiler to correctly accept every Python 2.5 syntax-compliant code.
    
        The central idea in my design is the construction of an Abstract Syntax Tree from the input source.
        The benefit of this approach are further underlined by noticing that Python itself adopted it during the 2.4 -> 2.5 transition
        (see http://www.python.org/dev/peps/pep-0339/).
    
        (More in the "How it will be done?" section)
    
    Why the need of this project ? Why should be the project approved?
        * If we want to maintain Cython in the long term, this will needed.
        * The project would benefit the python, Cython and Open Source community in several ways
    
    What will the accomplished project deliver?
        * Ability to support the full Python 2.5 syntax.
        * Better reasoning about local variables for optimization and correctness.
        * Pave the way to support Python 3000 features.
    
    How it will be done ?
    
       Compilation from source code to C code involved two steps:
        1. Parse the source code into a parse tree (Compiler/Parser.py)
        2. Emit C code based on the parse tree (Compiler/Nodes.py Compiler/ExprNodes.py)
    
       This is not how a standard compiler works. The usual steps for compilation are:
    
       1. Parse source code into a parse tree (new Parser)
       2. Transform parse tree into an Abstract Syntax Tree (new Abstract Syntax Tree)
       3. Transform AST into a Control Flow Graph ( new Flow Graph)
       4. Emit C code based on the Control Flow Graph (Compiler/Nodes.py Compiler/ExprNodes.py)
    
       compare the current code for the 'if' stmt
    ----------------------------------------------------------------------------------

    def p_simple_expr(s):
        pos = s.position()
        expr = p_or_test(s)
        if s.sy == 'if':
            s.next()
            test = p_or_test(s)
            if s.sy == 'else':
                s.next()
                other = p_test(s)
                return ExprNodes.CondExprNode(pos, test=test, true_val=expr, false_val=other)
            else:
                s.error("Expected 'else'")
        else:
            return expr
    ----------------------------------------------------------------------------------

        to the new one
    ----------------------------------------------------------------------------------

    ast = parser.parse (source)
    ast.visit(AstVisitor())
    
    class AstVisitor:
        ...
        def visitIfStmt (self, node):
           node.test.accept (self)
           node.then.accept (self)
           node.else_.accept (self)
    
    ----------------------------------------------------------------------------------

    
        This is NOT a "from-scratch" implementation. I have done this before and many of
        the proposed ideas are have been already tested in CPython and pypy (another open source python compiler)
        (I know this, because I participated to a pypy sprint in 2006 and worked on an Ast peephole optimizer)
    
        By modifying and adapting existing open source code and leveraging from my
        experience, I shall accomplish this project in the available 12 weeks.
    
    How do you know that your project is feasible?
       During this week I spent time on the iirc Cython channel discussing with the Cython community about pros, cons, caveats and pitfalls
       of my proposal.
    
       With the objective to understand my idea
       To explore the entity of the project and getting an inside understanding of the written code, I started modifying the existing
       code, and writing some first tests.
    
       At the moment I have a working test in my local repository for a small subset of the above ideas
       see: http://wiki.Cython.org/enhancements/AutoGenParser/CythonVisitorTest
    
       To have a concrete idea of the amount of work to be done I wrote some documents describing the expected behavior
       http://wiki.Cython.org/enhancements/Ast/FlowGraph
       http://wiki.Cython.org/enhancements/Ast/Mutator
       http://wiki.Cython.org/enhancements/AutoGenParser
    
    What is the Project Estimate ?
    The schedule constraint is 12 Full Weeks.
    
    Ast: needs to port ~141 Classes
    
    Why Me ?
    
        1. I have done this before
        2. I am an experienced Python and C/C++ programmer
        3. I am competent about project's topic
        4. I am passionate
    
     1. I have done this before:
    
         Many of the ideas of the Flow Graph and the base code comes from the pypy project.
    
         I participated to the EuroPython Conference in Geneve 2006 pypy sprint,
         doing some work on the stackless back-end support.
         During the sprint I proposed to implement a peephole optimizer for the pypy Ast
         for evidence see http://codespeak.net/pipermail/pypy-svn/2006-July.txt search for "misto" (my nick)
    
     2. I am an experienced Python / C/C++ programmer
    
        Cython is written in python and I am 3+ years experienced python
        programmer. It involves the knowledge of C/C++ and I have it.
        I have experience in writing compilers.
    
     3. I am competent about project's topic
    
        I'm graduating with a master's degree in "Computer Science" from the University of Rome "La Sapienza".
        I am writing a thesis on "automatic code generation from dynamics language for high performance computers", where I dealt and
        studied many of the project pitfalls.
    
     4. I am passionate
    
        I presented a Talk at the first Python Conference in Italy
        Title: Python & C/C++/Java/.Net : How To
        http://www.pycon.it/pycon1/schedule/speaker/1/
        I described the preferred ways of integrating python with existing applications.
    
        I study the process of agile development with focus on the creative stage.
        I was speaker at the Italian Agile Day 2007 (http://www.agileday.it/index.php?page=speakers)
    
        and at the European Summer School of Agile Programming 2007
        with the Title: Software Creativity
        (http://essap.dicom.uninsubria.it/pmwiki.php?n=Main.FabrizioMiloSoftwareCreativity)
    
        and many other public conferences (Linux Day, BarCamp, Java Meetings, etc)
    
     5. I am passionate
    
        I am passionated and highly motivated to accomplish this project,
        have strong communication skills and an innate force to continue improve
        myself and the world.
    
    What is in it for the Python community ?
    
       1. Better usability: Faster prototyping, development and code re-use
       2. Better module support for the different Python API versions
       3. Easier porting for existing C code, meaning to the python community more extension to use and leverage from.
    
    What is in it for the Cython project ?
    
       1. New features could be implemented on top of it
       2. Ability to support the full Python 2.5 syntax.
       3. Better reasoning about local variables for optimization and correctness.
       4. Pave the way to support Python 3000 features.
       5. Performance: many well know optimizing techniques could be implemented, boosting extension speed execution
    
    What is in it for the Open Source community ?
    
      1. Easier way of integrating python with existing C/C++ applications
      2. C Programs could leverage from the power of python in a faster way
    
    What is in it for me?
    
       1. This work will be the base of my master's thesis on
          "automatic code generation from dynamics language for high performance computers"
       2. Have a better understanding of Cython and Python internals
       3. Improve my skill in optimizing python applications
       4. Learn more on Python and C / C++ integration
       5. Have fun with the community of Cython!
       6. Be sponsored by my favorite company! (Google)
    
    Conclusion:
        By supporting this project, we can safe a lot of time to many developers
    
    
    Note: for further detailed explanation read the detailed Description: http://wiki.cython.org/FabrizioM/soc2008
    
    References:
     www.cython.org
     www.python.org
     Pyrex: http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/
     For more on PyPy see : http://codespeak.net/pypy/dist/pypy/doc/home.html

Detailed description
^^^^^^^^^^^^^^^^^^^^

 This section is meant to be a detailed tecnical version of the submitted Soc proposal.
 Some content may be repeated.

Intro
^^^^^

The Python language has been demonstrated to be successful for
its extendibility and his clean C API, besides at its intuitive and simple syntax.
Many of the existing extension are developed using the C language and this can be error prone, which means tedious, which really means long development cycles or the rejection of developing the extension. Cython, as Pyrex before, focuses on this problem.

How will be implemented ?
^^^^^^^^^^^^^^^^^^^^^^^^^

 * Overview
 * The project is divided in three sub tasks:
  * Parser
  * Abstract Syntax Tree
  * Flow Graph

Overview
^^^^^^^^

  The use of an AST is an enormous advantage in the design of a compiler
  Recently, a similar process have already been adopted by the Python language itself, (http://www.python.org/dev/peps/pep-0339/)

As Python to do the same improvement with Cython:
That is creating an Abstract Syntax tree to manipulate, transform and then traverse to produce the output.
developers did with 2.4 to 2.5 I suggest
Instead the parse tree is converted to an abstract syntax tree
(or AST), and it is the abstract syntax tree that's traversed
to produce the bytecode. This project will not take the tree all the way to the code generating stage, but will pass it off to the rest of Cython for further processing.

Parser
^^^^^^

 Task:: Adapt existing implementation of python parsers to Cython:
 Goal:: The Parser is able to parse the full Cython Test Suite (~200 tests, ~4176 line of code)
 Estimated Time:: 1 - 2 weeks
 Description::
 * creating the grammar
 * parsing the grammar
 * The CPython 2.5 parser
 * The pypy parser
 Task Page:

I can adapt this from a previous experience in a pypy sprint (see further section: Why me?)
The parser will be generated from the standard Python grammar file, with additions for Cython keywords.

Abstract Syntax Tree
^^^^^^^^^^^^^^^^^^^^

 Task:: Use the Parser to generate an Abstract Syntax Visitor
 Goal:: The Visitor runs and passes the entire Python and Cython test Suites (~200 tests, ~4176 line of code)
 Estimated Time:: 3 - 6 weeks
 Description::
 Further informations:: http://wiki.Cython.org/enhancements/Ast/Mutator

Flow Graph
^^^^^^^^^^

 Task:: Adapt the Flow Model Implement a Builder from the AST
 Goal:: The FlowGraph Logic is able to resolve the Locals test
 Estimated Time:: 6+ weeks
 Description::
 Note this could not be achieved in time.
 Further Informations:: http://wiki.Cython.org/enhancements/Ast/FlowGraph

 The proposed model is largely inspired by Pypy's one.
 The main difference is how it will be assembled:
 Their implementation assembles the Flow Graph visiting the Source-Compiled Byte Code
 I will assemble it visiting the FunctionNode's AST.

Schedule
^^^^^^^^

http://wiki.Cython.org/FabrizioM/soc2008/Schedule

Conclusion
^^^^^^^^^^

I proposed the next action that the Cython project have to take in order to reach the goal of full supporting the
Python 2.5 syntax.
Three initial steps have been proposed:
 * implementing/adapting a new parser
 * implementing an Abstract Syntax Tree
 * implementing a Graph Flow for the parser

At the completion of the project many existing issues will be resolved:
 * Python 2.3 2.4 2.5 syntax parsing
 * Correct locals variable handling

which really means to the python and Cython community is that we can save a lot of time to many developers.

----

References:
www.cython.org
www.python.org
Pyrex http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/
Peephole optimizer http://www.python.org/workshops/1998-11/proceedings/papers/montanaro/montanaro.html
