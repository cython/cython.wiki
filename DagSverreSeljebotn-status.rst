
Dag Sverre's status
^^^^^^^^^^^^^^^^^^^

Mercurial Repository
^^^^^^^^^^^^^^^^^^^^

http://hg.cython.org/cython-dagss/

I try to commit often and my worklog can pretty much be found there under commits with my name on them. Also tests/run/bufaccess.pyx is a good place to get an idea of the status.

Doing now
^^^^^^^^^

Finally done with segfault squashing. Will have to spend a few hours on fun stuff (= new features) to get back in shape, then I'll polish the last pieces and post to the mailing list for a merge of the basic functionality.

Open questions
^^^^^^^^^^^^^^

 1. Does any exceptions ``ReleaseBuffer`` might set matter? Should I start calling PyErr_Occurred?

      Don't call PyErr_Occurred, check the return value for -1 (which is what it is supposed to return on failure).

 1. Should I check for None on buffer access in "safe mode"?

      Perhaps we should check all cdef access in "safe mode."

Done
^^^^

 1. (A lot of stuff before I started keeping this list)
 1. "Basic functionality"...something to polish got ready
 1. Make GetBuffer use use_utility_code and not be used when not needed...
 1. Always include Includes/ so testcase can run without further setup. Ask if not Py_buffer should be removed from global scope then...
 1. Make it so that ``__cython__`` does not have to be included.
 1. Proper indirect indexing (!)
 1. Disallow buffers everywhere but in local function scope (as a temporary solution...that is sufficient for a lot of cases)

TODOs in prioritized order
^^^^^^^^^^^^^^^^^^^^^^^^^^

 1. Polish what goes into the function body and what is stuck in reusable ``__Pyx``-functions.
 1. Some magic functions: ``cython.shape, cython.ndim`` at least
 1. Rewrite temp allocation to either use existing or a new Code.py-framework, depending on time, then remove my proposal for temps.
 1. Tutorial/docs
 1. Add more testcases as docs are written. All set/get-testcases should test all forms of get/set
 1. Make the GetBuffer fake for <=2.5 a bit more robust, try to get the NumPy ``__getbuffer__`` into the pxds.

This is what I would myself consider critical for a stable release of this. If time allows, I can move on to either further improved buffers, or improving Cython design/code in related areas.

Improved buffers:
 1. Types being able to provide default buffer flags, and whether buffers should be auto-acquired for the types. I think this would be very useful.
 1. Complex numbers (a dependency on structs, perhaps).
 1. Structs
 1. Non-local buffers (might be done as a general self.attribute caching in local scope, which might tend to benefit from better transform support, so I'd sort of like to postpone this)
 1. Look at NumPy ndenumerate.

Related areas:
 1. "Generic consumer tests"/seperating out MockBuffer as a library. Travis might be interested in this...
 1. Support for C99 complex type, with emulation (through macros) for other compilers.
 1. Clean up ForInStatNode with a transform, and develop transforms as much as needed for this.
 1. I still haven't unhacked multiple compilation, should be done
 1. Inline final functions

Notes
^^^^^

 - What is the stuff about NULL passed to ``__getbuffer__``?
