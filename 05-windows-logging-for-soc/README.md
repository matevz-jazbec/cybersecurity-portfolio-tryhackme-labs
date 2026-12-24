[← Back to the portfolio](../README.md)

# Windows Logging for SOC

## Objective

Did anyone gain remote access after a series of failed logons? Which program opened an outbound connection?

Analysts in a security operations centre (SOC) use Windows event logs and PowerShell history to link actions to specific logon sessions and processes.

## 1. What Is Logged

Windows records events such as logons, account changes and application errors. Event Viewer displays local logs and opens exported `.evtx` files under `Saved Logs`.

| Field or control | Practical use |
| --- | --- |
| Source and Event ID | Identify the application or system component and the type of event. |
| Date and Time | Establish the order of events. |
| Keywords | Check for `Audit Success` or `Audit Failure` in security records. |
| Filter Current Log | Narrow the list by time, source or event type. |
| Find | Locate a specific account, filename or address. |

Windows normally stores event logs in `C:\Windows\System32\winevt\Logs\`.

## 2. Security Log: Authentication

Repeated failed logons from one address in a short period can indicate a brute-force attack. A subsequent successful logon from that address warrants closer attention, especially if it involves one of the targeted accounts.

| Event ID | Windows Logs > Security |
| --- | --- |
| 4625 | Failed logon |
| 4624 | Successful logon |

| Field | What it tells the analyst |
| --- | --- |
| Account Name and Account Domain | Which account is involved and which computer or domain manages it. |
| Logon ID | Which session a successful logon created. |
| Logon Type | How the account accessed the computer. |
| Source Network Address and Workstation Name | The source Internet Protocol (IP) address and reported computer name, when available. The name alone cannot reliably identify the device. |

A Remote Desktop Protocol (RDP) connection can generate both network and remote interactive logon events.

| Logon type | What a successful logon establishes |
| --- | --- |
| 3 - Network | Network access. This can occur during initial RDP authentication and does not establish desktop access on its own. |
| 10&nbsp;&#8209;&nbsp;RemoteInteractive | An interactive remote logon, such as a Remote Desktop session. |

One account can have several sessions. In event 4624, `New Logon` identifies the account that signed in and the `Logon ID` assigned to that session.

## 3. Security Log: User Management

A new account may be part of routine administration. Its group memberships reveal whether it gains additional rights, such as remote access or permission to back up sensitive files.

| Event ID | Account or group activity |
| --- | --- |
| 4720 | Account created |
| 4722 | Account enabled |
| 4723 | Password change attempted |
| 4724 | Password reset attempted |
| 4725 | Account disabled |
| 4726 | Account deleted |
| 4732 | Member added to a security-enabled local group |
| 4733 | Member removed from a security-enabled local group |
| 4738 | Account modified |

Who granted access, and who received it? The member's security identifier (SID) identifies the account gaining access even when its name is missing.

On the same computer, the `Logon ID` links account creation and group changes to a specific sign-in, even when the administrator has several sessions.

## 4. Sysmon: Process Monitoring

System Monitor (Sysmon) event 1, Process Create, shows which program started, what launched it and which arguments it received.

`Applications and Services Logs > Microsoft > Windows > Sysmon > Operational`

| Field | Meaning |
| --- | --- |
| `Image` | Full path to the executable. |
| `ProcessId` | Process identifier (PID) for this instance of the program. |
| `ProcessGuid` | Unique identifier that distinguishes processes even when Windows reuses a PID. |
| `CommandLine` | Command and arguments at launch. |
| `CurrentDirectory` | Working directory, which can differ from the executable's location. |
| `User` | Account running the process. |
| `LogonId` | Logon session, which can include many processes. |
| `ParentImage` and `ParentProcessId` | Executable path and PID of the parent process. |
| `OriginalFileName`, `Product` and `Company` | File metadata that can help identify a renamed program. |
| `Hashes` | File fingerprints for comparing files across records. |

When an unfamiliar program launches a system utility, the utility's command line can reveal its purpose, such as checking which domain the computer belongs to.

The Downloads folder alone tells little about a file's origin. Sysmon event 15 (FileCreateStreamHash) can identify the browser that wrote the file's `Zone.Identifier` stream. When present, `HostUrl` in the stream's `Contents` gives the download address (Uniform Resource Locator, or URL).

## 5. Sysmon: Files and Network

| Event ID | Activity | What the event can reveal |
| --- | --- | --- |
| 11 | File Create | Which process created or overwrote a file. |
| 13 | Registry Value Set | Which registry value a process changed. |
| 3 | Network Connection | Which endpoints communicated and over which ports. |
| 22 | DNS Query | Which name a process queried through the Domain Name System (DNS). |

In event 11, `Image` identifies the program writing the file and `TargetFilename` identifies the file itself. A shortcut in the Startup folder or a change to a registry Run key can allow a program to start again at logon.

In this example, the same process identifier (PID) links three activities to one program. The child process has its own PID.

![Example showing process 2500 creating a file, making a DNS query and opening a connection. Its child has PID 3700 and records 2500 as its parent.](./images/process-tree.svg)

| Field | Meaning |
| --- | --- |
| `QueryName` | Domain name queried. |
| `QueryStatus` | Success or error code. |
| `QueryResults` | Returned data, such as an IP address. |
| `Initiated` | Whether the local process initiated the connection. |
| `SourceIp` and `SourcePort` | Source address and port. |
| `DestinationIp` and `DestinationPort` | Destination address and port. |

A successful DNS lookup alone cannot confirm a connection. A match between `QueryResults` and `DestinationIp` helps link the lookup to a subsequent connection by the same process. The prefix `::ffff:` denotes an IP version 4 (IPv4) address in IP version 6 (IPv6) notation.

## 6. PowerShell: Logging Commands

PowerShell is a command shell and scripting language. It can run many commands in one process. The process creation event captures the launch command. Commands entered later may appear in the user's PSReadLine history.

By default, the Windows PowerShell console stores a separate history file in each user profile.

```text
C:\Users\<username>\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt
```

| Command | Purpose |
| --- | --- |
| `cd` | Change the working directory. |
| `Get-Content` | Display a file's contents. |
| `Get-LocalUser` | List local user accounts. |

File Explorer shows profile folders under `C:\Users`. A local account can exist without a corresponding folder.

The history file opens in Notepad. Its `Created` date in File Explorer can help estimate when recording began. Individual entries contain no timestamps, output or confirmation of success.

## 7. Practical Investigations

### Investigating unauthorised remote access

- Filtered security events in Windows Event Viewer.
- Analysed failed and successful logons using events 4625 and 4624.
- Identified the account used to gain access.
- Distinguished network logons from remote interactive logons.
- Identified the relevant session using the `Logon ID` field.

### Investigating account changes

- Identified a newly created user account.
- Established which account created it.
- Checked which privileged groups the new account joined.
- Linked the account changes to the previously identified logon session.

### Investigating malware activity

- Identified a downloaded file and its source URL.
- Examined how the process started and which child processes it launched.
- Correlated Sysmon events using process identifiers.
- Identified a file created in the Windows Startup folder.
- Traced an outbound connection to a command and control server.
- Matched DNS query results to network connections.

### Reviewing PowerShell command history

- Listed the available user accounts and inspected user profiles.
- Compared the account list with the profile folders on disk.
- Located and reviewed PowerShell history files.
- Analysed the commands recorded in each available history file.
