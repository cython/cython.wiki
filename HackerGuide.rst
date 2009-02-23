
Hacker-Guide
^^^^^^^^^^^^

How to work on the Cython compiler.

See also DevDocs

Mercurial
^^^^^^^^^

The obvious place to start is the [http://hg.cython.org/cython-devel/ source repository]. The Cython source is kept under [http://www.selenic.com/mercurial/wiki/ Mercurial] control. In case you don't know how to use "hg" yet (the command line tool of Mercurial), take a quick look at their [http://www.selenic.com/mercurial/wiki/index.cgi/Tutorial tutorial]. If you know Subversion or CVS, then hg is quite easy to learn. The most important difference is that the repository does not just reside on a server with which you have to interact. Instead, it is part of the source distribution and you get the entire repository when you do a checkout. So you can easily work on your local copy and commit changes (``hg ci``) as you see fit, pull updates from the main repository (``hg pull``) and then collect or select your changes to send them to the mailing list for approval.

The relevant repositories are:
 * ``cython`` -- The place for minor bugfixes. This should always be "release-ready". Usually minor releases (e.g. a 0.11.4 release) is taken from here as soon as important bugs are fixed.
 * ``cython-devel`` -- The place for new development which may break stuff (though one always try to develop in a stable fashion). Close to a new release (e.g. a 0.12 release), this repository fills about the same role as ``cython`` since there wouldn't be a new minor release and the two trees are likely to have diverged more, making transferring patches more difficult.

Often the two trees are not too different; a new release typically comes every third month or so.

The test suite
^^^^^^^^^^^^^^

A very good place to start understanding Cython is the [http://hg.cython.org/cython-devel/file/tip/tests/ test suite], which lives in the "tests" directory of the source repository.  The tests in runtests.py extend the [http://docs.python.org/lib/module-unittest.html unittest module] of Python.  It contains lots of little examples that Cython can compile, so if you want to understand a specific part of Cython or make a new feature work, it is a very good idea to look out for a related test case or to write one yourself, and then run Cython in a [http://nedbatchelder.com/code/modules/coverage.html code coverage tool] or debugger to see what happens. You run the test suite with this command:

::

    python runtests.py}}}
    To select a specific test (or a set of tests), just pass the name(s) as parameters. You can also pass regular expressions.
    

Tests
^^^^^

    The test suite is split over three different directories:
    
     * compile: tests that are only compiled, not run
     * errors:  tests that check for compile errors
     * run:     tests that are compiled and run using doctest
    A test consists of a .pyx file that Cython compiles, possibly accompanied by a couple of .pxd or header files in the same directory. Tests in the "tests/errors/" directory additionally contain an error description, as in this example:
    

::

    #!python
    cdef extern from *:
        void foo(void)
    
    _ERRORS = u"""
    2:13:Use spam() rather than spam(void) to declare a function with no arguments.
    """

This is valid Cython code, so you can compile this file yourself to see the error. However, the test runner splits the source file at the line starting with "_ERRORS" and parses the rest of the file for error output. That includes all lines that follow a "LINE:COLUMN:error message" scheme.

Runnable tests in the "tests/run/" directory start with a module docstring that contains a doctest, as the following example:

::

    #!python
    __doc__ = u"""
        >>> 1 + 2
        3
        >>> f()
        3
        >>> b
        3
    """
    def f():
        a = 1 + 2
        return a
    b = 1 + 2

The important thing to know here is that the doctest in ``__doc__`` will be executed by Python, while the rest of the file will be compiled to C code by Cython and only called by the doctest when run by the test runner. So you can directly compare results that Python delivers with results that you get from Cython.

Please also note that the docstring must be a unicode string. Otherwise, it will not be executed under Python 3.x.

Running the CPython test suite
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

To test the compatibility with CPython (the standard Python distribution), you can copy the directory ``Lib/test`` in the Python source distribution over to the directory ``tests/pyregr`` (not *into* this directory, *as* this directory!) in the Cython source tree. The test runner will then compile all unit test modules with Cython and run them.

Tip to create doctest scripts
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The doctest scripts have executable statements and output interleaved.  It is possible to type the test program directly into python and copy/paste the output but when the sequence of statements is more than a few lines, it can be convenient to use a text editor to prepare them.

One useful technique to aid in this is to use the "screen" program to run a text file with the doctest snippet to be run.  Screen can be instructed to read the text file and send it to python.  The output can then be captured and placed into the doctest file.  See the man page for screen on your system.

Some example steps to do this:
 * Use your favorite text editor to create a file, say "t", with the code to run.
 * Start screen in the same directory.
 * Start an interactive python session by typing it on a line.
 * To read the file into a screen buffer, type the command line:
   * <ctl-a>:readbuf t<ENTER>
 * Paste the buffer into python by typing the characters:
   * <ctl-a>]
 * Save the screen "hardcopy output" to a file named "hardcopy.0" by typing the characters:
   * <ctl-a>h
 * Exit screen
 * Edit the output of hardcopy.0 and paste the appropriate script into your doctest.
 * Alternatively, just turn on logging for your window to a file "screenlog.0" by typing the characters:
   * <ctl-a>H
 * By using logging, you can reuse the session iteratively and just look at the bottom of the log file for the current output.  Further, you can rerun the readbuf command quickly from the screen window history by just typing the characters (if it is the last command):
   * <ctl-a>:<up-arrow><ENTER>
   * or typing: <ctl-a>:<ctl-p><ENTER>
