
Towards Full Support of Python Syntax in Cython
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * Author Fabrizio Milo
[[TableOfContents(3)]]

Abstract
^^^^^^^^

Cython is a language that makes writing C extensions for the Python language as easy as Python itself, but it currently has some shortcomings.
I propose to improve the design of the Cython compiler by developing and integrating:

 * a new parser
 * an Abstract Syntax Tree
 * a Flow Graph.

This will allow full parsing of all valid Python 2.5 code (also facilitating an easier transition to Python 3000),
easier support of new features, and better reasoning about the code for optimizations.

End Abstract
^^^^^^^^^^^^

[The stuff below belongs in the body, and is already there]

The Python has been demonstrated to be successful for
its extendibility and his clean C API, besides at its intuitive and simple syntax.
Many of the existing extension are developed using the C language and this can be error prone, which means tedious, which really means long development cycles or the rejection of developing the extension. Cython, as Pyrex before, focuses on this problem.

The Cython project's vision is: "writing Python C extensions made as easy as Python itself"
with this mission: "To develop and maintain the Cython compiler, for the Cython language, that enable to express the required C/C++ semantic for fast C module extensions."

Studying the present Cython design and reading the Cython community suggested enhancement,
I propose to improve the design of the Cython compiler, by developing a new parser, an Abstract Syntax Tree and a Flow Graph,
with the goal to enable the Cython compiler to correctly transform every Python 2.5 syntax-compliant code.

The main motivations are:
 1. Ability to support the full Python 2.5 syntax.
 1. Better reasoning about local variables for optimization and correctness.
 1. Pave the way to support Python 3000 features.

The project would benefit the python, cython and OpenSource community in several ways:
 * Easier porting for existing C code, meaning to the python community more extension to use and leverage from.
 * Usability: Fast prototyping, code reuse
 * Performance, many well know optimizing techniques could be implemented, boosting extension speed execution
 * C Programs could leverage from the power of python in a faster way

The main deliverables will be: a new Parser + TestSuite, an AST + TestSuite, and a FlowGraph + TestSuite. Plus the required documentation

This is not a from-scratch implementation. [XXX right here you should mention your PyPy experience and that you have code from that experience] By modifying and adapting existing open source code and leveraging the author's experience it can be accomplished in the 12 weeks sponsored by this initiative.
If we want to maintain Cython in the long term this is the right way.

