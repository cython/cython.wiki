
Generate C switch if possible
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * Author: DagSverreSeljebotn
 * Status: Just a thought

This is easily implemented, but then again the gains are probably small as well.

StefanBehnel: This is actually non-trivial in a couple of cases, but the gain depends on the C compiler and can be quite noticeable.

The idea is that this code:

::

    if a == 1:
        BLOCK
    elif 2 == a:
        BLOCK
    elif a in [3, 4, 5]:
      ...
    elif a == 6 or a == 7:
      ...
    else:
        BLOCK

can be translated to a C switch statement. The rules are simple, it applies to if-elif-else statements where every clause operates on the same variable (say ``a``), and:
 * ``a`` is of a simple ordinal type
 * Either, ``a`` is on one side of a == expression, with a compile-time-evaluatable ordinal value on the other side. (Or more clauses like that seperated by or)
 * Or, the variable appears in a ``in``-statement against a compile-time-evaluatable list or tuple containing only ordinal values of the same type.

The C code to generate from this should be obvious. If one of these rules are violated, simply skip transforming the code to a switch statement and leave it as a list of ifs.

(The place where one will see performance gains I think is in the "a in [2,3,4]" part)

StefanBehnel: Note that deciding that the same variable is used in all cases is not necessarily trivial. Think of the case where an entry in a struct is used ("mystruct.some.entry").

Comments
^^^^^^^^

The ``a in [2,3,4]`` part could actually be a seperate transform done to all "in-compile-time-evaluatable-to-ordinal-list" expressions, as doing this rewrite:

::

    (a in [x_1, x_2, ...])
    =>
    (a == x_1 or a == x_2 or ...)

in all situations will always be faster than starting to construct a Python list object and then run through it to check for member variables. (Hmm. Is this true? The list object is created at program startup, and if it is then sorted then a binary search could be used instead. However whenever it is possible to type the list out in source the number of elements are likely so small that the chained == is the right apporach.)

This might already be done? I don't know.

Background
^^^^^^^^^^

::

    I did some experiments with this, and the results seemed to indicated
    it does not. Also, nested ifs performed poorly compared to a flat
    list of ifs (for a medium-sized (5-50) set of conditions).
    
    It would be nice to have some syntax for switch statements. Several
    alternatives have been rejected for Python: http://www.python.org/dev/
    peps/pep-3103/
    
    - Robert
    
    On Mar 12, 2008, at 11:32 AM, Simon Burton wrote:
    
    > > Does anyone know if gcc can optimise a switch done with nested if's
    > > as well as it optimises a real switch ? (eg. using computed-gotos)

