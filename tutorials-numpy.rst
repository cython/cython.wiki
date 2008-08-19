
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
    
    DTYPE = np.int
    
    def naive_convolve(f, g):
        if g.shape[0] % 2 != 1 or g.shape[1] % 2 != 1:
            raise ValueError("Only odd dimensions on filter supported")
        assert f.dtype == DTYPE and g.dtype == DTYPE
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

(Note that I am enforcing a single dtype, this becomes important later.) Let us save this as two files, ``convolve_py.py`` (Python version) and ``convolve1.pyx`` (1st Cython version). Cython source files must have the ``.pyx`` suffix.

Then we compile the Cython source files in two steps (there are tools to do this automatically but it is probably a good idea to do it manually once (TODO: Give links to distutils and pyximport)). First we compile the Cython source file into C:

::

    $ cython -a convolve1.pyx

This creates two output files: ``convolve1.c`` is the C source for a Python extension module, and ``convolve1.html`` which is a document that shows which Cython code translates to which C code line by line (the ``-a`` switch turns on generation of this file).

Then we compile the C file (your C compiler may vary; it should be built like other Python extensions (todo: find docs)). On Linux this means

::

    $ gcc -shared -fPIC -fno-strict-aliasing -I/usr/include/python2.5 -o convolve1.so convolve1.c

(``gcc`` should have access to the NumPy C header files so if they are not installed at ``/usr/include/numpy`` or similary you may need to pass another option for those).

This creates ``convolve1.so`` in the same directory, which is importable by Python by using a normal ``import`` statement; for instance (ipython session):

::

    #!python
    In[1]: import numpy as np
    In[2]: import convolve_py
    In[3]: convolve_py.naive_convolve(np.array([[1, 1, 1]], dtype=np.int), np.array([[1],[2],[1]], dtype=np.int))
    Out[3]:
    array([[1, 1, 1],
           [2, 2, 2],
           [1, 1, 1]])
    
    In[4]: import convolve1
    In[4]: convolve1.naive_convolve(np.array([[1, 1, 1]], dtype=np.int), np.array([[1],[2],[1]], dtype=np.int))
    Out[4]:
    array([[1, 1, 1],
           [2, 2, 2],
           [1, 1, 1]])
    In [11]: N = 100
    In [12]: f = np.arange(N*N, dtype=np.int).reshape((N,N))
    In [13]: g = np.arange(81, dtype=np.int).reshape((9, 9))
    In [19]: %timeit -n2 -r3 convolve_py.naive_convolve(f, g)
    2 loops, best of 3: 1.86 s per loop
    In [20]: %timeit -n2 -r3 convolve1.naive_convolve(f, g)
    2 loops, best of 3: 1.57 s per loop

There's not such a huge difference yet; because the C code still does exactly what the Python interpreter does (meaning, for instance, that a new object is allocated for each number used). Look at the generated html file and see what is needed for even the simplest statements you get the point quickly. We need to give Cython more information; we need to add types.

Adding types
^^^^^^^^^^^^

To add types we use custom Cython syntax, so we are now breaking Python source compatability. Here's convolve2.pyx:

::

    

After building this and continuing my (very informal) benchmarks, I get

::

    In [21]: import convolve2
    In [22]: %timeit -n2 -r3 convolve2.naive_convolve(f, g)
    2 loops, best of 3: 982 ms per loop

To compare the generated code, especially have a look at the for loops: In convolve1, these are ~20 lines of C code to set up while in convolve2.pyx a normal C for loop is used.

Some notes:
 * The ``cdef`` keyword is used to type variables. It can only be used at the top indendation level (there are non-trivial problems with allowing them in other places, though we'd love to see good and tought out proposals for it).
 * For the indices, the ``int`` type is used. This corresponds to a C ``int``, other C types (like ``unsigned int``) could have been used instead.
 * For the ``value`` ...

(The editing is rather irregular at the moment, I'm stealing moments now and then, but the programs are ready...)
