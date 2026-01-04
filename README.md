# SOC L1 Lab – End-to-End Security Monitoring & Incident Handling

This project simulates a **realistic SOC Level 1 (L1) workflow**, focusing on alert monitoring, investigation, false-positive handling, true-positive escalation, and incident documentation using enterprise-relevant tools.

The goal of this lab is to demonstrate **analyst decision-making**, not tool installation or offensive exploitation.

---

## Objectives
- Simulate common SOC alerts using real endpoint telemetry
- Perform alert triage and investigation in a SIEM
- Distinguish false positives from true positives
- Document incidents and escalate when required
- Follow realistic SOC L1 operational workflows

---

## Architecture Overview
The lab consists of a monitored Windows endpoint forwarding logs to a SIEM, where alerts are generated and investigated by a SOC analyst. Confirmed incidents are documented using a ticketing system.

Refer to `architecture/` for the detailed SOC architecture diagram and description.

---

## Tools Used
- **SIEM:** Splunk Enterprise
- **Endpoint Logging:** Windows Security Logs, Sysmon
- **Case Management:** Jira Cloud
- **Operating Systems:** Windows (endpoint), Linux (SIEM)

---

## Detections Implemented
The following SOC L1 detections were created and validated:

1. **Multiple Failed Login Attempts (Brute Force)**
   - Windows Security EventID 4625
   - Focused on authentication abuse
   - Demonstrates false-positive handling

2. **Suspicious PowerShell Process Creation**
   - Sysmon EventID 1
   - Detects LOLBin abuse using Invoke-WebRequest and encoded commands
   - Classified as a true positive and escalated

3. **Suspicious Outbound Network Connection (Phishing Simulation)**
   - Sysmon EventID 3
   - Detects PowerShell-initiated outbound traffic
   - Supports phishing and malware staging scenarios

Detection logic is documented in the `detections/` directory.

---

## Incident Handling
Two incidents were fully investigated and documented:

- **Incident 1:** Multiple Failed Login Attempts  
  - Classification: False Positive  
  - Cause: Repeated local authentication failures  

- **Incident 2:** Suspicious PowerShell Execution  
  - Classification: True Positive  
  - Action: Escalated to L2 SOC  

Detailed incident reports are available in the `incidents/` directory.

---

## Ticketing Workflow
All alerts were tracked using **Jira**, following SOC L1 procedures:

- Alert → Ticket Creation  
- Investigation → Documentation  
- Closure (False Positive) or Escalation (True Positive)  

Ticket evidence is provided in the `tickets/` directory.

---

## Evidence & Screenshots
Supporting evidence including SIEM alerts, raw log events, and investigation views is available in the `screenshots/` directory.

---

## Key Takeaways
This project demonstrates:
- Practical SOC L1 alert triage
- Working with raw log data (not pre-parsed labs)
- Analyst-driven decision making
- Proper escalation and documentation discipline

---

## Scope Limitations
- No SOAR automation
- No active remediation or containment
- No malware execution or destructive actions


---

## Author
**Hitesh Sharma**  
SOC L1 / Blue Team Enthusiast
