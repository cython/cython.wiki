
W3C DOM access to trees
^^^^^^^^^^^^^^^^^^^^^^^

Tree implementors
^^^^^^^^^^^^^^^^^

In order to provide DOM access to your tree, these steps must be followed:

 * Inherit from PyDOMNode (or, within Cython, CythonNode)
 * Somehow declare a nodeName attribute (though it will default to the class name)
 * Somehow declare a namespaceUri attribute (though it will default to the empty string)

**Children:** Define ``__childattrs__`` as a list containing the attribute names of the children nodes. This **must** be defined directly in the class body and not set on the instance; however it is possible to use the *class method* ``__getchildattrs__`` instead.

The children can then be accessed as normal attributes, however the assigned object's ``parentNode`` will automatically be updated on assignment and set to None when something else is assigned instead. It is ok to assign lists to the attributes, if so, the parentNode of all the items in the list (which are assumed to also be nodes) are updated as they are added to or removed from the list.

Example:

::

    #!python
    
    class IfNode(PyDOMNode)
        __childattrs__ = ["condition", "body"]
    
    
    ifnode = IfNode()
    # let a, b, c and d be simple statements...
    
    ifnode.body = a
    assert a.parentNode == ifnode
    ifnode.body = b
    assert a.parentNode == None
    ifnode.body = [a, b, c]
    assert b.parentNode == ifnode and c.parentNode == ifnode
    del ifnode.body[2]
    assert c.parentNode == None
    ifnode.body = c
    assert b.parentNode == None
    

BTW, this is all easily implemented using a metaclass creating property accessors...
