
CEP 108: String Literals
^^^^^^^^^^^^^^^^^^^^^^^^

Status: Implemented, Cython 0.12.

Background
^^^^^^^^^^

The handling of strings in Cython has been a topic of much discussion. [Link to some of the more significant thread postings...]
Opinions range from wanting things to be as trivial as possible for the user (with implicit encoding and decoding of unicode happening under the hood) to the attitude that if you're not explicitly dealing with encodings (and prefixing Py2 strings with 'u' for unicode) your code is already broken. The shift from byte strings to unicode strings in Python 3 further complicates matters.

This proposal only treats how string literals, and the ``str`` builtin, is handled in Python 3.

Proposal
^^^^^^^^

Unmarked string literals, when used in a Python context, would be of the environments ``str`` type (byte strings in Py2, unicode strings in Py3). Both the ``u"some unicode string"`` and ``b"some byte string"`` syntaxes would be supported in Cython.

||<tablestyle="text-align: center">||Python 2.x||Python 3.x||
||<)>``b"abc"``||``str``||``bytes``||
||<)>`` "abc"``||``str``||``str``||
||<)>``u"abc"``||``unicode``||``str``||

Also, the ``str`` builtin in Cython would get mapped to the ``str`` builtin in both Python 2 and Python 3. The builtin names ``bytes`` and ``unicode`` would be provided by Cython under both environments (with the obvious identification with ``str`` in each case).

String literals used in a C context would remain as they are now.

The transition would happen with a warning emitted for unmarked string literals for the 0.11.3 release, with a changeover in 0.12.

Coercion
^^^^^^^^

Conversion to/from ``char*`` can only happen via the ``bytes`` type. An attempted assignment between ``str``/``unicode`` and ``char*`` should lead to a meaningful error message, such as "Coercing str to char* is not portable to Python 3, please use the bytes type instead" and "Coercing unicode to char* requires an explicit encoding step".

Assignments between the three string types will be forbidden, i.e. ``bytes`` != ``str`` != ``unicode`` != ``bytes``. The only exception is an assignment from a literal ``str`` to a ``bytes`` or ``char*`` type such as in

::

    cdef bytes b = "abcdefg"
    cdef char* s = "abcdefg"

This makes sense considering that the ``bytes`` type is more or less the Python representation of the ``char*`` type.

It will not be allowed to do this:

::

    cdef unicode u = "abcdefg"

Assignments to a unicode type will require a unicode literal on the right.

Current State
^^^^^^^^^^^^^

Currently, one has the mapping

||<tablestyle="text-align: center">||Python 2.x||Python 3.x||
||<)>``b"abc"``||``str``||``bytes``||
||<)>`` "abc"``||``str``||``bytes``||
||<)>``u"abc"``||``unicode``||``str``||

and ``str``, when use in a Python 3 context, gets mapped to the ``bytes`` type.

Justification
^^^^^^^^^^^^^

Most users, when they type ``"some string"``, do not want to be bothered with details such as encodings and unicode--they just want a chunk of text. It is most convenient for this string to be in the "native" string format of the environment. This is especially true when the string in question is only used in a Python context and only interacts with from the surrounding environment, and equally applies to less obvious literals such as docstrings and keyword argument dictionary keys.

The bytes object is a poor substitute for str. It has very different semantics and (by design) does not mix with Py3 strings without explicit encoding and decoding. It is also very rare for most usecases that a ``bytes`` object was actually intended. Though makes sense to have to deal with explicit encodings and ``bytes`` objects when converting to and from the ``char*`` type, it is cumbersome and unnecessary to require dealing with it otherwise. Though the Py2 ``str`` type has no exact equivalent in Python 3, it is, from an API perspective, more like the Py3 ``str`` than the Py3 ``bytes``.

Pros
^^^^

 * Simplicity -- When a user types a string literal, they usually just want "some text" and don't want to be bothered with details such as encoding, especially if it's only going to interact with other ``str`` objects from the environment.

 * Consistency -- currently all other builtins (range, zip, etc.) from Python 3 get mapped to their Python 3 equivalents, despite any semantic changes.

 * Completeness -- currently there is no way to get a ``str`` object in both Python 2 and Python 3.

 * Cleanliness -- currently the ``'b'`` prefix carries no meaning (despite missing the above case).

 * Reduce confusion -- The current semantics of ``"abc"[0]``, ``"%s" % x`` and ``str(10)``, when compiled with Cython and built against Python 3, are both confusing and unlike either Python 2 or Python 3.

 * Prevent future breakage -- Currently, if a Cython module is written with unprefixed literals, errors may not ever show up when used with Python 2, but it is prone to breaking when others port/try to use it from Python 3.

Cons
^^^^

 * Backwards incompatible -- people relying on getting ``bytes`` objects for their string literals under Python 3 will have to add ``b`` prefixes.

 * More lenient -- currently, to get something working nicely with both Python 2 and Python 3, one is forced to use unicode prefixes explicitly in the Cython sources. (Though often good code practice, but in many cases this may be unnecessary, and it's not really Cython's place to enforce this.)

A motivating example
^^^^^^^^^^^^^^^^^^^^

::

    def charpoly(self, algorithm='a', **kwds):
        """
        Compute the charpoly of self.
        """
        if 'message' in kwds:
            print "Computing charpoly... ", kwds['message']
        if algorithm == 'a':
            ...
        else if algorithm == 'b':
            ...
        else:
            raise ValueError, "Unknown algorithm: %s" % algorithm

