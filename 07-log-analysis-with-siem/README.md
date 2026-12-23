[← Back to the portfolio](../README.md)

# Log Analysis with SIEM

*Partially completed room - Tasks 1-4 and the first question of Task 5.*

## Objective

Use Splunk to investigate suspicious activity, correlate events across logs and reconstruct what happened on a computer.

## 1. Benefits of SIEM for Analysts

A security information and event management (SIEM) system brings logs together in one place so analysts can link related events and review past activity.

## 2. Log Sources Overview

Different log sources provide complementary information about a security event. Network logs show which devices communicated, while system logs can help identify the processes and user accounts involved.

## 3. Windows Logs

Splunk uses Search Processing Language (SPL) to search and analyse events.

| Query element | Practical use |
| --- | --- |
| `index` | Select the dataset to search. |
| `ComputerName` | Limit the search to a specific computer. |
| `EventCode=1` | Find process creation events in Sysmon logs. |
| `EventCode=3` | Find network connection events in Sysmon logs. |
| `SourcePort`, `DestinationPort` | Filter by source and destination ports. |
| `OR` | Match either of two conditions. |
| `*` | Use a wildcard to match part of a value. |
| `\| table` | Display selected fields in a table. |

Network connection events can reveal the destination address and the process that initiated the connection.

Matching a process's `ProcessGuid` with its child's `ParentProcessGuid` makes it possible to trace a specific process chain even when several processes share the same name. The `Hashes` and `CommandLine` fields help analysts verify executable files and examine the commands used, including those that create scheduled tasks.

## 4. Linux Logs

Reviewing `auth.log` and sorting events chronologically with `| sort + _time` can reveal when a user account was created.

## 5. Practical Relevance

| Area | Practical use |
| --- | --- |
| Network investigation | Identify the process responsible for suspicious network traffic. |
| Process analysis | Reconstruct the sequence in which programs and commands ran. |
| Persistence detection | Investigate suspicious scheduled tasks and newly created user accounts. |
