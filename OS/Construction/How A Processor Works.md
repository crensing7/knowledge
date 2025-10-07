## Computer Architecture
- Machine Code
    - Loaded directly into RAM and read by the CPU
    - Instructions
        - Opcode that determines what instruction to run
    - Data
        - Whatever data is needed for the instruction
        - Little Endian
            - LSB first
        - Big Endian
            - MSB first
- Assembly
    - Closest language to machine code that is readable for humans
    - Compiled to binary that is then read by the CPU
### How Computers Are Architected
- Instruction Pointer
    - Points to the location in RAM where it's going to fetch the next instruction
    - After fetching each instruction, CPU moves the pointer and repeats
- [[Register]]
### Processors Are Naïve
- Processors only know about current pointer and internal state 
- Processors don't know about processes
### Two Rings to Rule Them All
- Mode
    - Level of access the processor has
    - Kernel
        - Full access
    - User
        - Limited access
    - Processors start in kernel mode and switch to user mode to execute code 
- CPL (Current Privilege Level)
    - Can be read from the two LSB of (cs) register
        - 00 = kernel
        - 01 = drivers
        - 10 = old software
        - 11 = user
- System Call
    - Special procedure that lets a program start a transition from user space to kernel space
    - Accomplished using software interrupts
        - During the boot process, the operating system stores IVT (Interrupt Vector Table) in RAM and registers it with the CPU
        - Userland programs can then use an instruction which is then looked up by the kernel and executed
    - Programs need to pass data to the operating system when triggering a syscall
    - OS needs to know which specific system call to execute alongside any data the syscall itself needs
    - Abstraction
        - Reusable higher-level library functions that wrap assembly instructions
        - libc
            - Unix-like
        - ntdll.dll
            - Windows
## Slice Dat Time
- Hardware interrupts
    - Before jumping to the program code, the OS sets the timer chip to trigger an interrupt after some period of time
    - The OS switches to user mode and jumps to the next instruction of the program
    - When the timer elapses, it triggers a hardware interrupt to switch to kernel mode and jump to OS code
    - The OS can now save where the program left off, load a different program, and repeat the process
- Timeslice
    - Duration an OS scheduler allows a process to run before preempting it
    - Fixed Round-Robin
        - Gives an equal amount of time to each process
    - Target Latency
        - Ideal longest time for a process to return after cycle
        - Divide the target latency by total number of processes
    - Minimum Granularity
        - Lower bound timeslice that prevents performance issues
    - CFS (Completely Fair Scheduler)
        - Linux system to intelligently divide timeslices based on process priority
### Kernel Preemptability
- Ability for the kernel to interrupt itself, helps with lag and long syscall handling
### A History Lesson
- In older computers, the programs would allow themselves to be interrupted, which was very insecure and could be overriden very easily by malware
## How to Run a Program
0. Definition
- **MAIN SYSCALL**
```
- SYSCALL_DEFINE3(execve,
        const char __user *, filename,
        const char __user *const __user *, argv,
        const char __user *const __user *, envp)
    return do_execve(getname(filename), argv, envp); 
```
- **getname()**
```
- struct filename {
        const char          *name;
        const __user char   *uptr; 
        int                 refcnt;
        struct audit_names  *aname;
        const char          iname[];
};
```
- **do_execve**
```
static int do_execve(struct filename *filename,
        const char __user *const __user *argv,
        const char __user *const __user *envp)
{
        struct user_arg_ptr argv = { .ptr.native = __argv };
        struct user_arg_ptr envp = { .ptr.native = __envp };
        return do_execveat_common(AT_FDCWD, filename, argv, envp, 0);
}
        
```
- **do_execveat**
```
static int do_execvat(int fd, struct filename *filename,
        const char __user *const __user *__argv,
        const char __user *const __user *__envp,
        int flags)
{
        struct user_arg_ptr argv = { .ptr.native = __argv };
        struct user_arg_ptr envp = { .ptr.n;tive = __envp };
        return do_execvat_common(fd, filename, argv, envp, flags)
}
```
1. Setup
- do_execveat_common sets up struct called linux_binprm (binary program)
    - mm_struct and vm_area_struct
        - Prepare virtual memory management
    - argc and env
        - Calculated and stored to be passed to the program
    - filename and interp
        - Store the filename and interpreter of the program
    - buf
        - Array that reads the first 256 bytes of the file
