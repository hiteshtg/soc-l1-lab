# Incident 2: Suspicious PowerShell Execution – External File Download

## Executive Summary
Splunk SIEM detected PowerShell execution using Invoke-WebRequest to
download an external file. The behavior matches common malware staging
techniques and was classified as a True Positive.

---

## Alert Details
- Detection: Suspicious PowerShell Process Creation
- Severity: High
- Log Source: Sysmon
- Event ID: 1
- MITRE ATT&CK: T1059 – PowerShell

---

## Affected Asset
- Hostname: DESKTOP-A6J2E9Q
- User: hitesh
- Process: powershell.exe

---

## Timeline
- PowerShell process created
- External file download observed
- SIEM alert generated
- L1 investigation completed
- Incident escalated to L2

---

## Evidence
Command executed:
powershell -Command "Invoke-WebRequest https://secure.eicar.org/eicar.com.txt -OutFile C:\Users\Public\eicar.txt"

---

## Analysis
Invoke-WebRequest is frequently abused by attackers to stage malware
payloads. Although the downloaded file was benign (EICAR test file),
the technique itself is high-risk and uncommon for normal user activity.

---

## Verdict
True Positive

---

## Action Taken
- Incident documented in Jira
- Evidence preserved
- Incident escalated to L2 SOC
