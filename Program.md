Once rules have been created, the must be compiled into a program. This calculates how the rules will interact with each other.

Namespace: `naga.lang`  
Functions:  
&nbsp;&nbsp;&nbsp;&nbsp;`(create-program rules axioms)`  

Creates a program from a seq of rules, and a seq of axioms. Seqs may be empty. Returns a Program, which is of the form  
```clojure
{:rules rule-sequence  
 :axioms axiom-sequence}
```
This structure is not the same as what was originally returned by the Pabu parser (or manually created), as the rules will have been recreated with special annotations required for execution.