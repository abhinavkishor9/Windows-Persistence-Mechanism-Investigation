# Troubleshooting Notes – Windows Persistence Mechanism Investigation

This document records common issues that may occur while examining Windows persistence locations and collecting endpoint telemetry.

## 1. Registry Key Not Found

### Symptom

A Registry Run or RunOnce location does not exist.

### Explanation

Not every registry location is necessarily present on every Windows installation.

### Validation

```powershell
Test-Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run"
```

### Resolution

Record the location as not present. Do not create missing system registry locations simply to make the inventory complete.

---

## 2. Access Denied While Reading Registry Locations

### Symptom

PowerShell returns an access or permission error.

### Explanation

Some system-level registry locations may require elevated permissions.

### Resolution

- Open PowerShell as Administrator.
- Retry the read-only query.
- Record any locations that remain inaccessible.
- Do not change registry permissions during the investigation.

---

## 3. Startup Folder Appears Empty

### Symptom

No files or shortcuts are returned.

### Explanation

The Startup folder may contain no entries, or its contents may differ between user and common Startup locations.

### Validation

```powershell
[Environment]::GetFolderPath("Startup")

[Environment]::GetFolderPath("CommonStartup")
```

### Resolution

Check both locations independently and record the actual result.

An empty Startup folder does not establish that the endpoint has no other persistence mechanisms.

---

## 4. Scheduled Task Information Is Incomplete

### Symptom

Some task properties, descriptions, authors, or execution details are empty.

### Explanation

Windows tasks can contain incomplete metadata. Some tasks may also restrict access to particular information.

### Resolution

- Review the task using `Get-ScheduledTask`.
- Examine individual task actions and triggers.
- Use Task Scheduler or the task's XML definition for further read-only examination when necessary.
- Record missing information rather than assuming a task is suspicious.

---

## 5. Sysmon Registry Events Not Found

### Symptom

The search for the controlled registry value returns no matching events.

### Possible explanations

- Sysmon registry event collection is not enabled for the relevant location.
- The installed configuration excludes the target registry path.
- The event was outside the selected time window.
- The search text does not match the event message.
- The event channel or collection query was unavailable.

### Validation

```powershell
Get-WinEvent -ListLog "Microsoft-Windows-Sysmon/Operational" |
    Format-List LogName, IsEnabled, RecordCount
```

Inspect the current Sysmon configuration:

```powershell
& "C:\Tools\Sysmon\Sysmon64.exe" -c
```

### Resolution

Record the telemetry gap and preserve the current configuration.

Do not claim that the registry modification was detected unless a matching event was collected.

---

## 6. Sysmon Event Query Returns an Error

### Symptom

`Get-WinEvent` returns an error or no records.

### Validation

```powershell
Get-WinEvent -ListLog "Microsoft-Windows-Sysmon/Operational"
```

Check the service:

```powershell
Get-Service Sysmon64
```

### Resolution

Confirm that the service is running and the event channel is enabled.

A query returning no matching events is different from an event-log access failure. Document which condition occurred.

---

## 7. Controlled Registry Value Already Exists

### Symptom

The value `LAB01_Persistence_Test` is already present.

### Explanation

The test name may have been used in an earlier run or by another process.

### Resolution

Stop before creating or overwriting the value.

Inspect the existing value:

```powershell
Get-ItemPropertyValue `
    -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run" `
    -Name "LAB01_Persistence_Test"
```

Do not overwrite or remove an entry unless it is confirmed to be the artifact created by this lab.

---

## 8. Registry Test Value Cannot Be Removed

### Symptom

`Remove-ItemProperty` returns an error.

### Resolution

Confirm that the correct registry path and value name are being used.

```powershell
Get-ItemProperty `
    -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run" `
    -Name "LAB01_Persistence_Test"
```

If the value is present and confirmed to be the lab-created entry, retry removal in an elevated PowerShell session.

Do not remove unrelated registry values.

---

## 9. CSV Export Warning in PowerShell 7

### Symptom

PowerShell displays a warning that `-NoTypeInformation` is obsolete.

### Explanation

PowerShell 7 does not require this parameter for normal CSV exports.

### Resolution

Use:

```powershell
$Results | Export-Csv "output.csv"
```

The warning does not necessarily mean the CSV export failed. Verify that the file exists and contains the expected records.

---

## 10. Investigation Time Window Does Not Match

### Symptom

Expected events are missing from the investigation results.

### Possible explanations

- The start time was not recorded.
- The event occurred before the collection window.
- The endpoint clock or time zone was not considered.
- The event query used an incorrect time range.

### Resolution

Use the recorded start time and the event's `TimeCreated` value to establish whether the event falls inside the collection window.

Do not extend the investigation window without documenting the change.

---

## General Troubleshooting Principle

Preserve the original endpoint configuration during evidence collection.

When a query fails, distinguish between:

- An artifact that does not exist.
- An artifact that exists but could not be accessed.
- An event that was not recorded.
- An event that was recorded but not returned by the query.

These are different findings and should not be treated as interchangeable.
