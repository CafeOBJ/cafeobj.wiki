## `step` switch ##

Possible values: `on` `off`, default `off`.

With this switch turned on, rewriting proceeds in steps and prompts
the user interactively. At each prompt the following commands can be
given to the stepper (with our without leading colon `:`): 

`help`
:   (`h`, `?`) print out help page
`next`
:   (`n`) go one step
`continue`
:   (`c`) continue rewriting without stepping
`quit`
:   (`q`) leave stepper continuing rewrite
`abort`
:   (`a`) abort rewriting
`rule`
:   (`r`) print out current rewrite rule
`subst`
:   (`s`) print out substitution
`limit`
:   (`l`) print out rewrite limit count
`pattern`
:   (`p`) print out stop pattern
`stop [<term>] .`
:   set (or unset) stop pattern
`rwt [<number>] .`
:   set (or unset) max number of rewrite

Other standard CafeOBJ commands that can be used are [`show`](/CafeOBJ/cafeobj/wiki/show),
[`describe`](/CafeOBJ/cafeobj/wiki/describe), [`dirs`](/CafeOBJ/cafeobj/wiki/dirs), [`set`](/CafeOBJ/cafeobj/wiki/set), [`cd`](/CafeOBJ/cafeobj/wiki/cd), 
[`ls`](/CafeOBJ/cafeobj/wiki/ls), [`pwd`](/CafeOBJ/cafeobj/wiki/pwd), [`pushd`](/CafeOBJ/cafeobj/wiki/pushd), [`popd`](/CafeOBJ/cafeobj/wiki/popd), 
[`lisp`](/CafeOBJ/cafeobj/wiki/lisp), [`lispq`](/CafeOBJ/cafeobj/wiki/lisp), and (on Unix only)
[`!`](/CafeOBJ/cafeobj/wiki/commandexec).

