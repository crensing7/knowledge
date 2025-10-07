## General
- Arrow keys scroll source code
## Script
- -x \[path]
	- Execute script file
- ex \[command]
	- Executes command
## Commands
- refresh
	- Refresh the display
- layout 
	- src
		- Shows source code
	- asm
		- Shows assembly
	- regs
		- Shows registers
- directory .
	- Reload cache
- focus
	- Change focus for scrolling
## Functions
```
if condition
> command
> end

while condition
> command
> end
```
### Breakpoints
- break \[point]
	- Set breakpoint at line, function, etc
- catch syscall \[syscall]
	- automatically breaks on syscall
- continue
	- Move to next break point
- info
	- breakpoints
		- Show breaks and watches
	- display
		- Shows display expressions
### Execution
- run
	- Execute the program
- n
	- Next line
- s 
	- Step into function
- finish
	- Step out of function
- c
	- Continue execution
### Info
- frame
	- Shows stack frame
- registers
	- Shows register values
- print
	- variable
	- $register
	- \*array@len
    - /c
        - Display as char
	- /x
		- Display in hex
- watch
	- variable
	- $register
	- \*array@len
- display 
	- variable
	- $register
	- /c
		- Shows characters instead of [[ASCII (American Standard Code for Information Interchange)|ASCII]] value
	- /x
		- Display in hex
- bt
	- Shows call stack
## Memory
- display/\[n]\[s]\[f]x
- x/\[n]\[s]\[f]x 
	- $register
		- Display/print value at memory address of register
	- 0xffffff
		- Display/print value at direct memory address
	- size
		- b: byte
		- h: 2 bytes
		- w: 4 bytes
		- g: 8 bytes
	- format
		- d: decimal
		- x: hex
		- s: string
		- i: instruction
### Modify 
- clear \[breakpoint]
	- Remove breakpoint
- delete \[num]
	- Deletes watch \[num]
- disable \[num]
	- Disables watch \[num]
- enable \[num]
	- Enables watch \[num]
- undisplay \[num]
	- Removes display expression \[num]





