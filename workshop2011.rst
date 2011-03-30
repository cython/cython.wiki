## page was renamed from workshop1

The 1st international symposium on advances in Cython
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

William Stein:

::

    When some Cython developers are ready to all get flown somewhere cool
    to work together on Cython for a few days, all expenses paid, let me
    know. I'm serious.

See the NSF grant: http://wstein.org/grants/compmath09/

Both developers and users should be welcome, and contents will be adjusted to the mix of people present. (We can't promise funding to everybody who wants to attend, but everybody who wants to do something is up for consideration for funding even if there's no previous contributions to Cython.) There are some restrictions on reimbursed travel: http://www.tvlon.com/resources/FlyAct.html

Possible themes
^^^^^^^^^^^^^^^

 * Doc sprint
 * Push for Cython 1.0
 * Hashing out CEPs and find overall direction beyond 1.0

Core development topics
^^^^^^^^^^^^^^^^^^^^^^^

 * generators
 * ``DefNode`` vs. ``CFuncDefNode`` split
 * analyse_types() refactoring (refactor into transform?)
 * control flow analysis
 * dependency graph for ``NameNode``s
 * improve the with statement (module scope, performance, etc.)
 * line tracing (enables coverage analysis, better pdb support)
 * accelerating the stdlib with Cython (e.g. difflib, sre_compile, weak containers), see [[recent python-dev thread|http://thread.gmane.org/gmane.comp.python.devel/122273/focus=122716|recent python-dev thread]]
 * what to do with multithreading/concurrency
 * get Haoyu's Py3 patches merged
 * built-in lightweight Cython array type (+SIMD)
 * array syntax additions (Kurt's branch)
 * support for CPU/GPU/OpenMP/OpenCL
 * simplify cdef classes, get them closer to Python classes in semantics
 * standard interface for "unpackable" Cython functions for C callbacks
 * 1.0 (Python features, language stability)
 * documentation (clean up, document "new" features)
 * testsuite cleanup (accessibility: find test for feature x)
 * pure Python mode improvements

Location
^^^^^^^^

München

 * Mannheimer Straße 17, see [[the map|http://maps.google.de/maps?f=q&source=s_q&hl=de&geocode=&q=Mannheimer+Stra%C3%9Fe+17,+M%C3%BCnchen&aq=t&sll=51.151786,10.415039&sspn=17.533947,46.362305&ie=UTF8&hq=&hnear=Mannheimer+Stra%C3%9Fe+17,+M%C3%BCnchen+80803+M%C3%BCnchen,+Bayern&z=16|the map]]
 * Contact: Stefan Behnel, +49-172-8405156
 * Getting there: use the U3 or U6 to "Münchner Freiheit", then take the head exit towards Leopoldstraße/Clemensstraße and follow the wide street Leopoldstraße straight on from the subway station until you hit "Sulzbacher Straße" on the left (before you reach the larger "Rheinstraße"). "Mannheimer Straße" is just a bit down that street on the left, the house is right at the corner.
   * from central train station: any suburban in eastern direction ("Marienplatz"/"Ostbahnhof"), change into U3/U6 at "Marienplatz"
   * from airport: prefer the faster S8 over the S1, change into U3/U6 at "Marienplatz". Expect at least one hour of travel time from the airport.

Local travel information for München
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

[[main public transport lines as PDF|http://mvv-muenchen.de/web4archiv/objects/download/schnellbahn-netzplan2011.pdf|main public transport lines as PDF]]

[[public transport connection planner|http://mvv-muenchen.de/en/home/timetable/journeyplanner/index.html|public transport connection planner]]

Talks
^^^^^

See [[Open Cython Day|workshop1/OpenCythonDay|Open Cython Day]]

Attendees
^^^^^^^^^

Assuming time and place is a good fit, I'll attend:

||**Who**||**Location**||**When, roughly, is a good time**||
||Stefan Behnel||Munich, Germany||Feb-early Mar, Apr, Jul, Oct-Dec ||
||Dag Sverre Seljebotn||Oslo, Norway ||Feb-Jul, Nov-Dec||
||Robert Bradshaw||Seattle, USA||May-Oct||
||Mark Florisson||Enschede, Netherlands || Feb-Apr, Mid-Apr-Jun, Oct-Dec||
||Vitja Makarov|| Moscow, Russia || Feb-Mar, ??need visa?? ||
||Pauli Virtanen||Wurzburg, Germany||||
||Francesc Alted||Castelló, Spain||||
||Haoyu Bai||Singapore||||

Originally proposed locations
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 * Munich works well (until end of April), proposed: March 2-6 or March 30-April 3rd.
 * Probably, Berkeley would be able to host as well (looking at William's NSF grant), as would University of Washington
 * How about in Paris, after or before EuroScipy. The EuroScipy organization can probably have rooms for free at ENS. Contact Gael Varoquaux if you are interested
     * Dag: I positively can't make it in August (can't make EuroScipy either :-( ). But the rest of you should feel free.
     * Gael: On a personal note: too bad, we'll miss you. With regards to the workshop, I extend my offer to help organizing it in Paris at any date if people are interested, but I can't warrant that anybody from the Paris crowd will come.
 * For a hacking-oriented workshop, one thing that's worked well for Sage Days is to rent out a small house and all work from there.
