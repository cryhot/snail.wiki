### NAME

`how` - show a command exit status

### SYNOPSIS

<code>how [_COMMAND_]...</code>

### DESCRIPTION

Show the given command status. The status can be _SUCCESS_ or _FAILURE_.  
If no command is specified, it refers to the last command (with `$?`).  

When the status is _FAILURE_ and the exit status differs from `1`, the exit status is specified.  

This command returns the exactly same exit status, which make it a transparent command.  

### OPTIONS

_`COMMAND`_ : the command(s) to execute (facultative)

### EXAMPLES

```sh
how make

how -- "$@"
# identical to
eval -- "$@"; how

make "${TARGETS[@]}"; how
# identical to
how 'make "${TARGETS[@]}"'
```
