## `including ( <modexp> )` ##

Imports the object specified by `modexp` into the current
module. 

See [`module expression`](/CafeOBJ/cafeobj/wiki/moduleexpression) for format of `modexp`.

Related: [module expression](/CafeOBJ/cafeobj/wiki/moduleexpression), [`using`](/CafeOBJ/cafeobj/wiki/using), [`protecting`](/CafeOBJ/cafeobj/wiki/protecting), [`extending`](/CafeOBJ/cafeobj/wiki/extending)

## `:ind { on (<variable> ...) | 
'{' on (<variable> ...) 
    base (<Term> . ... <Term> .)
    step (<Term> . ... <Term> .)
'}'` ## {#citp-ind}

':ind on (<variable> ...)' defines the variable for the induction tactic of CITP.
':ind { ... }' defines induction variable(s) and base pattern and step pattern specified by <Term>s.

Related: [`citp`](/CafeOBJ/cafeobj/wiki/citp)

### Example ###


~~~~~
:ind on (M:PNat)
:ind { on (M:PNat) 
       base (<Term> . ... <Term> .) 
       step (<Term> . ... <Term> .)
     }
~~~~~

