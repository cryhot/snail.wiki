### NAME

`mmake` - mill make

### SYNOPSIS

<code>mmake [_OPTION_]... [_TARGET_]...</code>

### DESCRIPTION

Run the `make` command in loop.  
The loop waits until `make` has something to do. Then the cycle executes, and the exit status is highlighted at the end.  

### OPTIONS

_`OPTION`_, _`TARGET`_ : arguments given to the `make` command

### SEE ALSO

[`mill`][man mill],
[`make`][man make],
[`how`][man how]



[man mill]: man-mill
[man how]:  man-how

[man make]: https://linux.die.net/man/1/make
