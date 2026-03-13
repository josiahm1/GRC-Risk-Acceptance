# GRC-Risk-Acceptance

## Overview

Every organization has risks it chooses to live with. The difference between strong and weak GRC programs is whether those decisions are intentional, documented and owned by the business. 

This project demonstrates how a GRC analyst can translate a technical vulnerability into a business risk, present decision options and document a formal risk acceptance. This goal is to enable informed decision-making, not hide risk behind technical jargon.

## Scenario

Company: FinanceHelpers Inc.

Industry: B2B Payment Processing

Employees: 400

Annual Revenue: $50M

Compliance Requirements: SOC 2 Type II and PCI DSS Level 2

## Security Gap Indentified 

The security team discovered that the company's legacy payment reconciliation system has multiple security weaknesses. 

### Technical Findings

System: PaymentReconciler v3.2

Database: Oracle 12c containing PCI cardholder data

Key issues indentified:
- A shared service account has database priviliges 
- The password has not been rotated in 18 months
- 15 employees know the password
- Authentication uses static credentials stored in a config file
- No database query logging exists
- The systems operates inside the PCI Cardholder Data Environment (CDE)

### Business Context
- The finance department relies on the system daily to reconcile transcations
- The system processes $2B in transactions annually
- No modernization budget exists in the current fiscal year
- Previous replacement attempt failed two years ago

Replacing the system would require 12-18 months of development.

### Phase 1: Vulnerability vs. Business Risk

| Vulnerability (Technical) | Business Risk                                                 |
| ------------------------- | ------------------------------------------------------------- |
| Shared service account    | Unauthorized access to financial transaction database         |
| No password rotation      | Compromised password could allow long-term access             |
| 15 people know password   | Increased likelihood of insider misuse or phishing compromise |
| No query logging          | Breach could occur without detection                          |
| Admin database privileges | Attacker could modify or delete financial records             |

Summary: If the password is compromised, an attacker could access $2B worth of financial transactions and potentially modify financial records without detection. 

### Phase 2: Risk Assessment

| Factor                | Assessment | Explanation                                                                        |
| --------------------- | ---------- | ---------------------------------------------------------------------------------- |
| Threat Actor Interest | High       | Financial data is a valuable target and payment processors are frequently attacked |
| Attack Complexity     | Low        | Shared password, no MFA, and many employees know the credential                    |
| Detection Capability  | Low        | No database query logging                                                          |
| Historical Incidents  | None Known | However detection capabilities are limited                                         |

Overall Likelihood: Moderate-High

Conditions suggest that compromise is plausible over time, particularly through phishing or insider misuse.

### Impact Table

| Impact Category     | Potential Consequence                  | Estimated Cost |
| ------------------- | -------------------------------------- | -------------- |
| Data Breach         | Exposure of cardholder data            | $5M – $15M     |
| Financial Fraud     | Manipulation of transaction records    | $1M – $10M     |
| Regulatory Action   | PCI DSS penalties and audit findings   | $500K – $5M    |
| Reputation Damage   | Loss of B2B clients and negative media | $2M – $20M     |
| Business Disruption | System shutdown during investigation   | $100K per day  |

Total Potential Impact: $8M - $50M

Most Likely Scenario: $10M - $15M

### Phase 3: Compensating Controls Evaluation

| Claimed Control      | Effectiveness | Honest Assessment                                                     |
| -------------------- | ------------- | --------------------------------------------------------------------- |
| Network segmentation | Partial       | Internal employees still have access and lateral movement is possible |
| Application logging  | Weak          | Application logs exist but database activity is not logged            |
| Background checks    | Minimal       | Does not prevent account compromise or insider abuse                  |
| Encryption at rest   | Irrelevant    | Authorized users can still access decrypted data                      |

### Conclusion

Current controls do not adequately reduce the core risk of shared privileged credentials.

### Phase 4: Decision Options

The options we have are Full Remediation, Partial Remediation, Accept the Risk or Accept with Minimal Improvements.

#### Full Remediation

Replace the legacy systems with a modern architecture.

Improvements:
- Unique service accounts
- MFA enforcement
- Automated password rotation
- Full audit logging

Cost: $800K - $1.2M

Timeline: 12-18 months

Residual Risk: Low

#### Partial Remediation

Improve controls without replacing the system. 

Improvements:
- Databases activity monitoring
- Reduce credential access to 3 people
- IP allow-listing
- Quarterly password rotation

Cost: $150K

Timeline: 3 months

Residual Risk: Medium

#### Accept Risk

Continue operating with current controls.

Cost: $0

Potential Loss: $10M - $15M if breach occurs

Residual Risk: High

#### Accept Risk with Minimal Improvements (Recommended)

Accept the risk temporarily while implementing limited improvements.

Actions:
- Immediate password rotation
- Reduce access from 15 people to 5
- Document all individuals with access
- Budget system replacement next fiscal year

Cost: $20k

Timeline: About 2 weeks

Residual Risk: High but reduced

## Risk Acceptance Document

### Risk ID
RA-2026-017

### System
PaymentReconciler v3.2

### Risk Owner
Jane Doe - CFO

### Prepared By
Josiah Marshall - GRC Analyst

### Date
March 2026

## Executive Summary
This document request formal acceptance of security risk associated with the PaymentReconciler system. 

This system uses a shared database administrator account known to 15 employees, with a password that has not been rotated in 18 months.

If the credential were compromised, an attacker could access or manipulate $2B in financial transaction data.

Recommendation: Accept the risk temporarily while implementing minimal improvements and planning for full remediation next fiscal year.

## Immediate Actions

Within two weeks:
1. Rotate the shared password
2. Reduce access from 15 employees to 5
3. Document all individuals with access
4. Establish quarterly password rotation

## FY2027 Plan
- Allocate $1M budget for system modernization
- Begin development planning in Q1 FY2027

## Conditions and Review
This risk acceptance is valid only if the following conditions are met:
- Password rotated within two weeks
- Access limited to 5 employees
- System replacement included in FY2027 budget
- Risk reviewed again within six months

Failure to meet these coniditions will require re-evalution of the risk.

## Reflection

In this project I strengthen my knowledge on translating technical findings into plain language while practicing documentation skills. I also learned that risk acceptance is not a security approval. It is a business decision documented with clear risks, consequences and ownership.
