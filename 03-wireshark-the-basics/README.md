[← Back to the portfolio](../README.md)

# Wireshark: The Basics

## Objective

Use Wireshark to analyse captured network traffic, identify which devices communicated with each other, inspect individual packets, filter traffic and reconstruct the data exchanged.

## 1. Tool Overview

Wireshark is an open-source tool for capturing and analysing network traffic. The lab exercises used two capture files in PCAPNG format.

| Interface pane | Purpose |
| --- | --- |
| Packet List | Review packets, addresses, protocols and a summary of each exchange. |
| Packet Details | Inspect individual protocols and their fields. |
| Packet Bytes | View packet data in hexadecimal and ASCII. |

The room also covered capturing live traffic (Traffic Sniffing), highlighting packets by colour (Colouring Packets) and combining capture files (Merge PCAP Files).

The review of Capture File Properties covered the capture period, network interfaces, file comments, total packet count and SHA-256 hash of the capture file.

## 2. Packet Dissection

Packet dissection reveals the information carried at each layer of network communication.

| Protocol or section | Data examined |
| --- | --- |
| Frame | Arrival time and frame length. |
| Ethernet II | Source and destination MAC addresses. |
| IPv4 | Source and destination IP addresses and the Time to Live (TTL) value. |
| TCP | Source and destination ports and TCP payload size. |
| Reassembled TCP Segments | Data reassembled from multiple TCP segments. |
| HTTP | Web requests, server responses and the entity tag (ETag) identifying a version of the content. |
| Application Data | The markup language used and the contents of the message. |

![The client and web server complete the TCP handshake. The client sends an HTTP GET request and the server responds with 200 OK and the requested data.](./images/http-exchange.svg)

In the captured web traffic, the server's response spanned several TCP segments. Wireshark used TCP reassembly to display the complete HTTP response.

## 3. Packet Navigation

Analysing large captures requires efficient ways to locate individual packets, text strings and transferred files.

| Feature | Practical use |
| --- | --- |
| Go to Packet | Jump directly to a packet by its number in the capture. |
| Find Packet | Search the packet list, packet details or raw packet bytes. |
| Mark Packets | Temporarily mark packets for further analysis. |
| Packet Comments | Review and add comments on individual packets. |
| Export Packets | Save selected packets to a separate capture file. |
| Export Objects | Extract files transferred over the network. |
| Time Display Format | Adjust how timestamps appear when examining the sequence of events. |
| Expert Information | Review warnings, errors and potential anomalies in network communication. |

The exercises included searching for a specific text string in Packet Details and reading the comment attached to a selected packet. The `md5sum` command was used to calculate the MD5 hash of an exported file.

In a separate exercise, Wireshark's Export Objects - HTTP feature was used to extract a text file from the capture and inspect its contents.

The analysis also included checking the number of entries marked as Warning in Expert Information. These warnings warrant further investigation but do not establish that a security incident occurred.

## 4. Packet Filtering

Filters narrow the analysis to traffic relevant to a particular investigation.

| Filter type | Purpose |
| --- | --- |
| Capture Filter | Determines which packets Wireshark captures. |
| Display Filter | Determines which captured packets Wireshark displays. |

The exercises focused on display filters. These can be entered manually or created by selecting fields in a packet.

| Display Filter | What it shows |
| --- | --- |
| `http` | Traffic that Wireshark recognises as HTTP. |
| `arp` | ARP traffic. |
| `ip.src == 192.0.2.10` | Packets with the specified source IP address. |
| `ip.dst == 192.0.2.10` | Packets with the specified destination IP address. |
| `ip.addr == 192.0.2.10` | Traffic to and from the specified IP address. |
| `tcp.port == 80` | TCP traffic with source or destination port 80. |
| `udp.port == 53` | UDP traffic with source or destination port 53. |
| `tcp.stream eq 0` | Packets belonging to a single TCP connection in the capture. |

| Feature | Practical use |
| --- | --- |
| Apply as Filter | Immediately apply a filter based on the selected field. |
| Conversation Filter | Display related packets exchanged between two endpoints. |
| Colourise Conversation | Highlight a conversation while keeping other packets visible. |
| Prepare as Filter | Build a filter expression and add conditions before applying it. |
| Apply as Column | Add the selected field as a column to compare its values across packets. |
| Follow Stream | Reconstruct a TCP, UDP or HTTP stream. |

In a capture containing more than 58,000 packets, Apply as Filter created a display filter for the selected protocol. The exercise included checking both the generated filter expression and the number of packets displayed.

Follow HTTP Stream reconstructed the conversation between a client and a web server. Examining the server's responses made it possible to identify and count individual entries on the web page.

## 5. Practical Relevance

| Activity | Example in an organisation |
| --- | --- |
| Incident investigation | Identify which servers a device communicated with and what data they exchanged. |
| Suspicious traffic detection | Identify unusual connections, port usage and communication patterns. |
| Suspicious file transfer analysis | Examine web requests, server responses and transferred files. |
| Digital forensics | Reconstruct network communication, extract files and verify their integrity. |
| Timeline analysis | Compare packet timestamps with log entries from other systems. |
| Network troubleshooting | Identify problems during connection setup and data transfer. |

A packet capture can confirm that a file was transferred. Determining whether the file was saved to disk or executed requires additional evidence from the endpoint.
