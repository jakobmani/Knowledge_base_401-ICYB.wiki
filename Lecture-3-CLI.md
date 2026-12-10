# What is the Command Line Interface (CLI)
A command line interface is a text-based interface that allows users to interact with a computer by entering commands.
Unlike a graphical user interface (GUI), where users interact with windows, buttons and menus, a CLI allows users to execute commands, manipulate files, manage systems and automate tasks directly through text.
The command line is particularly important in cybersecurity because many security tools and remote servers operate without a graphical interface.

# The History
## 1950s - batch:
Early computers used punched cards to receive instructions. Users submitted their instructions and received printed output, sometimes hours later. There was no interactive  interface where users could directly enter commands.

## 1960s-80s - terminal:
Computers introduced terminals and time-sharing, allowing multiple users to interact with the same computer.
Unix was introduced in 1969 and introduced concepts such as the shell and pipes, which allowed programs to communicate with each other.

## 1980s-90s - GUI:
Graphical interfaces became increasingly popular. Computers introduced the WIMP model:
- Windows
- Icons
- Menus
- Pointer
Operating systems such as Windows 95 made it possible for ordinary users to use computers without needing the command line.

## 2000s-now the CLI returns:
The growth of the internet increased the use of servers without graphical interfaces, known as headless servers.

Although graphical interfaces dominate personal computers, the command line remains essential for managing servers, automating tasks and performing cybersecurity operations.

# Why use the Command line (CLI)?
It composes: small tools joined by pipes do work no single program was written for
It is complete: a GUI shows the options in its menus; the CLI shows all of them, scripting ones included.
It is repeatable: a script runs the same way twice; clicks have to be remembered
It is where the work is: servers are headless, reached over SSH, and all that is left when a GUI will not start.

It is also stable: the same commands on Linux, macOS and WSL, little changed since the 1970s.

# Different Shells (CLIs)
A shell is a program that interprets commands entered by a user and allows the user to interact with the operating system

## CLI Ecosystems
### Unix Shells
Bash - a shell based on the POSIX shell language with additional functionality such as arrays and extended conditional expressions. It is the default shell on many Linux distributions.

Zsh (Z shell) - similar to bash but offers additional customization and convenience features. It is the default shell on modern macOS systems.

### Windows Shells
Powershell - a command line shell designed for system administration and automation. Unlike bash, which passes text between commands, PowerShell can pass structured .NET objects.

CMD (Command Prompt) - the older windows command line interface. It remains available but is considered a legacy shell.

WSL (Windows Subsystem for Linux) - allows users to run a Linux environment inside Windows, including Linux shells such as Bash and Zsh.

Cloud CLIs shuch as aws and az, and language interpreters such as python and node, are command line programs but are not general-purpose operating system shells.

# Useful Commands
## Navigation and File Manipulation
pwd - current directory
ls - list files in directories
ls -a - list files, including hidden files
ls -l - list files with detailed information
cd /path - change directory
cd .. - move to parent directory
touch file.txt - create an empty file or update its timestamp
cp file1 file2 - copy a file
mv file1 file2 - move or rename a file
rm file.txt - delete a file
rm -rf directory - force recursive deletion
man command - display the manual for a command
history - display previously executed commands

## Reading and Searching Files
cat file.txt - display the contents of a file
less file.txt - read a file one page at a time
head -n 10 file.txt - display the first 10 lines
tail -n 10 file.txt - display the last 10 lines
tail -f file.txt - continuously monitor new lines
grep "text" file.txt - search for text inside a file
grep -R "text" . - recursively search file contents
find . -name "file.txt" - recursively search for a filename

The main difference between find and grep is that find searches for files based on their properties, while grep searches for patterns inside text.

## The find command
The find command walks through a directory tree and searches for files or directories matching specified conditions.
    find . -name '*.tmp' -type f
searches the current directory and all its subdirectories for regular files ending in .tmp

    find . -maxdepth 2 -name '*.log'
searches for files ending in .log, but only searches up to two levels below the starting directory

## Pipes
A pipe is a mechanism that connects the output of one program to the input of another program.
The pipe symbol is | 
    command1 | command2
The standard output (stdout) of the first command becomes the standard input (stdin) of the second command.
this allows multiple small programs to work together without needing to manually create temporary files between each command. Commands in a pipeline can run concurrently.
The unix philosophy is to write programs that perform one task well and allow them to work together
Example (Find the three largest file from a directory listing):
    ls -l | sort -nk5 | tail -n3
The ls command generates a list of files. The sort command sorts the list numerically based on the fifth column, which represents files size in this listing. The tail command then returns the final three lines, which represents the largest entries.

