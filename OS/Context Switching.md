Context switching enables the OS to **stop processes and resume them later**, allowing multiple processes to share the CPU.

### When Context Switches Occur

1. **When I/O is completed** - Process was waiting, now ready to run
2. **At regular intervals** - Even if no I/O, prevent one process from monopolizing CPU

### Context Switching Process

```
Process A running → Timer Interrupt → Save A's state → Load B's state → Process B running
```

## Low-Level Implementation

```asm
# void swtch(struct context **old, struct context *new);
#
# Save current register context in old
# and then load register context from new.

.globl swtch
swtch:
    # Save old registers
    movl 4(%esp), %eax     # put old ptr into eax
    popl 0(%eax)           # save the old IP (instruction pointer)
    movl %esp, 4(%eax)     # save stack pointer
    movl %ebx, 8(%eax)     # save general purpose registers
    movl %ecx, 12(%eax)
    movl %edx, 16(%eax)
    movl %esi, 20(%eax)
    movl %edi, 24(%eax)
    movl %ebp, 28(%eax)    # save base pointer
    
    # Load new registers
    movl 4(%esp), %eax     # put new context ptr into eax
    movl 28(%eax), %ebp    # restore base pointer
    movl 24(%eax), %edi    # restore general purpose registers
    movl 20(%eax), %esi
    movl 16(%eax), %edx
    movl 12(%eax), %ecx
    movl 8(%eax), %ebx
    movl 4(%eax), %esp     # stack is switched here
    pushl 0(%eax)          # return addr put in place
    ret                    # finally return into new context
```

![[Pasted image 20250902000828.png]]
### What Gets Saved/Restored

The context switch saves and restores:
- **Instruction Pointer (EIP)** - Where the program was executing
- **Stack Pointer (ESP)** - Current position in the stack
- **General Purpose Registers** - EBX, ECX, EDX, ESI, EDI, EBP
- **Base Pointer (EBP)** - Frame pointer for function calls

## Performance Considerations

Context switching has overhead:
- **Saving state** - Store current process registers
- **Loading state** - Restore next process registers  
- **Cache effects** - New process may have different memory access patterns
- **TLB effects** - Translation Lookaside Buffer may need to be flushed
