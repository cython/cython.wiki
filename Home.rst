

Cython: C-Extensions for Python, Wiki
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This is a wiki for anything related to the [http://www.cython.org Cython] or [http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/ Pyrex] projects.

**[http://www.cython.org Cython]** is a language that makes writing C extensions for the Python language as easy as Python itself.

**Cython** is based on the well-known [http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/ Pyrex], but supports more cutting edge functionality and optimizations.

Development of Cython is mainly motivated by the needs of [http://www.sagemath.org SAGE].

----

 * [http://www.cython.org/Cython-0.9.8.zip Download Cython 0.9.8] (released 2008-06-12; Python Software Foundation License)

Quick Links
^^^^^^^^^^^

 * [:FAQ: The Cython FAQ]
 * [:ReleaseHistory: Release History] and older versions.
 * RecentChanges to this wiki
 * [http://trac.cython.org/cython_trac/ Bug and Feature Tracker]
 * [http://www.cython.org/hg/ Mercurial Repository] (and [http://www.cython.org/hg/cython Change Log])
 * **Cython Installers**
   * [http://bugs.gentoo.org/show_bug.cgi?id=191407 Gentoo Ebuild]
   * [http://packages.debian.org/sid/cython Debian package]
   * [:InstallingOnWindows: Installing Cython on Windows]
 * [:DifferencesFromPyrex: Differences between Cython and Pyrex]
 * [:Unsupported: Unsupported Python features] (aka TODO list)
 * [:HackerGuide: Hacker-Guide: How to work on the Cython compiler itself]
 * [:enhancements: Enhancement proposals]
 * Tips and Tricks
  * [:quickstart: Getting started]
  * [:tutorials/numpy: Tutorial for NumPy users]
  * [:EarlyBindingForSpeed: Using early binding techniques to improve speed]
  * [:WrappingCPlusPlus: Helpful notes for wrapping C++ APIs]
  * [:WrappingCorCpp: Discussion of all the options how to wrap C/C++ code to Python]
  * [:WrappingNumpy: Helpful notes for accessing numpy arrays from C]
  * [:RangeFromConverting: Automatically convert range(...) to from .. <= .. < ..]
  * [http://www.sagemath.org:9001/WritingFastPyrexCode WritingFastPyrexCode]
  * [:PackageHierarchy: Successful creation of a hierarchy of modules in a package]
  * [:DebuggingTechniques: One method for source-level debugging]
  * [:DynamicMemoryAllocation: Dynamic Memory Allocation (malloc, realloc, free)]
 * [:projects: Projects using Cython]
 * [:SWIG: Comparison with SWIG]

People
^^^^^^

[http://www.behnel.de/ Stefan Behnel], [http://www.math.washington.edu/~robertwb/ Robert Bradshaw], [http://wstein.org William Stein], Gary Furnish, [http://heim.ifi.uio.no/dagss/ Dag Seljebotn].

Mailing Lists
^^^^^^^^^^^^^

We often use the [http://lists.copyleft.no/mailman/listinfo/pyrex Pyrex] mailing list.

Our primary mailing list [http://codespeak.net/mailman/listinfo/cython-dev cython-dev] is hosted at [http://codespeak.net/ codespeak.net].

In the past we also used a [http://groups.google.com/group/cython Google group] and a list at [https://lists.berlios.de/mailman/listinfo/cython-dev BerliOS Developer]. You can still read [http://blog.gmane.org/gmane.comp.python.cython.devel the archives at Gmane].

Project Goals
^^^^^^^^^^^^^

 * Fully supported easy-to-use test suite: (see [http://www.cython.org/auttest.html this post]).
 * EasyInstall support
 * Put all the official Pyrex documentation into a latex document, clean it up, and augment it with discussion of all Cython-specific extensions.  Make sure the examples are plenty and can be automatically tested.
 * Make Cython part of the standard distribution of Python (like ctypes).
 * Compile all Python code except for possibly some obvious exclusions, which will be worked out by developers.
 * Very fast when the user explicitly declares types (but we're not going to make promises with type inference).  Precise benchmarks.
 * Mitigate or eliminate the need for users to invoke the Python/C API directly without sacrificing performance.

Documentation
^^^^^^^^^^^^^

 * See http://docs.cython.org/.
 * Official Pyrex [http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/version/Doc/LanguageOverview.html Language Overview] (note the [http://www.cython.org/hg/cython changes] though).
  * [http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/version/Doc/Manual/extension_types.html Extension Types]
  * [http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/version/Doc/Manual/sharing.html Sharing Declarations Between Pyrex Modules]
  * [http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/version/Doc/FAQ.html FAQ]
  * [http://ldots.org/pyrex-guide/ Quick Guide to Pyrex] from Michael JasonSmith.
 * CategoryCythonDoc lists pages that are related to Cython documentation.
 * SAGE Days 4 talk highlighting some of the [http://cython.org/talks/SageX.pdf differences between Pyrex and SageX] (the predecessor of Cython).
----

CategoryHomepage
