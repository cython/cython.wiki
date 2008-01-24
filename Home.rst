
Cython: C-Extensions for Python, Wiki
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This is a wiki for anything related to the [http://www.cython.org Cython] or [http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/ Pyrex] projects.

**[http://www.cython.org Cython]** is a language that makes writing C extensions for the Python language as easy as Python itself.

**Cython** is based on the well-known [http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/ Pyrex], but supports more cutting edge functionality and optimizations.

Development of Cython is mainly motivated by the needs of [http://www.sagemath.org SAGE].

----

Quick Links
^^^^^^^^^^^

 * [:FAQ: The Cython FAQ]
 * RecentChanges to this wiki
 * [http://www.cython.org/Cython-0.9.6.11b.zip Download Cython 0.9.6.11b] (released 2007-01-17; Python Software Foundation License)
 * [https://launchpad.net/cython Bug and Feature Tracker]
 * [http://www.cython.org/hg/ Mercurial Repository] (and [http://www.cython.org/hg/cython Change Log])
 * **Cython Installers**
   * [http://bugs.gentoo.org/show_bug.cgi?id=191407 Gentoo Ebuild]
 * [:DifferencesFromPyrex: Differences between Cython and Pyrex]
 * [:WrappingCorCpp: Discussion of all the options how to wrap C/C++ code to Python]
 * [:Unsupported: Unsupported Python features] (aka TODO list)
 * Tips and Tricks
  * [:EarlyBindingForSpeed: Using early binding techniques to improve speed]
  * [:WrappingCPlusPlus: Helpful notes for wrapping C++ APIs]
  * [:WrappingNumpy: Helpful notes for accessing numpy arrays from C]
  * [:RangeFromConverting: Automatically convert range(...) to from .. <= .. < ..]
  * [http://www.sagemath.org:9001/WritingFastPyrexCode WritingFastPyrexCode]
  * [:PackageHierarchy: Successful creation of a hierarchy of modules in a package]
  * [:DebuggingTechniques: One method for source-level debugging]

People
^^^^^^

[http://www.behnel.de Stefan Behnel], [http://www.math.washington.edu/~robertwb/ Robert Bradshaw], and [http://wstein.org William Stein].

Mailing Lists
^^^^^^^^^^^^^

We often use the [http://lists.copyleft.no/mailman/listinfo/pyrex Pyrex] mailing list.

We also have our own [http://groups.google.com/group/cython Google group], although there was some debate about the requirements Google pushes on subscribers.

The [https://lists.berlios.de/mailman/listinfo/cython-dev BerliOS list] is out-of-order, as the site admins can't manage to provide a reliable service (or currently any service at all). You can still read [http://blog.gmane.org/gmane.comp.python.cython.devel the archives at Gmane]. We are moving to a [http://codespeak.net/mailman/listinfo/cython-dev list at codespeak].

Project Goals
^^^^^^^^^^^^^

 * Fully supported easy-to-use test suite: (see [http://www.cython.org/auttest.html this post]).
 * EasyInstall support
 * Put all the official Pyrex documentation into a latex document, clean it up, and augment it with discussion of all Cython-specific extensions.  Make sure the examples are plentify and can be automatically tested.
 * Make Cython part of the standard distribution of Python (like ctypes).
 * Cython should be able to compile all Python code except for some obvious exclusions, which will be worked out by developers.
 * Very fast when the user explicitly declares types (but we're not going to do too much with type inference).  Precise benchmarks.

Documentation
^^^^^^^^^^^^^

 * Official Pyrex [http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/version/Doc/LanguageOverview.html Language Overview] (note the [http://www.cython.org/hg/cython changes] though).
  * [http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/version/Doc/Manual/extension_types.html Extension Types]
  * [http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/version/Doc/Manual/sharing.html Sharing Declarations Between Pyrex Modules]
  * [http://www.cosc.canterbury.ac.nz/greg.ewing/python/Pyrex/version/Doc/FAQ.html FAQ]
  * [http://ldots.org/pyrex-guide/ Quick Guide to Pyrex] from Michael JasonSmith.
 * CategoryCythonDoc lists pages that are related to Cython documentation.
 * SAGE Days 4 talk highlighting some of the [http://cython.org/talks/SageX.pdf differences between Pyrex and SageX] (the predecessor of Cython).
