# NIST SP 800-53 AC-6 Compliance Assessment: Orion Analytics

## Overview

This project is a mock compliance assessment of NIST SP 800-53 Rev. 5 **AC-6 (Least Privilege)** and all ten control enhancements (AC-6(1) through AC-6(10)) for a simulated AWS cloud environment called **Orion Analytics**.

Evidence was collected through structured CISO/IT Manager interview procedures and simulated control testing, aligned to NIST SP 800-53A assessment criteria. Risk was quantified using the **NIST SP 800-30 Rev. 1** Likelihood and Impact scoring methodology.

## Scope

**Organization:** Orion Analytics (simulated AWS cloud environment)
**Assessment Date:** February 2026
**Analyst:** Fabella Terry
**Assessment Method:** Interview (primary) + Testing (AC-6(7))
**Controls Assessed:** AC-6 through AC-6(10) — 11 controls total

## Control Assessment Results

| Control | Name | Status | Risk Score | Risk Level |
|---|---|---|---|---|
| AC-6 | Least Privilege | Partially In Place | 4 | Low |
| AC-6(1) | Authorized Access to Security Functions | In Place | 0 | None |
| AC-6(2) | Non-Privileged Access for Non-Security Functions | **Not In Place** | **25** | **High** |
| AC-6(3) | Network Access to Privileged Commands | In Place | 0 | None |
| AC-6(4) | Separate Processing Domains | In Place | 0 | None |
| AC-6(5) | Restrict Privileged Accounts | In Place | 0 | None |
| AC-6(6) | Privileged Access by Defined Personnel | In Place | 0 | None |
| AC-6(7) | Review of User Privileges | Partially In Place | 10 | Moderate |
| AC-6(8) | Privilege Levels for Code Execution | In Place | 0 | None |
| AC-6(9) | Log Use of Privileged Functions | In Place | 0 | None |
| AC-6(10) | Prevent Privilege Escalation | In Place | 0 | None |

**Overall Maturity: Moderate** — foundational least-privilege practices are in place across most controls; residual risk is concentrated in two gaps.

## Key Findings

### Finding 1 — AC-6(2): No Separation of Privileged and Non-Privileged Accounts — HIGH RISK (Score: 25)

Elevated IAM privileges are continuously assigned to administrative personnel with no requirement to use non-privileged accounts for non-security functions such as email, browsing, or routine tasks.

**Threat:** Any compromise of an admin account during routine activity immediately grants the attacker full administrative access with no need for further escalation.

**Risk Score:** Likelihood 5 × Impact 5 = **25 (High)**

**Recommended Remediation:** Implement a just-in-time (JIT) privilege model. Require administrators to use non-privileged accounts for daily tasks and assume elevated roles only for specific privileged operations.

---

### Finding 2 — AC-6(7): Annual Privilege Review Insufficient — MODERATE RISK (Score: 10)

IAM role assignments are reviewed annually. Given the frequency of personnel changes and role transitions at Orion Analytics, a yearly review cycle may not be sufficient to ensure timely removal of unnecessary privileged access.

**Threat:** Users who change roles or depart the organization may retain elevated access throughout the year, creating unauthorized access exposure.

**Risk Score:** Likelihood 2 × Impact 5 = **10 (Moderate)**

**Recommended Remediation:** Move to a quarterly review cadence. Generate automated IAM reports to identify stale or excessive role assignments. Implement a formal offboarding process that includes immediate access revocation.

---

### Finding 3 — AC-6 (Base): Control Language Ambiguity — LOW RISK (Score: 4)

Orion Analytics reported that wildcard permissions are avoided "whenever possible," but no enforcement documentation or IAM policy evidence was provided to validate this claim.

**Risk Score:** Likelihood 2 × Impact 2 = **4 (Low)**

**Recommended Remediation:** Formally document a wildcard permission prohibition policy. Implement AWS IAM Access Analyzer to programmatically validate that no policies contain `*:*` or broad resource wildcards.

---

## Risk Methodology

Risk scores are calculated using the **NIST SP 800-30 Rev. 1** methodology:

**Risk Score = Likelihood × Impact**

| Scale Value | Likelihood | Impact |
|---|---|---|
| 10 | Almost certain | Catastrophic |
| 8 | Highly likely | Severe |
| 5 | Somewhat likely | Moderate |
| 2 | Unlikely | Minor |
| 0 | Highly unlikely | Negligible |

**Risk Legend:**
- **High:** Scores in the upper range (e.g., 25, 40, 50+)
- **Moderate:** Mid-range scores (e.g., 10, 16)
- **Low:** Lower scores (e.g., 4)

## Project Structure

```
nist-ac6-gap-analysis/
├── README.md
├── docs/
│   ├── gap-analysis-report.md         - Full control-by-control findings
│   ├── compliance-snapshot.md         - Executive compliance summary
│   ├── remediation-plan.md            - Prioritized remediation steps
│   ├── audit-interview-notes.md       - CISO/IT Manager interview Q&A
│   ├── risk-methodology.md            - NIST SP 800-30 scoring reference
│   └── control-mapping.md             - Cross-framework mapping
└── templates/
    ├── access-review-checklist.md
    └── privilege-escalation-request-form.md
```

## Frameworks Referenced

- NIST SP 800-53 Rev. 5 — AC-6 and enhancements
- NIST SP 800-53A Rev. 5 — Assessment procedures
- NIST SP 800-30 Rev. 1 — Risk assessment methodology

## About

This project was completed as part of a career transition into **IAM Governance and GRC**. It demonstrates the ability to conduct structured compliance assessments, conduct audit interviews, apply quantitative risk scoring, and produce professional-grade security deliverables.

**Author:** Fabella Terry
**Certification:** AWS Certified Cloud Practitioner
**Target Domain:** Identity & Access Management | Governance, Risk & Compliance
