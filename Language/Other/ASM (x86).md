# General
- kernel memory
	- highest possible addresses
	- stores information about current processes
- networking integers are big endian
## Text (Code)
```
global _start
section .text

_start:
	code
label1:
	code
label2:
	code
label3:
	code
```
## Data (Initialized Values)
```
section .data

data name:
	d[size] value
	d[size] value
	d[size] value
	d[size] value
	d[size] value
```
- size
	- b: byte
	- w: 2 bytes
	- d: 4 bytes
	- q: 8 bytes
## Struct
- task_struct \*current
	- stores current process being run
- sockaddr
```
uint16_t: sa_family;  // Socket Type (internet, bluetooth, unix)
uint8_t : sa_data[14];
```
- sockaddr_in
```
uint16_t: sin_family; // Socket Type (internet, bluetooth, unix)
uint16_t: sin_port;   // Port
uint32_t: sin_addr;   // Interface Address
uint8_t : __pad[8];

AF_INET == 2 // Internet Socket
htons(port)  // Host to network translation for port (big endian conversion) 
{inet_addr("127.0.0.1")} // Address to listen on (big endian conversion)
{0}
```
## Instructions
- [[Syscalls|syscall]] 
	- Syscall rax
```
syscall 
```
- call
	- Push next address to stack
	- Jump to instruction in reg
```
call function
```
- return
	- Pops address of stack
	- Jumps to address
```
ret
```
### Math
- Addition (x += y)
```
add x, y
```
- Subtraction (x -= y)
```
sub x, y
```
- Multiplication (x \*= y)
```
imul x, y
```
- Division (x // y)
```
div x
```
### Bitwise
- Bitshift x left by y 
```
shl x, y
```
- Bitshift x right by y 
```
shr x, y
```
- x & y
```
and x, y
```
- x | y
```
or x, y
```
- x ^ y
```
xor x, y
```
- !x
```
not x
```
## Flags
- IF (Interrupt)
- ZF (Zero)
- SF (Sign)
- CF (Carry)
- OF (Overflow)









