### NAME

`mmake` - mill make

### SYNOPSIS

<code>mmake [-p _PERIOD_] [_OPTION_]... [_TARGET_]... </code>

### DESCRIPTION

Run the `make` command in loop.  
The loop waits until `make` has something to do. Then the cycle executes, and the exit status is highlighted at the end.  

### OPTIONS

`-p`, `--period` _`PERIOD`_ : latency used by `mill` command

_`OPTION`_, _`TARGET`_ : arguments given to the `make` command

### SEE ALSO

[[<code>mill</code>|man-mill]],
[<code>make</code>][man make],
[[<code>how</code>|man-how]]



[man make]: https://linux.die.net/man/1/make
