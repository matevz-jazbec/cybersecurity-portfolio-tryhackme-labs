[← Back to the portfolio](../README.md)

# Nmap Live Host Discovery

## Objective

Explore how Nmap uses different network protocols to identify reachable hosts. Compare the results of several discovery methods and determine what each response tells us about a device.

## 1. Subnetworks

A subnet is a logical division of an IP network. Whether the destination is on the same subnet determines where a computer sends its first Ethernet frame.

| Term | Role in network communication |
| --- | --- |
| IP address | Identifies a network interface at the IP layer. |
| MAC address | Identifies a network interface on the local link. |
| Switch | Forwards Ethernet frames between devices on a local network. |
| Router | Forwards IP packets between networks. |
| Default gateway | The router a host uses when it has no more specific route to the destination. |

To send an IPv4 packet to a printer on the same Ethernet network, a computer needs the printer's MAC address. If the address is missing from its ARP cache, the computer uses the Address Resolution Protocol (ARP) to look it up.

![The laptop at 192.0.2.10 sends a frame to the printer at 192.0.2.80. The switch preserves the printer's destination MAC address.](./images/local-delivery.svg)

The switch forwards the frame without changing its source or destination MAC address.

When the laptop moves to another subnet, it sends the first frame to its default gateway. The printer remains the destination of the IP packet.

![After the laptop moves to 198.51.100.10, the first frame goes to the gateway's MAC address. The router sends a new frame to the printer's MAC address. The destination IP remains 192.0.2.80.](./images/routed-delivery.svg)

In ordinary routing without network address translation (NAT), the source and destination IP addresses stay the same. The router uses new source and destination MAC addresses when it forwards the packet onto the next Ethernet network.

| In this example | Same subnet | Different subnets |
| --- | --- | --- |
| Can the laptop send a frame directly to the printer? | Yes | No |
| Is a router required? | No | Yes |
| Destination MAC address of the first frame | Printer's MAC address | Gateway's MAC address |
| Destination IP address of the packet | Printer's IP address | Printer's IP address |

Two experiments in a network simulator tracked which devices received an ARP request and whether the intended device replied. Sending the requests from different subnets illustrated the limits of ARP broadcast delivery across networks.

## 2. Understanding Hosts Discovery through TCP/IP Layer

Host discovery relies on protocols at different layers of the TCP/IP model.

![The OSI application, presentation and session layers map to the TCP/IP application layer. The transport layers correspond. The OSI network layer maps to the internet layer, and the data link and physical layers map to the network access layer.](./images/network-layers.svg)

| Protocol | TCP/IP layer | Main function |
| --- | --- | --- |
| ARP | Network access | Maps an IPv4 address to a MAC address on the local link. |
| ICMP | Internet | Carries diagnostic messages and reports network errors. |
| TCP | Transport | Delivers data reliably and in order. |
| UDP | Transport | Sends datagrams without establishing a connection first. |

A device may respond to one type of traffic and remain silent for another. Firewall rules, operating system settings and network configuration can all affect which replies reach the sender.

The simulator exercises used ICMP Echo Requests (ping) to compare communication within a subnet and across subnets.

The Network Log showed the sequence of ARP and ICMP requests and replies. Repeating the ping showed how the ARP cache affected the number of packets exchanged.

## 3. Enumerating Targets

The first step is to define the scope of the check. Nmap accepts individual addresses, address ranges, subnets and hostnames.

| Target format | Illustrative example | Scope |
| --- | --- | --- |
| Single IP address | `192.0.2.10` | One IPv4 address. |
| IP range | `192.0.2.10-20` | All addresses from .10 to .20 inclusive. |
| CIDR notation | `192.0.2.0/28` | A block of 16 IPv4 addresses. |
| Hostname | `printer.company.example` | A device identified by name. |

In Classless Inter-Domain Routing (CIDR) notation, the number after the slash specifies how many bits of the IP address form the network prefix.

| IPv4 prefix | Total addresses | Addresses normally available to hosts |
| --- | ---: | ---: |
| `/24` | 256 | 254 |
| `/25` | 128 | 126 |
| `/26` | 64 | 62 |
| `/27` | 32 | 30 |
| `/28` | 16 | 14 |
| `/29` | 8 | 6 |

In each of these subnets, the first address identifies the network and the last is the broadcast address.

| Option | Scan type | What it establishes |
| --- | --- | --- |
| `-sL` | List Scan | Which addresses fall within the specified scope. |
| `-sn` | Ping Scan | Which hosts appear to be online, without scanning their ports. |

The exercises involved identifying the first IP address in a subnet specified in CIDR notation and calculating the total number of IP addresses in a range spanning multiple octets.

List Scan provides a preview of the IP addresses included in the selected scope.

Reviewing the address list first helps keep a scan within the authorised scope.

## 4. Nmap Host Discovery Using ARP

ARP allows a host to look up the MAC address associated with a known IPv4 address on the local network.

1. ARP Request - The sender broadcasts a request asking which device has the specified IPv4 address.
2. ARP Reply - The device using that IPv4 address usually replies directly to the sender with its MAC address.

The sender temporarily stores the IP-to-MAC mapping in its ARP cache.

| Option | Method | Purpose |
| --- | --- | --- |
| `-PR` | ARP Ping | Check for ARP replies on the local network. |

An ARP Ping scan of the local lab subnet established how many hosts were active without scanning their ports.

The results included the IP address of the computer running Nmap. Identifying that address made it possible to distinguish the scanning computer from the other devices in the results.

The label `Unknown` next to a MAC address means Nmap could not identify the network interface vendor. That label alone gives no reason to classify the device as suspicious.

## 5. Nmap Host Discovery Using ICMP

The Internet Control Message Protocol (ICMP) carries diagnostic messages and reports network errors. The familiar `ping` command sends an Echo Request and waits for an Echo Reply.

| Option | ICMP message | Purpose |
| --- | --- | --- |
| `-PE` | Echo Request | Check whether a device responds to a standard ping. |
| `-PP` | Timestamp Request | Request timing information from a device. |
| `-PM` | Address Mask Request | Request a subnet mask using a legacy ICMP message. |

The number of responding addresses varied across ICMP checks of the same address range. Some hosts replied to one type of request but stayed silent for others.

A missing ping reply alone does not establish that a device is offline.

## 6. Nmap Host Discovery Using TCP and UDP

Responses to transport layer traffic can also provide evidence that a host is reachable.

The Transmission Control Protocol (TCP) normally establishes a connection before transferring application data.

![The client sends SYN. The server replies with SYN and ACK. The client sends ACK to complete the TCP handshake.](./images/tcp-handshake.svg)

| Step | TCP flags | What happens |
| --- | --- | --- |
| 1 | SYN | The client requests a connection and sends its initial sequence number. |
| 2 | SYN/ACK | The server acknowledges the request and sends its own initial sequence number. |
| 3 | ACK | The client acknowledges the server's response, completing the handshake. |

A TCP reset (RST) can indicate that a connection attempt was rejected. That rejection can still provide evidence of reachability.

The User Datagram Protocol (UDP) sends datagrams without a handshake. An application may reply directly. If no service is listening on the destination port, the operating system may return an ICMP Port Unreachable message.

| Option | Method | What Nmap checks |
| --- | --- | --- |
| `-PS` | TCP SYN Ping | The response to a TCP connection request. |
| `-PA` | TCP ACK Ping | The response to a TCP segment with the ACK flag set. |
| `-PU` | UDP Ping | The response to a UDP datagram. |

| Response | What it indicates |
| --- | --- |
| TCP SYN/ACK | The destination port is accepting TCP connection attempts. |
| TCP RST | A connection attempt was rejected or a connection was reset. |
| UDP reply | A UDP service responded. |
| ICMP Port Unreachable | The destination UDP port is usually closed. |
| No reply | There is insufficient evidence to determine whether the host is reachable. |

The exercises examined how user privileges affect TCP SYN Ping and TCP ACK Ping, comparing how Nmap initiates communication under privileged and unprivileged accounts.

A practical exercise also covered how to specify the destination port for a particular network service when using TCP SYN Ping.

Even a closed port can provide evidence that a host is reachable. In the discovery results, `Host is up` indicated that Nmap had detected signs of activity. The message alone did not establish whether a particular port was open or which service was running.

## 7. Using Reverse-DNS Lookup

The Domain Name System (DNS) associates domain names with different types of records. A reverse DNS lookup starts with an IP address and looks for an associated name.

| Lookup | Input | Example result |
| --- | --- | --- |
| Forward DNS (A record) | `printer.company.example` | `192.0.2.20` |
| Reverse DNS (PTR record) | `192.0.2.20` | `printer.company.example` |

| Setting | Reverse DNS behaviour |
| --- | --- |
| Default | During a typical discovery scan, Nmap looks up names for hosts it considers online. |
| `-n` | Skip reverse DNS lookups. |
| `-R` | Request reverse DNS lookups for all selected addresses. |

Hostnames such as `printer01`, `fileserver01` and `dc01` can suggest what a device does.

A reverse DNS lookup can return a name even when the device does not respond during host discovery. A DNS record alone cannot confirm that a device is currently online or that it performs the role suggested by its name.

## 8. Practical Relevance

| Activity | Example in an organisation |
| --- | --- |
| Asset discovery | Compare responding hosts with the inventory of computers, servers and network equipment. |
| Unauthorised device detection | Investigate devices missing from the inventory to establish who owns them and whether they are authorised. |
| Network troubleshooting | Distinguish a host or network connectivity issue from a problem affecting a single service. |
| Incident investigation | Identify which device was using an IP address when a security alert occurred. |
| Network documentation | Update records of IP addresses, hostnames and network interfaces. |