## Input and Output Redirection
Programs normally receive input and output through three standard streams.
stdin (Standard Input) - The input received by a program.
stdout (Standard Output) - The normal output produced by a program
stderr (Standard Error) - Error messages produced by a program
Redirection allows us to change where these streams come form or where they are sent.

> - Write output to a file, overwriting its contents
>> - Append output to a file
<escape><</escape> - Read input from a file
2> - Redirect error messages
2>/dev/null - Discard error messages
tee - Write output to a file and pass it onwards
\| - Pass output into another command

Redirection Examples:
    ls > files.txt
Stores the output of ls inside files.txt. If the file already exists, its previous contents are overwritten.
    ls >> files.txt
Appends the output to the existing contents of files.txt.
    find . -name '*.conf' 2>/dev/null
Searches for configuration files while hiding error messages, such as permission-denied errors.
    command | tee log.txt
Allows us to view the command's output while simultaneously saving it to a file

We should no redirect the output of a command into the same file that it is reading from. The shell may truncate the file before the command starts reading it.

# Hashing
A hash function takes an input and produces a fixed-length value representing that input.
In cybersecurity, hashing can be used to verify the integrity of files. If the contents of a file change, the resulting hash will generally change as well.

## SHA-256
    sha256sum file.txt
Calculates the SHA-256 hash of the bytes contained in file.txt

## Hashing and Trailing Newlines
    echo "hello" | sha256sum
Calculates the hash of the five characters in hello and the newline character automatically added by echo.
    echo -n "hello" | sha256sum
Calculates the hash of only the five characters in hello.
These commands produce different hashes because their inputs contain different bytes. 
However:
    sha256sum file.txt
    cat file.txt | sha256sum
These produce the same hash value because the same file contents are being hashed.

# Bash Scripting
## Loops
Loops allow us to repeat commands for multiple items.

## Functions
Functions allow us to group commands together and reuse them.
Bash function arguments are accessed using positional parameters.
$1 - First argument
$2 - Second argument
$3 - Third argument

## Exit Status
Every executed command returns an exit status indicating whether it succeeded or failed
0 - The command executed successfully.
Non-zero - The command failed or returned another unsuccessful result.
    echo $?
Displays the exit status of the previously executed command.

## Conditional Execution
    make && ./run.sh
The second command only executes if the first command succeeds.
    make || echo "failed"
The second command only executes if the first command fails.

## Command Substitution
Command substitution allows us to execute a command and store its output inside a variable.
    now=$(data)
    echo "$now"
the date command executes first, and its output is stored in the variable now

# PowerShell
PowerShell is a command line shell designed primarily for system administration and automation

## PowerShell Aliases
PowerShell includes aliases that have the same names as many Unix commands, such as ls, cp, mv, rm and cat.
However, these aliases refer to PowerShell commands and do not necessarily support the same parameters as their Unix equivalents.

Unix command       PowerShell cmdlet
ls                  Get-ChildItem
cp                  Copy-Item
mv                  Move-Item
rm                  Remove-Item
cat                 Get-Content
For example, ls -la works in Bash but does not work the same way in PowerShell.
To display hidden files in PowerShell:
    ls -Force
To find out which command an alias refers to:
    Get-Alias ls

## Text Streams vs. Object Streams
In bash and Zsh, pipes carry text between programs. The receiving program must interpret the text to extract the information it needs.
In PowerShell, commands can return structured .NET objects. The receiving command can directly access the properties of those objects.
Bash:
    ls | grep ".txt$"
PowerShell:
    ls | Where-Object Extension -eq ".txt"
The bash example searches textual output, while the PowerShell example checks the Extension property of each file object.
PowerShell is often more verbose but can be more precise when working with structured data.

## Difference Between Bash and PowerShell
Bash traditionally uses sudo to execute individual commands with elevated privileges. The lecture contrasts this with opening an elevated PowerShell session using Run as Administrator.
PowerShell scripts use the .ps1 extension and their execution is controlled by an execution policy.
Bash functions use positional arguments such as $1 and $2. PowerShell supports named parameters using param().
PowerShell's ForEach-Object processes individual objects received through a pipeline rather than simply words from a text stream.

# Editors and Script files
## Nano
Nano is a simple command line text editor. It is modeless, meaning that users can directly enter and modify text without switching between different operating modes.

## Vim
Vim is a modal command line text editor. It has different modes for entering text, navigating and executing commands

## Script files
A script is a file containing a sequence of commands that can be executed automatically.

## The shebang
The shebang is the first line of a Unix script that tells the operating system which interpreter should execute the file
    #!/bin/bash
This specifies that the script should be interpreted using Bash
    #!/usr/bin/python3
This specifies that the script should be interpreted using Python 3, assuming that interpreter exists at the specified path.

