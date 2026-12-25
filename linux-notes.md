# Linux Fundamentals -  Day 6

## What is Linux?

Linux is an open-source operating system kernel. Linux distributions combine it with software to create complete operating systems.

Popular distributions:
- Ubuntu
- Kali Linux
- Debian
- Fedora

## Linux File System

- `/` - Root directory.
- `/home` - Users' personal directories.
- `/root` - Root user's home directory.
- `/etc` - Configuration files.
- `/var` - Variable data and logs.
- `/tmp` - Temporary files.
- `/bin` - Essential commands.
- `/usr` - Applications and shared resources.
- `/dev` - Device files.

## Basic Linux Commands

- `pwd` - Displays current directory.
- `ls` - Lists files and directories.
- `ls -la` - Displays hidden files and detailed information.
- `cd` -  Changes directory.
- `cd ..` - Moves one directory up.
- `mkdir` - Creates a directory.
- `touch` - Creates an empty file.
- `cat` - Displays file contents.
- `clear` - Clears terminal.
- `whoami` - Displays current username.
- `date` - Displays date and time.

## File Management

- `cp` - Copies files.
- `mv` - Moves or renames files.
- `rm` - Removes files.
- `rmdir` - Removes empty directories.

## Linux Permissions

Three basic permissions:
- Read (r) = 4
- Write (w) = 2
- Execute (x) = 1

Permission categories:
- User (u)
- Group (g)
- Others (o)

Examples:
- 755 - Owner has full permissions; group and others can read and execute.
- 644 - Owner can read and write; group and others can read.

Useful commands:
- `ls -l` - Displays file permissions.
- `chmod 644 notes.txt` - Changes file permissions.

## Windows Linux Environment

WSL stands for Windows Subsystem for Linux.

It allows Linux distributions such as Ubuntu to run on Windows.

Useful Windows commands:
- `wsl --status`
- `wsl --list --verbose`
- `wsl -d Ubuntu`

---

# Linux Fundamentals - Day 7

## Linux Users and Groups

Linux is a multi-user operating system. Different users can have different access permissions.

Important concepts:
- User - An account that accesses the system.
- Group - A collection of users.
- Root - The administrator account with full system privileges.
- Sudo - Allows authorised users to execute commands with elevated privileges.

Useful commands:
- `whoami` - Displays current username.
- `id` - Displays user ID and group information.
- `groups` - Displays groups the current user belongs to.
- `sudo` - Executes a command with elevated privileges.

## Linux File Permissions

Linux permissions control access to files and directories.

Three basic permissions:
- Read (r) = 4
- Write (w) = 2
- Execute (x) = 1

Permission categories:
- User (u)
- Group (g)
- Others (o)

Examples:
- 755 - Owner has full permissions; group and others can read and execute.
- 644 - Owner can read and write; group and others can read.

Useful commands:
- `ls -l` - Displays file permissions.
- `chmod 644 notes.txt` - Sets file permissions to 644.
- `chmod 755 notes.txt` - Sets file permissions to 755.

## Linux Processes

A process is a program currently running on a computer.

Every process has a unique Process ID (PID).

Examples:
- Web browser.
- Terminal.
- Background system service.

Useful commands:
- `ps` - Displays processes running in the current terminal.
- `ps aux` - Displays detailed information about running processes.
- `ps -f` - Displays processes in full format.
- `top` - Displays live process and resource information.
- `echo $$` - Displays the current shell's PID.

Press `q` to exit the `top` command.

## Linux System Information

Useful commands:
- `uname -a` - Displays kernel and system information.
- `hostname` - Displays system hostname.
- `uptime` - Displays how long the system has been running.
- `df -h` - Displays disk space usage.
- `free -h` - Displays memory usage.
- `lsb_release -a` - Displays Linux distribution information.

## Cybersecurity Importance

Understanding Linux users, permissions and processes helps in:
- Managing user access.
- Understanding file security.
- Monitoring running processes.
- Identifying unusual system activity.
- Performing basic system administration.

------

# Linux Fundamentals - Day 8

## Linux Networking

Linux provides commands to check network interfaces, IP addresses, routes and network connections.

## Network Interfaces

A network interface connects a computer to a network.

Examples:
- `eth0` - Ethernet interface.
- `wlan0` - Wireless interface.
- `lo` - Loopback interface.

