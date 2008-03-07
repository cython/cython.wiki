
with statement
^^^^^^^^^^^^^^

This is low-hanging fruit for someone who wants to get to know the parser, code generator, and error handling.

There is already a with keyword that is used for acquiring the GIL. One would make it create a ``WithStatNode`` (one possibility is to extend the ``TryExceptFinally``(?) Node).

The specification (search for that word) at http://www.python.org/dev/peps/pep-0343/ could be nearly literally translated to C.
