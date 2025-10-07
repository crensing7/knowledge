- Small storage that is extremely fast for the CPU to read and write to
- Each architecture has a fixed set of registers
- Used frequently
- Placed in faster memory
- Stores the instruction pointer
## Arguments
```
rdi: parameter #1
rsi: parameter #2
rdx: parameter #3
rcx: parameter #4
r8-11 : parameter #5-9
```
## Returns
```
rax: return #1
rcx: return #2
rdx: return #3
rsi: return #4
rdi: return #5
r8-11: return #6-10
```
### Legacy
- RDI - Destination Index
- RSI - Source Index
- RDX - Data Register
- RAX - Accumulator
- RBX - Base Register
- RCX - Counter Register
- RBP - Base Pointer
- RSP - Stack Pointer
## Byte-Level Access

| Full 64-bit reg | 32-bit low part | 16-bit low part | 8-bit low part(s)             |
| --------------- | --------------- | --------------- | ----------------------------- |
| RAX             | EAX             | AX              | AL (low byte), AH (high byte) |
| RBX             | EBX             | BX              | BL, BH                        |
| RCX             | ECX             | CX              | CL, CH                        |
| RDX             | EDX             | DX              | DL, DH                        |
| RSI             | ESI             | SI              | SIL (low byte only)           |
| RDI             | EDI             | DI              | DIL (low byte only)           |
| RBP             | EBP             | BP              | BPL (low byte only)           |
| RSP             | ESP             | SP              | SPL (low byte only)           |
| R8              | R8D             | R8W             | R8B                           |
| R9              | R9D             | R9W             | R9B                           |
| R10             | R10D            | R10W            | R10B                          |
| R11             | R11D            | R11W            | R11B                          |
| R12             | R12D            | R12W            | R12B                          |
| R13             | R13D            | R13W            | R13B                          |
| R14             | R14D            | R14W            | R14B                          |
| R15             | R15D            | R15W            | R15B                          |
