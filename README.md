# Risk Assessment & Security Analysis – Capital One 2019 Breach

## Overview
This repository documents a comprehensive **risk assessment and security analysis** of the Capital One 2019 AWS breach. The analysis applies **ISO 27001 Annex A controls**, **NIST risk frameworks**, and cloud security best practices.

## Critical Assets
The assessment identified key assets at risk:

- **Customer Data**
- **S3 Buckets**
- **IAM Roles**
- **KMS Keys**
- **Metadata Service**

## Findings
The breach was facilitated by a combination of technical misconfigurations and control failures, including:

- **SSRF (Server-Side Request Forgery) exploitation**
- **Misconfigured WAF (Web Application Firewall)**
- **IAM privilege escalation**
- **Insecure S3 bucket policies**

## Risk Assessment
Each asset and threat was evaluated using **likelihood–impact scoring**, resulting in a detailed **risk register**. Mitigation strategies were defined, focusing on:

- **IAM hardening and privilege management**
- **Encryption controls for sensitive data**
- **WAF configuration and monitoring**
- **Enhanced cloud logging and auditing**

## Attacker Mapping
Attacker actions were mapped to:

- **MITRE ATT&CK Framework**
- **Cyber Kill Chain**
- **Indicators of Attack (IOA) / Indicators of Compromise (IOC)**

This mapping provided clear visibility into attacker tactics, techniques, and procedures (TTPs).

## Remediation & Governance
The analysis produced audit-ready documentation highlighting governance gaps and compliance issues. Key recommendations included:

- Strengthening IAM policies and permissions
- Implementing encryption for data at rest and in transit
- Configuring WAFs and cloud monitoring
- Enhancing logging and alerting mechanisms

## Conclusion
This project demonstrates practical skills in **cloud security, risk assessment, GRC, auditing, and threat analysis**, translating real-world breach scenarios into actionable insights for organizations.

