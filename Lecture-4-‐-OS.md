# What is an Operating System (OS)
An operating system is software that manages computer hardware and acts as a bridge between application and hardware.
The operating system manages resources such as CPU time, memory, storage and hardware devices while enforcing security policies.

## The Kernel
The kernel is the core component of the operating system. It is an event-driven program that manages hardware resources and responds to system calls, interrupts and exceptions.

### Kernel Mode vs. User Mode
Privileges - Kernel Mode (Ring 0) has full hardware privileges while User Mode (Ring 3) has restricted privileges.
Hardware access - Kernel has direct access while user mode needs to go through system calls.
Kernel memory access - Kernel Mode has access to the kernel memory, but the User mode does not.
Privileged instructions - The kernel is allowed privileged instructions while the user mode is not.
Used by - Kernel mode is used by OS kernel, User mode is used by applications.

The separation prevents normal applications from directly accessing hardware, kernel memory or the other processes.
If a user-space application attempts to execute a privileged instruction, the CPU transfers control to the operating system, which handles the violation. This is a type of trap or exception.

## Abstraction and System calls
Abstraction hides the complexity of hardware from applications by providing standardized software interfaces.
A system call allows an application to request a service from the operating system kernel.
Examples include opening files, reading data and creating processes.
The CPU switches to kernel mode, performs the requested operation and returns the result to the application.

## Resource Management
Computer resources are limited and must be shared between multiple processes. 
Time Multiplexing - Multiple processes take turns using the CPU
Space Multiplexing - Resources such as RAM and disk space are divided between processes.
Isolation - Prevents processes from interfering with each other or their allocated resources.

# Key functionalities
## Process Management
Program - A static collection of instructions stored on disk.
Process - An instance of a program in execution, with its own memory and execution state.

### Context Switching
Context switching allows the operating system to switch between processes.
 1. The currently running process is paused.
 2. Its CPU state is saved in a Process Control Block (PCB)
 3. The saved state of another process is loaded
 4. The CPU executes the new process.

This creates the illusion of parallel execution on a single CPU core.

## Memory Management (Virtual Memory)
Virtual memory provides each process with its own virtual address space.
The Memory Management Unit (MMU) translates virtual memory addresses into physical RAM addresses using mappings maintained by the operating system.

Virtual memory provides security through isolation:
 - Processes cannot normally access each other's memory.
 - User-space processes cannot directly access kernel memory.
 - Unauthorized memory access is detected.

Segmentation Fault (Segfault) - Occurs when a process attempts to access an invalid or unauthorized memory address.

## I/O and Interrupt Management
I/O operations are significantly slower than CPU operations. Instead of continuously waiting for hardware to respond (busy waiting), the operating system uses interrupts.
 1. Request - A process requests an I/O operation
 2. Sleep - The process enters a waiting state
 3. Interrupt - Hardware signals that it is ready
 4. ISR - The CPU executes the Interrupt Service Routine
 5. Wake - The process returns to the ready queue
This allows the CPU to execute other processes while waiting or hardware.

# File systems / storage abstractions
Physical View - Storage devices contain blocks of data
Logical View - The operating system data as files, directories and paths
The file system manages file locations, permissions, ownership and metadata
Journaling - Records file system changes to help maintain consistency following a system crash power failure.

# Operating Systems and Security
## Trusted Computing Base (TCB)
The trusted computing base is the collection of hardware, firmware and software responsible for enforcing the security policy of a computer system.
The operating system kernel is an important part of the TCB.
If the TCB is compromised, the security guarantees of the system can no longer be fully trusted.
Subject - An entity requesting access, such as a user or process.
Object - A resource being accessed, such as a file or hardware device.
The operating system acts as a gatekeeper between subjects and objects.

## Complete Meditation
Complete meditation is a security principle stating that every access to a protected resource should be checked against the security policy.
Previous authorization decisions should not be blindly trusted.
In practice, operating systems often perform access checks when a file descriptor or handle is created.

## Authentication and Authorization
Authentication - Asks "Who are you?"
Authorization - Asks "What are you allowed to do?"

## Identification vs. Verification
Identification - Claiming an identity, such as entering a username
Verification - Proving that identity using a password, biometric or cryptographic key

## Password Hashing
Passwords should never be stored in plaintext. Instead, the operating system stores password hashes.
When a user logs in, the entered password is hashed and compared with the stored hash.
If the hashes match, the password is considered correct.

Salt - A random value combined with a password before hashing, making precomputed hash attacks more difficult and preventing identical passwords from necessarily producing identical stored hashes.

# Access Control
Access control determines which resources an authenticated user process is allowed to access.
The operating system uses identifiers such as the User ID (UID) to enforce permissions.

## DAC (Discretionary Access Control)
The owner of a resource determines who is allowed to access it.
Example:
    Linux file permission using chmod
Risk - Malware running with a user's privileges may be able to change the permissions of files owned by that user.

## MAC (Mandatory Access Control)
Access is determined by centralized system security policy rather than individual resource owners.
Users cannot override the policy simply by changing file permissions.
Example:
    SELinux, Android and iOS
A MAC policy may prevent a web server from accessing a user's home directory even if ordinary file permissions allow it

