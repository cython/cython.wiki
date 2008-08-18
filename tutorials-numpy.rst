
Cython for NumPy users
^^^^^^^^^^^^^^^^^^^^^^

 * Author: Dag Sverre Seljebotn

**Note:** This tutorial is currently work in progress.

This tutorial is aimed at NumPy users who have no experience with Cython at all. If you have some

Furthermore, the main scenario considered is NumPy end-use rather than SciPy development. The reason is that Cython is not (yet) able to support functions that are generic with respect to datatype and the number of dimensions in a high-level fashion. This restriction is much more severe for SciPy development than more specific, "end-user" functions. See the last section (The future) for more information on this.

Cython at a glance
^^^^^^^^^^^^^^^^^^

Cython is a compiler which compiles Python-like code files to C code. Still, *Cython is not a Python to C translator*. That is, it doesn't take your full program and "turns it into C" -- rather, the result makes full use of the Python runtime environment. A way of looking at it may be that your code is still Python in that it runs within the Python runtime environment, but rather than compiling to interpreted Python bytecode one compiles to native machine code.

This has two important consequences:
 * Speed. A typical NumPy program will normally not gain much speed at most of the time will be spend in functions which are written in C anyway. However low-level for-loop-style-programming can get C speed (whereas this style of programming is so slow in Python as to not be a realistic alternative). Informal tests indicate 30% saving for "typical" Python code, but numerical programs are not typical in this sense. (TODO: Find mailing list post))

 * Easy calling into C code. One of Cython's big purposes is to allow easy wrapping of C libraries. When writing code in Cython you can call into C code as easily as into Python code.

This is especially important for numerical work as the "speed of the for loops" is the main obstacle to using Python for algorithms that cannot be efficiently expressed using higher-level operations.

Some Python constructs are not yet supported, though making Cython compile all Python code is a stated goal (among the more important omissions are inner functions and generator functions).

The first Cython program
^^^^^^^^^^^^^^^^^^^^^^^^

The code below does 2D discrete convolution of an image with a filter (and I'm sure you can do better!, let it serve for demonstration purposes). It is both valid Python and valid Cython code.

::

    #!python
    from __future__ import division
    import numpy as np
    
    DTYPE = np.int64
    
    def naive_convolve(f, g):
        if g.shape[0] % 2 != 1 or g.shape[1] % 2 != 1:
            raise ValueError("Only odd dimensions on filter supported")
        # f is an image and is indexed by (v, w)
        # g is a filter kernel and is indexed by (s, t),
        #   it needs odd dimensions
        # h is the output image and is indexed by (x, y),
        #   it is not cropped
    
        # smid and tmid are number of pixels between the center pixel
        # and the edge, ie for a 5x5 filter they will be 2.
        #
        # The output size is calculated by adding smid, tmid to each
        # side of the dimensions of the input image.
    
        vmax = f.shape[0]
        wmax = f.shape[1]
        smax = g.shape[0]
        tmax = g.shape[1]
        smid = smax // 2
        tmid = tmax // 2
    
        xmax = vmax + 2*smid
        ymax = wmax + 2*tmid
    
        # Allocate result image.
        h = np.zeros([xmax, ymax], dtype=DTYPE)
    
        # Do convolution
        for x in range(xmax):
            for y in range(ymax):
                # Calculate pixel value for h at (x,y). Sum one component
                # for each pixel (s, t) of the filter g.
                s_from = max(smid - x, -smid)
                s_to = min((xmax - x) - smid, smid + 1)
                t_from = max(tmid - y, -tmid)
                t_to = min((ymax - y) - tmid, tmid + 1)
                value = 0
                for s in range(s_from, s_to):
                    for t in range(t_from, t_to):
                        v = x - smid + s
                        w = y - tmid + t
                        value += g[smid - s, tmid - t] * f[v, w]
                h[x, y] = value
    
        return h

Let us save this as two files, ``convolvepy.py`` (Python version) and ``convolve1.pyx`` (1st Cython version). Cython source files must have the ``.pyx`` suffix.

Then we compile the Cython source files in two steps (there are tools to do this automatically but it is probably a good idea to do it manually once (TODO: Give links to distutils and pyximport)). First we compile the Cython source file into C:

::

    $ cython -a convolve1.pyx

This creates two output files: ``convolve1.c`` is the C source for a Python extension module, and ``convolve1.html`` which is a document that shows which Cython code translates to which C code line by line (the ``-a`` switch turns on generation of this file).

Then we use gcc to compile the C file (your C compiler may vary):