Useful commands:
- `ip addr` - Displays network interfaces and IP addresses.
- `ip link` - Displays network interface information.
- `ip -br addr` - Displays interfaces in a shorter format.

## IP Routing

Routing decides where network traffic should go.

- Routing table - Contains information about available network routes.
- Default route - Route used when no more specific route is available.
- Default gateway - Device that forwards traffic to other networks.

Useful commands:
- `ip route` - Displays the routing table.
- `ip route show default` - Displays the default route.

## Network Connections

A socket is an endpoint used for network communication.

Useful commands:
- `ss -tuln` - Displays listening TCP and UDP sockets.
- `ss -t` - Displays TCP sockets.
- `ss -u` - Displays UDP sockets.
- `ss -l` - Displays listening sockets.
- `ss -a` - Displays all sockets.

## Curl Command

`curl` is a command-line tool used to communicate with websites and APIs.

Useful commands:
- `curl https://example.com` - Displays the website response.
- `curl -I https://example.com` - Displays HTTP response headers.
- `curl -L https://example.com` - Follows redirects.

## Important Terms

- Network Interface - Point through which a computer connects to a network.
- Socket - Endpoint used for network communication.
- Listening Port - Port waiting for incoming connections.
- Routing Table - Contains information used to forward network traffic.
- HTTP Headers - Provide information about an HTTP request or response.

## Cybersecurity Importance

Linux networking commands help in:
- Checking network configuration.
- Understanding network communication.
- Viewing listening services.
- Troubleshooting network issues.
- Monitoring network activity.

---

# Linux Fundamentals - Day 9

## Network Connectivity

Network connectivity refers to the ability of devices to communicate over a network.

Useful command:

- `ping -c 4 example.com` - Sends four packets to test connectivity.

###Important terms:

- Packet - A small unit of data transmitted over a network.
- Latency - Time taken for data to travel and return.
- Packet Loss - Packets that do not successfully reach their destination or return.

## DNS Lookup

DNS converts domain names into IP addresses.

Useful commands:

- `getent hosts example.com` - Checks system name resolution.
- `nslookup example.com` - Performs a DNS lookup.

## Network Tracing

Traceroute tools display the intermediate network hops between a source and destination.

### Useful commands:

- `tracepath example.com` - Displays the network path.
- `traceroute example.com` - Traces the route to a destination.

### Important terms:

- Hop - A step through a network router.
- TTL (Time To Live) - Limits how many router hops a packet can pass through.
- Traceroute - A tool used to identify the network path to a destination.

## Downloading Files

`wget` is a command-line utility used to download files from the internet.

### Useful commands:

- `wget https://example.com` - Downloads a resource.
- `wget -O example.html https://example.com` - Downloads a resource with a specified filename.

## Cybersecurity Importance

These commands help in:

- Testing network connectivity.
- Troubleshooting DNS problems.
- Understanding network paths.
- Identifying latency and packet loss.
- Downloading resources from trusted websites.

---

# Linux Fundamentals - Day 10

## Package Management

Package management is used to install, update, remove and manage software in Linux.

Ubuntu uses APT (Advanced Package Tool) for package management.

## Linux Repositories

A repository is a server or location that stores software packages.

Linux downloads software from configured repositories.

## APT Commands

- `sudo apt update` - Updates the package information list.
- `sudo apt upgrade` - Upgrades installed packages.
- `sudo apt install package-name` - Installs a package.
- `sudo apt remove package-name` - Removes a package.
- `apt search package-name` - Searches for a package.
- `apt show package-name` - Displays package information.
- `apt list --upgradable` - Lists packages with available upgrades.

## Package Dependencies

Dependencies are additional packages or libraries required by software to work properly.

APT automatically handles most required dependencies during installation.

## DPKG

DPKG is a low-level Debian package management tool.

Useful commands:
- `dpkg -l` - Lists installed packages.
- `dpkg -s package-name` - Displays package information.

## Cybersecurity Importance

Package management helps in:
- Keeping software updated.
- Fixing known vulnerabilities.
- Managing installed applications.
- Removing unnecessary software.
- Maintaining system security.

---

# Linux Fundamentals - Day 11

## Text Processing

Text processing means searching, filtering, counting and organising text inside files.

## Important Commands

