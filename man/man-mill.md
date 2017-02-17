### NAME
`mill` - run a command in loop

### SYNOPSIS
mill [-p PERIOD|-i] [-q|-b|-B] [-T TIMEOUT] [-C CONDITION] COMMAND...

<code>mill [-p <em>PERIOD</em>|-i] [-q|-b|-B] [-T <em>TIMEOUT</em>] [-C <em>CONDITION</em>] <em>COMMAND</em>...</code>

### DESCRIPTION
Run a command in loop.  
Each cycle of the loops is composed of several stages :
- the COMMAND is executed
- latency stage : wait PERIOD
- test the condition options (`-T`,`-C`)
- while any is true, restart from latency stage
- start a new cycle

### OPTIONS
_`COMMAND`_ : the command(s) to execute

`-p`, `--period` _`PERIOD`_ : latency between two cycles, in seconds (default 0.2, or 0 if any condition options specified)

`-i`, `--instant` : don't wait between cycles (similar to `-p 0`); generally used with `-C` or other

`-T`, `--timeout` _`TIMEOUT`_ : if the time is up since the beginning of the cycle, go to the next cycle

`-C`, `--condition` _`CONDITION`_ : if this command succeeds, go to the next cycle; this command can be used to set arbitrary latency 

`-q`, `--quiet` : output only the COMMAND output (default if session is not interactive)

`-b`, `--unbuffered` : fancy output in real time (default if any condition option specified and session is interactive)

`-B`, `--buffered` : fancy output, printed when the command execution ends (default if no condition option specified and session is interactive)
