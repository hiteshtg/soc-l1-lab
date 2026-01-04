# Detection: Multiple Failed Login Attempts (Brute Force)

## Objective
Detect repeated failed authentication attempts that may indicate
brute-force activity against a user account.

---

## Log Source
- Windows Security Logs
- Event ID: 4625 (Failed Logon)

---

## MITRE ATT&CK
- **T1110 – Brute Force**

---

## Detection Logic
Multiple failed login attempts for the same user from the same source
within a short time window.

---

## Detection Query (Splunk)

```spl
index=windows
| rex "<EventID>(?<EventCode>\d+)</EventID>"
| rex "<Data Name='TargetUserName'>(?<TargetUserName>[^<]+)</Data>"
| rex "<Data Name='IpAddress'>(?<IpAddress>[^<]+)</Data>"
| search EventCode=4625
| stats count by TargetUserName, IpAddress, host
| where count > 5
