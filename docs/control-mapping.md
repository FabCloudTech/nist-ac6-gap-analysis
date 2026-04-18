# Cross-Framework Control Mapping: AC-6 (Orion Analytics Context)

This document maps the AC-6 controls assessed in this project to equivalent controls in other major compliance and security frameworks. This is relevant for cloud environments like Orion Analytics that may be subject to multiple regulatory or contractual requirements alongside NIST.

---

## Mapping Table

| NIST SP 800-53 | CIS Controls v8 | ISO 27001:2022 | SOC 2 (TSC) | AWS Well-Architected |
|---|---|---|---|---|
| AC-6 (Least Privilege) | 6.8 Define RBAC | A.8.2 Privileged Access Rights | CC6.3 | SEC 03 |
| AC-6(1) Security Functions | 6.1 Access Granting Process | A.8.2 Privileged Access Rights | CC6.1 | SEC 03 |
| AC-6(2) Non-Privileged Accounts | 5.4 Restrict Admin Privileges | A.8.2 Privileged Access Rights | CC6.3 | SEC 03 |
| AC-6(3) Network Privileged Commands | 6.3 Disable Dormant Accounts | A.8.18 Use of Privileged Utility Programs | CC6.6 | SEC 07 |
| AC-6(5) Restrict Privileged Accounts | 5.4 Restrict Admin Privileges | A.8.2 Privileged Access Rights | CC6.2 | SEC 03 |
| AC-6(7) Review of Privileges | 6.2 Access Revoking Process | A.8.2 Privileged Access Rights | CC6.2 | SEC 03 |
| AC-6(9) Log Privileged Functions | 8.5 Collect Audit Logs | A.8.15 Logging | CC7.2 | SEC 09 |
| AC-6(10) Prevent Privilege Escalation | 5.4 Restrict Admin Privileges | A.5.15 Access Control | CC6.3 | SEC 03 |

---

## AWS Well-Architected Framework — Security Pillar Alignment

The AWS Well-Architected Framework Security Pillar includes best practices that directly support AC-6 compliance in cloud environments:

| Best Practice | Relevant AC-6 Controls | Orion Analytics Status |
|---|---|---|
| SEC 03: Manage permissions for people and machines | AC-6, AC-6(1), AC-6(2), AC-6(5) | Partial — base IAM in place, no JIT |
| SEC 07: Protect data at rest | AC-6(4) | In Place |
| SEC 08: Protect data in transit | AC-6(3) | In Place |
| SEC 09: Incident response | AC-6(9), AC-6(10) | In Place |

**Gap relevant to AWS WAF:** The absence of JIT privilege access (AC-6(2)) is directly addressed by the AWS Well-Architected best practice of granting least privilege and using temporary credentials. AWS IAM Identity Center with permission sets is the recommended implementation path.

---

## CIS Controls v8 — Key Sub-Controls

| CIS Sub-Control | Description | Maps to |
|---|---|---|
| 5.4 | Restrict administrator privileges to dedicated administrator accounts | AC-6(2), AC-6(5) |
| 6.1 | Establish an access granting process | AC-6 |
| 6.2 | Establish an access revoking process | AC-6(7) |
| 6.8 | Define and maintain role-based access control | AC-6 |

---

## Practical Value for Multi-Framework Environments

For organizations subject to both NIST and other frameworks (e.g., SOC 2 + NIST, or AWS customers pursuing FedRAMP):

- Remediating **AC-6(2)** (the highest-risk finding) simultaneously satisfies CIS 5.4, ISO A.8.2, SOC 2 CC6.3, and AWS WAF SEC 03 — four frameworks addressed with one fix.
- Remediating **AC-6(7)** satisfies CIS 6.2, ISO A.8.2, and SOC 2 CC6.2 as well.

This makes the two open findings the highest-leverage remediation targets from a multi-framework compliance standpoint.
