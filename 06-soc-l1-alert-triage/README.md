[← Back to the portfolio](../README.md)

# SOC L1 Alert Triage

## Objective

Analyse security alerts in a simulated environment, prioritise them for review and assess whether the detected activity poses a genuine security threat.

## 1. Events and Alerts

A user logon, a program launch or a file download is an event that a system can record in a log.

A security information and event management (SIEM) system collects logs from multiple sources. When an event or a combination of events meets the conditions of a detection rule, the system generates an alert.

An alert alone does not establish that a security incident has occurred.

## 2. Alert Properties

| Field | What it tells the analyst |
| --- | --- |
| `Time` | When the system generated the alert, which may differ from when the event occurred. |
| `Name` | What type of activity the system detected. |
| `Severity` | How serious the detected activity may be. |
| `Status` | What stage the review has reached. |
| `Verdict` | Whether the analyst considers the activity a security threat. |
| `Assignee` | Which analyst is responsible for the review. |
| `Description` | What conditions triggered the detection rule. |
| `Analyst Comment` | What the analyst found and why they reached their decision. |

Alert details may also include the user account, hostname, source network, destination domain, process and file path.

## 3. Alert Prioritisation

Three factors help determine which alerts to review first.

- Status - Avoid duplicating work already underway or completed by another analyst.
- Severity - Assess the urgency of the review and the potential impact of the activity.
- Time - Consider how long the organisation may have been exposed to a threat.

A high severity rating alone does not confirm an attack.

## 4. Alert Triage

Analysts assess the detected activity in the context of the user, the device and the organisation's operations.

| Alert type | Relevant information |
| --- | --- |
| Potential data exfiltration | Volume of data sent and received, destination domain and purpose of the source device. |
| Creation of a file with a double extension | Actual file extension, download source, process that created the file and where it was saved. |
| Download from a GitHub repository | Source of the software, user account, source computer and the user's network. |

| Classification | Meaning |
| --- | --- |
| `True Positive` | The detected activity poses a genuine security threat. |
| `False Positive` | The detected activity does not pose a security threat. |

The analyst's comment should record the key findings and explain the classification.

Marking an alert as `Closed` does not mean the threat has been resolved. A confirmed threat may require further investigation and action by a Level 2 (L2) analyst.

## 5. Practical Investigations

The exercise covered three security alerts on a simulated security operations centre dashboard.

### Prioritising alerts

- Reviewed the available security alerts.
- Checked each alert's severity, status and timestamp.
- Determined which alerts to investigate first.
- Took ownership of the selected alerts.

### Analysing alerts

- Assessed a possible case of data exfiltration.
- Examined a suspicious filename with a double extension.
- Evaluated whether a software download from GitHub was legitimate.
- Considered the user account, network environment and file source when assessing the activity.

### Classifying alerts and documenting findings

- Classified alerts as true positives or false positives.
- Assessed whether each case required escalation to a Level 2 analyst.
- Documented the findings and the reasons for each decision.
