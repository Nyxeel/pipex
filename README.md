# 🔗 pipex

*This project has been created as part of the 42 curriculum by pjelinek*

---

## 🧠 Description

The goal of this project is to reproduce the behavior of shell pipes in C.

`pipex` simulates how the Unix shell executes commands connected through a pipe:
the output of one command becomes the input of the next.

The project focuses on process creation, inter-process communication, and execution of binaries using system calls instead of relying on shell behavior.

Core learning goals of the project:

* Understanding **pipes** and data flow between processes
* Using **fork** to create child processes
* Executing programs with **execve**
* Managing **file descriptors** (dup2, close)
* Handling input/output redirection
* Implementing robust error handling and memory cleanup

The implementation emphasizes correctness, process control, and faithful reproduction of shell behavior.

---

## ⚙️ Compilation

Compile the project using:

```bash
make
```

Compile bonus version:

```bash
make bonus
```

Clean object files:

```bash
make clean
```

Remove all build artifacts:

```bash
make fclean
```

Rebuild from scratch:

```bash
make re
```

---

## 🔌 Usage

Basic usage:

```bash
./pipex infile "cmd1" "cmd2" outfile
```

This behaves similarly to the shell command:

```bash
< infile cmd1 | cmd2 > outfile
```

Example:

```bash
./pipex input.txt "grep hello" "wc -l" output.txt
```

Bonus version (multiple pipes):

```bash
./pipex infile "cmd1" "cmd2" "cmd3" ... outfile
```

Equivalent shell behavior:

```bash
< infile cmd1 | cmd2 | cmd3 ... > outfile
```

---

## 🧩 Project Structure

```
pipex/
│
├── main.c                 # entry point (mandatory)
├── main_bonus.c           # entry point (bonus)
├── pipe_and_fork.c        # pipe creation and process handling
├── pipe_and_fork_bonus.c  # multiple pipes (bonus)
├── access_and_exec.c      # command resolution and execve logic
├── cleanup.c              # memory and descriptor cleanup
├── utils.c                # helper functions
├── utils2.c               # additional utilities
├── pipex.h                # header file & prototypes
└── Makefile               # build rules
```

---

## 🔍 Implementation Notes

* Commands are executed using `execve`.
* Environment paths are parsed to locate binaries.
* `fork` is used to create child processes.
* `pipe` establishes communication between processes.
* `dup2` redirects input and output streams.
* File descriptors are carefully closed to avoid leaks.
* Errors are handled consistently with proper cleanup.

Bonus features include:

* Support for multiple pipes
* Handling complex command chains
* Extended process and descriptor management

---

## 📎 Resources

* `man pipe`
* `man fork`
* `man dup2`
* `man execve`
* `man access`
* 42 pipex subject (official project PDF on the intra)
* Unix process and I/O documentation

---

## 🤖 Note

AI was used for the exploratory part of this project
(conceptual understanding, process flow design, edge-case considerations, and debugging strategies).

