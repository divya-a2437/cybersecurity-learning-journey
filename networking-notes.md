# Networking Fundamentals – Day 1

## 1. What is Computer Networking?

A computer network is a collection of interconnected devices that communicate and share resources.

## 2. Types of Networks

- **PAN:** Personal Area Network
- **LAN:** Local Area Network
- **MAN:** Metropolitan Area Network
- **WAN:** Wide Area Network

## 3. Networking Devices

- **Router:** Connects different networks.
- **Switch:** Connects devices within a LAN.
- **Firewall:** Filters network traffic according to security rules.
- **Access Point:** Provides wireless network connectivity.

## 4. Practical Networking Commands

- `ipconfig` : Displays network configuration.
- `ping` : Tests network reachability.
- `nslookup` : Queries DNS information.

---

# Day 2 - IP Addressing

## 1. IP Address

An IP address is a logical address assigned to a network interface to enable communication over an IP network.

## 2. IPv4

- 32-bit address.

- Four octets.

- Each octet ranges from 0 to 255.

- Example: 192.168.1.10

## 3. IPv6

- 128-bit address.

- Written in hexadecimal.

- Uses colons as separators.

- Example: 2001:db8::1

## 4. Public vs Private IP

Private IPv4 ranges:

- 10.0.0.0/8

- 172.16.0.0/12

- 192.168.0.0/16

Public IP addresses are globally routable.

## 5. Static vs Dynamic IP

- Static IP: Configured to remain fixed.

- Dynamic IP: Assigned automatically, usually through DHCP.

## 6. Subnet Mask

A subnet mask identifies the network and host portions of an IPv4 address.

Example:

- IP: 192.168.1.10

- Subnet Mask: 255.255.255.0

- CIDR: /24

## 7. Default Gateway

A default gateway forwards traffic from a local network towards other networks.

## 8. DNS

DNS translates domain names into IP addresses.

## 9. Windows Practical Commands

- `ipconfig`: Displays IP configuration.

- `ipconfig /all`: Displays detailed network information.

- `route print`: Displays routing information.

- `arp -a` : Displays the ARP cache.

---

# Networking Fundamentals - Day 3

## MAC Address

- A MAC address is a hardware-level identifier associated with a network interface.

- Usually 48 bits.

- Written in hexadecimal.

- Used for communication on a local network.

## IP Address vs MAC Address

- IP address: Logical network address.

- MAC address: Local network interface identifier.

- IP addresses help route traffic between networks.

- MAC addresses help deliver frames within a local network.

## ARP

ARP stands for Address Resolution Protocol.

It helps discover the MAC address associated with a local IPv4 address.

Basic process:

1. Check ARP cache.

2. Broadcast an ARP request if needed.

3. Receive an ARP reply.

4. Store the IP-to-MAC mapping.

## DNS

DNS stands for Domain Name System.

It translates domain names into IP addresses so devices can locate servers.

Example: google.com

DNS is important in cybersecurity because DNS logs can help analysts investigate unusual domain lookups.

## Practical Commands

`getmac` : Displays MAC addresses.

`arp -a` : Displays the ARP cache.

`nslookup google.com` : Performs a DNS lookup.

------ 

# Networking Fundamentals - Day 4

## TCP

TCP stands for Transmission Control Protocol.

- Connection-oriented.
- Provides reliable and ordered data delivery.
- Uses acknowledgements and retransmissions.
- Establishes connections using a three-way handshake.

### TCP Three-Way Handshake

1. SYN
2. SYN-ACK
3. ACK

## UDP

UDP stands for User Datagram Protocol.

- Connectionless.
- Does not guarantee delivery or ordering.
- Has lower protocol overhead.
- Used in real-time communication, gaming and DNS.

## TCP vs UDP

- TCP prioritises reliable, ordered delivery.
- UDP provides connectionless communication with lower overhead.

## HTTP and HTTPS

HTTP stands for Hypertext Transfer Protocol.

HTTPS is HTTP protected using TLS.

HTTPS provides:
- Encryption
- Authentication
- Integrity

Common ports:
- HTTP: 80
- HTTPS: 443

## Network Ports

A port identifies a service or application endpoint on a device.

Important ports:
- 22: SSH
- 25: SMTP
- 53: DNS
- 80: HTTP
- 443: HTTPS
- 3389: RDP

## Practical Windows Commands

- `netstat -ano` : Displays network connections and process IDs.
- `netstat -an` : Displays network connections and listening ports.
- `nslookup google.com` : Performs DNS lookup.
- `ping google.com` : Tests basic network reachability.
- `ipconfig /all` : Displays detailed network configuration.

-----

# Networking Fundamentals - Day 5

## OSI Model

OSI stands for Open Systems Interconnection.

It contains seven layers:

1. Physical - Transmits bits through a physical or wireless medium.
2. Data Link - Local communication using frames and MAC addresses.
3. Network - Logical addressing and routing using IP.
4. Transport - End-to-end communication using TCP and UDP.
5. Session - Manages communication sessions.
6. Presentation - Handles data representation, encryption and compression.
7. Application - Provides network services to applications.

## TCP/IP Model

The TCP/IP model is commonly represented using four layers:

1. Application - HTTP, DNS, SMTP, SSH.
2. Transport - TCP and UDP.
3. Internet - IP and routing.
4. Network Access - Ethernet and Wi-Fi.

## Encapsulation and Decapsulation

Encapsulation:
- Data moves down the sender's network layers.
- Each layer adds relevant protocol information.
- Data is prepared for transmission.

Decapsulation:
- The receiver processes the protocol information.
- Data moves up the network layers.
- The original application data is recovered.

## Network Devices

- Hub - Layer 1.
- Switch - Layer 2.
- Router - Layer 3.
- Firewall - Filters network traffic.
- Network cable - Layer 1.

## Troubleshooting Commands

- `ipconfig /all` - Detailed network configuration.
- `ping 127.0.0.1` - Tests local TCP/IP loopback.
- `ping YOUR_GATEWAY_IP` - Tests gateway reachability.
- `nslookup google.com` - Tests DNS resolution.
- `route print` - Displays the routing table.

-----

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


