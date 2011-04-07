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

CPython's code is actually hard to maintain and hard to read, in this context and having all the powerfull of Cython, the core idea of the project is to rewrite modules in CPython's standard library in Cython that are currently written in C, simplifying the implementation to make it easier for CPython developers to maintain their code base and to try to make the modules even faster than they are to illustrate Cython's optimisation capabilities.

Project Goals
^^^^^^^^^^^^^

The main project goals are to rewrite C modules in standard CPython's library in Cython and try to make the modules even faster than they are to show off Cython's optimisation capabilities. To fit Google Summer of Code period, I decided to rewrite three modules: cmathmodule, itertools and functools.

To rewrite CPython's module, you have to see what header the C files use and remove all the configuration code that are inside it. Cython makes things very simpler, because it is very similar to Python, creating short and powerfull libraries to be used in the code.

To implement the modules in Cython and test if they are correct, I'm intending to write the cython code, generate the .so, but not integrate to CPython in the moment, first, I'd like to test the module to see if it is implemented correctly, for example:

In Python, there is a C module called *_math.c*, one function that belongs to this module is:

::

    double
    _Py_asinh(double x)
    {
        double w;
        double absx = fabs(x);
    
        if (Py_IS_NAN(x) || Py_IS_INFINITY(x)) {
            return x+x;
        }
        if (absx < two_pow_m28) {           /* |x| < 2**-28 */
            return x;                       /* return x inexact except 0 */
        }
        if (absx > two_pow_p28) {           /* |x| > 2**28 */
            w = log(absx)+ln2;
        }
        else if (absx > 2.0) {              /* 2 < |x| < 2**28 */
            w = log(2.0*absx + 1.0 / (sqrt(x*x + 1.0) + absx));
        }
        else {                              /* 2**-28 <= |x| < 2= */
            double t = x*x;
            w = m_log1p(absx + t / (1.0 + sqrt(1.0 + t)));
        }
        return copysign(w, x);
    
    }
    

this Function after reimplemented in Cython is:

::

    cpdef double asinh(double x):
        cdef double w, absx
        absx = fabs(x)
    
        if Py_IS_NAN(x) or Py_IS_INFINITY(x):
            return x+x
        if absx < two_pow_m28:
            return x
        if absx > two_pow_p28:
            w = log(absx)+ln2
        elif absx > 2.0:
            w = log(2.0*absx + 1.0 / (sqrt(x*x + 1.0) + absx))
        else:
            t = x*x;
            w = log1p(absx + t / (1.0 + sqrt(1.0 + t)));
        return copysign(w, x);

After generated the library files, I'm intending to test it in Python (as I said) the process would be like this:

::

    import unittest
    import cython_generated
    import math
    
    class TestCythonFunctions(unittest.TestCase):
    
        def test_asinh(self):
            self.assertEqual(cython_generated.asinh(10), math.asinh(10))
    	self.assertEqual(cython_generated.asinh(0.5), math.asinh(0.5))
    
    if __name__ == '__main__':
        unittest.main()

After testing exhaustively I assume the function is reimplemented correctly and mark it as it can be published to CPython's code.

Another activity that I'm intending to do is to profile the code that I created, this is going to be very useful because we measure how efficient the code is, and whether it is meeting expectations.

The process described above that I started to do with math module, I intend to do with itertools and functools too. After doing this to these modules, I complete the goals of the project to Google Summer of Code 2011.

Roadmap
^^^^^^^

I'm already programming in Cython, so, I won't have to spend so much time learning language specification. So, I hope to start the project before the start of the program.

- 1st Milestone (April 26th to May 23rd)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

In the first week of this milestone I want to stay in contact with my mentor to define strategies that are going to be adopted in the project. By the time I do this, I wonder to take a more deep study about CPython's API.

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

Project's progress will be reported weekly in my blog [1]. If allowed, I intend to put some tips of Cython (implementation details) to users that I might be using in the GSoC project too.

Why me?
^^^^^^^

I am a very dedicated and motivated developer and have a good knowledge of Python language, as well as a good knowledge of C language too. I'm a person that really likes challenges and I'm really looking forward to work hard on this project. I already started rewriting some code to understand how work is going to be done and consequently got in contact with Cython too. I'm very excited to contribute with Cython community not only in Google Summer of Code, but, after it too.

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

Email: <<MailTo(arthurdesribeiro AT gmail.com DOT com)>>

----

CategoryHomepage
