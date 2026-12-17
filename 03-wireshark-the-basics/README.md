[← Back to the portfolio](../README.md)

# Wireshark: The Basics

## Objective

Use Wireshark to analyse captured network traffic, locate relevant packets, identify the communicating hosts and examine the data they exchanged.

## 1. Tool Overview

Wireshark is an open-source tool for capturing and analysing network traffic. The lab exercises used two capture files in PCAPNG format.

Capture File Properties provided an overview of the file metadata, the time period covered by the capture, the number of packets and the network interfaces used to capture the traffic.

| Pane | Purpose |
| --- | --- |
| Packet List | Review captured packets and key details of each exchange. |
| Packet Details | Inspect individual protocols and their fields. |
| Packet Bytes | View the data in hexadecimal and ASCII. |

## 2. Packet Dissection

Packet dissection reveals how data travels through the different layers of the TCP/IP model.

The analysis covered source and destination IP addresses, port numbers, timestamps, the amount of data transferred and the contents of HTTP messages.

### Communication between a client and a web server

![The client and web server complete the TCP handshake. The client sends an HTTP GET request and the server responds with 200 OK and the requested data.](./images/http-exchange.svg)

In the captured web traffic, the server's response spanned several TCP segments. Wireshark used TCP reassembly to display the complete HTTP response.

## 3. Packet Navigation

Analysing large captures requires efficient ways to locate individual packets, text strings and transferred files.

| Feature | Practical use |
| --- | --- |
| Go to Packet | Jump directly to a packet by its number in the capture. |
| Find Packet | Search for text or a sequence of bytes in captured traffic. |
| Packet Comment | Review and record findings about individual packets. |
| Time Display Format | Adjust how timestamps appear when analysing the timing of events. |
| Expert Information | Review warnings and potential problems in network communication. |

### Exporting and verifying files

Wireshark's Export Objects - HTTP feature made it possible to extract a text file from the captured traffic and examine its contents.

In a separate exercise, `md5sum` calculated the MD5 hash of an exported file for comparison with a reference hash.

## 4. Packet Filtering

Filters narrow the analysis to traffic relevant to a particular investigation.

| Filter type | Purpose |
| --- | --- |
| Capture Filter | Determines which packets are captured. |
| Display Filter | Determines which captured packets are displayed. |

### Display filter examples

| Filter | What it shows |
| --- | --- |
| `http` | Traffic that Wireshark recognises as HTTP. |
| `ip.src == 192.0.2.10` | Packets sent by the selected host. |
| `ip.dst == 192.0.2.10` | Packets addressed to the selected host. |
| `ip.addr == 192.0.2.10` | Traffic to and from the selected host. |
| `tcp.port == 80` | TCP traffic with source or destination port 80. |
| `tcp.stream eq 0` | Packets belonging to a single TCP connection. |

The TCP Conversation Filter isolated traffic in both directions between two endpoints using their IP addresses and TCP port numbers.

### Follow HTTP Stream

In a capture containing more than 58,000 packets, filtering isolated a specific web exchange. Follow HTTP Stream reconstructed the conversation between the client and the server, making it possible to match the response to its request and inspect the contents of the web page.

With HTTPS, message contents generally remain inaccessible without the appropriate decryption keys. IP addresses, port numbers, timing and traffic volume are still available for analysis.

## 5. Practical Relevance

| Activity | Example in an organisation |
| --- | --- |
| Incident investigation | Identify which servers a device communicated with and what data they exchanged. |
| Suspicious file transfer analysis | Examine file requests, server responses and any content available in the capture. |
| Digital forensics | Reconstruct network communication and export transferred files for further analysis. |
| Timeline analysis | Compare packet timestamps with log entries from other systems. |
| Network troubleshooting | Identify problems during connection setup and data transfer. |

A packet capture can confirm that a file was transferred. Determining whether the file was saved to disk or executed requires additional evidence from the endpoint.
