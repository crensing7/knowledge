```
#!/bin/bash
#!/user/bin/env bash
```
- Comments
	- \#
- Variables
	- Should be lowercase
	- Strings
		- x = 'string'
	- Numbers
		- x = 9999
    - Range
        - y = {0..100}
- Shell
	- Reference
		- $variable
			- Reference variable
		- Special
			- $?
				- Exit status of last command 
			- \$$
				- PID of shell
			- $0
				- Name of shell
			- $*
				- String of arguments passed to script
			- $@
				- Separates arguments passed to script
			- $#
				- Number of arguments passed to script
	- Substitution
		- $(command)
			- Substitutes command inside parenthesis
		- <(command)
			- Pipes command output as file
	- Parameter
		- ${parameter}
			- Represents variable whose value you want to check or use
		- ${\[num]}
			- Refers to num argument passed to function
		- ${#parameter}
			- Returns length of parameter
		- ${parameter:-\[word]}
			- If parameter is unset, return \[word]
		- ${parameter:+\[word]}
			- If parameter is set, return \[word] 
		- ${parameter:=\[word]}
			- If parameter is unset, set to \[word]
		- ${parameter:?\[word]}
			- If parameter is unset, returns \[word] error message
- Logical Operators
	- \[command1] ; \[command2]
	    - Do command1, then command2
	- \[command1] && \[command5]  (AND)
	    - Run command2 ONLY if command1 succeeded
	- \[command1] || \[command2]  (OR)
	    - Run command2 ONLY if command1 fails
	- \[command1] & \[command2]
	    - Runs both commands
- Comparisons
	- Numerical
		- -lt : Less than
		- -gt : Greater than
		- -eq : Equal
		- -ne : Not Equal
		- -le : Less or Equal
		- -ge : Greater or Equal
	- Logical
		- -n  : Not empty
		- -z  : Empty
		- &&  : And
		- ||  : Or
		- !   : Not
	- Type
		- -f  : File
		- -d  : Directory
		- -e  : Both
	- Permissions
		- -r  : Read
		- -w  : Write
		- -x  : Execute
- Function
```
function [name] {
	code
	code
	code
}
``` 
- Conditionals
```
if [[ expression ]]; then
	command
elif
	command
else
	command
fi

for [item] in [list]; do
	command
done

while [condition]; do
	command
done

case [$variable] in
	pattern1)
		command;;
	pattern2)
		command;;
	* )
		default commands;;
esac

```
- Formatting
    - String
        - printf '%s %03d' $i $j
        - %s
            String
        - %d
            Number
    - Trim
        - printf "${s\[type]\[glob]}
        - Types
            - #  (Prefix short)
            - ## (Prefix long)
            - %  (Suffix short)
            - %% (Suffix long)




