# Windows Persistence Mechanism Investigation

## Overview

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

## Limitations

- The lab does not execute malware.
- Existing registry entries and scheduled tasks are not modified.
- No system-wide persistence changes are made.
- No changes are made to Defender or Sysmon configuration.
- The controlled test demonstrates a Registry Run configuration, not an actual attacker compromise.
- The investigation does not establish whether every existing persistence mechanism is legitimate or malicious.

## Conclusion

This lab demonstrates how common Windows features can be examined during a persistence investigation.

By combining registry inspection, Startup folder analysis, scheduled task review, and Sysmon telemetry, an analyst can identify persistence configurations and determine which entries require further investigation.
