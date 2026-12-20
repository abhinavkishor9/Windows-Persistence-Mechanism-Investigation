# Windows-Persistence-Mechanism-Investigation
## Overview
### What Is Persistence?

Persistence is a technique that allows an application, script, or other component to execute automatically or remain available after a user logs out, logs back in, or restarts a computer.

Attackers may use persistence to maintain access to a compromised endpoint. However, persistence mechanisms are also legitimate parts of Windows and are commonly used by installed applications and system services.

For a SOC analyst, the important task is to identify unexpected configurations and determine whether they are authorized.

### Common Windows Persistence Mechanisms

#### 1. Registry Run Keys

Windows Registry Run keys allow applications to launch when a user logs in.

Common locations include:

- HKCU\Software\Microsoft\Windows\CurrentVersion\Run
- HKCU\Software\Microsoft\Windows\CurrentVersion\RunOnce
- HKLM\Software\Microsoft\Windows\CurrentVersion\Run
- HKLM\Software\Microsoft\Windows\CurrentVersion\RunOnce

HKCU applies to the current user, while HKLM provides a system-level configuration.

RunOnce entries are intended for one-time execution.

#### 2. Startup Folders

Windows Startup folders contain programs or shortcuts that are launched when a user signs in.

There are two commonly examined locations:

- User Startup folder.
- Common Startup folder.

An investigator should inspect the files and determine what applications or scripts their shortcuts reference.

#### 3. Scheduled Tasks

Windows Task Scheduler can execute applications or scripts based on defined triggers.

Common triggers include:

- User logon.
- System startup.
- Scheduled time.
- Specific system events.

A scheduled task should be examined by reviewing its action, trigger, execution account, and associated executable.

### Sysmon Telemetry

Sysmon can provide useful registry activity records.

| Event ID | Description |
|---|---|
| 12 | Registry object creation or deletion |
| 13 | Registry value modification |
| 14 | Registry key/value rename |

The presence of a Sysmon service does not guarantee that every registry operation is being recorded. The installed configuration determines which events are collected.

### Windows Security Auditing

Windows Security events can also provide information about scheduled task changes.

| Event ID | Description |
|---|---|
| 4698 | Scheduled task created |
| 4702 | Scheduled task updated |

These events depend on the relevant audit policy and event availability.

### How an Analyst Investigates Persistence

A persistence investigation should examine:

1. Registry values and their executable paths.
2. Startup folder files and shortcut targets.
3. Scheduled task actions and triggers.
4. Associated users and execution privileges.
5. File properties and timestamps.
6. Supporting Sysmon or Windows Security events.

No single artifact should automatically be treated as malicious.

### Controlled Lab Demonstration

In this lab, a harmless Registry Run value named `LAB01_Persistence_Test` is created and configured to point to Notepad.

The entry demonstrates how Windows can launch an application during a subsequent user logon.

The corresponding Sysmon registry events are then searched, and the test value is removed.

### Key Takeaway

Windows persistence mechanisms are legitimate operating system features that can also be abused by attackers.

Effective investigation requires examining the configuration, execution path, context, and supporting telemetry before deciding whether an entry is suspicious.


This lab focuses on investigating common Windows persistence mechanisms that can allow applications, scripts, or other components to execute automatically when a user logs in or the system starts.

Attackers may abuse legitimate Windows functionality to maintain access to a compromised endpoint. These same mechanisms are also commonly used by legitimate applications and system components.

The objective of this investigation is to understand where persistence configurations are stored, examine their associated execution paths, and determine how endpoint telemetry can help identify changes.

## Investigation Scope

The investigation covers three common Windows persistence locations:

- **Registry Run Keys:** Examine user-level and system-level Run and RunOnce registry locations.
- **Startup Folders:** Identify shortcuts and executable files configured to launch at user logon.
- **Scheduled Tasks:** Review registered tasks, execution actions, triggers, and security principals.

A controlled Registry Run test is also performed using Notepad as a harmless test application.

## Lab Environment

| Component | Details |
|---|---|
| Endpoint | DESKTOP-9MMM37V |
| Operating System | Windows 11 |
| Shell | PowerShell 7.7.x |
| Sysmon | Version 15.21 |
| Sysmon Log | Microsoft-Windows-Sysmon/Operational |
| Endpoint Security | Microsoft Defender |
| Additional Agent | Wazuh agent |
| Lab Directory | C:\EPP-EDR-Labs\Step03-Lab01 |

## Lab Objectives

### Primary Objectives

- Understand how Windows persistence allows applications and scripts to execute automatically.
- Identify common Registry Run and RunOnce locations.
- Examine user-level and system-wide Startup folders.
- Investigate scheduled task configurations and their execution triggers.
- Understand how legitimate Windows functionality can be abused for persistence.

### Technical Objectives

