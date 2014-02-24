
Cython: C-Extensions for Python, Wiki
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This is a wiki for anything related to the [[Cython|http://www.cython.org|Cython]] or [[Pyrex|http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/|Pyrex]] projects.

**[[Cython|http://www.cython.org|Cython]]** is a language that makes writing C extensions for the Python language as easy as Python itself.

**Cython** is based on the well-known [[Pyrex|http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/|Pyrex]], but supports more cutting edge functionality and optimizations.

Development of Cython is partly motivated by the needs of [[SAGE|http://www.sagemath.org|SAGE]].

See our proposals for the [[Google Summer of Code 2011|GSoC2011|Google Summer of Code 2011]].

----

Quick Links
^^^^^^^^^^^

 * [[ The Cython FAQ|FAQ| The Cython FAQ]]
 * [[ Release History|ReleaseHistory| Release History]] and older versions.
 * [[Documentation|http://docs.cython.org/|Documentation]]
 * [[Example|examples/mandelbrot|Example]] (Mandelbrot fractal)
 * [[Bug and Feature Tracker|http://trac.cython.org/cython_trac/|Bug and Feature Tracker]]
 * [[Mercurial Repository|http://hg.cython.org/|Mercurial Repository]] (and [[Change Log|http://hg.cython.org/cython|Change Log]])
 * [[ Differences between Cython and Pyrex|DifferencesFromPyrex| Differences between Cython and Pyrex]]
 * [[Unsupported Python features|https://github.com/cython/cython/blob/master/docs/src/userguide/limitations.rst|Unsupported Python features]] (aka TODO list)
 * [[ Hacker-Guide: How to work on the Cython compiler itself|HackerGuide| Hacker-Guide: How to work on the Cython compiler itself]]
 * [[ Enhancement proposals|enhancements| Enhancement proposals]] (CEPs)
 * [[ Projects using Cython|projects| Projects using Cython]]
 * [[ Comparison with SWIG|SWIG| Comparison with SWIG]]
 * [[Automatic .pxd/.pyx generation|AutoPxd|Automatic .pxd/.pyx generation]] from C or C++ header files.

Cython Installers
-----------------

 * [[PyPi|http://pypi.python.org/pypi/Cython/|PyPi]] via ``easy_install`` or pip
 * [[Gentoo Ebuild|http://bugs.gentoo.org/show_bug.cgi?id=191407|Gentoo Ebuild]] (very old)
 * [[Debian package|http://packages.debian.org/sid/cython|Debian package]] (not always up to date)
 * [[ Installing Cython on Windows|InstallingOnWindows| Installing Cython on Windows]]



Tips and Tricks
---------------

 * [[Getting started|http://docs.cython.org/src/quickstart/index.html|Getting started]]
 * [[ Using early binding techniques to improve speed|EarlyBindingForSpeed| Using early binding techniques to improve speed]]
 * [[ Writing Cython programs in pure Python|http://docs.cython.org/src/tutorial/pure.html| Writing Cython programs in pure Python]]
 * [[ Helpful notes for wrapping C++ APIs|WrappingCPlusPlus| Helpful notes for wrapping C++ APIs]]
 * [[ Discussion of all the options how to wrap C/C++ code to Python|WrappingCorCpp| Discussion of all the options how to wrap C/C++ code to Python]]
 * [[WritingFastPyrexCode|http://www.sagemath.org:9001/WritingFastPyrexCode|WritingFastPyrexCode]]
 * [[ Successful creation of a hierarchy of modules in a package|PackageHierarchy| Successful creation of a hierarchy of modules in a package]]
 * [[ One method for source-level debugging|DebuggingTechniques| One method for source-level debugging]]
 * [[ Dynamic Memory Allocation (malloc, realloc, free)| https://github.com/cython/cython/blob/master/docs/src/tutorial/memory_allocation.rst| Dynamic Memory Allocation (malloc, realloc, free)]]
 * [[Profiling]]
 * [[ Building a Windows Installer|BuildingWindowsInstaller| Building a Windows Installer]]
 * [[Embedding Python|EmbeddingCython|Embedding Python]] to create standalone Cython programs.
 * [[List Subclass Example|ListExample|List Subclass Example]] Adding mathematical operations to subclassed built-in list.
 * Working with Numpy

    * [[Tutorial for NumPy users|http://docs.cython.org/src/tutorial/numpy.html|Tutorial for NumPy users]]
    * [[Accessing a Numpy pointer for passing to C|tutorials-NumpyPointerToC]]
    * [[ Helpful notes for accessing numpy arrays from C|WrappingNumpy| Helpful notes for accessing numpy arrays from C]]

People
^^^^^^

[[Stefan Behnel|http://scoder.behnel.de/|Stefan Behnel]], [[Robert Bradshaw|http://www.math.washington.edu/~robertwb/|Robert Bradshaw]], [[Dag Seljebotn|http://heim.ifi.uio.no/dagss/|Dag Seljebotn]], Lisandro Dalcin.

Mailing Lists
^^^^^^^^^^^^^

Our development mailing list is [[cython-dev|http://mail.python.org/mailman/listinfo/cython-devel|cython-dev]]
and user mailing list at http://groups.google.com/group/cython-users.

In the past we also used a [[Google group|http://groups.google.com/group/cython|Google group]] and a list at [[BerliOS Developer|https://lists.berlios.de/mailman/listinfo/cython-dev|BerliOS Developer]]. You can still read [[the archives at Gmane|http://blog.gmane.org/gmane.comp.python.cython.devel|the archives at Gmane]].

Project Goals
^^^^^^^^^^^^^

 * Fully supported easy-to-use test suite (see [[this post|http://www.cython.org/auttest.html|this post]]), including the normal CPython test suite.
 * Easy installation and usage.
 * Rich, accessible documentation.  Make sure the examples are plenty and can be automatically tested.
 * Make Cython part of the standard distribution of Python (like ctypes).
 * Compile all Python code except for possibly some obvious exclusions, which will be worked out by developers.
 * Very fast when the user explicitly declares types (but we're not going to make promises with type inference).  Precise benchmarks.
 * Mitigate or eliminate the need for users to invoke the Python/C API directly without sacrificing performance.

Documentation
^^^^^^^^^^^^^

 * See http://docs.cython.org/.
 * Official Pyrex [[Language Overview|http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/version/Doc/LanguageOverview.html|Language Overview]] (note the [[changes|http://hg.cython.org/cython|changes]] though).
  * [[Extension Types|http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/version/Doc/Manual/extension_types.html|Extension Types]]
  * [[Sharing Declarations Between Pyrex Modules|http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/version/Doc/Manual/sharing.html|Sharing Declarations Between Pyrex Modules]]
  * [[FAQ|http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/version/Doc/FAQ.html|FAQ]]
  * [[Quick Guide to Pyrex|http://ldots.org/pyrex-guide/|Quick Guide to Pyrex]] from Michael JasonSmith.
 * CategoryCythonDoc lists pages that are related to Cython documentation.
 * [[ Pure Python mode|pure| Pure Python mode]]
 * SAGE Days 4 talk highlighting some of the [[differences between Pyrex and SageX|http://cython.org/talks/SageX.pdf|differences between Pyrex and SageX]] (the predecessor of Cython).
----

CategoryHomepage