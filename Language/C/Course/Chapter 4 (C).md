- Functions cannot be declared inside another function
- External linkage
	- All references to variable or function are the same
- Variable types
	- External 
		- Globally accessible
		- Used to reduce arguments and return values
        - May only be one copy per source program
		- Declaration
			- Announces the properties
		- Definition
			- Causes storage to be set aside
	- Static
		- File accessible ONLY
		- Cannot be extern defined from another file
    - Register
		- Advised compiler that variable will be heavily used
		- Designed to be placed in machine registers to improve speed
			- Compilers are free to ignore this
## Scope
- The scope of a name is the part of the program within which the name can be used
- Local variables of the same name in different functions are unrelated
- External variables last from the point at which it is declared to the end of the file being compiled
## Header Files
- Used to centralize declarations and definitions
- May have to be broken up into sub-modules depending on project size
## Initialization
- External and static variables 
	- Guaranteed to be initialized to zero
	- Initializer must be a constant expression
- Automatic and register variables 
	- Undefined initial values
	- Initializer is not restricted to being a constant
- Arrays
	- May be initialized by following its declaration with a list of initializers enclosed in braces and separated by commas
	- If there are fewer initializers for an array than the specified size, the others will be zero for external, static and automatic variables
	- It is impossible to specify a repeated initializer or place an initializer in the middle of an array without previous values
	- Character arrays are a special case where a string may be specified instead of the full array with terminator
## Recursion
- When a function calls itself it gets a fresh set of all the automatic variables, independent of the previous set
## Preprocessor
- File Inclusion
```
#include <filename> - Standard libraries
#include "filename" - User libraries
```
- Macro
```
#define [name] [replacement] [text]
```
- Conditional Selections
```
#if SYSTEM == SYSV
#define HDR "sysv.h"
#elif SYSTEM == BSD
#define HDR "bsd.h"
#elif SYSTEM == MSDOS
#define HDR "msdos.h"
#else
#define HDR "default.h"
#endif
#include HDR
```