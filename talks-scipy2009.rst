
Cython tutorial at SciPy 2009
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * http://conference.scipy.org

Doc links
^^^^^^^^^

 * http://docs.cython.org
 * Longer full-day tutorial material: [[talks/notur2009]]
 * [[attachment:slides.pdf]] Slides for today

Tutorial material
^^^^^^^^^^^^^^^^^

Here's a basic setup.py:

::

    from distutils.core import setup
    from distutils.extension import Extension
    from Cython.Distutils import build_ext
    
    ext_modules = [Extension("ex1", ["ex1.pyx"])]
    
    setup(
      name = 'Demos',
      cmdclass = {'build_ext': build_ext},
      ext_modules = ext_modules
    )

Attaching [[attachment:cblas.h]] in case you don't have it. NumPy should come with the necesarry BLAS libraries.

Papers
^^^^^^

 * PREPRINT: Fast numerical computations with Cython -- [[attachment: numerical-cython-preprint.pdf]]
