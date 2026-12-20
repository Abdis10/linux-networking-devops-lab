# Day 01 - Linux Fundamentals

## Learning objectives
    - Understand the Linux architecture
    - Navigate the linux filesystem
    - Understand standard input, output and error
    - Process text using the Linux commands

## Environment 
    - Operating system: ubuntu
    - Shell: Bash
    - Client: Windows

## Session 1 - Linux Architecture 

### Theory 
In order to make use of a computer's hardware, we need something that can manage hardware resources and handle requests from our applications. This is where the operating system comes into the picture. 

A Linux system can be divided into two main execution environments: user space and kernel space. Strictly speaking, Linux is the kernel itself, while a complete Linux-based operating system consists of the kernel and the software built around it, including system utilities, libraries and applications. Ubuntu, Debian and Fedora are examples of Linux distributions that use the Linux kernel but differ in their software packages, configurations and package management systems.

User space is where our applications and programs run. Examples include web browsers, text editors, terminals shells and backend applications. 

Kernel space, on the other hand, is where the kernel operates. The kernel acts as an intermediary between applications and the underlying hardware. It's responsible for managing memory, processes, hardware devices and other system resources. 

This distinction is important for several reasons:
- Security: Applications cannot freely access hardware or the memory of other processes. 
- Stability: If an application crashes, the operating system can usually continue running without affecting other applications. 
- Resource management: The kernel manages how system resources, such as CPU time and memory, are allocated among processes. 
- Hardware abstraction: Applications can interact with hardware through standardized interfaces without having to understand the underlying hardware implementations. For example, when we want to print a document, the application does not need to know whether we are using a printer from HP, Canon or Epson. The operating system and the appropriate device drivers handle the communication with the printer on the behalf of the application.


The kernel manages the hardware resources, memory and processes. The shell interprets user commands.

![img.png](img.png)


### Practical exercise

The objective of this exercise was to investigate my Linux environment 
and identify its main components.

I executed the following commands in the terminal

```bash
uname -r
echo $SHELL
cat /etc/os-release
```

| Command | Purpose |
|---------|---------|
|`uname-r`| Display the running kernel release |
| `echo $SHELL` | Display the configured login shell variable |



### Observations

## Challenges and troubleshooting


### Root cause


### Solution


## Key takeaways
- What I learned
- What I can now do independently
- What I need to investigate further


## References

