# Task 4: Detection and Mitigation

## 1. Telemetry Sources
To detect the BlueMoon chain, defenders should collect and monitor the following telemetry:

| Log Source | Event ID / Category | What to Monitor |
| :--- | :--- | :--- |
| Sysmon | Event ID 1 (Process Creation) | `chrome.exe` spawning suspicious child processes such as `curl.exe`, `cmd.exe`, or executables from `%TEMP%`. |
| Sysmon | Event ID 8 (CreateRemoteThread) | Remote thread injection targeting `chrome.exe`. |
| Sysmon | Event ID 10 (ProcessAccess) | Suspicious processes opening handles to `chrome.exe` with injection rights (e.g., `PROCESS_VM_WRITE`). |
| Windows Security | Event ID 4688 | Process creation with command-line logging enabled. |
| Windows Security | Event ID 4672 | Special privileges assigned to a new logon (indicates SYSTEM-level access). |
| Chrome Internals | `chrome://crashes` | Unexpected renderer process crashes, especially preceding suspicious process activity. |

## 2. Detection Logic and False Positive Considerations
The most reliable detection point is the final stage of the chain, where the compromised Chrome parent process spawns a child process to download the payload.

**Detection Rule (Sigma-style logic):**
```text
Rule: Chrome Spawning Suspicious Child Process
Condition: ParentImage ends with "chrome.exe" AND
           (Image ends with "curl.exe" OR Image ends with "cmd.exe" OR Image contains "%TEMP%")
Action: Alert
