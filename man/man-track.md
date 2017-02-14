### NAME
`track` - pause the script until the file is modified

### SYNOPSIS
<code>track [-a] <em>FILE</em> [...]</code>

### DESCRIPTION
Pause the script until the file is modified. Modification is deduced from modification time.  

When multiple files are tracked, two behaviors are possible : resume the script when one file is modified, or when every file is modified.

### OPTIONS
_`FILE`_ : the file(s) to track

`-o`, `--or` : only one modification is needed (default behavior)

`-a`, `--and` : every file must be modified
