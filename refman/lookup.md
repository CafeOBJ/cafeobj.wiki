## `look up <something>` ##

displays the location (module) and further information
where `<something>` has been defined.

### Example ###

~~~~~
open INT .
%INT> look up Nat .

Nat
  - sort declared in NAT-VALUE
  - operator:
    op Nat : -> SortId { constr prec: 0 }
    -- declared in module NAT-VALUE

%INT>
~~~~~

