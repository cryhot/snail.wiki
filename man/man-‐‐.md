### NAME
`--` - increment a variable by one

### SYNOPSIS
<code>-- <em>VAR</em> [<em>MIN</em>] [<em>MAX</em>]</code>

### DESCRIPTION
Decrement a variable by one.  

If bounds are specified, switch to modular arithmetic, and the variable will iterate within the boundaries.  
The second bound is set to zero if not given.  
An unset variable will be set to the greatest bound if the last one is defined.  

### OPTIONS
_`VAR`_ : the decremented variable

_`MIN`_, _`MAX`_ : range boundaries (order does not matter)

### SEE ALSO
[[<code>++</code>|man-++]]
