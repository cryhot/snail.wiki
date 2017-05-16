### NAME

`how` - show a command exit status

### SYNOPSIS

<code>how [-p _INDEX_|-P|[_COMMAND_]...]</code>

### DESCRIPTION

Show the given command status. The status can be _SUCCESS_ or _FAILURE_.  
If no command is specified, it refers to the last command (with `$?`).  

When the status is _FAILURE_ and the exit status differs from `1`, the exit status is specified.  

This command returns the exactly same exit status, which make it a transparent command.  

The pipe-status mode provides more detailed informations, and can be enabled with `-p` (or `-P`).  
When the pipe-status mode is enabled, `how` can only refers to the last command.  
The content of `${PIPESTATUS[@]}` will be lost, but the error status is set to the first failure status among the selected pipe commands, or `0` if they are all successful.  

### OPTIONS

_`COMMAND`_ : the command(s) to execute (facultative)

`-p`, `--pipe-status` _`INDEX`_ : show the status of the `INDEX`-th command in a line of piped commands. If `INDEX` is a negative number, start counting from the end. If `INDEX` is `@`, all the piped commands are selected.

`-P`, `--pipe-status-all` : alias for `-p @`

### EXAMPLES

```sh
how make

how -- "$@"
# identical to
eval -- "$@"; how

make "${TARGETS[@]}"; how
# identical to
how 'make "${TARGETS[@]}"'

javac *.java | head -16; how -p 0
```
