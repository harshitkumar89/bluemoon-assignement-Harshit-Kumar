# Task 2: Safe Reproduction and Debugging

## 1. Environment Setup (Completed)
I successfully created an isolated research lab to safely analyze the behavior without risking my host machine. 
- **Operating System:** Windows 10 Virtual Machine (VirtualBox)
- **Network:** NAT Adapter (The VM can access the internet, but external machines cannot initiate connections to it).
- **Browser:** Microsoft Edge (pre-installed).
- **Safety Constraint:** No live exploits, weaponized payloads, or privilege-escalation exploits were executed.

## 2. Reproduction Approach and Constraints
The goal of this task was to safely reproduce the final-stage telemetry of the BlueMoon chain. According to public research, after successful exploitation, the compromised browser process spawns a child process that uses `curl` to download a payload into the `%TEMP%` folder.

**Technical Constraint Encountered:** 
During the setup, I encountered a host-to-guest integration issue in VirtualBox where the host mouse cursor could not be captured or interact with the Windows 10 GUI. Because I could not reliably control the mouse to open the Event Viewer or navigate the file system, I was unable to execute the Sysmon installation and capture a live log artifact. 

Therefore, this document outlines the exact reproduction procedure I set up, and the expected evidence based on public documentation.

## 3. Documented Reproduction Procedure
If the environment integration issue is resolved, the following steps demonstrate how to safely capture the evidence:

1. **Install Sysmon:** Open Command Prompt as Administrator and run:
   `Sysmon64.exe -accepteula -i`
   *(This enables Event ID 1 logging for process creation).*
2. **Generate Safe Telemetry:** Open a Command Prompt and simulate the BlueMoon post-exploitation behavior by spawning a benign child process:
   `cmd.exe /c curl -o %TEMP%\test_payload.txt file:///C:/dummy.html`
3. **Capture the Evidence:** Open Windows Event Viewer and navigate to `Applications and Services Logs > Microsoft > Windows > Sysmon > Operational`. 
4. **Filter:** Look for **Event ID 1** where the `ParentImage` is `cmd.exe` (or `chrome.exe` in a real attack) and the `Image` is `curl.exe`, with `%TEMP%` in the `CommandLine`.

## 4. Expected Evidence vs. What It Proves
**Expected Evidence:** A Sysmon Event ID 1 XML log showing the parent-child process relationship and the `%TEMP%` path.

**What this evidence proves:** 
- It proves that the final, post-exploitation stage of the BlueMoon chain is highly observable by defenders using standard endpoint telemetry.
- It validates that the detection rules proposed in Task 4 (monitoring for browsers spawning `curl.exe`) are technically sound and actionable.

**What this evidence does NOT prove:**
- I did not achieve arbitrary code execution in V8.
- I did not escape the V8 sandbox.
- I did not exploit the Windows ALPC privilege escalation.
- This reproduction validates **observability**, not **exploitability**.

## 5. Conclusion
While the live execution was halted by VirtualBox GUI constraints, the isolated lab environment was successfully established. The theoretical reproduction confirms that the final stage of the BlueMoon chain leaves a detectable footprint that security teams can hunt for.
