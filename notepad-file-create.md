# Lab Note: Notepad File Creation Telemetry (ProcMon)

**Date:** 2026-12-28  
**Tools Used:** Process Monitor (ProcMon), Process Explorer

## 1. What Happened (Plain English)
Launched Notepad directly (blank, with no file argument), typed a test word, and saved `drill3.txt` to the Desktop while capturing activity in ProcMon.

## 2. Raw Fields Observed
* **Process Name / Image:** `C:\Windows\System32\notepad.exe`
* **Command Line:** `"C:\Windows\system32\notepad.exe"` 

* **Parent PID / Process:** 9864 

* **User Account:** `<HOST>\<user>`
* **Operation:** `CreateFile` / `WriteFile` (Result: `SUCCESS`)
* **Target File (Path):** `C:\Users\<user>\Desktop\drill3.txt`

## 3. Key Takeaway: Image Path vs. Command Line
* **Normal launch:** When an app is opened blank from the Start menu or taskbar, **Image Path** and **Command Line** look nearly identical.
* **Launch with arguments:** When opening a specific file or passing flags, **Command Line** appends those extra arguments (for example: `"C:\Windows\system32\notepad.exe" `"C:\Users\<user>\Desktop\drill3.txt"`).
* **Why Detection Engineers care:** Attackers frequently abuse legitimate Windows binaries (`powershell.exe`, `cmd.exe`), so **Image Path** looks normal while the suspicious behavior hides in **Command Line** arguments.

## 4. Sysmon & Sigma Mapping
* **Process Creation:** Matches **Sysmon Event ID 1** (`Image`, `CommandLine`, `ParentImage`)
* **File Creation:** Matches **Sysmon Event ID 11** (`TargetFilename`)
* **Detection Idea:** Instead of alerting on `notepad.exe` saving a `.txt` file, alert when an unusual parent process or script engine writes executables or scripts to user-writable folders like `Desktop` or `Temp`.