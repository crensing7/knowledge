## General
- Stream Editor
- Parsing and transforming test from input streams or files
- sed [options] 'command' file
## Options
- -n
    - Suppress output
- -e [script]
    - Add the script to the command 
- -f [script-file]
    - Add script file to the command
- -i
    - Edit files in place
- -l [N]
    - Specify the desired line-wrap length
- -E
    - Extended regex
- -s
    - Consider files as separate rather than single stream
- -u
    - Load minimal amounts of data from the input files and flush output buffers
- -z
    - Separate lines by NUL characters
## Commands
- s/regex/
    - Substitute
- /regex/d
    - Delete
- /regex/p
    - Print 
- q
    - Quit
- [line]i\[replace]
    - Insert
- [line]a\[replace]
    - Append
- [line]c\[replace]
    - Change
- y/pattern/pattern/
    - Transform (character level subtitute)
- r [file]
    - Appends file to lines in file
    - N r [file]
        - Appends only [N] line to lines in target file
## Other
- [num]
    - Designates line number








