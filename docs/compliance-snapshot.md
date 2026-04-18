# Mock NIST 800-53 Compliance Snapshot: Orion Analytics

**Prepared by:** Fabella Terry
**Date:** 02/27/2026

---

## System Overview

Orion Analytics is a simulated AWS cloud environment subject to NIST SP 800-53 Rev. 5 controls. This compliance assessment evaluates AC-6 (Least Privilege) and enhancements AC-6(1) through AC-6(10), focusing on IAM role configuration, privileged access governance, logging controls, and access review practices.

Evidence was collected through structured CISO interview procedures and simulated control evaluation testing aligned to NIST SP 800-53 criteria.

---

## Control Assessment Summary

| Control ID | Control Name | Status | Risk Level | Notes / Remediation |
|---|---|---|---|---|
| AC-6 | Least Privilege | Partially Implemented | Low | Wildcard permissions reportedly avoided "whenever possible"; no enforcement validation provided. Recommend formal prohibition documentation. |
| AC-6(1) | Authorized Access to Security Functions | Implemented | None | Security-sensitive roles restricted and MFA enforced. |
| AC-6(2) | Non-Privileged Access for Non-Security Functions | **Not Implemented** | **High** | Elevated privileges continuously assigned; recommend just-in-time privilege model. |
| AC-6(3) | Network Access to Privileged Commands | Implemented | None | Bastion host and VPC segmentation in place; CloudTrail logging enabled. |
| AC-6(4) | Separation of Network Domains | Implemented | None | Production, development, and administrative environments segmented via VPCs. |
| AC-6(5) | Restrict Privileged Accounts to Roles | Implemented | None | Root account use prohibited; IAM roles aligned to job responsibilities. |
| AC-6(6) | Privileged Access by Defined Personnel | Implemented | None | Eligibility restricted to Cloud Security and Infrastructure teams. |
| AC-6(7) | Review of Privileged Access | Partially Implemented | Moderate | Annual review may be insufficient; recommend quarterly review cycle. |
| AC-6(8) | Privilege Levels for Code Execution | Implemented | None | Service roles scoped to least privilege; no embedded admin permissions. |
| AC-6(9) | Log Use of Privileged Functions | Implemented | None | CloudTrail and CloudWatch monitoring active for sensitive actions. |
| AC-6(10) | Prevent Privilege Escalation | Implemented | None | Continue periodic review of IAM policies to ensure wildcard restrictions and `iam:PassRole` limitations remain enforced. Validate MFA enforcement and maintain CloudTrail alert monitoring. |

---

## Overall Control Maturity

The AWS environment demonstrates foundational least-privilege practices. Persistent administrative access and annual review cadence introduce residual risk exposure. Overall AC-6 control maturity is assessed as **Moderate**.

---

## Stakeholder Communication

**Subject:** AC-6 Compliance Snapshot — Orion Analytics

Hello Team,

The AC-6 (Least Privilege) assessment has been completed. Most enhancement-level controls are implemented and supported by IAM role segmentation, MFA enforcement, and continuous monitoring through CloudTrail and CloudWatch.

Moderate residual risk was identified in three areas: control language ambiguity regarding wildcard permissions (AC-6), persistent administrative privilege assignments (AC-6(2)), and the current annual privileged access review cadence (AC-6(7)). Recommendations have been documented to strengthen enforcement assurance and review frequency.

Overall AC-6 control maturity is assessed as Moderate, with targeted opportunities for improvement.

— GRC & IAM Analyst, Fabella Terry
