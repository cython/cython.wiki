This page is my proposed SoC application for Cython. If you are involved in me applying to SoC then feel free to edit directly without inserting name, I'll just inspect the wiki differences.

I might be wrong of making NumPy the primary vehicle rather than raw Cython features, however that is where interest has been highest for the end users so I took that approach.

Abstract and motivation
^^^^^^^^^^^^^^^^^^^^^^^

I propose a project to improve the user experience of Python when used in the area of numerical computations. The plan is to make a better integration between NumPy (http://scipy.org) and Cython (http://cython.org), both already successful projects.

NumPy is widely used for numerical calculations with Python, however one is for speed reasons restricted to higher-level operations that operate on thousands of numbers at the time. Often this is a good approach, but sometimes only a low-level for-loop will do the  trick. Using for-loops within the Python interpreter is not an option for numerical computations for speed reasons, so the common approach is to implement the needed loops in C or FORTRAN instead.

Cython can here provide an alternative to wrapping C and FORTRAN, allowing one to write code operating in a full Python environment with all its conveniences and in a Python-like syntax. The proposed project removes a final barrier in the usability of the Python/Cython/NumPy combination. I believe the project should be attractive because most of the tools is already well developed and in production use -- this project will add a small finishing touch that have a big impact on usability.

My private motivation is that in my own university, Python is used as the introductory programming language, however the current culture is to put Python away and switch to C or FORTRAN for serious work later. As I'm going to do a master's degree involving numerical computations, I would like to have a more convenient solution available. As I plan to use this project as a tool for my master's thesis work I have good motivation for making it work and stay involved later.

Also I see that to introductory students this project can be especially useful since one is often asked to program low-level numerical algorithms oneself rather than relying on library functions, so this could help with Python adoption for that target audience.

The details
^^^^^^^^^^^

NumPy arrays can currently be accessed just like in Python using Cython, however there's an unacceptable speed penalty because every access happens through the Python runtime environment. From Cython it is in addition possible to access the underlying C data-structure of the NumPy objects, and then the code becomes as fast as the pure C equivalent. The problem with this is that there's a steep learning curve and that one has to access NumPy implementation internals. The following code is valid in current Cython and will result in fast, natively compiled C code:

::

    def negative_grayscale_image(c_numpy.ndarray img):
      assert img.nd == 2 and img.dtype == numpy.dtype(numpy.uint8)
      cdef int di, dj, i, j
      di = arr.strides[0]/sizeof(c_numpy.npy_uint8)
      dj = arr.strides[1]/sizeof(c_numpy.npy_uint8)
      cdef c_numpy.npy_uint8* buf = <c_numpy.npy_uint8*>img.data
      for i in range(arr.shape[0]):
        for j in range(arr.shape[1]):
          buf[i * di + j * dj] = 255 - buf[i * di + j * dj]

Clearly, this can be done better. The goal of this project is make Cython and NumPy play together nicely enough so that a variation of the following code snippet compile with Cython to efficient code:

::

    def negative_grayscale_image(numpy.ndarray(numpy.uint8, 2) img):
      cdef int i, j
      for i in range(arr.shape[0]):
        for j in range(arr.shape[1]):
          img[i, j] = 255 - img[i, j]

There is a 1:1 correspondance between the two snippets and this is therefore not that difficult in principle.

The Cython community has expressed some desire to later implement automatic type inference, making it possible to express the code above in normal Python syntax. While type inference is definitely outside the scope, the implementation must be clean enough that NumPy will continue to work with future efforts in this direction. In effect, native support must be built in the Cython compiler rather than using a preprocessor.

Strategy
^^^^^^^^

I have already contributed a patch to Cython that makes it possible to introduce pluggable code tree transforms in different compiler phases without affecting the existing operations of the compiler. The patch was well accepted in the community and will be the foundation of this project. It will make it possible to introduce new functionality to Cython without breaking existing Cython code. (http://wiki.cython.org/enhancements/parsetreetransforms)

It is possible to simply do the rewrite scetched above using a NumPy-specific plugin doing the necesarry transform of the parsed code tree, and this will be the approach taken for a quick, initial prototype. This will make me understand any subtleties involved. I expect that writing this should be possible in two to three weeks.

The problem with this initial approach is that it will contain a lot of "magic" applying only to the numpy types -- as a generic Python compilation tool, Cython should aim for easy custom code-generation for all libraries and promote code reuse between them, rather than require a full-blown Cython-specific plugin written for each.

So what I plan to do after the initial implementation is to refactor it one transform after another. For instance, generic support for specifying the behavior of the [] operator would be better than doing a magic rewrite only for the NumPy type -- my work can then be used by others for accessing standard C++ containers as well (also a missing feature in Cython). It is difficult to say exactly how long each of these steps will take; the important thing is that this process of refactoring the functionality in the prototype can be aborted at any time while leaving the code in a working state.

Each step in the development can be defined by a code snippet that one should be able to compile in Cython, making test-driven development easy.

While I will strive to write reuseable code, I am conscious about the trap of guessing too early what future use of the code will demand from it. Therefore I will make sure that the needs of NumPy integration "pull" my code design through, rather than "pushing" through a code design that I think can be assembled into NumPy support.

About Cython
^^^^^^^^^^^^

Cython is a fork of the well-known Pyrex initiated by the SAGE project (http://sagemath.org). It's original purpose is to be a good tool for seamlessly wrapping code compiled in C into compiled Python modules, however support is added all the time to make it a good all-round Python compiler as well.

What especially appeals to me about the Cython philosophy is that it doesn't try to convert pure Python to pure C, instead it has a default behavior of using the C equivalents of the Python opcodes that would have been generated, making it easy to make full use of the Python runtime environment and go in and out between compiled and non-compiled code. Once this principle is in place, it is possible to optimize performance more by translating a few well-known patterns to pure C (this project is a good example), and do it one optimization at the time after Cython has been adopted for regular use.

About me
^^^^^^^^

I'm graduating with a bachelor's degree in "Mathematics, informatics and technology" from the University of Oslo this spring.

While I don't think knowing a language is important in itself, I do have lots of experience with both Python, C and C++. I also have experience with transforming XML through different approaches (Java and SAX, XSLT), which might provide some higher-level abstraction experience necessary for working with transforms towards the compiler code tree.

I have been having summer internships the last four summers for a company developing Norwegian language tools (http://nynodata.no), doing Java and C development. From there I got experience with test-driven development and thinking very consciously about code architecture

A few years ago I was one of five active developers for two years in an open source computer game project that failed miserably. In retrospect I believe this has been important because I learned a lot about what not to do there. Especially, I learned first-hand that releasing small improvements early and often is much more important than having an 100% elegant dream-solution that remains a dream.

In high school I was twice on the Norwegian team in the International Olympiad in Informatics (algorithm competition). I am currently the project administrator for a (successful) effort for running Linux on the Compaq EVO T20 thin client (http://open-evot20.sourceforge.net).
