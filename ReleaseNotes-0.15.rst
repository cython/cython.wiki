
Cython 0.15
^^^^^^^^^^^

 * Release date: August 2011
 * Release candidate: http://cython.org/release/Cython-0.15rc0.tar.gz
 * Download:

Major Features
^^^^^^^^^^^^^^

 * Generators (yield)

 * Re-acquiring the gil: ``with gil``

 * OpenMP support: [[enhancements/prange]]

 * Control flow (is it always enabled?)

General improvements and bug fixes
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The bug tracker has not been as heavily used this release cycle, but is still a useful  [[list of improvements and fixes|http://trac.cython.org/cython_trac/query?status=closed&group=component&order=id&col=id&col=summary&col=milestone&col=status&col=type&col=priority&col=owner&col=component&milestone=0.15&desc=1|list of improvements and fixes]]

Incompatible changes
^^^^^^^^^^^^^^^^^^^^

 * Uninitialized variables are no longer initialized to None

 * globals() now returns a read-only dict of the Cython module's globals, rather than the globals
   of the first non-Cython module in the stack

Contributors
^^^^^^^^^^^^

----

CategoryReleaseNotes
