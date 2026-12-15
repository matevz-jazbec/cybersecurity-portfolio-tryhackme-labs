[← Back to the journal](../README.md)

# Nmap Live Host Discovery

## 1. Objective

The aim of this exercise was to learn about different methods of discovering active devices on a computer network and to understand how network protocols work when checking whether those devices are reachable.

### Topics covered

- The basics of network communication and subnets
- ARP, ICMP, TCP and UDP
- Using Nmap in the Linux terminal
- Obtaining additional information through DNS

Nmap (Network Mapper) is an open-source tool for exploring networks and assessing their security.

Host discovery is often the first step before scanning for open ports (port scanning).

## 2. Network fundamentals

### The OSI and TCP/IP models

To understand the different methods of host discovery, it helps to know the layers of network communication and which layer each protocol operates at.

![The OSI application, presentation and session layers map to the TCP/IP application layer. The transport layers correspond. The OSI network layer maps to the internet layer, and the data link and physical layers map to the network access layer.](./images/network-layers.svg)

### Subnets and CIDR

CIDR (Classless Inter-Domain Routing) notation defines the range of IP addresses in a subnet.

When specifying targets, I also used Nmap to list the selected IP addresses without checking whether the devices were reachable.

```bash
nmap -sL -n 192.0.2.0/28
```

- `-sL` (List Scan) lists the target addresses.
- `-n` disables reverse DNS lookups.
- `/28` specifies a block of 16 IPv4 addresses.

### IP and MAC addresses

The destination IP address identifies the final destination of a packet. The destination MAC address identifies the network interface that should receive the frame on the current link.

ARP (Address Resolution Protocol) is used to find the MAC address associated with a known IPv4 address on the local network.

#### On the same subnet

![The laptop at 192.0.2.10 sends a frame to the printer at 192.0.2.80. The switch preserves the printer's destination MAC address.](./images/local-delivery.svg)

If a computer does not yet know the destination device's MAC address, it broadcasts an ARP request. The device with the requested IPv4 address replies with its MAC address.

The computer temporarily stores this information in its ARP cache, so it often does not need to repeat the request the next time it communicates with that device.

#### Across two subnets

![After the laptop moves to 198.51.100.10, the first frame goes to the gateway's MAC address. The router sends a new frame to the printer's MAC address. The destination IP remains 192.0.2.80.](./images/routed-delivery.svg)

When communicating with a device on another subnet, the computer uses the MAC address of its default gateway.

The router then forwards the packet towards its destination in a new frame.

In ordinary routing without address translation, the destination IP address stays the same, while the MAC addresses change as the packet crosses from one Ethernet network to another.

## 3. Host discovery methods

During the exercise, I tested several host discovery methods and compared their results.

| Method | Protocol | How it works |
| --- | --- | --- |
| ARP Ping | ARP | Requests the MAC address of a device on the local network. |
| Echo Request | ICMP | Checks whether a device responds to a standard ping. |
| Timestamp Request | ICMP | Requests time information. |
| Address Mask Request | ICMP | Uses a legacy message to request the subnet mask. |
| SYN Ping | TCP | Checks the response to a request to establish a connection. |
| ACK Ping | TCP | Checks the response to a TCP acknowledgement segment. |
| UDP Ping | UDP | Checks for a reply from a service or a related ICMP message. |

### ICMP

ICMP (Internet Control Message Protocol) carries diagnostic messages and error reports across a network.

The familiar `ping` command uses two types of ICMP message, Echo Request and Echo Reply.

### TCP and the three-way handshake

TCP (Transmission Control Protocol) normally establishes a connection between two devices before transferring data. This process is called the *three-way handshake*.

![The client sends SYN. The server replies with SYN and ACK. The client sends ACK to complete the TCP handshake.](./images/tcp-handshake.svg)

1. **SYN** – The client requests a connection and sends its initial sequence number.
2. **SYN/ACK** – The server acknowledges the request and sends its own initial sequence number.
3. **ACK** – The client acknowledges the server's initial sequence number, completing the handshake.

The RST (Reset) flag is also relevant to host discovery. A computer can reject a connection request by sending a reset, which also shows that it is responding.

### UDP

UDP (User Datagram Protocol) sends datagrams without first establishing a connection. It does not guarantee delivery, ordering or retransmission of lost data.

A network service can still reply, or the operating system can return an ICMP Port Unreachable message.

## 4. Using Nmap

### Options used in the exercise

| Option | Name | Purpose |
| --- | --- | --- |
| `-sL` | List Scan | List target addresses. |
| `-sn` | No Port Scan | Perform host discovery without a port scan. |
| `-n` | No DNS Resolution | Disable reverse DNS lookups. |
| `-R` | Reverse DNS | Request reverse DNS lookups for all target addresses. |
| `-PR` | ARP Ping | Check for an ARP reply. |
| `-PE` | ICMP Echo | Check for an ICMP Echo Reply. |
| `-PP` | ICMP Timestamp | Check for an ICMP Timestamp Reply. |
| `-PM` | ICMP Address Mask | Check for an ICMP Address Mask Reply. |
| `-PS` | TCP SYN Ping | Check for a response to a TCP SYN segment. |
| `-PA` | TCP ACK Ping | Check for a response to a TCP ACK segment. |
| `-PU` | UDP Ping | Check for a response to a UDP datagram. |

## 5. DNS and hostnames

DNS (Domain Name System) associates domain names with IP addresses. A reverse DNS lookup can find the name associated with a known IP address.

| Lookup | Input | Example result |
| --- | --- | --- |
| Forward (A record) | `printer.company.example` | `192.0.2.80` |
| Reverse (PTR record) | `192.0.2.80` | `printer.company.example` |

Hostnames can give clues about the roles of individual devices on a network.

I compared how Nmap handles DNS by default and with the `-n` and `-R` options.

A DNS record alone does not establish that a device is currently active.

## 6. Key takeaways

- Different discovery methods can detect different numbers of active devices on the same network.
- A lack of response does not necessarily mean that a device is switched off.
- A firewall can prevent a device from responding to certain types of network traffic.
- Even a response from a closed port can indicate that a device is reachable.
- An open port alone does not establish that a service is vulnerable.
- The number of IP addresses detected does not necessarily correspond to the number of physical devices.
- Comparing results from different methods can provide a more reliable picture of the network.
