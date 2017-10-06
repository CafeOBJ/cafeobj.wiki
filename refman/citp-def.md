## `:def <symbol> = { <ctf> | <csp>}` ##

Assigns a name to a specific case splitting (`ctf` or `csp`),
so that it can be used as tactics in `:apply`.

Related: [`citp`](/wiki/citp)

### Example ###

~~~~~
:def name-1 = ctf [ <Term> . ]
:def name-2 = ctf-{ eq LHS = RHS . }
:def name-3 = csp { eq lhs1 = rhs1 . eq lhs2 = rhs2 . }
:def name-4 = csp-{ eq lhs3 = rhs3 . eq lhs4 = rhs4 . }
:apply(SI TC name-1 name-2 name-3 name-4)
~~~~~

