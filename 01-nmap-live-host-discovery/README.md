[← Back to the journal](../README.md)

# Nmap Live Host Discovery

## 1. Objective

I compared several ways to identify active devices (hosts) on a network.

### Topics covered

- Network communication and subnets
- ARP, ICMP, TCP and UDP
- Using Nmap in the Linux terminal
- Looking up hostnames with DNS

Nmap (Network Mapper) is an open-source tool for exploring networks and assessing their security. Host discovery checks which devices respond. A port scan can then check which ports on a device are open.

## 2. Network fundamentals

### The OSI and TCP/IP models

The OSI and TCP/IP models group network functions into layers. ARP works on the local link, ICMP at the internet layer, and TCP and UDP at the transport layer.

![The OSI application, presentation and session layers map to the TCP/IP application layer. The transport layers correspond. The OSI network layer maps to the internet layer, and the data link and physical layers map to the network access layer.](./images/network-layers.svg)

### Subnets and CIDR

In CIDR notation, the number after the slash tells us how many initial bits the addresses in a block share. In this example, the first 28 of the 32 IPv4 bits are fixed. The remaining four bits give 16 possible addresses.

```bash
nmap -sL -n 192.0.2.0/28
```

- `-sL` (List Scan) lists the selected addresses without checking whether the devices respond.
- `-n` skips reverse DNS lookups.

The list runs from `192.0.2.0` to `192.0.2.15`. It includes every address in the block, even if no device uses it.

### IP and MAC addresses

The destination IP tells us where the packet is going. The destination MAC tells us which network interface should receive the Ethernet frame on the current link. The frame carries the IP packet.

The two diagrams show what changes when a laptop moves to another subnet and sends a print job to the same printer.

#### On the same subnet

![The laptop at 192.0.2.10 sends a frame to the printer at 192.0.2.80. The switch preserves the printer's destination MAC address.](./images/local-delivery.svg)

If the printer's MAC address is missing from the laptop's ARP cache, the laptop broadcasts an Address Resolution Protocol (ARP) request. The printer replies with its MAC address. The switch forwards the print traffic using that address.

#### Across two subnets

![After the laptop moves to 198.51.100.10, the first frame goes to the gateway's MAC address. The router sends a new frame to the printer's MAC address. The destination IP remains 192.0.2.80.](./images/routed-delivery.svg)

The laptop now sends the frame to its default gateway. The router builds a new frame for the printer's subnet. If it needs the printer's MAC address, it sends its own ARP request on that subnet. With no address translation in this example, the printer's IP stays the same throughout.

<details>
<summary>How does the reply get back to the laptop?</summary>

The printer sends the reply to its own gateway, with the laptop as the IP destination. On the final link, the router addresses a new frame to the laptop's MAC address. The printer never needs to know that MAC address.

</details>

## 3. Host discovery methods

### ARP and ICMP

ARP can establish that a device on the local link answers for an IPv4 address. A ping checks whether an IP packet can reach the destination and an ICMP Echo Reply can come back.

In the simulator, I saw an ARP request before the first ping. When I repeated the ping, the computer could reuse the address stored in its ARP cache.

ICMP (Internet Control Message Protocol) carries diagnostic messages and error reports. The exercise also covered requests for timestamps and subnet masks.

### TCP and the three-way handshake

TCP (Transmission Control Protocol) normally starts a connection with a three-way handshake. Each side announces its initial sequence number and acknowledges the other side's number.

![The client sends SYN. The server replies with SYN and ACK. The client sends ACK to complete the TCP handshake.](./images/tcp-handshake.svg)

Nmap can detect a host without completing this handshake. If no service is listening on a TCP port, the operating system can return a reset (RST). Even a refusal tells us that something responded.

### UDP

UDP (User Datagram Protocol) sends datagrams without a handshake. It does not guarantee delivery, ordering or retransmission. An application can still reply, and the operating system can report a closed UDP port with an ICMP Port Unreachable message.

## 4. Nmap options used in the exercise

I used `-sn` to check for active hosts without running a port scan afterwards. The table shows what each type of check can detect.

| Option | Method | What the check looks for |
| --- | --- | --- |
| `-PR` | ARP Ping | An ARP reply on the local network |
| `-PE` | ICMP Echo | An Echo Reply, as in a standard ping |
| `-PP` | ICMP Timestamp | A reply containing time information |
| `-PM` | ICMP Address Mask | A reply containing the subnet mask, using a legacy ICMP message |
| `-PS` | TCP SYN | A SYN/ACK or a reset |
| `-PA` | TCP ACK | Usually a reset because the ACK has no matching connection |
| `-PU` | UDP Ping | A reply from an application or an ICMP Port Unreachable message |

## 5. DNS and hostnames

A forward DNS lookup can find an IP address for a name. A reverse lookup asks for the name recorded for an IP address.

| Lookup | Input | Example result |
| --- | --- | --- |
| Forward (A record) | `printer.company.example` | `192.0.2.80` |
| Reverse (PTR record) | `192.0.2.80` | `printer.company.example` |

During host discovery, Nmap normally looks up names for hosts it considers active. I compared that behaviour with `-n`, which skips reverse lookups, and `-R`, which requests them for every target.

A DNS server can return a name even when the device is offline. This explains why looking up more names did not increase the number of hosts marked as active.

## 6. Key takeaways

- The set of addresses that responded varied with the method I used, even when I checked the same range.
- A missing reply leaves the device's status uncertain. A firewall may block one type of traffic while allowing another.
- A closed port can provide evidence of an active host. An open port alone does not establish that a service is vulnerable.
- My own machine appeared in the local results. Checking its address helped me distinguish it from other devices.
- One device can have several IP addresses. Comparing the addresses across checks is more useful than adding up the totals.
