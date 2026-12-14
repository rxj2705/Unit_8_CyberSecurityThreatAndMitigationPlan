# Cybersecurity Threat Assessment and Mitigation Plan: PayAcquire

## Scenario

PayAcquire, a hypothetical PCI DSS–compliant acquiring fintech, holds merchant records (owners' identity documents, company papers, contact and bank details) and transaction records containing customers' card numbers.

The incident began with a phishing email, disguised as a chargeback dispute, sent to the finops team. One employee entered their password on a fraudulent login page, then approved one of many login requests sent to their phone. The attacker copied 3,200 merchant identity files from a cloud storage folder accessible to all employees, then attempted to deploy ransomware on a server sharing a network with a payments database. Security software stopped the ransomware, but the files had already been stolen.

## Threat assessment

The assessment identified five vulnerabilities. Three involved existing controls that had been configured incorrectly.

| Threat | Vulnerability | Asset at risk | Risk level |
| --- | --- | --- | --- |
| Phishing | No staff training on dispute-themed emails; links not scanned | Staff credentials | High |
| Repeated login requests (MFA fatigue) | Phone prompts needed only one tap to approve | Both systems | High |
| Cloud misconfiguration | Identity documents accessible to every employee account | Merchant identity documents | High |
| Ransomware spread | No separation between office servers and card systems | Card data | Critical |
| Insider misuse | Excessive permanent access to sensitive data | Both systems | Medium |

## Mitigation plan

The plan assumes a future phishing attempt may succeed and focuses on stopping it from becoming a breach.

### Security protocols

- **Phishing-resistant logins.** Passkeys or hardware security keys replace phone approvals for all staff. They cannot be used on a fraudulent page or approved by mistake.
- **Network separation.** Firewalls separate office systems from card systems, blocking all unnecessary traffic, and are tested every six months.
- **Restricted access.** Access to merchant identity files is granted only when needed and reviewed quarterly.
- **Monitoring and recovery.** Automated checks for exposed cloud storage, security software on all devices, continuous monitoring and unalterable backups, so a ransom never needs to be paid.
- **Email security.** Filtering of impersonation emails, link scanning and quarterly phishing awareness exercises.

### Encryption

- **Tokenisation.** Card numbers are replaced with tokens at the point of payment, so most systems never store real card numbers.
- **Stored data.** Card numbers and identity documents are encrypted with AES-256, with keys held in a hardware security module and replaced annually.
- **Data in transit.** All communication between systems uses TLS 1.2 or later.

### Compliance

The compliance requirements of PCI DSS, GDPR and ISO/IEC 27001 are explained in [Appendix A](#appendix-a-compliance-standards), together with how this plan meets each one.

## Ethical and legal considerations

- **Transparency.** Affected merchants face a real risk of fraud and should receive a prompt, clear explanation and support such as identity monitoring.
- **Fair treatment of staff.** The incident reflects a control failure, not individual fault. A no-blame approach encourages early reporting, and staff monitoring should be transparent and proportionate.
- **Ransom payments.** Paying funds criminal activity and may breach sanctions law, so the company should not pay.
- **Conflicting obligations.** Anti-money-laundering rules require identity records to be kept for years, while GDPR requires minimal retention, so records should be kept only as long as legally required.
- **Legal exposure.** GDPR fines can reach €20 million or 4% of global annual turnover, and card schemes such as Visa and Mastercard can impose further penalties.

## References

Bolton, N. (2026) *PCI DSS v4.0.1 Requirements: Key Updates and What They Mean for Small Businesses*. SecureTrust, 10 April. Available at: <https://www.securetrust.com/blog/pci-4-0-requirements> (Accessed: 14 December 2026).

## Appendix A: Compliance standards

This appendix explains each standard relevant to the scenario and how the mitigation plan meets it.

### PCI DSS v4.0.1

**What it is.** The Payment Card Industry Data Security Standard, set by the PCI Security Standards Council, which the major card brands founded. It applies to every organisation that stores, processes or transmits card data.

**What it requires.** Twelve core requirements covering secure networks, protection of stored card data, access control, monitoring and testing, and security policies. Version 4.0.1 is the current standard, and all of its requirements have been mandatory since 31 March 2025 (Bolton, 2026).

**How the plan meets it.** Phishing-resistant logins, network separation tested every six months, tokenisation and encryption of card numbers, and a defined incident response process.

### GDPR

**What it is.** The General Data Protection Regulation, the EU law governing personal data, in force since 25 May 2018. It applies to any organisation handling the personal data of people in the EU.

**What it requires.** Personal data must be processed lawfully, kept to a minimum and kept secure. Serious breaches must be reported to the data protection regulator within 72 hours, and affected individuals must be informed when they face a high risk.

**How the plan meets it.** Merchant owners' identity documents are personal data. PayAcquire must report this breach within 72 hours, inform the affected owners and retain records only as long as legally required.

### ISO/IEC 27001:2022

**What it is.** An international standard for managing information security, published by ISO and IEC. Certification is voluntary and is granted by independent auditors.

**What it requires.** An information security management system (ISMS): a documented risk assessment, a set of security controls, defined responsibilities, regular internal audits and continual improvement.

**How the plan meets it.** Every control in this plan is recorded in one risk register with a named owner and is reviewed through regular audits.
