
Compiling 64bit extension modules on Windows
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Q: How do I build a cython extension for a 64bit Windows 7 machine?

A: Don't use MingW. There are issues with the mingw runtime conflicting with the MSVC runtime on Windows 64.

Use the free C/C++ platform compiler from Microsoft. Specifically, use Windows 7 SDK for .NET 3.5, not later versions! Later or earlier versions of the SDK will link with the wrong C runtime. (Note that you do not need Visual Studio 2008 Express).

The link for the SDK is: [[http://www.microsoft.com/downloads/en/details.aspx?familyid=71DEB800-C591-4F97-A900-BEA146E4FAE1&displaylang=en]]

You want the ISO file GRMSDKX_EN_DVD.iso for AMD64. (It can build 32-bit binaries for x86 as well.) Windows 7 can burn ISO images to DVD, otherwise you will e.g. need Nero.

Before you run setup.py to build with distutils, do this in the SDK command window:

::

      C:\Program Files\Microsoft SDKs\Windows\v7.0>set DISTUTILS_USE_SDK=1
      C:\Program Files\Microsoft SDKs\Windows\v7.0>setenv /x64 /release

The yellow text should now turn green, and you are ready to build AMD64 Python extension modules.

Setting the DISTUTILS_USE_SDK environment variable to 1, tells distutils to use the platform C/C++ compiler. Otherwise it will use the compiler shipped with Microsoft Visual C++.

If you need Fortran (e.g. for f2py or fwrap), Intel, Absoft and Portland have compilers compatible with Microsoft's C compiler and linker.

::

    Also observe that while you can get 64-bit mingw builds from e.g. TDM-GCC, mingw-w64 is still in "beta" and there is no offcial 64-bit mingw release. Unless you need the compiler's source code, this is not a problem because Microsoft will give you a C/C++ compiler for free. The C/C++ compiler in the Windows platform SDK is the same optimizing compiler shipped with Visual Studio professional and enterprise, not the crippled compiler shipped with Visual Studio standard.

