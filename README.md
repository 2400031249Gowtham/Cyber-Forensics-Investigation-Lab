# Cyber Forensics Investigation Lab

This project demonstrates a simulated PowerShell download activity and the forensic investigation process used to analyze the generated artifacts.

## Environment
- VMware Workstation
- Windows 10 (Victim Machine)
- Kali Linux (HTTP Server)
- Sysmon
- Autopsy
- Volatility

## Investigation Workflow
1. Lab Setup
2. Attack Simulation
3. Sysmon Log Analysis
4. Artifact Discovery
5. Evidence Hashing
6. Autopsy Forensic Analysis
7. Timeline Reconstruction

## Key Evidence
- PowerShell execution detected in Sysmon logs
- Artifact file created in AppData directory
- HTML directory listing recovered from the downloaded file

## Tools Used
Sysmon, Autopsy, Volatility, Kali Linux, VMware