# Vulnerabilities in the command line
The command line provides users with powerful functionality, but incorrect use of commands, variables and permission can introduce serious security vulnerabilities.

## Unquoted Variable Expansion
When variables are not surrounded by quotation marks, Bash can perform word splitting and pathname expansion on their contents.

Vulnerable code:
    rm $filename
If the filename contains spaces or wildcard characters, the command may receive multiple arguments instead of one filename. If the filename contains text beginning with a hyphen, parts of it may also be interpreted as command options.

Secure code:
    rm --"$filename"
The double quotes ensure that the filename is treated as a single argument.
The -- tells the command that there are no more options, meaning that any subsequent arguments should be treated as operands rather than flags.
It is important to understand that the contents of a variable are not automatically interpreted again as shell syntax. The vulnerability here comes from argument splitting, pathname expansion and option interpretation.

## The Curl | Bash Anti-pattern
Some software installation tells users to download a script from the internet and immediately execute it using Bash.
The problem is that users are executing remote code without first inspecting it. If the server hosting the script has been compromised, the downloaded script may contain malicious instructions.
The risk becomes even greater when the script is executed with administrator privileges.
A safer approach is to download the script, inspect its contents, verify its source and integrity, and only execute if it is trusted.
This is another example of a potential software supply chain attack.

## History file leaks
Shells often store previously executed commands in a history file, such as .bash-history.
If users enter passwords, API keys or other sensitive information directly into commands, this information may be stored as plaintext in the history file.
Sensitive command line arguments may also be visible to other processes or users with sufficient privileges.
To reduce the risk, users should use interactive password prompts or appropriate secret-management mechanisms. Environment variables can sometimes be used, but they are not automatically secure either.

## Path Hijacking 
The $PATH environment variable defines the directories that the shell searches when looking for executable programs
    echo "$PATH"
Displays the directories currently included in the PATH variable.

When a user enters a command such as ls, the shell searches these directories in order until it finds a matching executable.
If an untrusted directory appears before trusted system directories, a malicious executable with the same name as a legitimate command could be executed instead.

Including the current working directory (.) in PATH is particularly dangerous because the contents of that directory may not be trusted.

Mitigation - Avoid adding the current directory or untrusted writable directories to PATH. Use trusted absolute paths when necessary.

## Permission Laziness - chmod 777
When users receive a permission-denied error, they sometimes give everyone full permission instead of identifying which permissions are actually required.
    chmod 777 file.sh
This gives, read, write and execute permissions to the owner, group and everyone else.

read (r) = 4
write (w) = 2
execute (x) = 1
7 = 4 + 2 + 1, meaning all three permissions are granted

| Permission | Owner | Group | Others |
|------------|-------|-------|--------|
| `777`      | rwx   | rwx   | rwx    |
| `755`      | rwx   | r-x   | r-x    |
| `644`      | rw-   | r--   | r--    |
| `600`      | rw-   | ---   | ---    |

If an important script is writable by everyone, an unauthorized user or compromised service could modify it. If the modified script is later executed by an administrator, the malicious code could execute with elevated privileges.
This violates the principle of least privilege.

## Running as Root
Root is the privileged administrative user on Unix-based operating systems. It has extensive control over files, processes and system configuration.
Running all commands as root is dangerous because a mistake or malicious command can affect the entire system.
Users should normally operate as standard users and only use sudo when elevated privileges are required.
Using sudo can also improve accountability because elevated command executions can be recorded in system logs, creating an audit trail of who performed administrative actions.
The principle of least privilege states that a user or process should only have the permissions required to perform its task.

## Wildcard Injection
Wildcard injection occurs when filenames are interpreted as command options rather than filenames.
When a command uses the * wildcard, the shell expands it into the list of filenames. If one of those filenames begins with a hyphen, the receiving command maty interpret it as an option.
This can cause the command to behave differently from what the user intended.
There are two common ways to prevent this.
    rm -- *
The -- indicates the end of command options.
    rm ./*
The ./ ensures that the expanded filenames begin with a directory path rather than a hyphen.
These techniques prevent filenames from being interpreted as command options, although normal wildcard deletion still requires care.

# Command line security principles
Never trust user input - Input may contain unexpected characters, options or patterns.
Always quote variables - Prevent unintended word splitting and wildcard expansion.
Use least privilege - Only execute commands with administrator privileges when necessary.
Verify download scripts - Never blindly execute code downloaded from the internet.
Protect sensitive information - Avoid exposing passwords and secrets in commands or history files.
Use secure file permissions - Only grant the permission necessary for users and processes.
Maintain an audit trail - Use logging to keep track of administrative actions.
Never trust the current directory - Files and executables inside untrusted directories may have been manipulated.
