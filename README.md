# Cybersecurity & Detection Engineering Labs

Windows telemetry labs, log triage notes, and Sigma detection rules for SOC and Detection Engineering practice.

## Tools Used
* **Telemetry & Analysis:** Process Monitor (ProcMon), Process Explorer, Sysmon
* **Detection & Docs:** Sigma (`.yml`), Markdown, Git/GitHub, VS Code

## Lab Index

| Lab | Focus | Artifacts | Key Takeaway |
| :--- | :--- | :--- | :--- |
| **01 – Notepad File Creation** | Windows File Event Telemetry | [Lab Note](./notepad-file-create.md) · [Sigma Rule](./notepad-file-create.yml) | Baseline `Image` vs. `CommandLine` behavior, Sysmon ID 1 & 11 mapping, and tuning out noisy `.txt` alerts in favor of script/executable extensions on Desktop. |

## Standards
All labs follow basic OPSEC hygiene (redacting usernames and hostnames) and focus on **false-positive awareness** alongside detection logic.
