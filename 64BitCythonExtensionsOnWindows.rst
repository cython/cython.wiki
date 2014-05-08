Compiling extension modules on Windows
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
So you want to compile a Cython extension (works for CPython extensions also) for Windows **without Visual Studio**?

In order to do this, you need the **Windows SDK C/C++ compiler**. Depending on which Python version you want to compile your extension for, you need a different version of the SDK as shown below.

+----------+---------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| Python   | Windows SDK / .NET                                      | Download the GRMSDKX_EN_DVD.iso                                                                  |
+==========+=========================================================+==================================================================================================+
| | 2.6    | MS Windows SDK for Windows 7 and .NET Framework 3.5 SP1 | `Windows SDK (.NET 3.5 SP1) <http://www.microsoft.com/en-us/download/details.aspx?id=18950>`_    | 
| | 2.7    |                                                         |                                                                                                  |
| | 3.1    |                                                         |                                                                                                  |
+----------+---------------------------------------------------------+--------------------------------------------------------------------------------------------------+
| 3.3      | MS Windows SDK for Windows 7 and .NET Framework 4       | `Windows SDK (.NET 4) <https://www.microsoft.com/en-us/download/details.aspx?id=8442>`_          |
+----------+---------------------------------------------------------+--------------------------------------------------------------------------------------------------+

    *At this point it does not matter if you want to compile for 64 or 32 bit. The version you downloaded can do both.*

Before you run something along the lines of
::

    pip install package_name

or

::

    python setup.py command_name 

to install or build a package, you do have to start a **SDK Command Prompt** or **CMD Shell** and set some environment variables.

By default the shell starts in at the installation path of the Windows SDK (``C:\Program Files\Microsoft SDKs\Windows\v7.0``. There, we have to to two things:

1. Tell distutils / setuptools to use the Microsoft SDK compiler
2. Tell the compiler to compile a 32 or 64 bit release and weather it should be a debug or a release build

Thus, we have to enter two commands
::

    set DISTUTILS_USE_SDK=1
    setenv /x64 /release

Assuming you haven't changed the Windows SDK installation path, this looks something like this
::

    C:\Program Files\Microsoft SDKs\Windows\v7.0>set DISTUTILS_USE_SDK=1
    C:\Program Files\Microsoft SDKs\Windows\v7.0>setenv /x64 /release

As you might have guessed, you can swap out ``x64`` for ``x86`` or ``/release`` for ``/debug`` and vice versa.

Then, switch to your project directory and try to ``python setup.py command_name`` or ``pip install package_name``. This should work now.

Finally, you should `distribute your binary package as a .whl file to PyPi <http://pythonwheels.com/>`_.

Additional information
""""""""""""""""""""""
The C/C++ compiler and linker that comes with the Windows SDK should be used because Python itself is compiled with it. That way your extensions will always be binary compatible with Python and other installed system components and libraries.

You should find the SDK Command Prompt or the CMD Shell it in the start menu. In case you don't find it, check your Windows SDK installation path (default: ``C:\Program Files\Microsoft SDKs\Windows\v7.0\``)

Less useful information
"""""""""""""""""""""""

** **Do not use MinGW-w64**. As you will notice, the MinGW import library for Python (e.g. libpython27.a) is omitted from the AMD64 version of Python. This is deliberate. Do not try to make one using dlltool. There is no official MinGW-w64 release yet, it is still in "beta" and considered unstable, although you can get a 64-bit build from e.g. TDM-GCC. There have also been issues with the mingw runtime conflicting with the MSVC runtime; this can happen from places you don't expect, such as inside runtime libraries for g++ or gfortran. To stay on the safe side, avoid MinGW-w64 for now.

** Those with experience from Linux or Apple MacOSX might pick GCC (MinGW) as their C/C++ compiler of choise on Windows. Note that **GCC is not the platform C compiler on Windows**. To be binary compatible with most libraries and applications on Windows, use Microsoft's compiler. This is no different from selecting GCC as the compiler of choise on Linux. Microsoft's platform C/C++ compiler for Windows is free or charge.

** For C++, observe that GCC (Mingw) and MSVC use different C++ runtimes. If you use C++ in your extension, the C++ runtime must also be compatible with Python's C runtime. For this reason, **always use Microsofts compiler for C++**, even on 32-bit x86. This is very important on a platform like Windows where C++ is pervasive (cf. COM and ActiveX). If you use GCC as C++ compiler your extension will not be binary compatible with other C++ libraries or COM, not be compatible with Python's C runtime, and differences in exception handling between GCC and MSVC can crash your application.

** If you need **Fortran** (e.g. for f2py or fwrap), Intel, Absoft and Portland have compilers compatible with Microsoft's C compiler and linker. Be very careful if you use an unofficial MinGW-w64 build of gfortran, as **libgfortran is linked against an uncompatible C runtime**. Unlike C and C++, there is no freely available Fortran compiler except MinGW-w64 gfortran on Windows 64.

** If you prefer to use **Microsoft Visual C++** for editing and debugging, the SDK can be registered with the commercial version of Microsoft Visual Studio. For Python 2.6, 2.7 and 2.8, you will need Visual Studio 2008.