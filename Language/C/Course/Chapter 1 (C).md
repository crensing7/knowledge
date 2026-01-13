```
#include <library>
main ()
{
	function;
	function;
	return 0;
}
/* comment */
```
## Optimization
- Try to reduce redundant variables
	- For word counting function, instead of having variable for whether in/out of word AND count of word length, just use the word length > 0 to check if we are in word
- Make for loop as efficient as possible, do not just ++i to spam through it and manually make stuff happen
- Generate array 
```
for (i=0; c = getchar(); ++i) {
	array[i] = c;
}
```
## General
- Integer division truncates
	- 2 / 5 = 0
- EOF = End of File = -1
	- Ctrl + D on Linux
- \0 = Null terminator
	- Used to terminate string arrays
- For loop can be used just as iterator
	- Doesn't need inside function
- Assignments 
	- Read from RIGHT to LEFT
	- ( x = y = 0 )	
	- ( x = ( y = 0 ) )
- getchar() returns ascii value, can be converted to digit using (ascii - '0')
- Remove component from while statement and add under as 'if' statement to check for additional things outside loop
- Flush leftovers characters in stdin after reading
- Bounds checks when filling arrays (i < LIMIT - 1)
- Null-terminate strings before printf("%s")
- i%x=y
	- x = gap
	- y = offset
- for (;;) is valid, can omit any argument from loop
- for (i,j; i<j; i++, j--) can use commas in between ;
## Strings
- Format Specifier
	- %s  : String
	- %c  : Character
	- %d  : Signed Integer
	- %u  : Unsigned Integer
	- %f  : Float + Double
	- %e  : Scientific notation
	- %g  : Shorter of %f and %e
	- %x  : Hex
	- %h_ : Short \_Type_
	- %l_ : Long \_Type_
	- %zu : Size_t
	- Special
		- %\[#].\[#]f : Pad/Truncate to #
		- %-\[#]d : Left-Pad to #
		- %0\[#]d : 0-Pad to #
- Escape Sequence
	- \b : Backspace
	- \f : Formfeed
	- \n : Newline
	- \r : Carriage return
	- \t : Horizontal Tab
	- \v : Vertical Tab
## Variables
- Internal
```
[type] name = value;
```
- External
```
int name;
void main() {
	extern int name;
}
```
- Modifiers
	- short
		- Short Integer
	- long
		- Long Integer
	- const
		- Variable does not change
- Types
	- int
		- Integer
	- float
		- Real number
	- double
		- Long Real number
	- char
		- Single byte character
	- void
		- Returns nothing
	- size_t
		- Unsigned int of size
## Operators
- + : Addition  
- - : Subtraction
- * : Multiplication 
- / : Division
- % : Modulus
## Conditions
- >  : Greater
- >= : Greater or Equal
- <  : Less
- <= : Less or Equal
- == : Equals
- != : Not equal
- ++ : Increment 1
- \-- : Decrement 1
- && : AND
- || : OR
## Statements
- Declaration
```
int a;
int math(x, y);
```
- Definition
```
int a = 5;
int math(x, y) {
	function;
	function;
}
```
- Conditional
```
while () {
	function;
	function;
	function;
}

for (init; condition; action) {
	function;
	function;
	function;
}

if (condition) {
	function;
}
else if {
	function;
}
else {
	function;
}
```
## Arrays
- Fixed size at compile time
- Init
```
[type] name[size] = {value, value, value};
```
- Elements
```
name[index] = new;
```
- String
```
string[] = "hello";
```
## Functions
```
return-type name(parameters);

return-type name(parameters) {
	declarations;
	statements;
	return;
}
```
- Parameter
	- Listed in function declaration or definition
- Argument
	- Actual value passed to function during runtime
		- Variable : Passed by Value
		- Array    : Passed by Reference
## Constants
- Symbolic 
	- \#define \[NAME] \[value]
- Character
	- 'a' = 65
	- "a" = a
- Enumeration
	- enum months {JAN=1, FEB, MAR, APR, MAY, JUN, JUL, AUG, SEP, OCT, NOV, DEV}
