
Installing Cython
^^^^^^^^^^^^^^^^^

Distributions
^^^^^^^^^^^^^

Last update: 2009-08-09

Getting a *scientific Python distribution* will often include a working Cython out of the box:
 * [[Sage|http://sagemath.org|Sage]] (Sage 4.1.1 is soon to be released and will include Cython 0.11.2; current Sage include an older Cython version)
 * [[Python(x,y)|http://pythonxy.com|Python(x,y)]] Works on Windows too, contains Cython 0.11.2

Ubuntu 9.4 contains Cython 0.10.

Manual installation
^^^^^^^^^^^^^^^^^^^

(On Ubuntu, make sure to first uninstall the ``cython`` package, which takes precedence.)

 1. Download latest release from http://cython.org and untar or unzip it
 2. Run (as superuser or similar) ``python setup.py install``

In addition, a C compiler and the necesarry Python development environment are needed:
 * **Ubuntu/Debian**: ``sudo apt-get install python-dev build-essential`` (untested, please report back if more packages are needed here)
 * **Mac OS X**: Install XCode (usually bundled with the Mac OS X installation disks)
 * **Windows**: See InstallingOnWindows.
