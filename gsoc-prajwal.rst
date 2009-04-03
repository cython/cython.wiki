## Please edit system and help pages ONLY in the master wiki!
## For more information, please see MoinMoin:MoinDev/Translation.
## IMPORTANT NOTE:
## When you use this page as a template for creating your project's groups page:
##  * please remove all lines starting with two hashes (##)
##  * except the acl line, please keep that, but remove one hash, so it reads #acl ...
##  * fix the acl line so it has the correct page instead of the sample Project/AdminGroup
##  * the "ME" will be automatically replaces with your name when you save the page
##acl Project/AdminGroup:read,write,delete,revert
##master-page:Unknown-Page
##master-date:Unknown-Date
#format wiki
#language en
 . .

Google Summer of Code 2009 Proposal -- Control flow analysis for Cython
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Author: Prajwal Suhas P

Content:

** Summary**

Programs spend most of their time in loops and inside recursive cycle, therefore there is a larger payoff for optimizations that exploit loop structure. Moreover many special optimizations can be performed on loops. Control flow analysis plays a large role in code optimization. For example what can we know about the possible values of a variable at a given point in a program? If Cython can know that it is impossible for a variable to be None in a given situation one can safely drop a check to see if it is; likewise, checks can be safely dropped if it is known that a given array access will always be within the array bounds.

::

    For example the given cython code -
    
    a = 2
    
    if a is not None:
       print a
    
    generates the corresponding c code -
    
    __pyx_1 = __Pyx_GetName(__pyx_m, __pyx_kp_a);
     if (unlikely(!__pyx_1)) {
        __pyx_filename = __pyx_f[0];
        __pyx_lineno = 3;
        __pyx_clineno = __LINE__;
        goto __pyx_L1_error;
    }
    __Pyx_GOTREF(__pyx_1);
    __pyx_t_1 = (__pyx_1 != Py_None);
    __Pyx_DECREF(__pyx_1); __pyx_1 = 0;
    if (__pyx_t_1) {
    
    /* "/root/development/cython/control_flow.pyx":4
    
    if a is not None:
        print a
    
      __pyx_1 = __Pyx_GetName(__pyx_m, __pyx_kp_a);
    if (unlikely(!__pyx_1)) {
        __pyx_filename = __pyx_f[0];
    __pyx_lineno = 4;
    __pyx_clineno = __LINE__;
    goto __pyx_L1_error;
    }
    __Pyx_GOTREF(__pyx_1);
    if (__Pyx_PrintOne(__pyx_1) < 0) {
        __pyx_filename = __pyx_f[0];
        __pyx_lineno = 4;
        __pyx_clineno = __LINE__;
        goto __pyx_L1_error;
    }
    __Pyx_DECREF(__pyx_1); __pyx_1 = 0;
    goto __pyx_L2;
    }
    

If cython knows that variable a is not None, it can avoid the check to see if it is not None. The same control flow optimization can be performed by the c compiler when it compiles this c output, but control flow analysis has far reaching implications than *just* the case specified above.

This project has big consequences for the user-friendliness of Cython. Currently, one must make a choice between safety and speed, between checked access and fast access. This project would give the best of both worlds: One could insert checks for safety, but avoid doing expensive redundant checking, making the "safe mode" potentially almost as quick as the fast mode.

**Schedule**

**Start of program:**

Getting to speed with cython code base and understand where control flow logic would be implemented in cython.

**Midterm evaluation:**

Eliminating redundant None check case will be my concrete goal for the midterm evaluation. Will update and add more goals to my midtem evaluation by mid may, since by then i should be up to speed with the cython codebase.

**Final evaluation:**

The final goal  will be to establish a suitable representation of the possible execution paths inside a function (and, less importantly, the global module code). So this really is about finding and implementing an efficient way for establishing, maintaining and querying the control state of a function at each parse tree node.

The next priority in line, if time permits, would be to understand the other areas where control flow analysis in cython can be implemented and implement it in the cython code base. It would be nice, if my mentor/cython-dev community decide the other final-evaluation goals as i work on the project. Since the project is very much algorithmic in nature, I believe no specific timeframe can be applied to this project. The schedule would involve understanding more of where we can introduce control flow analysis in cython's optimization pipeline and implementing them as and when needed.

**About Me:**

I'm Prajwal Suhas P, a final year engineering student at The National Institute of Engineering, Mysore, India, and am majoring in Computer Science. I am an avid coder and have won many c coding competitions. I am also involved in algorithm competitions and my current project is an algorithm analysis tool which finds the space and time complexity. I have been coding in python from almost 6 months and i am actively following the mailing list.

I am in touch with Robert Bradshaw, Stefan Behnel, Dag Sverre Seljebotn and the cython community and i am keenly following the developments in the mailing list. I have also spoken to Anoop Saldanha who's keen on co-mentoring me for this project. Recently i committed a patch(#203) and currently i am working on tracing the cython code base for a better understanding of how the cython compiler works. The current project which i am taking, i.e. "control flow analysis" is a complex one and requires considerable experience in this field but i would like to take this a challenge and a learning experience and i would contribute for this project and cython after the gsoc time frame as i understand that there is no proper fixed work in this area and we would well pass the gsoc time frame. This would also help me to be a long term contributor to cython.

**Contact Info:**

email id: psp.reachable<at>gmail<dot>com

contact no: +919902358124

IRC nick: pajju

::

