# Detection: Suspicious PowerShell Process Creation

## Objective
Identify suspicious PowerShell executions commonly associated with
script-based attacks and malware staging.

---

## Log Source
- Sysmon
- Event ID: 1 (Process Creation)

---

## MITRE ATT&CK
- **T1059 – Command and Scripting Interpreter (PowerShell)**

---

## Detection Logic
PowerShell process creation with suspicious command-line arguments
such as Invoke-WebRequest or encoded commands.

---

## Detection Query (Splunk)

```spl
index=sysmon
| rex "<EventID>(?<EventID>\d+)</EventID>"
| rex "<Data Name='Image'>(?<Image>[^<]+)</Data>"
| rex "<Data Name='CommandLine'>(?<CommandLine>[^<]+)</Data>"
| search EventID=1 Image="*powershell.exe*"
| search CommandLine="*Invoke-WebRequest*" OR CommandLine="*EncodedCommand*"
| stats count by host Image CommandLine