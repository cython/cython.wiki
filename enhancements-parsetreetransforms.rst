
Enhancement proposal: Support for parse tree transforms
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * Author: DagSverreSeljebotn
 * Status: Proposal written, my own prototype implementation ready.
 * Note: If you came here directly, please be aware that I'm not a developer in the project, this is only a demonstration by a user of Cython. I.e. this has no official status.

Description
^^^^^^^^^^^

In order to more easily implement more advanced features, it is suggested to have a simple API for implementing
transforms that work on the parse tree level, at seperate stages. From this perspective the operation of Cython can be specified through
a series of phases where the parse tree is successively transformed in small increments from the original Cython code and to a tree
that will generate the wanted C code.

This can be done almost without touching the original code base, only using the API when it is best for the job. If the API is
not used, nothing is different to the rest of Cython.

In order to do this:

 * A very simply "document object model" is put on top of the parse tree, so that code can be manipulated symbolically.
 * A simple Transform interface is specified.
 * A series of phases/cut-points are specified (by ID names), by which it is possible to install optional (and perhaps in time not-so-optional) transforms.
 * In each phase, different information is available in the tree: Ie it is possible both to do processing before variables are typed (what PEX does, but better) and after (NumPy, operator overloading).
 * Cython compilation then proceeds exactly like before, but when hitting a phase/cut-point, the tree is handed off to the appropriate transforms for extra processing.

Simplified example of an idealized compile using this:
 * Internal: Cython code is parsed
 * Through API: The transforms that currently happen in PEX can happen, but with a DOM (simple for-loop optimizations etc.)
 * Internal: Typing happens
 * Through API: Transforms demanding typing (operator overloading, NumPy support etc.) happens
 * Internal or through API: Coercion happens
 * Internal: Generate C code.

However, more sophisticated phases can be done once everything is stable. Type inference and so on should at least be possible without agonizing pain using this framework (even if it is not wanted, there might be other optimizations waiting to happen).

A more concrete example further down.

Discussion
^^^^^^^^^^

The background for this proposal comes from trying to find a good way to implement CodeGeneratorPluginArchitecture, and once this is in place it should be rather easy to implement that. However I believe this approach to give much power beyond that goal and it should make it very easy to implement custom optimizations.

Impact on existing code
^^^^^^^^^^^^^^^^^^^^^^^

The parse tree was already well designed and transformations that happens to it happen in seperate, well-defined
steps. Making a simple prototype that allows plugging in new transforms that has hooks within function/"def" scope only, and only for two stages (before and after typing of symbols),
took about four hours including experimentation and examples once the ideas was in place. It also had very small consequences for existing code
(generate_function_definition had an added parameter everywhere and that was about it). So all in all things look very good.

However, there's one obstacle left that might call for a bigger refactoring: The "type analysis" (figure out the type of each symbol)
and "type coercion" (inserting new wrapper nodes in the tree to do coercions) currently happen as one phase. This obviously makes it
much more difficult to write transforms that depends on type information. It is possible
(simply always rewrite entire statements instead of individual parts), however
a refactor, making analysis one phase and coercion another phase with a call to external transforms in-between,
is probably a much better solution.

This doesn't look like an impossible task at all, because the two are already quite seperate, they just happen to be done
in the same chain of function calls.

Demonstration
^^^^^^^^^^^^^

Download my patch here: http://heim.ifi.uio.no/dagss/cython-transforms-1.diff , and apply it to the Mercurial cython-devel repo as of Thu Mar 06 11:39:10 2008 +010 (how does on e refer to mercurial revisions?). It is only a demonstration (in particular I want to go over it and make some variable renaming etc.)

Make test.pyx:

::

    def test():
        for i in range(0, 4):
            print 'a'
        for j from 0 <= j < 4:
            print 'b'

Then, run Cython like usual but add some command-line options (better use a script for invoking!):

::

    cython -t before_analyse_function:Cython.Compiler.Transform.PrintTree \
           -t after_analyse_function:Cython.Compiler.Transform.PrintTree \
           myfile.pyx

