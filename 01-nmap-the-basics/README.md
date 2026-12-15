[← Back to the journal](../README.md)

# Nmap: The Basics

## Objective

Use Nmap (Network Mapper) to find reachable hosts, check which ports are open and identify the services listening on them. A key part of the exercise was learning what the results can tell us and where the evidence is inconclusive.

**Tools** · Nmap and the Linux terminal

## 1. Host Discovery - Who Is Online?

Nmap accepts a single IP address, a range of addresses, a subnet in CIDR notation or a hostname. Checking the scope of a scan and checking which hosts respond are two separate tasks.

| Option | Scan type | What it tells us |
| --- | --- | --- |
| `-sL` | List Scan | Which addresses are in scope, without testing whether the hosts respond. |
| `-sn` | Ping Scan | Which hosts appear to be online, without scanning their ports. |

On a local IPv4 network, ARP can identify the MAC address associated with an IP address. ARP requests stay on the local link. For hosts beyond a router, Nmap can use other evidence of reachability, such as ICMP or TCP replies.

## 2. Port Scanning - Who Is Listening?

A single host can run several network services. TCP and UDP use port numbers to direct traffic to the appropriate service.

### Comparing TCP, UDP and ICMP

| Feature | TCP | UDP | ICMP |
| --- | --- | --- | --- |
| Main role | Reliable, ordered delivery | Datagram delivery with low overhead | Diagnostics and error reporting |
| Connection setup | Yes | No | No |
| Port numbers | Yes | Yes | No |
| Examples | HTTPS, SSH | DNS, DHCP | Ping |

### Comparing scan types

| Option | Scan type | How it works |
| --- | --- | --- |
| `-sT` | TCP Connect Scan | The operating system completes the TCP handshake if the port is open. |
| `-sS` | TCP SYN Scan | Nmap interprets the response to a SYN without completing the handshake. |
| `-sU` | UDP Scan | Nmap looks for UDP replies or ICMP errors. A service may also remain silent. |

![On an open TCP port, both scans receive SYN/ACK. The Connect Scan completes the handshake with ACK. The SYN Scan ends the attempt with RST.](./images/tcp-scan-comparison.svg)

**Lab observation.** Both TCP scans identified the same open ports. The UDP scan took considerably longer and was stopped before it finished, so its results were incomplete.

### Interpreting port states

| State | What the result means |
| --- | --- |
| `open` | A service is accepting connections or datagrams on this port. |
| `closed` | The port is reachable, but no service is listening on it. |
| `filtered` | Filtering prevents Nmap from determining whether the port is open or closed. |
| `open\|filtered` | Nmap cannot distinguish an open port from a filtered one. |

A response from a closed port can still provide evidence that the host is online. Silence alone does not establish that the host is offline.

## 3. Version Detection - Extract More Information

A port number suggests which service might be running. Identifying the software requires additional evidence from the service itself.

![Illustrative example. On the host web-demo, port 443 TCP serves HTTPS. The service response identifies the software as nginx version 1.26.3.](./images/service-identification.svg)

| Option | Feature | What it identifies |
| --- | --- | --- |
| `-sV` | Service Version Detection | The service, software product and version, when the response provides enough detail. |
| `-O` | OS Detection | The likely operating system, based on patterns in network responses. |

In the lab, service detection identified the web server software and its version. An operating system estimate can be less precise, sometimes covering several versions.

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

## 6. Practical Relevance

| Activity | Example in an organisation |
| --- | --- |
| Asset discovery | Compare responding hosts with the asset inventory and investigate discrepancies. |
| Network security | Check whether a service intended for internal use is reachable from a network where access should be restricted. |
| Vulnerability management | Use detected versions to identify software that needs a closer review of its patch status. |
| Change monitoring | Compare reports from the same network location before and after a firewall change. |
| Security reporting | Record the scope, findings and any checks that were left incomplete. |

An open port alone does not establish a vulnerability. Which service is listening? Is it needed? Who should be able to reach it?
