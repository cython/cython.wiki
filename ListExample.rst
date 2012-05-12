The use of numpy arrays, or CPython lists for doing element-wise operations (addition, subtraction, multiplication, division) is quite slow if the arrays you are operating on are relatively small (~10 elements).  The overhead of array creation further penalizes the numpy solution in particular.  Using a subclassed CPython list in Cython you can achieve better speed than either the numpy solution or the CPython list.  In the attachment zip file [[attachment:listmath.zip]] are included a pure-Python subclassed list implementation of the four fundamental operations, a Cython implementation of the same, and a distutils setup file.  The Cython extension can be created by running

::

        python setup.py build_ext --inplace

in the folder that the files are in.

Then the file listmath.py can be run which should provide the output something like

::

        Using listm, time is 3.35039 us/call
        Using numpy, time is 1.97892 us/call
        Using Cython extension type, time is 0.947084 us/call

