##master-page:HomepageTemplate
#format wiki
#language en

Arthur de Souza Ribeiro's Page
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

----

Cython's Google Summer of Code Proposal
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**Project Title:** Reimplement C modules in CPython's standard library in Cython.

**Student:** Arthur de Souza Ribeiro

**Organization:** Python Software Foundation

Abstract
^^^^^^^^

Cython is a language that makes writing C extensions for the Python language as easy as Python itself. The Cython language is very close to the Python language, but Cython additionally supports calling C functions and declaring C types on variables and class attributes. This allows the compiler to generate very efficient C code from Cython code. This makes Cython the ideal language for wrapping external C libraries, and for fast C modules that speed up the execution of Python code.

CPython's code is actually hard to maintain and hard to read, in this context and having all the powerfull of Cython, the core idea of the project is to rewrite modules in CPython's standard library in Cython that are currently written in C, simplifying the implementation to make it easier for CPython developers to maintain their code base and to try to make the modules even faster than they are to show off Cython's optimisation capabilities.

Project Goals
^^^^^^^^^^^^^

Under construction

Roadmap
^^^^^^^

I'm already programming in Cython, so, I won't have to spend so much time learning language specification. So, I hope to start the project before the start of the program.

- 1st Milestone (April 26th to May 23rd)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

In the first week of this milestone I want to keep in contact to my mentor to define strategies that are going to be adopted in the project. By the time I do this, I wonder to take a more deep study about CPython's API.

After that, I don't need a big study period to get familiar with cython things, so, I want implement Python's cmathmodule creating unit tests for the code that it was rewritten.

- 2nd Milestone (May 24th to July 15th)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

In this milestone, I want to continue the work done in the first one, but, now I'm going to rewrite Python's itertools module.

In the first week of the project, I want to profile the code created in the first milestone for cmathmodule to see how better the code got after it was written in Cython. In the following weeks I want to rewrite itertools module, create unit tests and profile it. In this milestone I want to start the rewrite of functools module too.

- Final Milestone (May 24th to July 15th)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

In the final milestone I want to finish the rewrite process of functools module, create unit tests and profile it. After doing this I want to integrate the created Cython code to Python's one generating a release of Python 3.2 that have Cython modules written in it.

Progress
^^^^^^^^

Project's progress will be reported weekly in my blog [1]. If allowed, I may put some tips of Cython (implementation details) to users that I might be using in the GSoC project too.

Who am I?
^^^^^^^^^

My name is Arthur de Souza Ribeiro and I'm a fourth-year student of Computer Science in Federal University of Campina Grande, Brazil. I'm a python programmer and have good knowledge of other languages too, like Java, C, C++, Qt, Grails and ActionScript .

I've already participated of other open source projects, like BRisa UPnP framework[2], that has a version written in Python and other in Qt. Beyond this project, I've worked in projects that involves Python for S60 (Symbian OS nokia cellphones) and porting python applications to maemo devices, like Nokia N800. Also realized another activities like Web Programming, and applications that interact with Twitter Platform. I'm experienced with SVN, Mercurial and GIT, I also have good knowledge of database systems.

Contact Info
^^^^^^^^^^^^

Email: <<MailTo(arthurdesribeiro AT SPAMFREE gmail.com DOT com)>>

Blog: http://arthursribeiro.blogspot.com

Freenode: arthursribeiro

References
^^^^^^^^^^

[1] - http://arthursribeiro.blogspot.com/
[2] - https://garage.maemo.org/projects/brisa/

----

Email: <<MailTo(arthurdesribeiro AT SPAMFREE gmail.com DOT com)>>

----

CategoryHomepage
