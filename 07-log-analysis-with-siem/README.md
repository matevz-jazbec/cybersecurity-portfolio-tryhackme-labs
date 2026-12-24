[← Back to the portfolio](../README.md)

# Log Analysis with SIEM

## Objective

Use Splunk to investigate suspicious activity on Windows and Linux systems and in web applications, correlate events across logs and reconstruct the sequence of events.

## 1. Benefits of SIEM for Analysts

A security information and event management (SIEM) system collects, stores and analyses security events from multiple systems.

Three capabilities are particularly useful in incident investigations.

- Centralisation - Access logs from different devices, systems and applications in one place.
- Correlation - Link events from multiple sources to reconstruct activity.
- Historical analysis - Compare current activity with past events to identify departures from normal behaviour.

For example, a network alert may provide only a source IP address. Correlating that address with system logs from the same period can help identify the device, user account and process involved.

## 2. Log Sources Overview

Different log sources can reveal different aspects of the same security event.

| Log type | Sources | Information recorded |
| --- | --- | --- |
| Host-based logs | Workstations and servers | Logins, processes, user accounts and changes to files and system settings. |
| Network-based logs | Firewalls, routers and intrusion detection systems | Network connections, IP addresses, ports and detected threats. |
| Web-based logs | Web servers and applications | Web requests, requested paths and server responses. |

Systems can record the same information in different formats. Normalisation converts the data into a consistent format, making it easier to search, compare and correlate events.

Reconstructing a timeline also requires accounting for time zones and differences between timestamps from different sources.

## 3. Windows Logs

Two sources are particularly useful for analysing activity on Windows systems.

- Windows Event Logs - The built-in Security log records events such as logons and changes to user accounts. The System log records events involving system services, among other activity.
- Sysmon (System Monitor) - An additional tool that records detailed information about process activity, network connections, registry changes and file creation.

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

A single event often provides only part of the information needed for an investigation. Linking network connections to process creation events helps reconstruct what happened on the system.

Unique process identifiers allow analysts to distinguish between processes with the same name and trace their relationships.

## 4. Linux Logs

The analysis covered two key Linux log sources.

- `auth.log` - Login attempts, authentication events and the use of elevated privileges.
- `syslog` - General system events, service activity, background processes and the execution of scheduled jobs.

| Log entry or query element | Purpose |
| --- | --- |
| `Failed password` | Identify failed password-based login attempts. |
| `Accepted password` | Identify successful password authentication. |
| `sudo` | Run an authorised command with another user's privileges. |
| `su` | Switch to another user account. |
| `root` | The administrative account with the highest level of system privileges. |
| `useradd` | Create user accounts. |
| `cron` | Run jobs on a schedule. |
| `\| sort + _time` | Sort events in chronological order. |

Repeated failed login attempts over Secure Shell (SSH) followed by a successful login can indicate a successful brute-force attack.

Subsequent privilege escalation, the creation of new user accounts and the execution of suspicious scheduled jobs can reveal attempts to maintain unauthorised access.

## 5. Web Application Logs

Access logs from web servers such as Apache and Nginx record client requests and server responses. Analysing these logs can reveal several types of suspicious activity.

| Type of activity | Common indicators |
| --- | --- |
| Brute-force attack | Many repeated login requests in a short period. |
| Web shell | Unusual requests to web scripts that may allow remote command execution. |
| Distributed denial-of-service (DDoS) attack | A sudden increase in traffic from multiple sources, potentially accompanied by service disruption. |

The web traffic analysis used the following SPL query elements.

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

Assessing suspicious activity involves considering the frequency, source, target path and method of the requests together.

A high volume of login requests may indicate an automated attack. Confirming whether it succeeded requires additional evidence, such as the application's login records.

## 6. Practical Investigations

The lab included three investigations of suspicious activity in Splunk.

### Windows - Investigating a suspicious network connection

- Identified the destination IP address of the suspicious connection.
- Identified the process that initiated the connection.
- Retrieved the MD5 hash of the executable file.
- Correlated network connection events with process creation events.
- Reconstructed the chain of parent and child processes.
- Examined the commands that ran and identified a scheduled task used to maintain access.

### Linux - Investigating unauthorised access

- Established when a new user account was created.
- Identified the user who gained administrative privileges.
- Determined the source IP address of the successful remote login.
- Counted the failed login attempts that preceded the successful login.
- Reconstructed the timeline of suspicious activity.
- Examined scheduled jobs and identified the destination port configured for a suspicious connection.

### Web server - Investigating a sudden increase in traffic

- Identified the path that received the most requests.
- Determined the source IP address of the suspicious activity.
- Compared the frequency of GET and POST requests.
- Counted and compared requests across time intervals.
- Identified a pattern of automated password guessing consistent with a brute-force attack.
- Used the User-Agent field to identify the tool likely used in the attack.
