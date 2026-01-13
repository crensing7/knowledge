## ANSI Additions
- Signed and unsigned forms of all integer types
- Floating point single and double precision
- String constants may be concatenated at compile time
- Enumerations have become part of the language
- Objects may be declared const
## Variable Names
- Letters and digits
	- _ counts as a letter
- First character 
	- Must be a letter
	- Should not be _
- lowercase: variables
- UPPERCASE: SYMBOLIC CONSTANTS
## Data Types and Size
- char  : single byte
- short : 16-bit
- int   : 32-bit
- long  : 64-bit
- float : single-precision floating point
- double: double-precision floating point
## Headers
- Include guard
```
#ifndef FILENAME_H
#define FILENAME_H
	code
	code
	code
#endif
```
## Conversion
- If signed type > unsigned type
	- Convert to signed
- Else
	- Convert to unsigned
```
int i;
char c;

i = c; // Char converted to int 
c = i; // Int converted to char (data loss)
```
- Casting
	- (type)expression
		- Expression is converted to type
- Function prototypes will auto cast upon function call
## Inc/Dec Operator
```
i = 5;
c = ++i; // C = 6
c = i++; // C = 5
```
## Bitwise
- &  : AND  
	- Bit mask
- |  : OR
	- Toggle ON
- ^  : XOR
	- Flip bits 
- ~  : Invert 
	- Clear bits
- << : Left Shift
- >> : Right Shift
- Octal
	- Used to generate bitmask
	- 0377 : 11111111
	- 015  : 00001101
## Assignment
```
(i = i + 2) == (i += 2)
(x *= y + 1) == (x = x * (y + 1))
```
- +=
- -=
- *=
- /=
- %=
- <<=
- >>=
- &=
- |=
- ^=
## Ternary Operator
```
if (a > b)
	z = a;
else
	z = b;
	
z = (a > b) ? a : b;
z = expression ? (value if true) : (value if false)
```
- Might wanna be spamming this shit lmao, seems very concise
## Column Print (cool shit)
```
for (i = 0; i < n: i++) {
	printf("%c%c", a[i], (i%20==19 || i==n-1) ? '\n' : ' ')
}
```
- i%20\==19
	- 20 sets the column width
	- 19 is the first iteration
## Precedence
- () \[] -> . 
- ! ~ ++ -- + - * (type)sizeof 
- * / %
- + -
- << >>
- < <= > >=
- == !=
- &
- ^
- |
- &&
- ||
- ?:
- = += -= \*= /= %= &= ^= |= <<= >>=
- ,