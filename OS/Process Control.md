## Core System Calls

The Unix/Linux operating system provides three fundamental system calls for process control: **fork()**, **wait()**, and **exec()**.

## Fork System Call

The `fork()` system call creates a new process by duplicating the current process:

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

int main(int argc, char **argv) {
    printf("hello world (pid:%d)\n", (int) getpid());
    int rc = fork();
    
    if (rc < 0) {
        // fork failed; exit
        fprintf(stderr, "fork failed\n");
        exit(1);
    } else if (rc == 0) {
        // child (new process)
        printf("hello, I am child (pid:%d)\n", (int) getpid());
    } else {
        // parent goes down this path (main)
        printf("hello, I am parent of %d (pid:%d)\n", rc, (int)getpid());
        // wait for child return exit code of child
        int wc = wait(NULL);
    }
    return 0;
}
```

### Fork Behavior
- **Returns < 0**: Fork failed
- **Returns 0**: You are in the child process
- **Returns > 0**: You are in the parent process, return value is child's PID

## Exec System Call

The `exec()` family of system calls replaces the current process image with a new program:

```c
// Various exec calls (all mostly identical)
char *argv[] = { "ls", "-lh", "/usr/bin", NULL };
char *envp[] = { NULL };

execv("/bin/ls", argv);                    // Execute with argument vector
execvp("ls", argv);                        // Search PATH for executable
execve("/bin/ls", argv, envp);             // Include environment variables
execl("/bin/ls", "ls", "-lh", "/usr/bin", (char *)NULL);  // List arguments
execlp("ls", "ls", "-lh", "/usr/bin", (char *)NULL);      // Search PATH
execle("/bin/ls", "ls", "-lh", "/usr/bin", (char *)NULL, envp); // With environment
```

## Why Fork + Exec?

The separation of `fork()` and `exec()` allows the shell to set up the environment for the new program before it starts executing. This enables features like:
- Setting up pipes between processes
- Redirecting input/output
- Setting environment variables
- Changing working directory

## Wait System Call

The `wait()` system call allows a parent process to wait for its child processes to complete:
- Returns the exit status of the terminated child
- Prevents zombie processes from accumulating
- Enables synchronization between parent and child

## Process Lifecycle

1. **Creation**: Parent calls `fork()` to create child
2. **Execution**: Child may call `exec()` to run different program  
3. **Termination**: Child process exits
4. **Cleanup**: Parent calls `wait()` to collect child's exit status