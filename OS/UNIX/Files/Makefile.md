- Script for compiling or building binaries
- Can also provide means of updating a software package
- Make command invokes [[gcc (GNU Compiler Compilation)|gcc]]
```
// Structure
target: dependencies
	gcc command;

// General compilation
%: %.c
	gcc -Wall -Wextra -o $@ $<

// Object compilation
CC = gcc
CFLAGS = -Wall -Wextra
OBJS = file1.o file2.o file3.o

program: $(OBJS)
	$(CC) $(CFLAGS) $(OBJS) -o $@

%.o: $.c
	$(CC) $(CFLAGS) -c $< -o $@
	
```
- Variables
	- %  : Wildcard
	- $@ : Target
	- $< : First dependency
	- $^ : All dependencies