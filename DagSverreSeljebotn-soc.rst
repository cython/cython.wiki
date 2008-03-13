This page is my proposed SoC application for Cython. If you are involved in me applying to SoC then feel free to edit directly without inserting name, I'll just inspect the wiki differences.

I might be wrong of making NumPy the primary vehicle rather than raw Cython features, however that is where interest has been highest for the end users so I took that approach.

Developing Cython for easy NumPy integration
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Abstract and motivation
^^^^^^^^^^^^^^^^^^^^^^^

I propose a project to work on improving several aspects of Cython (http://cython.org). Cython is a fork of the well-known Pyrex initiated by the SAGE project (http://sagemath.org). Cython's original purpose is to be a good tool for seamlessly wrapping C libraries into compiled Python modules, however support is added all the time to make it a good all-round Python compiler as well. Cython does not convert Python code to a pure C program, instead it generates C code that corresponds to CPython opcodes and makes full use of the CPython runtime environment, making it easy to mix compiled and non-compiled code.

The goal of this project is to improve Cython in a way that makes a better integration of NumPy (http://numpy.scipy.org/) with Cython possible, and to do that integration. In this way, adding improved NumPy support will be an advanced use-case that will both require some new and useful features added to Cython, and be a very important use-case in its own right.

NumPy is widely used for numerical calculations with Python, however one is for speed reasons restricted to higher-level operations that operate on thousands of numbers at the time. Often this is a good approach, but sometimes only a low-level for-loop will do the trick. Using for-loops within the Python interpreter is not an option for numerical computations for speed reasons, so the common approach is to implement the needed loops in C or FORTRAN instead. Cython can here provide an alternative, allowing one to write code operating in a full Python environment with all its conveniences and in a Python-like syntax, while achieving the speed of the equivalent C code. I believe the project should be attractive because most of the tools is already well developed and in production use -- this project will add a small finishing touch that have a big impact on usability.

My private motivation is that in my own university, Python is used as the introductory programming language, however the current culture is to put Python away and switch to C or FORTRAN for serious work later. As I'm going to do a master's degree involving numerical computations, it would be nice to have a more convenient tool available. Also I think from my experiences as an undergraduate that this could help with Python adoption as a generic numerical algorithms teaching tool, as one is often asked to implement numerical algorithms from scratch. The speed of Cython combined directly with the features of NumPy with the consistency and ease of use of Python is not something that is currently available anywhere, and I believe it has the potential to in time become a real killer-application of Python. [Too much boasting?]

The details
^^^^^^^^^^^

Ideally, accessing a NumPy array should be only a small step away from the world of Python for the end-user, all that should be needed is simply adding type information to the variables:

::

    # Listing 1
    import numpy
    
    def negative_grayscale_image(numpy.ndarray(numpy.uint8, 2) img):
      cdef int i, j
      for i in range(arr.shape[0]):
        for j in range(arr.shape[1]):
          img[i, j] = 255 - img[i, j]

The ultimate goal of this project is to develop Cython to the point that compiling this code efficiently is possible.

With a few syntactic changes this code will currently compile correctly with Cython, because Cython will generate equivalents to the Python opcodes when it doesn't know about the direct C behavior of a statement. However this is too inefficient for numerical calculations; what is needed is to generate code that accesses the memory buffer of NumPy directly.

This is not a very difficult problem in principle. In fact, it is already possible to generate a very efficient version of the above function using Cython, the problem is that the needed code has a high learning curve, is three times as long, and results in code that depends on NumPy internals (example of this (listing 2): http://wiki.cython.org/DagSverreSeljebotn/soc/codeexample).

A string-based preprocessor named PEX (not published) takes the approach of doing string-based preprocessing to get from something similar to listing 1, but e.g. using less natural curly braces to index the arrays, to listing 2. I plan to spend about one day studying what PEX has done so that I am sure I understand all the issues involved and don't reinvent the wheel.

Instead of a preprocessing approach, I believe Cython should be improved so that NumPy support can easily be added through the right declarations. The details can be found on a seperate page (http://wiki.cython.org/DagSverreSeljebotn/soc/details), here is a short summary of the kind of features I plan to add. Note however that this must be done in close cooperation with others in the Cython community, and that the feature-set might change. If this project is accepted I will attend a conference where Cython development will be in focus (http://wiki.sagemath.org/dev1), allowing me to discuss the issues face to face with the core Cython developers.

 * Extending the Cython parser and type system so that declaring parametrized types is possible, since the NumPy types needs parameters.
 * Implement type-wide operator overloading, so that types can specify custom C code to be generated when instances of given types are operated on. This includes support for the NumPy array indexing that must happen.
 * In a similar way, implement hooks for types to introduce custom code that is run when objects of the given type enters or leaves scope.
 * Currently the Cython native types and Python types live in seperate namespaces which is confusing to new users, make an effort to merge the two (optional).
 * Split the type analysis and type coercion phases in the compiler so that parse tree operations can be run in-between.

I have already contributed a patch to Cython that makes it possible to introduce new functionality through reasonably independent code tree transforms. The patch was well accepted in the community and will be very useful to most of these features. It will make it possible to introduce new functionality to Cython without breaking existing Cython code (http://wiki.cython.org/enhancements/parsetreetransforms).

About me
^^^^^^^^

I'm graduating with a bachelor's degree in "Mathematics, informatics and technology" from the University of Oslo this spring.

While I don't think knowing a language is important in itself, I do have lots of experience with both Python, C and C++. I also have experience with transforming XML through different approaches (Java and SAX, XSLT), which might provide some higher-level abstraction experience necessary for working with transforms towards the compiler code tree.

I have been having summer internships the last four summers for a company developing Norwegian language tools (http://nynodata.no), doing Java and C development. From there I got experience with test-driven development and thinking very consciously about code architecture

A few years ago I was one of five active developers for two years in an open source computer game project that failed miserably. In retrospect I believe this has been important because I learned a lot about what not to do there. Especially, I learned first-hand that releasing small improvements early and often is much more important than having an 100% elegant dream-solution that remains a dream.

In high school I was twice on the Norwegian team in the International Olympiad in Informatics (algorithm competition). I am currently the project administrator for a (successful) effort for running Linux on the Compaq EVO T20 thin client (http://open-evot20.sourceforge.net).