[XXX we have a table of contents at the top, and the proposal is short enough we don't need another one here]

Discussion
^^^^^^^^^^

This document describes the plan of the project and is composed of  the following sections:
 * Introduction:  What is Cython and how it is related to Python
 * Motivation:    Why should be done
 * Deliverables:   What will be done
 * How?:     How it will be done
 * Why Me ?  What qualifies me for this project

Intro
^^^^^

The Python programming Language (Python) has demonstrated successful for
its extendibility and his clean C API, as well as its intuitive and simple syntax.
Many of the existing extension are developed using the C language and this can be error prone, which means tedious, which really means long development cycles or the rejection of developing the extension. Cython, as Pyrex before, focuses on this problem.

The Cython Project
^^^^^^^^^^^^^^^^^^

[XXX I'd cut vision/mission, they don't flow well with the rest of the app (well, the mission doesn't flow at all)]
Vision:: writing Python C extensions made as easy as in Python.
Mission:: "To develop and maintain the Cython compiler, for the Cython language, that enable to express the required C/C++ semantic for fast C module extensions."

[XXX just put some references at the bottom, it's not big enough to have to number them]
The Cython language[1] makes writing C extensions, for the
Python language[2], as easy as Python itself. Cython is based on the
well-known Pyrex[3], but supports more cutting edge functionality
and optimizations.
The Cython Compiler generates C code that makes full use of the CPython API, making it easy to mix compiled and non-compiled code.
It does not convert Python code to a pure C programs.

Motivations
^^^^^^^^^^^

[XXX use list above]
Why this Project?
The existing implementation cannot support the full Python 2.5 syntax.
The existing design is unable to support some resolution case.
The existing design will require much more major efforts to support Python 3000 features.

Benefits
^^^^^^^^

[XXX kill this subsection]
DRAFT
This features will improve the use of Cython
will improve the use of Cython among the python community
helping porting legacy codes to Python
Other solutions exists, although produced code is ugly and poorly optimized

How will be implemented ?
^^^^^^^^^^^^^^^^^^^^^^^^^

 * Overview
 * The three Sub Tasks: The project is divided in 3 sub task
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
to produce the bytecode. [XXX added] This project will not take the tree all the way to the code generating stage, but will pass it off to the rest of Cython for further processing.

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

[XXX mention borrowing ideas from experience with PyPy]

Schedule
^^^^^^^^

http://wiki.Cython.org/FabrizioM/soc2008/Schedule

Why Me?
^^^^^^^

 * I have done this before
 * I am an experienced Python and C/C++ programmer
 * I am competent about project's topic
 * I am passionate

I have done this before
^^^^^^^^^^^^^^^^^^^^^^^

Much of the ideas and the base code comes from the pypy project.

I participated to the EuroPython Conference in Geneve 2006 pypy sprint,
doing some work on the stackless back-end support.
During the sprint I proposed to implement a peephole optimizer for the pypy Ast [10]
See http://codespeak.net/pipermail/pypy-svn/2006-July.txt search for "misto" (my nick)

I am an experienced Python / C/C++ programmer
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Cython is written in python and I am 3+ years experienced python
programmer. It involves the knowledge of C/C++ and I program a lot
I have experience in writing compilers.

I'm graduating with a master's degree in "Computer Science" from the University of Rome "La Sapienza".
I am writing a thesis on on stream computing for High Performance Computing.
I have already studied many of the issues.

I presented a Talk at the first Python Conference in Italy
Title: Python & C/C++/Java/.Net : How To
http://www.pycon.it/pycon1/schedule/speaker/1/

I study the process of agile development with focus on the creative stage.
I was speaker at the Italian Agile Day 2007 http://www.agileday.it/index.php?page=speakers
and at the European Summer School of Agile Programming 2007
with the Title: Software Creativity
http://essap.dicom.uninsubria.it/pmwiki.php?n=Main.FabrizioMiloSoftwareCreativity

and many more things:
 * http://www.communitydays.net/speakers/fabriziomilo.aspx (IronPython)

I am passionate
^^^^^^^^^^^^^^^

I am passionated and highly motivated to accomplish this project,
have strong communication skills and an innate force to continue improve
myself and the world.

Benefits
^^^^^^^^

What is in it for the Python community
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 1. Faster development
 1. Better module support for the different Python API versions

What is in it for the Cython project
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 1. New features could be implemented on top of it

What is in it for me?
^^^^^^^^^^^^^^^^^^^^^

 1. This work will be the base of my thesis on automatic parallel code generation from dynamics language.
 1. Better understanding of Cython and Python internals
 1. Grow skill in optimization python scripts
 1. Learn more on Python and C / C++ integration
 1. Have fun with the community of Cython!
 1. Being sponsored by my favorite company! (Google)

Status
^^^^^^

To explore the entity of the project and getting an inside
understanding of the written code, I started modifying the code,
and writing some first tests,
I have a working test in my local repository for a small subset of the above
http://wiki.Cython.org/enhancements/AutoGenParser/CythonVisitorTest

To have a concrete idea of the amount of work to be done I wrote some documents describing the expected behaviour
http://wiki.Cython.org/enhancements/Ast/FlowGraph
http://wiki.Cython.org/enhancements/AutoGenParser

Summary
^^^^^^^

[XXX most proposals don't have summaries]
I proposed the next action that the Cython project have to take in order to reach the goal of full supporting the
Python 2.5 syntax.
Three initial steps have been proposed:
 * implementing/adapting a new parser
 * implementing an Abstract Syntax Tree
 * implementing a Graph Flow for the parser

At the completion of the project many existing issues will be resolved:
 * Python 2.3 2.4 2.5 syntax parsing
 * Correct locals varaible handling

[XXX just a closing statement like this]
which really means to the python and Cython community is that we can save a lot of time to many developers.
----

References:
[1] www.cython.org
[2] www.python.org
[3] http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/
    http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/version/Doc/About.html
[10] http://www.python.org/workshops/1998-11/proceedings/papers/montanaro/montanaro.html

Google SOC Official Application
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Abstract
^^^^^^^^

::

    Cython is a language that makes writing C extensions for the Python language as easy as Python itself, but it currently has some shortcomings.
    Studying the present Cython design and reading the Cython community suggested enhancement, I propose to improve the design of the Cython compiler by developing and integrating:
    
        * a new parser
        * an Abstract Syntax Tree
        * a Flow Graph.
    
    with the goal to enable the Cython compiler to correctly accept every Python 2.5 syntax-compliant code.
    This will allow full parsing of all valid Python 2.5 code (also facilitating an easier transition to Python 3000), easier support of new features, and better reasoning about the code for optimizations.
    
    This is not a from-scratch implementation. By modifying and adapting existing open source code and leveraging the author's experience it can be accomplished in the 12 weeks sponsored by this initiative.
    If we want to maintain Cython in the long term this is the right way.

Detailed Description
^^^^^^^^^^^^^^^^^^^^

::

    
    Summer of code Proposal:
    
    Synopsis:
    
    The idea: Cython support for Python 2.5 and 3000
    
    
    Benefits: Fast prototyping, C testing and more, Improved speed and features, code reuse
    
    Discussion
    
    This document is composed of  the following sections:
    The Objective: What are the goals to achieve
    What:	       What will be done
    Why:	       Why should be selected
    How:	       How it will be done
    
    The Objective:
        I will implement the machinery needed for Cython to accept all [XXX this would be cool, but I bet it'd take more than 12 weeks -> handle the generation of code for] Python 2.5 syntax. I will also pave the way for future improvements and optimizations.
    
    What is Cython:
         The Cython language makes writing C extensions, for the
         Python language, as easy as Python itself. Cython is based on the
         well-known Pyrex, but supports more cutting edge functionality
         and optimizations.
    
         [Scope]
         The project is defines Major Improvements in the Cython
         Codebase, some modules must be updated, others have to be created from scratch
    
         [What have been allready done]
         To explore the entity of the project and getting an inside
         understanding of the written code, I started modifyng the code,
         and writing some first tests, (a patch of the modified part is
         published at [4])
    
    Why?
         This features will improve the use of cython
         will improve the use of cython among the python community
         helping porting legacy codes to Python
         Other solutions exists, although produced code is ugly
         and poorly optimized
    
    Why Me?
        Cython is writteng in python amd I am 3+ experienced python
        programmer it involves the knowledge of C/C++ and I program a lot
        I have a experience in writing Compilers, I partecipated to
        pypy sprints and did examples with the spark compiler.
    
        I am appasionate and highly motivated to accomplish this project,
        have good communication skills and an innate to continue improve
        myself and the world.
    
    Benefits:
         [What is in it for the comunity?]
    	  - faster developement
    
    	  [What is in it for me?]
    	  - Better understanding of Cython and Python internals
    	  - Grow skill in optimization python scripts
    	  - Learn more on Python and C / C++ integration
    	  - Have fun with the community of cython!
    	  - Being sponsored by my favourite company! (Google)
    
         If you want more insights read: http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/version/Doc/About.html
    
    How:
    	As Python to do the same improvement with Cython:
    	That is creating an Abstract Syntax tree to manipulate, transform and then traverse to produce the output.
    
    	developers did with 2.4 to 2.5 I suggest
    	Instead the parse tree is converted to an abstract syntax tree
    	(or AST), and it is the abstract syntax tree that's traversed
    	to produce the bytecode
    
    	Generating a Python Parser: I can adapt this from a previous experience in a pypy sprint
    
    
    Schedule:
    	Weeks?
    	Task ?
    	Estimation 4 months?\
    
    May 26:
    
        * Students begin coding for their GSoC projects;
        * Google begins issuing initial student payments provided tax forms are on file and students are in good standing with their communities.
    
        Interim Period: July 7: 	Mentors give students a helping hand and guidance on their projects.
        July 14:	Mentors and students can begin submitting mid-term evaluations.
        August 11:
    
    Summary:
    	By supporting this project, we can safe a lot of time to many developers
    
    References:
     www.cython.org
     www.python.org
     http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/
     link to the patches TODO
    
    
    