2. Binfmts
- Kernel iterates through binary format handlers
    - Each handler exposes a 'load_binary()' function which takes a 'linux_binprm' struct and checks if the handler understands the program's format
        - Checks for magic numbers, decode attempt, checking extension
    - Kernel tries each binfmt until it reaches one that succeeds
    - binfmt_script
        - if ((bprm->buf(0) != '##' || (bprm->buf(1) != '!'))
                return -ENOEXEC;
        - Checks for shebang and exits if not found
    - binfmt_misc
        - Mounts a special file system at /proc/sys/fs/binfmt_misc/
        - Programs can perform specially formatted writes to files in this directory to add their own handlers
        - Config Entry
            - How to detect their file format
            - Their path to an interpreter executable
            - Configuration flags
3. End
- Binary reaches format that is understandable and the code executes
- All options exhausted and the code will fail
    - Sometimes shells will attempt to run as native shell script
## Becoming an Elf Lord
- ELF (Executable and Linkable Format)
    - Format that specifies how to set up a program for execution
    - Structure
        - ELF Header
            - Basic information about the binary, locations of PHT and SHT
                - What processor it's designed to be run on
                - Is the program an executable or library
                - Memory address of first machine code instruction
        - PHT (Program Header Table)
            - Series of entries describing how and where to load the ELF's data into memory
            - Each entry has a type field that says what detail it's specifying
                - Position of data
                - What virtual memory address should be used for loading 
                - Length of the data
                - Length of the memory region
                - Flags specify what operations should be permitted if it's loaded into memory
                    - PF_R = read
                    - PF_W = write
                    - PF_X = execute
        - SHT (Section Header Table)
            - Optional map of the data to assist in debugging
            - Each section has name, type, flags
                - .text
                    - Machine code to be loaded into memory and executed on CPU
                - .data
                    - Initialized data hardcoded in the executable to be loaded into memory
                - .bss
                    - Length of bss segment
                - .rodata
                    - Read-only data
                - .shstrtab
                    - Names of sections themselves are included directly in the section header table
                    - Each entry contains an offset to a location in the ELF file that contains its name
                    - Name data is stored in this section
        - Data
            - Actual data to be loaded into memory
    - binfmt_elf
        - Thousands of lines of code
        - Responsible for parsing out details from ELF file and using them to load the process into memory and execute it
### Brief Explanation of Linking
- In the PHT there are two important types of entries
    - PT_LOAD
        - Specifies where all the program data sections need to be loaded into memory
    - PT_INTERP
        - Specifies the dynamic linking runtime
- Programmers tend to build their code on top of reusable libraries
    - Static Linking
        - Linker resolves references to library code and copies them into the binary file
        - External code is included directly in the file that's distributed
    - Dynamic Linking 
        - Binaries reference the names of library functions, which are loaded from the user's computer at runtime
- .so (Shared Object)
    - Dynamically linkable libraries packaged in ELF format 
    - .dynsym
        - Section in the SHT which contains information on what symbols are exported from the file and can be linked to
### Execution
- To run binary file with dll, the OS needs to figure out what libraries are need, load them, and replace all the named pointers with actual jump instructions, then start the code
- ELF files specify the path to the program they want to use in a PT_INTERP entry in the program header table
- After reading the headers, the kernel can set up the memory structure for the new program
    - Loads PT_LOAD segments into memory 
    - Populates the program's static data, BSS space, machine code
    - Also loads the interpreter's data, BSS, and code into memory
- Kernel sets the instruction pointer for the CPU to restore when returning to user space
    - Start of executable or interpreter's code in the memory if linked
- Kernel pushes the arg and env variables to the stack for the program to read when it begins, clears registers before moving back to user space
## The Translator in Your Computer
- MMU (Memory Management Unit)
    - Translates locations in virtual memory to locations in the RAM
    - Page Table
        - Dictionary used to translate between virtual and physical
    - Pages
        - Chunks of virtual memory in fixed size
        - x86-64 = 4096 bytes
- Process
    - Kernel constructs the page table in RAM
    - Stores the physical address of the start of the table in a register PTBR (Page Table Base Register)
    - Kernel enables paging to translate all memory access with the MMU
        - CR3 (Control Register 3)
            - Top 20 bits function as the PTBR 
            - Bit 31 set to 1 to enable paging 
- Page table can be edited while the computer is running
### Security with Paging
- Processes have isolated memory space
    - When OS switches between processes, task remaps the entire virtual memory space to a different area in physical memory
    - Processes cannot access memory from other processes because they only know about their only virtual memory
- Kernel Allocation
    - Linux   = Higher Half Kernel
    - Windows = Similar to Linux
    - macOS   = what
- Each page must specify permission flags
    - Read vs Write
    - Kernel only
- Entire kernel space is in virtual memory
    - Page table itself is in kernel memory
    - CPU switches to kernel mode and reads from kernel only page table
    - Lower half of virtual memory remapped for new process 
    - CPU switches to user mode and reads the new virtual memory
### Hierarchical Paging and Other Optimizations
- 64-bit systems have 64 bits for memory addresses
    - 16 EXB in size
    - Would be impossible to page the entire 32PB required
- Hierarchical Paging
    - Each page table entry is found by offsetting the start of the containing table by a portion of the address
    - Paging ignores the top 16 bits which still gives 128TB which is maneagable
    - Unmapped areas do not take up space because the CPU will error if next pointer is null
    - Efficient switching of memory space
    - Kernel can multiple mappings in memory and simply update the pointers at the top level of the tree when switching processes
    - **New operating systems use 5-level paging with 57-bit addresses** 
    - Level 4
        - Bits 39-47
    - Level 3
        - Bits 30-38
    - Level 2
        - Bits 21-29
    - Level 1
        - Bits 12-20
    - Address
        - Last 12 Bits = 4KB
### Swapping and Demand Paging
- Causes of memory access failure
    - Out of Range
    - Unmapped
    - Unpresent entry
- Page fault
    - Hardware interrupt that is triggered by kernel upon memory access failure
- Segmentation fault
    - Memory read without permission
    - Illegal memory access
    - Invalid memory read
- Demand Paging
    - Storing addresses in virtual memory until required by CPU which then loads to physical memory to be read
    - mmap
        - Map entire files from disk to virtual memory to exist until needed
        - When CPU tries to execute code it instantly faults and kernel replaces the page with a real block of memory
- Swapping
    - Operating systems can free up physical memory by writing memory pages to disk and then removing them from physical memory but keeping them in virutal memory with the present flag set to 0
    - If that virtual memory is read, the OS can then restore the memory from disk to RAM and set the present flag back to 1
    - OS may have to swap a different section of RAM to make space for the memory being loaded from disk
    - Disk reads and writes are slow, so operating systmes try to make swapping happen as little as possible with algorithms

## The Final Question
- fork
    - Fundamental system call to all multiprocessing
    - Clones the current process and its memory, leaving the saved instruction pointer exactly where it is, and then allows both processes to proceed as usual
    - New process is referred to as the 'child' with the original the 'parent'
    - Processes can fork multiple times
    - PID
        - Parent returns PID of child
        - Child returns PID of 0
    - Unix launches new programs by forking and immediately execve the child
- COW (Copy on Write) Pages
    - On fork, MMU duplicatess only the page table for new process
    - Both processes can **read** from the same physical address
    - Only when information is **written** will the new RAM be copied
### In the Beginning
- All processes are forks of INIT process (PID 1)
### Back to the Kernel
- Motherboard searches disk for bootloader
- Loads bootloader into RAM and executes it ^eef73e
- Bootloader finds kernel, loads into RAM, executes it
    - Some bootloaders let you switch between multiple operating systems
- Kernel is now running and initializes tasks
    - Interrupt handlers, loading drivres, creating the initial memory mapping
- Kernel switches to user mode and start the init program
#### Initializing Linux
- start_kernel
    - 200 lines of calls









