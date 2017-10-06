## `{bresolve | :bresolve}` ##

Computes all possible variable assignments that render an abstracted
term `true`. The variant with leading colon is for usage during a [CITP](/wiki/citp) proof.

### Example ###


~~~~~
CafeOBJ> bresolve

** The following assignment(s) can make the term 'true'.
  (1): { P-5:Bool |-> true, P-4:Bool |-> true, P-3:Bool |-> true, P-2:Bool |-> true, P-1:Bool |-> true }
  (2): { P-5:Bool |-> false, P-4:Bool |-> true, P-3:Bool |-> true, P-2:Bool |-> true, P-1:Bool |-> true }
...
~~~~~

