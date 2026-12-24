[← Back to the portfolio](../README.md)

# Nmap: The Basics

## Objective

Use Nmap (Network Mapper) to find reachable hosts, check which ports are open and identify the services listening on them. A key part of the exercise was learning what the results can tell us and where the evidence is inconclusive.

## 1. Host Discovery - Who Is Online?

Nmap accepts a single IP address, a range of addresses, a subnet in CIDR notation or a hostname. Checking the scope of a scan and checking which hosts respond are two separate tasks.

| Option | Scan type | What it tells us |
| --- | --- | --- |
| `-sL` | List Scan | Which addresses are in scope, without testing whether the hosts respond. |
| `-sn` | Ping Scan | Which hosts appear to be online, without scanning their ports. |

On a local IPv4 network, ARP can identify the MAC address associated with an IP address. ARP requests stay on the local link. For hosts beyond a router, Nmap can use other evidence of reachability, such as ICMP or TCP replies.

## 2. Port Scanning - Who Is Listening?

A single host can run several network services. TCP and UDP use port numbers to direct traffic to the appropriate service.

| Feature | TCP | UDP | ICMP |
| --- | --- | --- | --- |
| Main role | Reliable, ordered delivery | Datagram delivery with low overhead | Diagnostics and error reporting |
| Connection setup | Yes | No | No |
| Port numbers | Yes | Yes | No |
| Examples | HTTPS, SSH | DNS, DHCP | Ping |

| Option | Scan type | How it works |
| --- | --- | --- |
| `-sT` | TCP Connect Scan | The operating system completes the TCP handshake if the port is open. |
| `-sS` | TCP SYN Scan | Nmap interprets the response to a SYN without completing the handshake. |
| `-sU` | UDP Scan | Nmap looks for UDP replies or ICMP errors. A service may also remain silent. |

![On an open TCP port, both scans receive SYN/ACK. The Connect Scan completes the handshake with ACK. The SYN Scan ends the attempt with RST.](./images/tcp-scan-comparison.svg)

| State | What the result means |
| --- | --- |
| `open` | A service is accepting connections or datagrams on this port. |
| `closed` | The port is reachable, but no service is listening on it. |
| `filtered` | Filtering prevents Nmap from determining whether the port is open or closed. |
| `open\|filtered` | Nmap cannot distinguish an open port from a filtered one. |

A response from a closed port can still provide evidence that the host is online. Silence alone does not establish that the host is offline.

An open port alone does not establish a vulnerability.

## 3. Version Detection - Extract More Information

A port number suggests which service might be running. Identifying the software requires additional evidence from the service itself.

| Option | Feature | What it identifies |
| --- | --- | --- |
| `-sV` | Service Version Detection | The service, software product and version, when the response provides enough detail. |
| `-O` | OS Detection | The likely operating system, based on patterns in network responses. |

An operating system estimate can be less precise, sometimes covering several versions.

## 4. Timing - How Fast Is Fast?

Scan duration depends on the number of hosts and ports, how quickly devices respond and whether packets are lost.

| Option | What it controls |
| --- | --- |
| `-T` | The timing profile for the scan. |
| `--max-rate` | The upper limit on packets sent per second. |
| `--host-timeout` | How long Nmap spends on an individual host before giving up. |

The timing examples showed why speed alone is a poor measure of scan quality. A short time limit can leave gaps in the results for slower hosts.

## 5. Output - Controlling What You See

Progress messages help distinguish time spent on host discovery, DNS lookups and port scanning. Saved reports make it possible to compare findings across scans.

| Option | Output | Practical use |
| --- | --- | --- |
| `-v` | Verbose Output | Follow scan stages and see open ports as Nmap discovers them. |
| `-oN` | Normal Output | Save a text report for manual review. |
| `-oX` | XML Output | Save structured results for other tools to process. |
| `-oA` | All Formats | Save normal, XML and grepable reports together. |

## 6. Practical Exercises

### Host discovery and port scanning

- Identified active hosts on the lab network.
- Determined which ports were open on the target computer.
- Ran a TCP Connect scan and a TCP SYN scan.
- Compared the results and confirmed that both scans identified the same open ports.
- Stopped the slower UDP scan before it finished, leaving the UDP results incomplete.

### Service identification and verification

- Identified the services listening on open ports.
- Used version detection to identify the web server software and its version.
- Opened the lab website in Firefox to verify that the service was accessible on the TCP port reported by Nmap.
