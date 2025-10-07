## General
- Create filters to accept data from stdin, change it, and send to stdout
- Spaces are delimiters for fields on each line
- awk -F "delimiter" '/pattern/ {print $\[field]}' \[file]
## Special
- BEGIN (function)
    - Perform function before the input processing
- END (function)
    - Perform function after the input processing
- ~
    - Compares a field and regex
## Variables
- O (prefix)
    - Specify output format
- NR
    - Number of records 
- NF
    - Number of fields 
- RS
    - Record separator 
- FS
    - Field separator 
## Functions
- length(string)
    - Prints length of string
- substr(string, start, length)
    - Extracts substring from string
- index(string, search)
    - Returns the position of search in string
- match(string, regex)
    - Searches string for regex and returns index
- tolower(string)
    - Converts string to lowercase
- toupper(string)
    - Converts string to uppercase
- split(string, array, separator)
    - Splits string into elements of array using separator
- sub(regex, replacement, target)
    - Substitutes the first match of regex with replacement in target field
- delete array\[index]
    - Deletes the element at index from array
- system(command)
    - Executes the command in shell and returns the exit status
## Statements
- if()
- else()
- while()
- for()
- break
- continue