- `grep "word" file` - Searches for a word in a file.
- `grep -i "word" file` - Searches without case sensitivity.
- `grep -n "word" file` - Shows matching lines with line numbers.
- `grep -c "word" file` - Counts matching lines.
- `head file` - Displays the first 10 lines.
- `head -n 5 file` - Displays the first 5 lines.
- `tail file` - Displays the last 10 lines.
- `tail -n 5 file` - Displays the last 5 lines.
- `less file` - Reads a file page by page.
- `wc file` - Counts lines, words and bytes.
- `wc -l file` - Counts lines.
- `sort file` - Sorts lines alphabetically.
- `uniq file` - Removes consecutive duplicate lines.
- `sort file | uniq -c` - Counts repeated lines.
- `find . -name "*.txt"` - Finds text files in the current directory.

## Linux Logs

Logs are records of events happening on a system or application.

Common log locations and files:

- `/var/log` - Directory containing system logs.
- `syslog` - General system messages.
- `auth.log` - Authentication-related events.
- `apt/history.log` - Package installation and removal history.
- `dpkg.log` - Package management activity.

## Pipe Operator

The pipe symbol (`|`) passes the output of one command as input to another command.

Example:

`sort app.log | uniq -c`

## Cybersecurity Importance

Logs help in:

- Identifying errors and warnings.
- Investigating unusual activity.
- Checking authentication events.
- Troubleshooting system problems.
- Understanding what happened on a system.

---

# Linux Fundamentals - Day 12

## What is Bash?

Bash stands for Bourne Again Shell.

It is a command-line shell used in Linux to execute commands.

## Shell Scripting

Shell scripting means writing multiple commands inside a file and executing them together.

- Bash scripts commonly use the `.sh` extension.
- Scripts help automate repetitive tasks.
- `#!/bin/bash` is called the shebang. It specifies Bash as the interpreter.

## Basic Commands

- `echo` - Displays text.
- `read` - Takes input from the user.
- `chmod +x file.sh` - Adds execute permission.
- `./file.sh` - Runs a script from the current directory.

## Variables

Variables store information that can be reused.

Example:

`name="Divya"`

- `$name` - Accesses the variable's value.
- Don't use spaces around `=` when assigning variables.

## If-Else Conditions

Conditions allow scripts to make decisions.

- `if` - Starts a condition.
- `then` - Runs when the condition is true.
- `else` - Runs when the condition is false.
- `fi` - Ends the condition.

Comparison operators:

- `-eq` - Equal to.
- `-ne` - Not equal to.
- `-gt` - Greater than.
- `-lt` - Less than.

## Loops

Loops repeat commands.

- `for` loop - Repeats for each item in a list.
- `while` loop - Repeats while a condition is true.
- `done` - Ends a loop.

## Arithmetic

`$(( ))` is used for arithmetic operations.

Example:

`count=$((count + 1))`

## Cybersecurity Importance

Bash scripting helps with:

- Automating repetitive tasks.
- Collecting system information.
- Searching and processing logs.
- Performing routine system checks.

---

# Linux Fundamentals - Day 13

## Environment Variables

Environment variables store information used by the shell and programs.

Common environment variables:

- `$HOME` - User's home directory.
- `$USER` - Current username.
- `$PATH` - Directories searched for executable commands.
- `$SHELL` - Default login shell.
- `$PWD` - Current working directory.
- `$LANG` - Language and locale settings.

Useful commands:

- `printenv` - Displays environment variables.
- `printenv HOME` - Displays a specific environment variable.
- `echo "$HOME"` - Displays the value of a variable.

## Local vs Environment Variables

- Normal shell variables are available in the current shell.
- `export variable=value` makes a variable available to child processes.

## PATH

PATH is an environment variable containing directories where Linux searches for executable commands.

Useful commands:

- `echo "$PATH"` - Displays PATH.
- `echo "$PATH" | tr ':' '\n'` - Displays each PATH directory on a separate line.
- `which ls` - Shows the location of a command.
- `command -v python3` - Shows how the shell finds a command.

## Bash Functions

Functions are reusable blocks of commands.

Example:

`greet() { echo "Hello"; }`

- Functions reduce repeated code.
- `$1` - First argument.
- `$2` - Second argument.
- `$@` - All arguments.

## Exit Status

Exit status tells whether a command executed successfully.

- `0` - Usually means success.
- Non-zero - Usually means an error or failure.
- `$?` - Stores the exit status of the previous command.

## Cybersecurity Importance

These concepts help in:

- Understanding system configuration.
- Inspecting command locations.
- Writing reusable scripts.
- Automating system checks.
- Identifying command failures.