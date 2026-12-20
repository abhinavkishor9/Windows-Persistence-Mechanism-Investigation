# Investigation Timeline 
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