# The principles of least privilege
A user or process should have the minimum privileges necessary to perform its intended task.
The purpose is to limit the blast radius of a security incident.
Blast Radius - The amount of damage that can occur when a user or system component is compromised.
Example:
    A calculator application should not require access to kernel memory or administrative privileges.

# System Logs
System logs are records of events that occur within an operating system.

They can contain information about successful and failed logins, sudo usage, crashes, errors and service activity.
Logs are important for investigating security incidents and reconstructing what happened.
However, logs are not tamper-proof. A compromised administrator may be able to modify or delete local logs. Organizations therefore often forward logs to a separate logging server.

## Reading Logs in Linux
Traditional text logs can be read using cat, less, grep and tail.
    tail -f /var/log/auth.log
display new log entries in real time.
    tail -f /var/log/auth.log | grep --line-buffered "root"
displays new log entries containing the word root in real time.
    grep -rh "2025-12-09" /var/log | grep -Ei "cron|crontab" | sort
searches text logs recursively for entries from a specific date containing cron or crontab and sorts the matching timestamp-first lines chronologically.

## jounalctl
On systems using systemd, logs are in a binary journal and can be accessed using journalctl.
    journalctl -u ssh --since "1 hour ago" -p err
Displays ssh service errors and more severe events from the previous hour.

# File integrity and system auditing
## System auditing
System auditing records detailed security-related operations, including system calls, files access and permission changes.
Unlike standard system logs, auditing can record which process attempted to access a particular resource and whether the operation succeeded or failed.
System auditing is important for forensic investigations, accountability and compliance.

## File integrity monitoring (FIM)
File Integrity Monitoring detects unexpected or unauthorized changes to files.
It works by creating a baseline of file hashes and other file properties and comparing the current state of files against that baseline
FIM can detect created, modified and deleted files, as well as changes to permissions and ownership.

Example:
    if an important system binary is replaced with a malicious version, its hash will generally differ from the original.
AIDE (Advanced Intrusion Detection Environment) is an example of a FIM tool.

# Common Vulnerabilities and Exploits
## Memory safety - Buffer overflows
A buffer overflow occurs when a program writes more data into a buffer than it was allocated to hold.
This is particularly relevant in languages such as C and C++, which do not automatically enforce bounds checking or every memory operation.

## Stack Smashing
Stack smashing is a buffer overflow that affects the stack and can corrupt important information such as function return addresses.
Corrupting a return address can change the execution flow of a program and potentially result in unauthorized code execution.

## Mitigation 
ASLR (Address Space Layout Randomization) - Randomize memory locations, making addresses less predictable.
DEP (Data Execution Prevention) - Prevents code execution in memory regions intended to contain data.
NX (No Execute) - Marks memory pages as non-executable.
Bounds Checking - Prevents programs from writing outside allocated memory.
ALSR and DEP/NX are an example of Defense in Depth because they address different conditions required for an attack.

## Race Conditions
A race condition occurs when the behavior of a program depends on the timing or execution order of multiple operations.

## Command Injection
Command injections occurs when untrusted user input is interpreted as part of an operating system command rather than ordinary data.
This can cause an application to execute unintended commands.
The consequences depend on the privileges of the application executing the command.
Mitigation - Validate user input, avoid constructing shell commands from untrusted input, pass arguments separately and use least privilege.

## Privilege Escalation
Privilege escalation occurs when a user or process obtains permissions beyond those originally assigned to it.
Vertical Privilege Escalation - A standard user gains higher privileges, such as administrator or root.
Horizontal Privilege Escalation - A user gains unauthorized access to another user's resources at a similar privilege level.
Common causes include excessive permissions, insecure sudo configurations and vulnerabilities in privileged programs.

## Kernel Exploits
Kernel exploits target vulnerabilities within the operating system kernel.
They are particularly dangerous because the kernel has extensive access to hardware and memory.
Third-party drivers can introduce vulnerabilities because they may execute with kernel privileges.
Mitigation - Keep the operating system and drivers updated and minimize unnecessary privileged software.

## Rootkits
A rootkit is malware designed to hide its existence and maintain unauthorized access to a system.

## Zero-day Vulnerabilities
A zero-day vulnerability is a vulnerability for which the vendor has not yet had an opportunity to provide an effective fix.
Defense in depth - Using multiple layers of security so that the failure of one security mechanism does not compromise the entire system.
Examples:
    firewalls, access control, isolation, least privilege and monitoring.


# Scheduling Jobs with Cron
Cron is a mechanism used to automatically execute commands at scheduled times. Scheduled commands are stored in configuration files called crontabs.

## Security Risks of Cron
Scheduled jobs execute with the privileges of their assigned user.
If a scheduled job runs with root privileges, its scripts must not be writable by unauthorized users.
Incorrect permissions on scheduled scripts can introduce privilege escalation vulnerabilities.

# Operating system security principles
Least privilege - Only grant the permissions necessary to perform a task.
Complete Mediation - Enforce access control for protected resources.
Isolation - Prevent processes from interfering with each other.
Defense in depth - use multiple layers of security.
Secure permissions - prevent unauthorized access and modifications 
System auditing - record security-related operations for accountability and investigation.
File Integrity Monitoring - detect unexpected changes to important file
Minimize the TCB - reduce the number of components that must be trusted for the system to remain secure.
