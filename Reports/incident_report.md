# SOC Incident Report

## 1. Incident Summary

**Incident Type:** Email Threat Investigation  
**Environment:** FortiMail – HELK/Kibana Lab  
**Investigation Date:** July 16, 2026  
**Severity:** High – Preliminary Assessment

This investigation identified an email containing an attachment detected as Emotet malware, another email transaction from the same sender recorded as Passed, and a separate email classified as Antispam.

## 2. Key Findings

### Finding 1: Emotet Malware Detection

- Sender: invoice-service@external-billing.net
- Recipient: Systemadmin@cyberhaze.io
- Attachment: Quarter_Report.docm
- Malware: WM/Emotet.A!tr
- Source IP: 185.211.245.170
- Action: Quarantine

**Result:** The malicious attachment was detected and the email was quarantined by FortiMail.

### Finding 2: Separate Passed Email

A separate transaction from the same sender and source IP was recorded as Passed.

**Result:** The message was processed and routed to the recipient. Its safety remains unverified.

### Finding 3: Antispam Detection

- Sender: alert@cibeg.com
- Recipient: cfo@cyberhaze.io
- Source IP: 193.56.28.14
- Classifier: Antispam
- Action: Quarantine

**Result:** The message was classified as Antispam and routed to the spam quarantine.

## 3. Indicators of Compromise (IOCs)

| Indicator | Value |
|---|---|
| Source IP | 185.211.245.170 |
| Sender Domain | external-billing.net |
| File Name | Quarter_Report.docm |
| File Hash (SHA-256) | 2f865f3f9f4c3a6493bde1a8bb2a792c349e59d9ffbc83e2182c0b46ebf7b15a |
| Malware Name | WM/Emotet.A!tr |

## 4. Recommended Actions

1. Keep the confirmed malicious email quarantined.
2. Search mailboxes for other messages from the identified sender and source IP.
3. Investigate the separate Passed transaction.
4. Review whether the recipient accessed or downloaded the attachment.
5. Check endpoint and network logs for related suspicious activity.
6. Block confirmed malicious indicators according to organizational security procedures.

## 5. Evidence Limitations

The available logs do not confirm:

- Whether the recipient opened the email.
- Whether the attachment was executed.
- Whether the endpoint was compromised.
- Whether the separate Passed email contained malware.

## 6. Final Conclusion

FortiMail successfully detected and quarantined an email attachment identified as Emotet malware.

However, a separate transaction from the same source was recorded as Passed and requires further investigation.

The available evidence confirms email-level malware detection but does not establish endpoint compromise.

## 7. Tools Used

- FortiMail
- HELK
- Kibana

**Project Type:** Practical SOC Analyst Investigation Lab
