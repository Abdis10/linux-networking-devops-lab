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


### Directory Structure in Linux's Distributions
Linux based operating systems use a standard called Filesystem Hierarchy Standard or FHS.
The purpose of FHS is to help users, developers and systemadministrators know where to locate 
programs, configuration files, logs and other system resources, regardless of the Linux distribution. 
Although most Linux distribution follow FHS to some extent, and share similar directory structure,
the content of individual directories may differ. For example, both Ubuntu and Fedora
have the /etc directory, but since they have different package manager (apt for Ubuntu and dnf for Fedora),
their package configuration files can be found respectively /etc/apt and etc/dnf. 

The following are directories I found in my Ubuntu:
| Catalog| Purpose and what it contains|
|--------------------|---------------------------------------------------------------------|
| `/` | Root directory of the entire filesystem hierarchy |
| `/etc` | System-wide and service configuration files |
| `/var` | Variable data, including logs, databases and caches |
| `/usr` | User-space programs, libraries and shared resources |
| `/home` | Users' personal files and configuration files |
| `/bin` | Essential executable commands such as ls, cp and cat |
| `/sbin` | System administration commands |
| `/proc` | Virtual filesystem containing process and kernel information |
| `/dev` | Device files representing physical and virtual devices |
| `/sys` | Virtual filesystem exposing devices, drivers and kernel information |
| `/boot` | Linux kernel, initial RAM filesystem and bootloader-related files |
| `/root` | Home directory of the root user |
| `/tmp` | Temporary files created by applications and users |
| `/lib` | Essential shared libraries and kernel modules |
| `/opt` | Additional software packages |
| `/mnt` | Temporary mount points for filesystems |
| `/media` | Mount points for removable storage devices |
| `/run` | Runtime data created since the system was booted |
| `/srv` | Data provided by services running on the system |


![img.png](img.png)


### Practical exercise

The objective of this exercise was to investigate my Linux environment 
and identify its main components.

I executed the following commands in the terminal

Exercise session1:

```bash
uname -r
echo $SHELL
cat /etc/os-release
```

| Command | Purpose |
|---------|---------|
|`uname-r`| Display the running kernel release |
| `echo $SHELL` | Display the configured login shell variable |



### Terminal output
![img_1.png](img_1.png)

### Observations

After executing the commands, I identified the following
components of my Linux environment:

| Component | Resutl |
|-----------|--------------------|
| Kernel release | 7.0.0-48-generic |
| Default login shell | /bin/bash |
| Linux distribution | Ubuntu 26.04.1 TLS |

One interesting observation was that the Linux kernel 
and the Linux distribution have separate version numbers. 
This helped med understand that Ubuntu is a Linux distro 
that includes the Linux kernel, system utilities, 
libararies and various applications.

I also observed that my configured login shell is Bash (Bourne Again Shell). 
The shell is at it's core a program like other programs.
It means that its an executable binary just like other programs in user space.
But the shell have a distinctive role: to make it easy for 
users to interact with the operating system through commands in the CLI. 


When I executed the `cat /etc/os-release` command, the cat program
requested access to the file through system calls handled by the kernel.

This gave me a practical example of how user space and kernel space work together.


## Challenges and troubleshooting

Initially, I found it difficult to distinguish between Linux, the operating system and Bash,
as those terms are often used together. I thought that Linux (the kernel) and OS the same thing.


### Root cause

My confusion came from having an incomplete understanding of the different components
that make up of an operating system and their individual responsibilies.

### Solution

Running the shell commands give a better understanding of the difference between 
the kernel and OS, and what Bash is. I investigated the purpose of each component
and orginazed the according to their responsibilities.

|Component|Responsibility|
|-----------------|-----------------|
|Linux kernel| Manages the hardware and system resources|
|Ubuntu| Provides a complete Linux-based operating system |
|Bash| Interprets and executes shell commands|
|Terminal emulator | Provides a graphical interface to a terminal session |



## Key takeaways
- What I learned
    - The difference between user space and kernel space
    - The main responsibilities of the Linux kernel
    - THe difference between a kernel and a Linux distro
    - How applications request kernel services through system calls
    - The purpose of hardware abstraction
    - Understanding Bash

- What I can now do independently
- What I need to investigate further



