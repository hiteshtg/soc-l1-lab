# Detection: Suspicious Outbound Connection via PowerShell (Phishing)

## Objective
Detect outbound network connections initiated by PowerShell that may
indicate phishing-related payload staging or command-and-control
activity.

---

## Log Source
- Sysmon
- Event ID: 3 (Network Connection)

---

## MITRE ATT&CK
- **T1071 – Application Layer Protocol**
- **T1059 – PowerShell**

---

## Detection Logic
PowerShell initiating outbound network connections to external
destinations.

---

## Detection Query (Splunk)

```spl
index=sysmon
| rex "<EventID>(?<EventID>\d+)</EventID>"
| rex "<Data Name='Image'>(?<Image>[^<]+)</Data>"
| rex "<Data Name='DestinationIp'>(?<DestinationIp>[^<]+)</Data>"
| rex "<Data Name='DestinationHostname'>(?<DestinationHostname>[^<]+)</Data>"
| search EventID=3 Image="*powershell.exe*"
| where DestinationIp!="127.0.0.1"
| stats count by host Image DestinationIp DestinationHostname