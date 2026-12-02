# FortiMail Log Analysis – Evidence Collection

## Case Overview

Investigation of suspicious email activity using FortiMail logs collected from the HELK/Kibana lab environment.

## Incident 1 – Emotet Detection

| Field | Value |
|---|---|
| Timestamp | July 16, 2026 – 06:10:03 |
| Sender | invoice-service@external-billing.net |
| Recipient | Systemadmin@cyberhaze.io |
| Subject | Quarterly Financial Audit Report |
| Source IP | 185.211.245.170 |
| Attachment | Quarter_Report.docm |
| File Hash | 2f865f3f9f4c3a6493bde1a8bb2a792c349e59d9ffbc83e2182c0b46ebf7b15a |
| Detected Malware | WM/Emotet.A!tr |
| Action | Quarantine |

### Related Events

- 06:10:01 – SMTP connection accepted.
- 06:10:02 – Message routed to system quarantine.
- 06:10:03 – Antivirus detected Emotet.
- 06:10:04 – Email moved to system quarantine.

## Incident 2 – Passed Email

| Field | Value |
|---|---|
| Timestamp | July 16, 2026 – 06:11:02 |
| Sender | invoice-service@external-billing.net |
| Recipient | Systemadmin@cyberhaze.io |
| Subject | Quarterly Financial Audit Report |
| Source IP | 185.211.245.170 |
| Disposition | Passed |
| Session ID | wenol09883er3304-b2c3d4e5f6a704 |

The message was processed and routed to the recipient.

The available logs do not establish whether this second message contained malware.

## Incident 3 – Antispam Quarantine

| Field | Value |
|---|---|
| Timestamp | July 16, 2026 – 06:40:02 |
| Sender | alert@cibeg.com |
| Recipient | cfo@cyberhaze.io |
| Subject | URGENT: Suspicious Activity On Your Corporate Account |
| Source IP | 193.56.28.14 |
| Client Name | unknown-malicious-host.net |
| Classifier | Antispam |
| Disposition | Quarantine |

The email was routed to the system spam quarantine.

## Evidence Limitations

The collected logs do not independently confirm whether recipients opened the emails, clicked links, or executed attachments.
