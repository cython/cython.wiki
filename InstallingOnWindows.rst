This is a short description of the installation process on Windows, using the MinGW compiler (also known as mingw32, see http://www.mingw.org/mingwfaq.shtml#faq-what)
The information has been collected from the web, but it is useful to have a (hopefully) coherent description in a single place.
A very useful link is the following
http://sebsauvage.net/python/mingw.html

MinGW Compiler
^^^^^^^^^^^^^^

1) Start by downloading the MinGW compiler at http://www.mingw.org/download.shtml

2) If you untar and ungzip with Winzip, be sure to uncheck the "smart tar" option.

3) Add the path of the compiler to your PATH environment variable (eg: c:\mingw\bin should appear in the PATH)

4) Now open the prompt and check if the compiler is correctly installed (gcc --version should be properly working)

5) It is very useful to tell distutils to use mingw. To achieve this, create a file named
distutils.cfg (if you already don't have it) in your \PythonXY\Lib\distutils
and add to it the following lines:

[build]
compiler = mingw32

Installing Cython
^^^^^^^^^^^^^^^^^

The installation process is almost over:

6) Download and install cython: python setup.py install
This should end with something like

running install_scripts
copying build\scripts-2.5\cython.py -> C:\python251\Scripts
running install_egg_info
Writing C:\python251\Lib\site-packages\Cython-0.9.6.12-py2.5.egg-info

Checking the installation
^^^^^^^^^^^^^^^^^^^^^^^^^

7) Go to the Cython demos dir

8) Comment out the submodule demo in Setup.py (This demo doesn't come with the standard distribution)

9) From the demos dir type:

python setup.py build_ext --inplace

now start up python and import primes
and you're done :-)

What to do if you are using older versions of Python
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

To compile the .pyx files you need a .a version of the python library. Luckily,
Python 2.5 (but not all the previous versions)
comes with a libpython25.a file in the PythonXX\libs dir (the same folder of python25.lib).
In case the version you are using doesn't already contains the file, you need to produce it, starting from the dll.
Namely, you want to create the libpythonXX.a file from the pythonXX.dll file in the windows\system folder.

For this you can use pexports, http://www.emmestech.com/software/cygwin/cygwin-progs.html to dump
the def file from the dll:

C:\pexports-0.43\bin>pexports.exe c:\WINDOWS\system32\python25.dll > python25.def

Now create the .a file with the dlltool utility from MinGW:
C:\pexports-0.43\bin>dlltool --dllname c:\windows\system32\python25.dll --def python25.def --output-lib libpython25.a

and copy libpython25.a in the same dir of python25.lib.
Again, note that the libpython25.a file is ALREADY present in the 2.5 distribution, so you shouldn't need this step.
