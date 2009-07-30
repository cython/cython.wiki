
::

    
    Profiling Cython extensions

    
    cProfile
    --------

    
    Support for Python's cProfile was recently added to Cython http://hg.cython.org/cython-devel/rev/181618626844. This lets one profile code across the Python/C boundary.
    
    
    Linux
    -----

    
    ::
    
      valgrind --tool=callgrind -v --dump-instr=yes --trace-jump=yes --callgrind-out-file=callgrind.log python myscript.py
      kcachegrind callgrind.log
    
    
    OSX
    ---
    
    OSX itself provides very good profiling tool called ``Instruments.app``.  Valgrind now also runs under OSX, and kcachegrind can be installed via `macports <http://macports.org>`_.
    
    A quick way to get profiling info is to
    
    1. Start your long running process
    2. Go to the activity monitor, select the process, and click "Sample Process"
    3. In the window that pops up, select "Display: Percent of Parent"
    
    Windows
    -------

    

