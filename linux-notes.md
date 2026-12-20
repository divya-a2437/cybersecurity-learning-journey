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
<<<<<<< HEAD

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
=======
>>>>>>> eb4d2d0f01b5be8edc19491513bd44a441147871
