[← Back to the portfolio](../README.md)

# Log Analysis with SIEM

## Objective

Use Splunk to investigate suspicious activity on Windows and Linux systems and in web applications, correlate events across logs and reconstruct the sequence of events.

## 1. Benefits of SIEM for Analysts

A security information and event management (SIEM) system lets analysts collect, search and correlate security events from multiple sources in one place.

## 2. Log Sources Overview

Network logs show which devices communicated. System logs record process and user account activity, while web server logs capture client requests and server responses.

## 3. Windows Logs

The investigation used Splunk's Search Processing Language (SPL) to search and analyse events.

| Query element | Purpose |
| --- | --- |
| `index` | Select the dataset to search. |
| `ComputerName` | Filter events by computer. |
| `EventCode=1` | Find process creation events in Sysmon logs. |
| `EventCode=3` | Find network connection events in Sysmon logs. |
| `SourceIp`, `DestinationIp` | Identify the source and destination IP addresses. |
| `SourcePort`, `DestinationPort` | Identify the source and destination ports. |
| `Image`, `ParentImage` | Identify the executable files for a process and its parent. |
| `ProcessGuid`, `ParentProcessGuid` | Distinguish individual process instances and link them to their parents. |
| `CommandLine`, `ParentCommandLine` | Examine the command lines used to launch a process and its parent. |
| `Hashes` | Retrieve the executable file's hash values. |
| `OR` | Match at least one of the conditions. |
| `*` | Match part of a value using a wildcard. |
| `\| table` | Display selected fields in a table. |

The investigation identified the process responsible for a suspicious network connection and retrieved the MD5 hash of its executable. Reconstructing the process chain revealed commands to create a scheduled task.

## 4. Linux Logs

| Log entry or query element | Purpose |
| --- | --- |
| `auth.log` | Review authentication events and the use of elevated privileges. |
| `Failed password` | Identify failed password-based login attempts. |
| `Accepted password` | Identify successful password authentication. |
| `sudo`, `su` | Investigate the use of privileged accounts. |
| `useradd` | Identify account creation events. |
| `cron` | Review scheduled jobs. |
| `\| sort + _time` | Sort events in chronological order. |

A timeline of events linked remote logins over Secure Shell (SSH) to the acquisition of administrative privileges and the creation of a new user account.

A review of scheduled jobs revealed a suspicious command to connect to an external system.

## 5. Web Application Logs

| Query element | Purpose |
| --- | --- |
| `clientip` | Identify the client's source IP address. |
| `uri_path` | Identify the requested path on the web server. |
| `method` | Check the request method (`GET`, `POST`). |
| `status` | Check the web server's response code. |
| `useragent` | Identify the software the client reported using. |
| `\|` | Pass the results to the next command. |
| `bin _time span=5m` | Group events into five-minute intervals. |
| `stats count by` | Count events grouped by selected fields. |

Analysis of request frequency revealed a pattern consistent with automated password guessing (a brute-force attack). The logs identified the source of the requests and suggested which tool was used.

Confirming whether the attack succeeded would require checking the application's login records.
