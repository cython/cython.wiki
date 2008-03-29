
Developing Cython for easy NumPy integration
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Overview and motivation
^^^^^^^^^^^^^^^^^^^^^^^

I propose a project to work on improving several aspects of Cython (http://cython.org). Cython is a fork of the well-known Pyrex initiated by the SAGE project (http://sagemath.org). Cython's original purpose is to be a good tool for seamlessly wrapping C libraries into compiled Python modules, however support is added all the time to make it a good all-round Python compiler as well. Cython does not convert Python code to a pure C program, instead it generates C code that makes full use of the CPython libraries and runtime environment, making it easy to mix compiled and non-compiled code.

The goal of this project is to improve Cython so that is it possible to cleanly integrate NumPy in a better way (http://numpy.scipy.org/). Improved NumPy support is an important goal in its own right, while at the same time improved NumPy support will be an advanced use-case that can help drive Cython development forward.

NumPy is widely used for numerical calculations with Python, however one is for speed reasons restricted to higher-level operations that operate on thousands of numbers at the time. Often this is a good approach, but sometimes only a low-level for-loop will do the trick. Using for-loops within the Python interpreter is not an option for numerical computations for speed reasons, so the common approach is to implement the needed loops in C or FORTRAN instead. Cython can here provide an alternative, allowing one to write code operating in a full Python environment with all its conveniences and in a Python-like syntax, while achieving the speed of the equivalent C code. I believe the project should be attractive because most of the tools is already well developed and in production use -- this project will add a small finishing touch that have a big impact on usability.

My private motivation is that in my own university, Python is used as the introductory programming language, however the current culture is to put Python away and switch to C or FORTRAN for serious work later. As I'm going to do a master's degree involving numerical computations, it would be nice to have a more convenient tool available. Also I think from my experiences as an undergraduate that this could help with Python adoption as a generic numerical algorithms teaching tool.

Details
^^^^^^^

The goal of the project is that it should be easy for Python and NumPy users to write fast for-loop calculations by writing Cython code that, with the exception of added type information, closely resembles the Python code they are used to. Example:

::

    import numpy
    
    def negative_grayscale_image(numpy.ndarray(numpy.uint8, 2) img):
      cdef int i, j
      for i in range(arr.shape[0]):
        for j in range(arr.shape[1]):
          img[i, j] = 255 - img[i, j]

A draft of the wanted functionality for NumPy integration can be found here: http://wiki.cython.org/enhancements/numpy

The above code will, with a few modifications, compile in the current Cython. However it will access the array data through NumPy's generic Python interface, making it too slow. NumPy can also be accessed by it's inner C interface from Cython, which gives the necesarry speed but at the cost of a steeper learning curve and code that is much less convenient and harder to maintain (further details on the page linked to above). By improving Cython in a few areas it will be possible to offer the convenience of the former approach with the performance of the latter.

Cython access to C libraries (including Python extensions written in C) is normally added by writing "pxd"-files. These files are analogous to C header files and declares the types, functions and structures that should be made available from the C library. The plan is to add features to Cython so that efficient and convenient NumPy support can be provided entirely through writing a NumPy pxd file. This approach will make sure that any work that goes into NumPy support can equally benefit other, similar libraries.

Detailed implementation plan:

http://wiki.cython.org/DagSverreSeljebotn/soc/details

In short, it involves implementing a few features similar to C++ (but with a Cython twist): Parametrized types, inlineable code in pxd "header" files, and simple template support. While the features might seem many, they are all restricted in scope: Rather than e.g. trying to craft the perfect template system, only the kind of templates that are neeed and wanted now will be supported, making it easier to complete the project and allowing the actual needs to drive Cython development, rather than spending time polishing and adding extras that might never be used. Thus for instance class templates, which might be nice to have, are left out since they are not needed now.

The implementation plan scetches a few different options that can be taken depending on how quickly development goes. In the main plan, a working implementation with suboptimal performance will be achieved first, and then an optional step afterwards is to introduce generic Cython features that will optimize the performance.

None of the added features should impact Cython backwards-compatability at all. Regression testing will be done by checking that the Cython compiler produces the exact same result as before when compiling existing Cython code (compiling the Cython code within the SAGE project will provde a very good test-case). Most of the new features can be tested by making a small code snippet testing the feature in isolation, and I plan to write such isolated tests for all new features.

About me
^^^^^^^^

I'm graduating with a bachelor's degree in "Mathematics, informatics and technology" from the University of Oslo this spring.

I have experience with both Python, C and C++. I also have experience with transforming XML through different approaches (Java and SAX, XSLT), which might provide some higher-level abstraction experience necessary for working with transforms towards the compiler code tree. I believe I have the necesarry knowledge of algorithms etc. for this project.

The previous four summers I've had summer internships for a company developing Norwegian language tools (http://nynodata.no), doing Java and C development. From there I got experience with test-driven development and thinking very consciously about code architecture.

A few years ago I was one of five active developers for two years in an open source computer game project (using C++ with heavy use of all features like templates etc.) that failed miserably. In retrospect I believe this has been important because I learned a lot about what not to do there. Especially, I learned first-hand that releasing small improvements early and often is much more important than having an 100% polished dream-solution.

In high school I was twice on the Norwegian team in the International Olympiad in Informatics (algorithm competition). I am currently the project administrator for a (successful) effort for running Linux on the Compaq EVO T20 thin client (http://open-evot20.sourceforge.net).
