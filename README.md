# Email Threat Investigation – SOC Analyst Case Study

## Project Overview

This project demonstrates a practical email threat investigation using FortiMail logs collected from a HELK/Kibana lab environment.

The investigation focuses on identifying malicious email activity, analyzing email gateway logs, examining malware detection events, and documenting findings in a SOC incident report.

## Objectives

- Analyze FortiMail email gateway logs.
- Investigate suspicious email activity.
- Identify malware detection events.
- Understand email quarantine and delivery actions.
- Extract Indicators of Compromise (IOCs).
- Create a structured SOC incident report.

## Lab Environment

| Component | Technology |
|---|---|
| Log Analysis | Kibana |
| Security Platform | HELK |
| Email Gateway | FortiMail |
| Threat Detection | FortiMail Antivirus / Antispam |

## Investigation Findings

### 1. Emotet Malware Detection

- Attachment: `Quarter_Report.docm`
- Detection: `WM/Emotet.A!tr`
- Source IP: `185.211.245.170`
- Action: Quarantine

### 2. Separate Passed Email

A separate transaction from the same sender and source IP was recorded as Passed.

Further investigation is required to establish whether this message was malicious.

### 3. Antispam Detection

A separate suspicious email was classified as Antispam and routed to system quarantine.

## Repository Structure

```text
Email-Threat-Investigation/
│
├── README.md
│
├── Evidence/
│   └── fortimail_logs.md
│
├── Analysis/
│   └── email_analysis.md
│
└── Reports/
    └── incident_report.md
```

## Tools Used

- FortiMail
- HELK
- Kibana

## Key Skills Demonstrated

- Email Security Analysis
- Log Analysis
- Malware Detection Investigation
- IOC Identification
- Incident Documentation
- SOC Investigation Workflow



## Investigation Screenshots

### Emotet Malware Detection
![Emotet Detection](Evidence/emotet_detection.png.png)

### Email Quarantine
![Email Quarantine](Evidence/email_quarantine.png.png)

### Kibana Investigation
![Kibana Investigation](Evidence/kibana_investigation.png.png)

## Disclaimer

This project was conducted in a cybersecurity training lab environment for educational purposes.

The findings are based on the available lab logs. No endpoint compromise or user interaction is claimed without supporting evidence.