- Use PowerShell to enumerate registry persistence locations.
- Collect Startup folder contents and file metadata.
- Retrieve scheduled task details, including actions, triggers, and execution principals.
- Create a controlled Registry Run entry using a harmless application.
- Search Sysmon telemetry for the associated registry activity.
- Understand the relevance of Sysmon Event IDs 12, 13, and 14.
- Remove the controlled test value and verify its removal.
- Generate an evidence inventory and SHA256 hash records.

### Investigation Objectives

- Distinguish normal system configuration from entries requiring further investigation.
- Examine executable paths and associated file metadata.
- Recognize the limitations of incomplete telemetry.
- Avoid treating unfamiliar registry entries or scheduled tasks as confirmed malicious activity.
- Document confirmed findings, plausible leads, unknowns, and limitations separately.

### Expected Learning Outcomes

By completing this lab, the analyst should be able to explain how common Windows persistence mechanisms operate, identify their associated artifacts, and use endpoint telemetry to investigate controlled changes.

The analyst should also understand that the presence of a persistence configuration does not independently prove malicious activity or successful execution.

## Lab Scenario

### Scenario

You are working as a SOC analyst investigating a Windows endpoint as part of a routine endpoint security review.

The objective is to identify common locations where applications can be configured to execute automatically. These locations are important because attackers may abuse legitimate Windows functionality to maintain access after an initial compromise.

The endpoint contains normal Windows components, installed applications, and scheduled tasks. Some entries may be unfamiliar, but their presence alone does not establish malicious activity.

### Investigation Assignment

You have been asked to examine three common persistence areas:

- Registry Run and RunOnce keys.
- User-level and system-wide Startup folders.
- Windows Scheduled Tasks.

The investigation must identify the available entries, inspect their execution paths and configuration, and preserve the collected information for further analysis.

### Controlled Test

To understand how Registry Run persistence works, you will create a harmless test entry named `LAB01_Persistence_Test`.

The entry will point to the legitimate Windows Notepad application.

You will then examine the Sysmon Operational log to determine whether the registry modification was recorded.

The test entry will be removed after validation. Existing endpoint configuration will remain unchanged.

### Investigation Requirements

During the investigation:

1. Collect basic endpoint information.
2. Examine the selected registry locations.
3. Review Startup folder contents.
4. Inventory scheduled tasks and their configurations.
5. Create and verify the controlled Registry Run entry.
6. Search for corresponding Sysmon registry events.
7. Remove the controlled test value.
8. Preserve the evidence and document any telemetry limitations.

### Expected Deliverable

Produce an investigation record that explains the persistence mechanisms examined, the artifacts collected, the controlled test performed, and the telemetry available to support the analysis.

The final assessment must distinguish between normal endpoint configuration, entries requiring additional review, and confirmed suspicious activity.

No malware execution or real endpoint compromise is part of this scenario.

## Investigation Workflow

1. Create the investigation workspace.
2. Collect endpoint information and record the investigation start time.
3. Examine common Registry Run and RunOnce locations.
4. Inspect user-level and system-wide Startup folders.
5. Inventory scheduled tasks and review their configuration.
6. Create a controlled Registry Run entry pointing to Notepad.
7. Search Sysmon events for the controlled registry modification.
8. Remove the test entry and preserve the collected evidence.

## Telemetry and Event IDs

| Event ID | Source | Description |
|---|---|---|
| 12 | Sysmon | Registry object creation or deletion |
| 13 | Sysmon | Registry value modification |
| 14 | Sysmon | Registry key/value rename |
| 4698 | Windows Security | Scheduled task created |
| 4702 | Windows Security | Scheduled task updated |

Event availability depends on the relevant Sysmon configuration and Windows auditing settings.

The absence of an event does not establish that an action did not occur.

## Controlled Persistence Test

A test value named `LAB01_Persistence_Test` is created under:

`HKCU\Software\Microsoft\Windows\CurrentVersion\Run`

The value points to:

`C:\Windows\System32\notepad.exe`

This demonstrates how a Registry Run entry can configure an application to launch at a subsequent user logon.

The test entry is removed after telemetry validation. No malware is executed, and no existing persistence entries are modified.

## Evidence Structure

```text
Step03-Lab01/
│
├── evidence/
│   ├── baseline/
│   ├── registry/
│   ├── startup/
│   ├── scheduled-tasks/
│   ├── sysmon/
│   └── controlled-test/
│
├── analysis/
│   ├── start-time.txt
│   ├── end-time.txt
│   └── investigation-duration.txt
│
├── logs/
│
└── reports/
    ├── evidence-inventory.csv
    └── evidence-hashes.csv
```

## Key Investigation Principles

- An unfamiliar registry value is not automatically malicious.
- A scheduled task outside the Microsoft task directory is not automatically suspicious.
- Executable paths, file properties, task actions, triggers, and associated accounts require examination.
- Sysmon telemetry depends on the installed configuration.
- A persistence configuration is not, by itself, proof of successful execution or compromise.
- Findings should be classified using available evidence rather than assumptions.

## Investigation Results

Actual endpoint findings should be documented in `investigation-notes.md`.

The results of the controlled registry test and its Sysmon visibility should be confirmed from the collected event records before claiming successful detection.

