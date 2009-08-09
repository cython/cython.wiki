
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

 1. Download latest release from http://cython.org and untar or unzip it
 2. Run (as superuser or similar) ``python setup.py install``
 3. That's it!, unless you are using Windows, in which case you also need to get and set up a C compiler. See InstallingOnWindows.
