### NAME

`track` - pause the script until the file is modified

### SYNOPSIS

<code>track [-t|-T <em>TIMEOUT</em>] [-o|-a] [-g|-w] <em>FILE</em>...</code>

### DESCRIPTION

Pause the script until the file is modified. Modification is deduced from modification time.  
If a file does not exists, it is still tracked; creations and deletions of files still count as modifications.  

When multiple files are tracked, two behaviors are possible : resume the script when one file is modified, or when every file is modified.

File name patterns can be matched with the option `-g` (or `-w`), using the same syntax as globbing, which must be activated.  
The pattern must be quoted, or it will be expanded before given to the function, and `track` won't detect changes like new file creation.  

### OPTIONS

_`FILE`_ : the file(s) to track

`-o`, `--or` : only one modification is needed (default behavior)

`-a`, `--and` : every file must be modified

`-t`, `--timeout` _`TIMEOUT`_ : if the time is up, resume the script and return 255

`-T`, `--delay` _`TIMEOUT`_ : same as -t, but do nothing until TIMEOUT is up

`-g`, `--glob` : activate post globbing

`-w`, `--wildcard` : alias for `-g`

### EXIT STATUS

`0` : if OK (change detected)

`1` : if invalid parameters

`255` : if interrupted while the conditions weren't fulfilled

### EXAMPLES

```sh
track -w "*.txt"

track -w "/dev/sd?"

track -w "/dev/sd[a-z]"

track -w "/dev/sd[^a]*"
```
