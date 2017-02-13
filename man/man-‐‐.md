### NAME
`--` - increment a variable by one

### SYNOPSIS
<code>-- <em>VAR</em> [<em>MIN</em>] [<em>MAX</em>]</code>

### DESCRIPTION
Decrement a variable by one.  
If one bound is specified, the other one is set to zero by default, and the variable will iterate within the boundaries.  
An unset variable will be set to the greatest bound if the last one is defined.  

### OPTIONS
_`VAR`_ : the decremented variable

_`MIN`_,_`MAX`_ : range boundaries (order does not matter)

### SEE ALSO
[[<code>++</code>|man-++]]
