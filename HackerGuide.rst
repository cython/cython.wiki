
Hacker-Guide
^^^^^^^^^^^^

How to work on the Cython compiler.

Mercurial
^^^^^^^^^

The obvious place to start is the [http://hg.cython.org/cython-devel/ source repository]. The Cython source is kept under [http://www.selenic.com/mercurial/wiki/ Mercurial] control. In case you don't know how to use "hg" yet (the command line tool of Mercurial), take a quick look at their [http://www.selenic.com/mercurial/wiki/index.cgi/Tutorial tutorial]. If you know Subversion or CVS, then hg is quite easy to learn. The most important difference is that the repository does not just reside on a server with which you have to interact. Instead, it is part of the source distribution and you get the entire repository when you do a checkout. So you can easily work on your local copy and commit changes (``hg ci``) as you see fit, pull updates from the main repository (``hg pull``) and then collect or select your changes to send them to the mailing list for approval.

The test suite
^^^^^^^^^^^^^^

A very good place to start understanding Cython is the [http://hg.cython.org/cython-devel/file/tip/tests/ test suite], which lives in the "tests" directory of the source repository. It contains lots of little examples that Cython can compile, so if you want to understand a specific part of Cython or make a new feature work, it is a very good idea to look out for a related test case or to write one yourself, and then run Cython in a [http://nedbatchelder.com/code/modules/coverage.html code coverage tool] or debugger to see what happens. You run the test suite with this command:

::

    python runtests.py}}}
    To select a specific test (or a set of tests), just pass the name(s) as parameters. You can also pass regular expressions.
    