## Execution Models

### Direct Execution vs Virtual Execution

There are two primary approaches to running programs:

**Direct Hardware Execution:**
- **Fast** - Programs run directly on hardware  
- **Dangerous** - Program has full control over system

**Virtual Environment Execution:**
- **Slower** - Additional overhead from virtualization
- **Safe** - Program doesn't have full system control

### Limited Direct Execution

Modern operating systems use **Limited Direct Execution** to balance performance and safety:

- **Computation** → Runs directly on CPU in **user mode** (fast, limited control)
- **I/O Operations** → Hand control to OS in **kernel mode** (safer, more controlled)

This allows programs to run efficiently while maintaining system security and stability.