## `:cp { "[" <label> "]" | "(" <sentence> . ")" } >< { "[" <label> "]" | "(" <sentence> .")" }` ##

Computes the critical pair of the two given equations.
Here either a label or a full equation can be used to specify the equations.

Related: [`citp`](/CafeOBJ/cafeobj/wiki/citp)

### Example ###


~~~~~
:cp (ceq top(sq(S@Sys)) = I@Pid if pc(S@Sys,I@Pid) = cs .)
><
(ceq top(sq(S@Sys)) = J@Pid if pc(S@Sys,J@Pid) = cs .)
~~~~~

