
Towards Full Support of Python Syntax in Cython
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * Author Fabrizio Milo
[[TableOfContents(3)]]

Abstract
^^^^^^^^

Cython is a language that makes writing C extensions for the Python language as easy as Python itself.
The existing implementation cannot support the full Python 2.5 syntax. Cython
Builds the transformation tree during the parsing phase.

Vision:: Cython can transform the full Python 2.5 syntax correctly

This project defines three steps that the design of Cython must accomplish to evolve further.

Actions::
 :: add Abstract Syntax Tree support to Cython
 :: add Flow Graph support to Cython

Benefits::
  Fast prototyping, C testing and more, Improved speed and features, code reuse
  More easy porting for the python community

Discussion
^^^^^^^^^^

This document describes the plan of the project and is composed of  the following sections:
 * The Objective: What are the goals to achieve
 * Why?:     Why should be done
 * What?:     What will be done
 * How?:     How it will be done
 * Why Me ?  What qualifies me for this project

What is Cython ?
^^^^^^^^^^^^^^^^

The Cython language[1] makes writing C extensions, for the
Python language[2], as easy as Python itself. Cython is based on the
well-known Pyrex[3], but supports more cutting edge functionality
and optimizations.

Vision:: Cython can transform the full Python 2.5 syntax correctly

Why this Project?
^^^^^^^^^^^^^^^^^

DRAFT
The use of an AST is an enormous advantage in the design of a compiler
This claim is supported by the same Python2.5 community http://www.python.org/dev/peps/pep-0339/

This features will improve the use of cython
will improve the use of cython among the python community
helping porting legacy codes to Python
Other solutions exists, although produced code is ugly and poorly optimized

How ?
^^^^^

 * Overview
 * The three Sub Tasks: The project is divided in 3 sub task
  * Parser
  * Abstract Syntax Tree
  * Flow Graph

Overview
^^^^^^^^

As Python to do the same improvement with Cython:
That is creating an Abstract Syntax tree to manipulate, transform and then traverse to produce the output.
developers did with 2.4 to 2.5 I suggest
Instead the parse tree is converted to an abstract syntax tree
(or AST), and it is the abstract syntax tree that's traversed
to produce the bytecode
Generating a Python Parser: I can adapt this from a previous experience in a pypy sprint (see further section: Why me?)

Parser
^^^^^^

 Task:: Adapt existing implementation of python parsers to Cython :
 Goal:: The Parser is able to parse the full Cython Test Suite (~200 tests, ~4176 line of code)
 Estimated Time:: 1 - 2 weeks
 Description::
 * creating the grammar
 * parsing the grammar
 * The CPython 2.5 parser
 * The pypy parser
 Task Page:

Abstract Syntax Tree
^^^^^^^^^^^^^^^^^^^^

 Task: Use the Parser to generate an Abstract Syntax Visitor
 Goal:: The Visitor runs and passes the entire test Suite (~200 tests, ~4176 line of code)
 Estimated Time:: 3 - 6 weeks
 Description::
 Further information http://wiki.cython.org/enhancements/Ast/Mutator

Flow Graph
^^^^^^^^^^

 Task:: Adapt the Flow Model Implement a Builder from the AST
 Goal:: The FlowGraph Logic is able to resolve the Locals test
 Estimated Time:: 6+ weeks
 Description::
 Note this could not be achieved in time.

 Further Information:http://wiki.cython.org/enhancements/Ast/FlowGraph

Schedule
^^^^^^^^

Why Me?
^^^^^^^

* I have done this before
* I am an experienced Python / C/C++ programmer
* I am competent about project's topic
* I am passionate

I have done this before
^^^^^^^^^^^^^^^^^^^^^^^

Much of the ideas and the base code comes from the pypy project.

I participated to the EuroPython Conference in Geneve 2006 pypy sprint,
doing some work on the stackless back-end support.
During the sprint I proposed to implement a peephole optimizer for the pypy Ast [10]
For evidence http://codespeak.net/pipermail/pypy-svn/2006-July.txt search for "misto" (my nick)

I am an experienced Python / C/C++ programmer
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Cython is written in python and I am 3+ experienced python
programmer. It involves the knowledge of C/C++ and I program a lot
I have experience in writing compilers,

I am writing a thesis on on stream computing for High Performance Computing (Cell Be)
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

What is in it for the community
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 1. faster development

What is in it for me?
^^^^^^^^^^^^^^^^^^^^^

1. This work will be the base of my thesis on automatic parallel code generation from dynamics language.
1. Better understanding of Cython and Python internals
1. Grow skill in optimization python scripts
1. Learn more on Python and C / C++ integration
1. Have fun with the community of cython!
1. Being sponsored by my favorite company! (Google)

Status
^^^^^^

To explore the entity of the project and getting an inside
understanding of the written code, I started modifying the code,
and writing some first tests,
I have a working test in my local repository for a small subset of the above
http://wiki.cython.org/enhancements/AutoGenParser/CythonVisitorTest

To have a concrete idea of the amount of work to be done I wrote some documents describing the expected behaviour
http://wiki.cython.org/enhancements/Ast/FlowGraph
http://wiki.cython.org/enhancements/AutoGenParser

Schedule:
	Weeks?
	Task ?
	Estimation 4 months?

May 26:

    * Students begin coding for their GSoC projects;
    * Google begins issuing initial student payments provided tax forms are on file and students are in good standing with their communities.

    Interim Period: July 7: 	Mentors give students a helping hand and guidance on their projects.
    July 14:	Mentors and students can begin submitting mid-term evaluations.
    August 11:

Summary
^^^^^^^

I proposed the next action that the cython project have to take in order to reach the goal of full supporting the
Python 2.5 syntax.
Three initial steps have been proposed:
 * implementing/adapting a new parser
 * implementing an Abstract Syntax Tree
 * implementing a Graph Flow for the parser

At the completion of the project many existing issues will be resolved:
 * Python 2.3 2.4 2.5 syntax parsing
 *
Locals

which really means to the python and cython community is that we can save a lot of time to many developers.
----

References:
[1] www.cython.org
[2] www.python.org
[3] http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/
    http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/version/Doc/About.html
[10] http://www.python.org/workshops/1998-11/proceedings/papers/montanaro/montanaro.html
