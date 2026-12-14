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

- `ipconfig` – Displays network configuration.
- `ping` – Tests network reachability.
- `nslookup` – Queries DNS information.

# Day 2 — IP Addressing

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

- ipconfig: Displays IP configuration.

- ipconfig /all: Displays detailed network information.

- route print: Displays routing information.

- arp -a: Displays the ARP cache.