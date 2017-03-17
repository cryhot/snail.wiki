### NAME

`++` - increment a variable by one

### SYNOPSIS

<code>++ <em>VAR</em> [<em>MIN</em>] [<em>MAX</em>]</code>

### DESCRIPTION

Increment a variable by one.  

If bounds are specified, switch to modular arithmetic, and the variable will iterate within the boundaries.  
The second bound is set to zero if not given.  
An unset variable will be set to the least bound if the last one is defined.  

With boundaries given, when the variable (re)start a cycle the error code 255 is returned (instead of 0). This let you chain the commands with `||`.  

### OPTIONS

_`VAR`_ : the incremented variable

_`MIN`_, _`MAX`_ : range boundaries (order does not matter)

### EXIT STATUS

`0` : if OK and no revolution

`1` : if invalid parameters

`2` : if previous value is inconsistent

`255` : if OK and revolution (modular arithmetic)

### EXAMPLES
```sh
++ SECOND 59 || ++ MINUTE 59 || ++ HOUR 23
```

### SEE ALSO
[[<code>--</code>|man-‐‐]]
