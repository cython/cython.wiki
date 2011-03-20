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
 * analyse_types() refactoring
 * control flow analysis
 * dependency graph for ``NameNode``s
 * improve the with statement (module scope, performance, etc.)
 * line tracing (enables coverage analysis)
 * accelerating the stdlib with Cython (e.g. difflib, sre_compile, weak containers), see [[recent python-dev thread|http://thread.gmane.org/gmane.comp.python.devel/122273/focus=122716|recent python-dev thread]]

Locations
^^^^^^^^^

 * Munich works well (until end of April), proposed: March 2-6 or March 30-April 3rd.
 * Probably, Berkeley would be able to host as well (looking at William's NSF grant), as would University of Washington
 * How about in Paris, after or before EuroScipy. The EuroScipy organization can probably have rooms for free at ENS. Contact Gael Varoquaux if you are interested
     * Dag: I positively can't make it in August (can't make EuroScipy either :-( ). But the rest of you should feel free.
     * Gael: On a personal note: too bad, we'll miss you. With regards to the workshop, I extend my offer to help organizing it in Paris at any date if people are interested, but I can't warrant that anybody from the Paris crowd will come.
 * For a hacking-oriented workshop, one thing that's worked well for Sage Days is to rent out a small house and all work from there.

Talks
^^^^^

[SB]: It would be nice to include both a series of general Cython talks (for interested non-core developers and locals to join) and a series of core development talks, be it about things that were achieved but are worth noting/explaining or about future development directions.

Talks for Cython core developers:

 * ?

General talks for Cython users:

 * Cython tutorial (? Stefan?)
 * Cython core development for beginners (?)
 * Cython gdb debugging tutorial (Mark)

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

Local travel information for München
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

[[main public transport lines as PDF|http://mvv-muenchen.de/web4archiv/objects/download/schnellbahn-netzplan2011.pdf|main public transport lines as PDF]]

[[public transport connection planner|http://mvv-muenchen.de/en/home/timetable/journeyplanner/index.html|public transport connection planner]]
