### 1. Virtualization
- **Runs programs** by providing virtualization of hardware resources
- Each program operates in its own **private memory** with a **virtualized address space**
- Prevents programs from accessing arbitrary memory locations

### 2. API Provider
- Provides **system calls (syscalls)** as the interface between user programs and hardware
- Acts as a controlled gateway to hardware resources

### 3. Resource Manager
- Controls and manages access to system resources
- Ensures proper isolation between processes

## System Call Mechanism

### User Mode to Kernel Mode Transition

```
user mode → syscall → OS → hardware
```

The system call process works through a **trap** mechanism:

1. User program issues a **trap** instruction
2. CPU jumps to a **trap handler** (gains kernel privileges)
3. OS sets up a **trap table** in memory during boot
4. After handling the syscall, OS uses **return from trap instruction** to return control

### Why File Systems Need OS Control

If any program could read memory from anywhere, there would be no point to having a file system. The OS provides:
- Controlled access to storage
- File permissions and security
- Resource allocation and management

Each syscall transfers control to the OS, which then performs operations at the hardware level with appropriate privileges.