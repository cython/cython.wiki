
CEP 903 - Abstract Syntax Tree
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * **Community status:** Accepted
 * **Implementation status:** Prototyped
 * **Comments:** This is part of [:FabrizioM]'s GSoC 2008 project proposal
 * [:enhancements/Ast/Status: Test status]

[[TableOfContents(2)]]

This Page describes the idea of introducing an Abstract Syntax Tree in Cython.

I suggest to follow the same transition made by Python from the 2.4 version to 2.5 [http://www.python.org/dev/peps/pep-0339 PEP0339]

Intro
^^^^^

In the current compilation phase, from Cython source to C code, two steps are involved:

 1. Parse the source code into a parse tree (Compiler/Parser.py)
 1. Emit C code based on the parse tree (Compiler/Nodes.py Compiler/ExprNodes.py)

This is not how a standard compiler works. The usual steps for compilation are:

 1. Parse source code into a parse tree (new Parser)
 1. Transform parse tree into an Abstract Syntax Tree (new Abstract Syntax Tree)
 1. Transform AST into a Control Flow Graph ( new Flow Graph)
 1. Emit C code based on the Control Flow Graph (Compiler/Nodes.py Compiler/ExprNodes.py)

Compare the current code for the 'if' stmt

::

    #!python
    def p_simple_expr(s):
        pos = s.position()
        expr = p_or_test(s)
        if s.sy == 'if':
            s.next()
            test = p_or_test(s)
            if s.sy == 'else':
                s.next()
                other = p_test(s)
                return ExprNodes.CondExprNode(pos, test=test, true_val=expr, false_val=other)
            else:
                s.error("Expected 'else'")
        else:
            return expr

to the new one

::

    #!python
    ast = parser.parse (source)
    ast.visit(AstVisitor())
    
    class AstVisitor:
        ...
        def visitIfStmt (self, node):
           node.test.accept (self)
           node.then.accept (self)
           node.else_.accept (self)
    

To generate the AST, you provide the required action. For example the for_stmt to build the ast.For Node:

::

    #!python
    def build_for_stmt(builder, nb):
        """for_stmt: 'for' exprlist 'in' testlist ':' suite ['else' ':' suite]"""
        atoms = get_atoms(builder, nb)
        else_ = None
        # skip 'for'
        assign = to_lvalue(atoms[1], consts.OP_ASSIGN)
        # skip 'in'
        iterable = atoms[3]
        # skip ':'
        body = atoms[5]
        # if there is a "else" statement
        if len(atoms) > 6:
            # skip 'else' and ':'
            else_ = atoms[8]
        builder.push(ast.For(assign, iterable, body, else_, atoms[0].lineno))

Where the ast.For in the last line is:

::

    #!python
    class For(Node):
        def __init__(self, assign, list, body, else_, lineno=None):
            self.assign = assign
            self.list = list
            self.body = body
            self.else_ = else_
            self.lineno = lineno
    
    #   ...
        def accept(self, visitor):
            return visitor.visitFor(self)

Notice here the visit Method. The AstNodes support the [:enhancements:/Ast/Visitor: VisitorPattern]

Once you create the AST to convert it to the Cython actual representation you create a CythonVisitor:

::

    #!python
    class CythonVisitor(ASTVisitor):
        # ...
        def visitCFunction (self, node):
            pos = (__file__, 0, node.lineno)
            basenode = CSimpleBaseTypeNode(pos,name = 'int',module_path = [],is_basic_c_type = True,signed = 1,longness = 0,is_self_arg = False)
            base = CNameDeclaratorNode(pos, name = node.name, cname = node.name)
            declarator = CFuncDeclaratorNode (pos,base = base,args = [],has_varargs = False,exception_value = None, exception_check = 0,nogil = True, with_gil = False)
            suite = node.code.accept(self)
            return CFuncDefNode(pos,visibility = 'private',base_type = basenode, declarator = declarator, body = suite,doc = node.doc,modifiers = [],api = False, overridable = False)
        # ...

The above code is just a prototype of course. But it already translates with the new parser small Cython programs.
The CFuncDefNode and other classes are used unmodified.

To use the ASTVisitor you simply do:

::

    #!python
    v = CythonVisitor()
    tree = ast.accept (v)

The main benefit of this approach is this: you can feed different AstVisitor for a same ast.
This is really useful if you want to support different Python API versions:

::

    #!python
    if opt.output == PYTHON_23:
       v = CythonVisitor23()
    elif opt.output == PYTHON_24:
       v = CythonVisitor24()
    elif opt.output == PYTHON_25:
       v = CythonVisitor25()
    
    tree = ast.accept (v)
    output_code (tree)
    # untested code

Why this is needed?
Every release of Python API brings new C API features.
You can add support for new C API language feature in a clear way.
Look at the new [http://docs.python.org/whatsnew/ports.html Python 2.5 API] features especially the big change for the [http://www.python.org/dev/peps/pep-0353/ Py_ssize_t]
at a high level should look like:

::

    #!python
    class CythonVisitor24(ASTVisitor):
        # ...
        def visitIndex (self, node):
            return ssize_tProducer(node)
        # ...
    
    class CythonVisitor25(ASTVisitor):
        # ...
        def visitIndex (self, node):
            return Py_ssize_tProducer(node)
        # ...
    #untested invented code

Right now, handling the logic for different versions will involve to plug obscure if in the parser.

More AST features:
On fly code injection
For the example supporting the with statement ([:enhancements/with: an other proposal] will be easy:
You simply detect the WithNode in the generate AST and replace it with an new generate AstNodes:

::

    #!python
    class ASTVisitor:
          def expandWith (self, node):
            with_transform = """
            mgr = (%(EXPR)s)
            exit = mgr.__exit__  # Not calling it yet
            value = mgr.__enter__()
            exc = True
            try:
                try:
                    %(VAR)s
                    %(BLOCK)
                except:
                    # The exceptional case is handled here
                    exc = False
                    if not exit(*sys.exc_info()):
                        raise
                    # The exception is swallowed if exit() returns true
            finally:
                # The normal and non-local-goto cases are handled here
                if exc:
                    exit(None, None, None)
            """ % {
                    EXPR : flatten(node.expr), # re transform ast to python code,
                    VAR : if node.value "%(VAR)s = value  # Only if "as VAR" is present" % node.var or " ",
                    BLOCK : flatten(node.block)
                   }
            new_node = build_ast (with_transform_code ) # parse the code and generate an ast subtree
            return new_node
    
          def visitWithNode (self, node):
              return self.transformWith (node)
    

The above code is only a vision of how it would operate the With Transform, more advance transformations should be handled with the Mutator interface

For a complete FUNCTIONAL test case look at: /CythonVisitorTest

Pros
^^^^

 * Design improvement: Separation of how to parse the logic (Parser) from how to give a Meaning to it (Nodes, ExprNodes).
 * Peephole optimization like a = 10 * 5 directly in the AST
 * Code flow analysis could be implemented easily by

Cons
^^^^

  * should be clear that any future Pyrex feature parser-dependent will be not supported, but I am sure will be emulated without too much effort

  The previous code is functional but not yet published

Thanks for reading! (and Sorry for the BAD English)

-----

Comments
^^^^^^^^

robertwb: Could you please write an example mutator for the visitWithNode? Re-creating and re-parsing a huge string is a bad idea on several levels (efficiency, loosing line number information, indentation woes, etc.)

robertwb: you need to have a way of actually modifying the grammar file, not just adding new nodes (e.g. the ``positional_arguments`` note must accept type information.

robertwb: your ``Py_ssize_t`` index visitor example doesn't make any sense, could you come up with a more concrete example?

robertwb: I would really like to see control flow, if possible, as a central part of the project
fabrizioM: here it is [:enhancements/FlowGraph: Control Flow ]

Subpages
^^^^^^^^

 * [:enhancements/Ast/Visitor: Visitor Interface]
 * [:enhancements/Ast/Mutator: Mutator Interface]
