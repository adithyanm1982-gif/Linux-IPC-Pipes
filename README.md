# Linux-IPC--Pipes
Linux-IPC-Pipes

### DEVELOPER: ADITHYA NM
### REG NO: 212225040011


# Ex03-Linux IPC - Pipes

# AIM:
To write a C program that illustrate communication between two process using unnamed and named pipes

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Write the C Program using Linux Process API - pipe(), fifo()

### Step 3:

Testing the C Program for the desired output. 

# PROGRAM:

## C Program that illustrate communication between two process using unnamed pipes using Linux API system calls
```
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <string.h>
#include <sys/wait.h>

int main() {
    int fd[2];
    pid_t pid;
    char write_msg[] = "Hello from Parent Process | Reg No: 212225040011";
    char read_msg[100];

    // Create unnamed pipe
    if (pipe(fd) == -1) {
        perror("Pipe failed");
        exit(1);
    }

    // Create child process
    pid = fork();

    if (pid < 0) {
        perror("Fork failed");
        exit(1);
    }

    if (pid > 0) {
        // Parent Process: Writes to the pipe
        close(fd[0]); // Close unused read end
        printf("[Reg No: 212225040011] Parent (PID: %d): Sending message...\n", getpid());
        write(fd[1], write_msg, strlen(write_msg) + 1);
        close(fd[1]); // Close write end after sending
        wait(NULL);   // Wait for child process to finish
    } else {
        // Child Process: Reads from the pipe
        close(fd[1]); // Close unused write end
        read(fd[0], read_msg, sizeof(read_msg));
        printf("[Reg No: 212225040011] Child (PID: %d): Received message -> \"%s\"\n", getpid(), read_msg);
        close(fd[0]); // Close read end
    }

    return 0;
}
```
## OUTPUT
<img width="1755" height="556" alt="image" src="https://github.com/user-attachments/assets/be01d154-d676-4375-a298-13b4d5605b07" />



## C Program that illustrate communication between two process using named pipes using Linux API system calls
```
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <fcntl.h>
#include <sys/stat.h>
#include <sys/wait.h>
#include <string.h>

#define FIFO_PATH "/tmp/fifo_212225040011"

int main() {
    pid_t pid;
    char write_msg[] = "Hello via Named Pipe (FIFO) | Reg No: 212225040011";
    char read_msg[100];

    // Remove existing FIFO if present, then create a new named pipe
    unlink(FIFO_PATH);
    if (mkfifo(FIFO_PATH, 0666) == -1) {
        perror("mkfifo failed");
        exit(1);
    }

    // Create child process
    pid = fork();

    if (pid < 0) {
        perror("Fork failed");
        exit(1);
    }

    if (pid > 0) {
        // Parent Process (Writer)
        int fd = open(FIFO_PATH, O_WRONLY);
        if (fd == -1) {
            perror("Open for write failed");
            exit(1);
        }
        printf("[Reg No: 212225040011] Writer (PID: %d): Sending message to FIFO...\n", getpid());
        write(fd, write_msg, strlen(write_msg) + 1);
        close(fd);
        wait(NULL);
        unlink(FIFO_PATH); // Clean up FIFO file after execution
    } else {
        // Child Process (Reader)
        int fd = open(FIFO_PATH, O_RDONLY);
        if (fd == -1) {
            perror("Open for read failed");
            exit(1);
        }
        read(fd, read_msg, sizeof(read_msg));
        printf("[Reg No: 212225040011] Reader (PID: %d): Received message -> \"%s\"\n", getpid(), read_msg);
        close(fd);
    }

    return 0;
}
```
## OUTPUT
<img width="1692" height="477" alt="image" src="https://github.com/user-attachments/assets/ec03bf24-2846-4102-9ca3-c3334636d310" />



# RESULT:
The program is executed successfully.
