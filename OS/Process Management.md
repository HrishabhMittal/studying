## Process Definition

A **process** is an abstraction of a running program provided by the operating system. The memory that this process can access is called its **address space**.

## Process APIs

Operating systems provide several key APIs for process management:

### Core Operations
- **Create** - Start new processes
- **Destroy** - Terminate existing processes  
- **Wait** - Wait for process completion
- **Control** - Modify process behavior
- **Status** - Query process information

### Process Creation Steps

When creating a process, the OS performs these operations:

1. **Load content** - Load program instructions into memory (often done lazily)
2. **Initialize runtime stack** - Set up the call stack for function calls
3. **Initialize heap** - Set up dynamic memory allocation space

## Process States

A process can be in one of several states:

- **Running** - Currently executing on the CPU
- **Ready** - Ready to run but waiting for CPU time
- **Blocked** - Waiting for some event (e.g., I/O completion)

Additional states in real systems:
- **UNUSED** - Process slot is available
- **EMBRYO** - Process is being created
- **SLEEPING** - Process is blocked waiting for an event
- **RUNNABLE** - Process is ready to run
- **ZOMBIE** - Process has exited but hasn't been cleaned up (waiting for parent's wait())

## Process Data Structures

Operating systems track processes using data structures like this example from xv6:

```c
// The registers xv6 will save and restore
// to stop and subsequently restart a process
struct context {
    int eip;  // Instruction pointer
    int esp;  // Stack pointer
    int ebx;  // General purpose registers
    int ecx;
    int edx;
    int esi;
    int edi;
    int ebp;  // Base pointer
};

// The different states a process can be in
enum proc_state {
    UNUSED, EMBRYO, SLEEPING,
    RUNNABLE, RUNNING, ZOMBIE
};

// The information xv6 tracks about each process
// including its register context and state
struct proc {
    char *mem;                    // Start of process memory
    uint sz;                      // Size of process memory
    char *kstack;                 // Bottom of kernel stack for this process
    enum proc_state state;        // Process state
    int pid;                      // Process ID
    
    struct proc *parent;          // Parent process
    void *chan;                   // If non-zero, sleeping on chan
    int killed;                   // If non-zero, have been killed
    
    struct file *ofile[NOFILE];   // Open files
    struct inode *cwd;            // Current directory
    struct context context;       // Switch here to run process
    struct trapframe *tf;         // Trap frame for current interrupt
};
```

## Context Switching

**Context switching** occurs when the OS switches from one process to another. This happens when:
- A process becomes blocked (to avoid wasting CPU cycles)
- Time slice expires (in preemptive scheduling)

The OS saves the current process state and loads the state of the next process to run.