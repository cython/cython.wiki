
Dag Sverre's status
^^^^^^^^^^^^^^^^^^^

Worklog, my blockers, todos, what I'm working on...

Mercurial Repository
^^^^^^^^^^^^^^^^^^^^

http://hg.cython.org/cython-dagss/

Up next
^^^^^^^

*Update*: Hack #2 seems very promising, will have a look at that first, then B if hack #2 doesn't succeed right away. Added problem with B.

I should at least get a clearer picture of what B involves, now that I've got a picture of what A involves. That might involve actually just doing B. I've got a feeling that B can be done in a matter of hours but will bite me on the more advanced features (non-local buffers) but I should explore it.

Strategy
^^^^^^^^

Currently looking at two different paths. My opinion: First one is better but will not have time for a full version, need a hack somewhere or go for the second one.

Path A
^^^^^^

 * **buffers** -- Getting buffers working, depends on **temps** and **assignments**.
 * **assignments** -- Reducing number of ways assignments can happen (mailing list post about this). *Dependencies*: **temps**. *Side-effects*: Cleaning up ForInStatNode.
 * **temps** -- allocate_temps is run during analysis, meaning temp allocation is not robust against post-analysis transforms. I'm pretty sure that post-analysis transforms would be a good thing to have. A nice unified temp handling approach could be have if only **result_code**(dependency) was refactored (I'll describe what I have in mind if somebody asks). *Side effects*: Fix TryExceptNode so that only the right temps are decref-ed, with options for even more efficient strategies.
 * **result_code** -- Have result_code generated at code generation time, while anything that is saved before that should be saved as Entry references (i.e. the temporary result could be a temp_result_entry attribute etc.). *Side effects*: Working closures.

Possible hack #1: Temporaries could perhaps be hacked for the buffer case only by modifying Nodes.py to store just the temps I need in the relevant AssignmentNodes or IndexNodes. This is a bit ugly, but would mean I'm only left with **buffers** and **assignments** to get GSoC working, and then the rest (which need to happen at some point IMO, especially the last one, Pyrex is also going in that direction) can be done later.

Possible hack #2: Start a new round of temporaries after analysis, mark nodes with the temps they use, and run a transform which modifies Try...Nodes prior to code generation to add cleanup code for these new temps.

Path B
^^^^^^

Drop the transform approach, add buffer-specific code to IndexNode and NameNode, do all "figuring out stuff" at type analysis.

The big problem I see here is once you start with non-local buffers ... doing support for non-local buffers without transforms is not something I'd like to touch. But if one simply reduce the scope and go for local buffers only then this could be a nice solution.

Tasklist
^^^^^^^^

 1. Get buffers working for all kinds of assignments
 2. Bounds checking (easy once temps are in place)
 3. Non-local buffers (track scope exits etc.)
 4. Struct buffers.
 5. Documentation and tutorial for numerical users.
