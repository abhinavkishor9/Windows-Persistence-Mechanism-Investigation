# Investigation Timeline – Windows Persistence Mechanism Investigation

## Overview

This timeline describes the sequence of activities performed during Step 03 – Lab 01.

The exact timestamps should be taken from the collected investigation records. No event timestamps are assumed in this document.

**Endpoint:** DESKTOP-9MMM37V

**Lab directory:** `C:\EPP-EDR-Labs\Step03-Lab01`

## Activity Timeline

| Sequence | Activity | Description |
|---|---|---|
| 1 | Workspace preparation | Created the evidence, analysis, logs, and reports directories. |
| 2 | Baseline collection | Collected endpoint information, PowerShell version, and security service status. |
| 3 | Investigation start | Recorded the investigation start time. |
| 4 | Registry inspection | Examined common Registry Run and RunOnce locations. |
| 5 | Startup inspection | Collected user-level and common Startup folder contents. |
| 6 | Scheduled task inspection | Collected task inventory, actions, triggers, and principal information. |
| 7 | Controlled persistence test | Created the `LAB01_Persistence_Test` Registry Run value pointing to Notepad. |
| 8 | Telemetry validation | Searched Sysmon Event IDs 12, 13, and 14 for the controlled registry value. |
| 9 | Cleanup | Removed the controlled test registry value and checked its removal. |
| 10 | Evidence finalization | Recorded the end time and generated evidence inventory and SHA256 hash files. |

## Timestamp Sources

Use the following files to establish the actual collection window:

- `analysis/start-time.txt`
- `analysis/end-time.txt`
- `analysis/investigation-duration.txt`

For registry telemetry, use the `TimeCreated` field in the collected Sysmon events.

## Interpretation Notes

- The investigation sequence does not establish that every activity generated a corresponding Windows event.
- Registry inventory results describe the endpoint state observed during collection.
- The controlled Registry Run entry demonstrates a persistence configuration, not confirmed execution at logon.
- Sysmon detection must be supported by an actual matching event record.
- The cleanup verification establishes whether the controlled test value remained present after removal.

## Final Timeline Assessment

Complete the actual timestamps and relevant event IDs after reviewing the collected output.

Do not assign timestamps to activities based only on the order of commands in the lab instructions.
