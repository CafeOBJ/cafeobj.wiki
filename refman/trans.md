## `trans [ <label-exp> ] <term> => <term> .` ##

Defines a transition, which is like an equation but without
symmetry. 

See [`eq`](/CafeOBJ/cafeobj/wiki/eq) for specification of requirements on `<label-exp>`
and the terms.

Transitions and equations server similar, but different purpose. In
particular, reductions (both with or without behavior axioms used) do
not take transitions into account. Only [`exec`](/CafeOBJ/cafeobj/wiki/execute) also uses
transitions. On the other hand, the built-in 
[search predicate](/CafeOBJ/cafeobj/wiki/searchpredicate) searches all possible transitions
from a given term.

