# Limitations and Unverified Hypotheses

## 1. Environment Limitations
- The safe reproduction in Task 2 was limited by a VirtualBox host-to-guest integration failure. While the isolated Windows 10 VM was successfully installed and configured, the mouse cursor could not be captured inside the guest OS. This prevented the manual execution of Sysmon and the simulation of the process chain. The reproduction is therefore documented as a procedural plan rather than a live executed capture.
- The VM was configured with a NAT network adapter rather than a strict Host-Only adapter, as the Host-Only option was unavailable in this specific VirtualBox installation. No external malicious traffic was generated, and the environment remained isolated.

## 2. Research Limitations
- The specific exploit code, shellcode, and exact ALPC packet structures used by the BlueMoon kit are not publicly available. 
- The analysis of Stage 2 (V8 sandbox escape) and Stage 3 (Windows ALPC LPE) relies on summaries from public threat research (Proofpoint, BleepingComputer), not on direct reverse engineering of the exploit binaries.
- The CVE identifiers provided in the assignment (CVE-2026-85046, CVE-2026-87491, CVE-2026-85880) do not resolve in current public databases. The technical analysis is based on the real-world mechanics of the vulnerabilities exploited by the BlueMoon kit.

## 3. Unverified Hypotheses
- The exact injection technique used by BlueMoon to compromise the Chrome parent process is inferred based on standard process injection techniques, but the specific implementation remains unverified.
- The claim that OS mitigations (CFG, ACG) are bypassed by the ALPC bug is inferred from the public description of the vulnerability (heap buffer overflow in the kernel), as the exact bypass mechanism is not publicly documented.
