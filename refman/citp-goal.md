## `:goal { <sentence> . ... }` ##

Define the initial goal for CITP

Related: [`citp`](/CafeOBJ/cafeobj/wiki/citp)

### Example ###


~~~~~
CafeOBJ> select PNAT .
PNAT> :goal { 
   eq [lemma-1]: M:PNat + 0 = M . 
   eq [lemma-2]: M:PNat + s N:PNat = s( M + N ) . 
}
~~~~~

