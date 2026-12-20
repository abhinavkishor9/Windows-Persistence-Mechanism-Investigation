# Investigation Notes – Windows Persistence Mechanism Investigation

## 1. Investigation Summary

This investigation examines common Windows persistence mechanisms and the endpoint artifacts associated with them.

The focus is on Registry Run keys, Startup folders, and scheduled tasks. A controlled Registry Run entry is used to understand how a persistence configuration is created and whether Sysmon records the associated registry activity.

**Investigation type:** Windows DFIR / Endpoint Persistence

**Lab reference:** Step03-Lab01

**Endpoint:** DESKTOP-9MMM37V

**Investigation directory:** `C:\EPP-EDR-Labs\Step03-Lab01`

## 2. Investigation Objectives

- Identify common Registry Run and RunOnce entries.
- Examine user-level and system-wide Startup folders.
- Inventory scheduled tasks and inspect their configuration.
- Understand the relationship between persistence mechanisms and automatic execution.
- Create a controlled Registry Run test.
- Search Sysmon telemetry for the registry modification.
- Remove the controlled test and preserve the evidence.

## 3. Environment and Evidence Collection

The investigation workspace contains separate directories for baseline information, registry artifacts, Startup folders, scheduled tasks, Sysmon events, and controlled test evidence.

The endpoint baseline records:

- Computer and operating system information.
- PowerShell version.
- Sysmon and Wazuh agent service status.
- Investigation start and end times.

Refer to the files under `evidence/baseline/` for the actual collected values.

## 4. Registry Run Key Investigation

The following locations were selected for examination:

| Registry Location | Scope |
|---|---|
| HKCU\Software\Microsoft\Windows\CurrentVersion\Run | Current user logon |
| HKCU\Software\Microsoft\Windows\CurrentVersion\RunOnce | Current user, one-time execution |
| HKLM\Software\Microsoft\Windows\CurrentVersion\Run | System-wide user logon |
| HKLM\Software\Microsoft\Windows\CurrentVersion\RunOnce | System-wide, one-time execution |
| HKLM\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Run | 32-bit application registration on applicable systems |

### Analysis considerations

For each discovered value, examine:

- Value name.
- Executable or command path.
- Whether the referenced file exists.
- File location and properties.
- Whether the entry is expected for the installed software.

### Findings

Record actual registry entries and any follow-up leads here.

Do not classify an entry as malicious based only on an unfamiliar name or path.

## 5. Startup Folder Investigation

Two Startup locations were examined:

- Current user's Startup folder.
- Common Startup folder.

The inventory records file names, paths, sizes, and timestamps.

### Analysis considerations

- Identify shortcuts and executable files.
- Examine shortcut targets where applicable.
- Verify referenced executable paths.
- Review file creation and modification timestamps.
- Identify unexpected scripts or executables.

### Findings

Record the actual Startup folder contents and any relevant observations here.

## 6. Scheduled Task Investigation

The scheduled task inventory was collected using PowerShell scheduled-task cmdlets.

The collected information includes:

- Task name and task path.
- Task state.
- Author and description.
- Execution action.
- Trigger configuration.
- Security principal.
- Last and next run information, where available.

### Analysis considerations

A scheduled task should be evaluated based on its complete configuration.

A task outside the Microsoft task directory is not automatically malicious. Its purpose, action, executable path, trigger, and execution account should be examined.

### Findings

Record the actual scheduled task observations here.

The lab inventory does not independently establish whether every task is authorized.

## 7. Controlled Registry Run Test

A harmless test entry was created under:

`HKCU\Software\Microsoft\Windows\CurrentVersion\Run`

**Test value name:**

`LAB01_Persistence_Test`

**Configured application:**

`C:\Windows\System32\notepad.exe`

The test demonstrates how Windows can use a Registry Run value to configure application execution at a subsequent user logon.

The command creates the configuration; it does not launch Notepad immediately.

### Test validation

The created value was read back from the registry and exported to:

`evidence/controlled-test/registry-run-test.txt`

### Sysmon validation

The Sysmon Operational log was searched for Event IDs 12, 13, and 14, with a filter for the controlled test value.

Expected relevant telemetry depends on the installed Sysmon configuration.

**Actual result:** Record whether a matching event was returned, its event ID, timestamp, and registry target.

Do not claim Sysmon detection unless a matching event is present.

## 8. Evidence and Integrity

Evidence inventory:

`reports/evidence-inventory.csv`

SHA256 hash inventory:

`reports/evidence-hashes.csv`

The hash inventory records SHA256 values for collected files at the time of collection.

Hashes can help identify subsequent changes to evidence files. Their presence alone does not establish that the original collection was complete or independently verified.

## 9. Cleanup and Verification

The controlled registry value was removed using its exact test name.

Verification was performed by querying the same registry value after removal.

Only the controlled test value should be removed. Existing registry entries, Startup files, and scheduled tasks must remain untouched.

**Actual cleanup result:** Record whether the verification query returned a value or no result.

## 10. Findings Classification

Use the following classification when writing the final analysis:

| Classification | Meaning |
|---|---|
| Confirmed | Directly supported by collected evidence |
| Plausible | Consistent with the evidence but not fully established |
| Unknown | Insufficient information to determine |
| Not established | The available evidence does not demonstrate the claim |

## 11. Final Assessment

The investigation examines common Windows persistence locations and demonstrates how a controlled Registry Run configuration can be created and removed.

The final assessment should state:

- Which persistence locations were examined.
- Whether any entries required additional investigation.
- Whether Sysmon recorded the controlled registry modification.
- Whether any telemetry gaps were identified.
- Whether the controlled test value was successfully removed.

No malicious persistence or endpoint compromise should be claimed without supporting evidence.