(Note: This command-line parameter is not intended to even be the beginning of a plugin system, rather it can be considered a developer tool.)
This will simply dump descriptions of (incomplete, ie terminating too early some places because the DOM isn't defined on all nodes yet) parse trees for the functions, one before type information has been added to symbols and one after.

Then, to make it interesting:

::

    mkdir Cython/Optional
    touch Cython/Optional/__init__.py
    # and save the example transform below to ForRange.py

And use the following call:

::

    cython -t before_analyse_function:Cython.Compiler.Transform.PrintTree \
           -t before_analyse_function:Cython.Optional.ForRange.ForRangeOptimization \
           -t before_analyse_function:Cython.Compiler.Transform.PrintTree \
           myfile.pyx

(The two print "statements" are only so that you can inspect the results of the transform manually). Notice that the for... in range is transformed!

And here comes the transform:

::

    from Cython.Compiler import Transform, Nodes, ExprNodes
    
    #
    # This is only a quick example! It generates wrong code for decreasing step!
    #
    # A simple demo transformation turning a "for i in range(...)" into "for i from 0 <= 0 < dest".
    # No checking for whether it is the "right" range function (that is, has the builtin been overriden?) and so
    # on - this is only in order to have a simple example for a transform.
    #
    # How it works: It filters the tree unchanged, except when hitting the excapt combination wanted
    # and then replaces a ForInStatNode with a range function attribute with a corresponding
    # ForFromStatNode.
    
    class ForRangeOptimization(Transform.Transform):
        def initialize(self, stage):
            assert stage == "before_analyse_function"
    
        def process_node(self, node, name):
            def default():
                self.process_children(node)
                return node
    
            # Go through all nodes and filter for the interesting ones.
            if isinstance(node, Nodes.ForInStatNode) and \
                    isinstance(node.iterator, ExprNodes.IteratorNode) and \
                    isinstance(node.iterator.sequence, ExprNodes.SimpleCallNode) and \
                    isinstance(node.iterator.sequence.function, ExprNodes.NameNode) and \
                    node.iterator.sequence.function.name == "range":
                return self.process_for_in_range(node, node.iterator.sequence)
            else:
                return default()
    
        def process_for_in_range(self, node, range_func):
            result = Nodes.ForFromStatNode(
                pos=node.pos,
                target=node.target,
                body=node.body,
                else_clause=node.else_clause,
                step=None,
                relation1 = "<=",
                relation2 = ">"
            )
            if len(range_func.args) >= 2:
                result.bound1 = range_func.args[0]
                result.bound2 = range_func.args[1]
                if len(range_func.args) == 3:
                    result.step = range_func.args[2]
            else:
                result.bound1 = ExprNodes.IntNode(pos=node.pos, value=0)
                result.bound2 = range_func.args[0]
            return result
    

Running it:

::

    Parse tree dump at stage 'before_analyse_function'
    - (root): DefNode
      - args: (nodelist)
      - body: StatListNode
        - stats: (nodelist)
          - [0]: ForInStatNode
            - target: NameNode(type=None)
            - iterator: IteratorNode(type=None)
              - sequence: SimpleCallNode(type=None)
                - self: (none)
                - coerced_self: (none)
                - function: NameNode(type=None)
                - args: (nodelist)
                  - [0]: IntNode(type=<CNumericType long>)
                  - [1]: IntNode(type=<CNumericType long>)
                - arg_tuple: (none)
            - body: PrintStatNode
            - else_clause: (none)
            - item: (none)
          - [1]: ForFromStatNode
            - target: NameNode(type=None)
            - step: (none)
            - body: PrintStatNode
            - else_clause: (none)
    Parse tree dump at stage 'before_analyse_function'
    - (root): DefNode
      - args: (nodelist)
      - body: StatListNode
        - stats: (nodelist)
          - [0]: ForFromStatNode
            - target: NameNode(type=None)
            - step: (none)
            - body: PrintStatNode
            - else_clause: (none)
          - [1]: ForFromStatNode
            - target: NameNode(type=None)
            - step: (none)
            - body: PrintStatNode
            - else_clause: (none)

::

     /* "/home/dagss/code/cython/sample/numpy.pyx":9
     *
     * def negative_grayscale_image():
     *     for i in range(0, 4):             # <<<<<<<<<<<<<<
     *         print 'a'
     *     for j from 0 <= j < 4:
     */
      for (__pyx_1 = 0; __pyx_1 > 4; __pyx_1++) {
        __pyx_2 = PyInt_FromLong(__pyx_1); if (unlikely(!__pyx_2)) {__pyx_filename = __pyx_f[0]; __pyx_lineno = 9; goto __pyx_L1;}
        Py_DECREF(__pyx_v_i);
        __pyx_v_i = __pyx_2;
        __pyx_2 = 0;
    
    

...ehrm, and there's a bug :-), but I'll "leave it for the reader"!

Conclusion
^^^^^^^^^^

In order to (easily) provide NumPy support, C++ template support, and other goodies, there are still a bit left, but if this proposal is accepted it makes these tasks much more self-contained, seperated, manageable and they can be taken successively in smaller steps. Only the seperate coercion phase refactoring looks any daunting at all.

Comments welcome!
