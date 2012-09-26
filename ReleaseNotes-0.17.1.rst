
Cython 0.17.1
^^^^^^^^^^^^^

 * Release date: September 26, 2012
 * Downloads:
   * http://cython.org/release/Cython-0.17.1.tar.gz [[MD5|http://cython.org/release/Cython-0.17.1.tar.gz.md5|MD5]]
   * http://cython.org/release/Cython-0.17.1.zip [[MD5|http://cython.org/release/Cython-0.17.1.zip.md5|MD5]]
 * Git: https://github.com/cython/cython/commit/91a3e0388328156f92d5a5b96a79d4d4355456c9

The bug tracker has a [[list of the major improvements|http://trac.cython.org/cython_trac/query?status=closed&group=component&order=id&col=id&col=summary&col=milestone&col=status&col=type&col=priority&col=component&milestone=0.17.1&desc=1|list of the major improvements]].

General Improvements and Bug Fixes
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * A reference leak was fixed in the new dict iteration code when the loop target was not a plain variable but an unpacked tuple.
 * Memory views did not handle the special case of a NULL buffer strides value, as allowed by PEP3118.

Contributors
^^^^^^^^^^^^

Many thanks to all people who contributed to this release:

 * Stefan Behnel
 * Mark Florisson
 * Christoph Groth

----

CategoryReleaseNotes
