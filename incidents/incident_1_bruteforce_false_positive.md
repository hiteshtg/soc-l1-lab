# Incident 1: Multiple Failed Login Attempts (False Positive)

## Executive Summary
Multiple failed Windows logon attempts were detected for a single user
within a short time window. Investigation determined the activity was
caused by repeated manual login errors by the legitimate user.

---

## Alert Details
- Detection: Multiple Failed Login Attempts
- Severity: Medium
- Log Source: Windows Security Logs
- Event ID: 4625
- MITRE ATT&CK: T1110 – Brute Force

---

## Affected Asset
- Hostname: DESKTOP-A6J2E9Q
- User: hitesh
- Source IP: 127.0.0.1

---

## Investigation Timeline
- Failed logon alerts triggered in Splunk
- Authentication logs reviewed
- Source IP identified as localhost

---

## Evidence
- Windows Security EventID 4625
- Repeated authentication failures from local system

---

## Analysis
The failed logon attempts originated from the local machine and were
consistent with a user entering incorrect credentials multiple times.
No indicators of external brute-force activity were observed.

---

## Verdict
False Positive

---

## Action Taken
- Incident documented
- Ticket closed as False Positive
- No escalation required
