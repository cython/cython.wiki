Inheritance is working good. Now we are working on 'new' and 'del' operators to instanciate C++ ocjects.
The keyword 'del' is already in use (Python using). But changes are needed on DelStatNode, to know what the object to be deleted is (Python or C++ object)
The 'new' is on work. It's a simple expression, so it needs to be tested on a function called by 'p_simple_expr', in this case, on 'p_power'.
