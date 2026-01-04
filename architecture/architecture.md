# SOC Architecture Overview

This project simulates a small-scale **Security Operations Center (SOC) L1 environment** focused on alert monitoring, investigation, and incident handling using enterprise-relevant tools.

The architecture is intentionally minimal to reflect real SOC L1 responsibilities rather than infrastructure engineering.

---

## Architecture Components

### 1. Windows Endpoint
- **Operating System:** Windows
- **Log Sources:**
  - Windows Security Logs (authentication events, logon failures)
  - Sysmon (process creation, network connections)
- **Purpose:**
  - Acts as the monitored endpoint
  - Generates endpoint and authentication telemetry during simulated attacks

---

### 2. SIEM Platform (Splunk)
- **Role:** Centralized log ingestion and analysis
- **Ingested Data:**
  - Windows Security Events (EventID 4625)
  - Sysmon Events (EventID 1 – Process Creation, EventID 3 – Network Connection)
- **Functionality:**
  - Correlates security events
  - Generates alerts based on detection logic
  - Enables analyst investigation through SPL queries

---

### 3. SOC L1 Analyst
- **Responsibilities:**
  - Monitor SIEM alerts
  - Perform initial triage and investigation
  - Identify false positives vs true positives
  - Collect evidence from logs
- **Scope:**
  - No remediation or containment actions
  - Escalation to higher tiers when required

---

### 4. Incident Ticketing (Jira)
- **Tool:** Jira Cloud
- **Purpose:**
  - Case management for SOC alerts
  - Documentation of investigation findings
  - Tracking incident lifecycle
- **Workflow:**
  - Alert → Ticket Creation
  - Investigation → Documentation
  - Closure (False Positive) or Escalation (True Positive)

---

## Data Flow Summary

1. Security-relevant activity occurs on the Windows endpoint  
2. Logs are forwarded to Splunk SIEM  
3. Detection rules generate alerts  
4. SOC L1 analyst investigates alert context  
5. Incident is documented in Jira and closed or escalated  

---

## Design Philosophy

This architecture focuses on:
- Realistic SOC L1 workflows
- Analyst decision-making
- Clear separation between detection, investigation, and case management

The goal is to demonstrate **practical SOC operations**, not infrastructure complexity.

---

## Scope Limitations

- No SOAR automation
- No active response or containment
- No malware execution or system damage

These activities fall outside the responsibilities of a SOC L1 analyst and are intentionally excluded.

---

## Conclusion

This architecture accurately represents a foundational SOC L1 environment and supports realistic alert triage, investigation, and incident documentation workflows.
