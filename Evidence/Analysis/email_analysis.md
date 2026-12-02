# Email Threat Investigation – Analysis

## 1. Investigation Objective

The objective of this investigation is to analyze suspicious email activity using FortiMail logs available in the HELK/Kibana lab environment.

## 2. Incident 1 – Emotet Detection

### Observations

- An email was received from `invoice-service@external-billing.net`.
- The recipient was `Systemadmin@cyberhaze.io`.
- The email contained an attachment named `Quarter_Report.docm`.
- FortiMail detected the malware as `WM/Emotet.A!tr`.
- The attachment was quarantined by the Antivirus policy.

### Analysis

The Antivirus detection indicates that the attachment was identified as malicious.

The email was successfully moved to the system quarantine folder.

### Finding

**Confirmed:** Malware was detected in the email attachment, and the email was quarantined.

---

## 3. Incident 2 – Passed Email

### Observations

A separate email transaction was recorded with the following characteristics:

- Same sender as Incident 1.
- Same recipient.
- Same subject.
- Same source IP address.
- Disposition: Passed.

### Analysis

The available statistics log indicates that the message was processed and routed to the recipient.

However, the available evidence does not confirm whether this message contained malware.

Further investigation is required.

### Finding

**Unresolved:** A separate email transaction from the same source was recorded as Passed. Its safety has not been established.

---

## 4. Incident 3 – Antispam Detection

### Observations

- Sender: `alert@cibeg.com`
- Recipient: `cfo@cyberhaze.io`
- Source IP: `193.56.28.14`
- Client name: `unknown-malicious-host.net`
- Subject: Urgent: Suspicious Activity On Your Corporate Account
- Classifier: Antispam
- Disposition: Quarantine

### Analysis

FortiMail classified the message as Antispam and routed it to the system spam quarantine.

The sender identity and domain require further verification before reaching a final phishing verdict.

### Finding

**Confirmed:** The email was classified as Antispam and quarantined.

---

## 5. Investigation Limitations

The available FortiMail logs do not establish:

- Whether recipients opened the emails.
- Whether recipients clicked any links.
- Whether attachments were downloaded or executed.
- Whether any endpoint was compromised.
- Whether the second email contained malicious content.

Additional endpoint, email tracking, and network evidence would be required.

## 6. Preliminary Conclusion

The investigation identified:

1. A confirmed Emotet detection in an email attachment.
2. A separate email transaction from the same sender recorded as Passed.
3. Another email classified as Antispam and quarantined.

Further investigation is required to determine the full scope and impact of the suspicious email activity.
