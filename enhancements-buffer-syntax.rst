
Syntax for buffer access
^^^^^^^^^^^^^^^^^^^^^^^^

It's been pretty much decided on to have dtype before ndim.

 1. ``cdef ndarray[float, 2] arr = x``
 2. ``cdef ndarray<float, 2> arr = x`` Problem: Want to reserve this for wrapping C++ templates?
 3. ``cdef ndarray(float, 2) arr = x`` Problem: Looks like constructor
 4. ``cdef ndarray arr[float, 2] = x``
 5. ``cdef buf(float, 2) arr = x``

Comments:
 * None are liked...
