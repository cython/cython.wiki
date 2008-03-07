
import *
^^^^^^^^

The issue is that the actual names inserted into the scope can only be determined at runtime. I would propose that this only be enabled at the module-level scope to avoid costly lookups and other major complications. Python now makes this assertion too for similar reasons. (See the bottom of http://docs.python.org/ref/import.html.)

Cons
^^^^

One would not be able to override a builtin function with something of the same name from *. Also, this would disable the compile-time name-error warnings.

Explicit imports of course can be done anywhere.
