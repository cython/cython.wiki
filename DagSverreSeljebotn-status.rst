
Dag Sverre's status
^^^^^^^^^^^^^^^^^^^

Mercurial Repository
^^^^^^^^^^^^^^^^^^^^

http://hg.cython.org/cython-dagss/

**Latest stable**: ``  8c789b655340 `` (888 in cython-dagss). Please do *not* merge the tip.

I try to commit often and my worklog can pretty much be found there under commits with my name on them. Also tests/run/bufaccess.pyx is a good place to get an idea of the status.

Bugs discovered after merge
^^^^^^^^^^^^^^^^^^^^^^^^^^^

I might patch these myself in cython-devel if we go for a release before the next merge.

 * C compilation error on unused cdef buffer variable in a function
 * typestring attribute not defined to None on typedefs

Links
^^^^^

 * [[enhancements/buffer]]

Doing now
^^^^^^^^^

 * Writing 100 times on a blackboard: I will finish my sentences in mailing list emails.
 * Pragmas for bounds checking is probably the next important feature...
 * ...but looking into numpy.int not blocking the runtime context is perhaps more in line with what I've been doing recently and could be smarter at this stage
 * NumPy testcase. I expect not to get any surprises but good to have a NumPy-specific testcase as well.

Open questions
^^^^^^^^^^^^^^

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
 1. Rewrite temp allocation to use a new Code.py-framework
 1. Should make optimized strided mode available: ``mode='strided'``
 1. ``CCodeWriter.globalstate.use_utility_code``
 1. Make the GetBuffer fake for <=2.5 a bit more robust, try to get the NumPy ``__getbuffer__`` into the pxds.
 1. Should reset suboffets if they are set to ``__Pyx_minusones``, prior to release.

TODOs in prioritized order
^^^^^^^^^^^^^^^^^^^^^^^^^^

 1. Pragmas for dropping bounds checking (needs buffer tests, decorators and with statements)
 1. Some buffer information getter functions: ``cython.buffer.shape`` at least. ("The way I'd like to do it is blocked by result_code refactoring.")
 1. Tutorial/docs
 1. Add more testcases as docs are written. All set/get-testcases should test all forms of get/set
 1. Support ``object[object]``. This is a low-hanging fruit.
 1. Try to treat positive int literals as unsigned in order to get optimization.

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

General cleanup ideas
^^^^^^^^^^^^^^^^^^^^^

Because writing them here at least is less of a detour than actually doing anything about it:
 1. Revert Main.py/CmdLine.py relationship, use optparse
 1. ModuleNode should be split into ModuleNode and CodeGenerator, furthermore Main.py should be in control of the CCodeWriters and construct them and simply pass them down to CodeGenerator for better IoC.

Notes
^^^^^

 * [:DagSverreSeljebotn/buildingsage] wstein on building SAGE

Remind myself to
^^^^^^^^^^^^^^^^

 * Test and fix exceptions raised in ``__Pyx_InitGlobals``
 * Robert wrote some code handling that pxds weren't transformed but now they are so the code should be redundant, fix that.
