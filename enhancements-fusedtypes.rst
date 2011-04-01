
CEP 523 - Fused Types, a.k.a implicit interfaces
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * **Status:** None
 * **Implementation status:** None

Often one wants to write a single piece of code that can operate on several different types. C++ accomplishes this with templates, which are powerful but add an enormous level of complexity to the language. There is also the issue of requiring implementations to be in header files and re-compiled for every computational unit. Java generics can only operate on boxed values, which is unsuitable for scientific computation (though one does get type safety vs. typing everything as object). This CEP is an alternative to full [[parameterized types|/enhancements/typeparameters|parameterized types]] for the common usecase where the set of needed types is small and fixed ahead of time.
