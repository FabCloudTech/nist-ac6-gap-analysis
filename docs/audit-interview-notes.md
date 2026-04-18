# Audit Interview Notes: CISO / IT Manager

**Organization:** Orion Analytics
**Interviewees:** Susan Waters (CISO), George Adams (IT Manager)
**Date:** 02/17/2026
**Interviewer:** Fabella Terry
**Control Family:** AC-6 — Least Privilege (NIST SP 800-53 Rev. 5)

---

## AC-6 — Least Privilege

**Q:** How does the organization enforce the principle of least privilege across systems and applications?

**A:** Orion Analytics enforces least privilege using AWS Identity and Access Management (IAM). Access to AWS resources is provisioned through role-based access control (RBAC) policies aligned with documented job functions. IAM policies are scoped to specific services and resources, avoiding wildcard permissions whenever possible. Access is granted only after documented approval and reviewed quarterly to ensure continued necessity.

**Analyst Note:** "Whenever possible" is non-committal language. No enforcement documentation or IAM policy evidence was provided. Disposition: **Partially In Place.**

---

## AC-6(1) — Authorized Access to Security Functions

**Q:** How is authorization formally approved and documented for personnel requiring access to security-relevant information?

**A:** Access to security-sensitive functions (e.g., IAM policy management, CloudTrail configuration, security group modification) is restricted to designated Security and Cloud Infrastructure personnel. Administrative roles require documented approval and are provisioned through IAM roles with enforced multi-factor authentication (MFA).

**Analyst Note:** Control is substantiated. MFA enforcement and role-based restriction in place. Disposition: **In Place.**

---

## AC-6(2) — Non-Privileged Access for Non-Security Functions

**Q:** How does the organization prevent privileged accounts from being used for non-administrative tasks?

**A:** Elevated IAM privileges are continuously assigned to administrative personnel.

**Analyst Note:** The response confirms the absence of separation. Persistent elevated access with no just-in-time model and no requirement for non-privileged accounts for routine work. This is a direct control gap. Disposition: **Not In Place.**

---

## AC-6(3) — Network Access to Privileged Commands

**Q:** Is authenticated network access required before executing privileged commands? If so, how is privileged command execution logged, monitored, and reviewed?

**A:** Privileged administrative access requires secure authentication and is restricted through IAM policies and VPC-based controls. Access to sensitive resources (e.g., production EC2 instances) is limited via security groups and bastion host architecture. All API activity is logged in AWS CloudTrail.

**Analyst Note:** Bastion host architecture and CloudTrail logging support this control. Disposition: **In Place.**

---

## AC-6(4) — Separate Processing Domains

**Q:** Do you separate network domains between departments/teams within the organization so that only specific users have access to that data?

**A:** The organization implements network segmentation using separate VPCs and subnets for production, development, and administrative environments. Security groups and network ACLs restrict cross-environment access. Access between environments requires documented change approval.

**Analyst Note:** VPC segmentation with documented change approval is sufficient. Disposition: **In Place.**

---

## AC-6(5) — Restrict Privileged Accounts to Specific Roles

**Q:** How are privileged accounts limited to authorized personnel? And what mechanisms ensure that role-based permissions align with documented job responsibilities?

**A:** Privileged access is assigned through IAM roles aligned with defined job responsibilities. Direct root account usage is prohibited. Elevated permissions are limited to approved personnel and documented within the Access Control Policy.

**Analyst Note:** Root account prohibition and role-aligned IAM assignments substantiate this control. Disposition: **In Place.**

---

## AC-6(6) — Privileged Access by Organizationally Defined Personnel

**Q:** What criteria determine who qualifies for privileged access?

**A:** Only members of the Cloud Security and Infrastructure teams are eligible for privileged IAM roles. Eligibility is reviewed annually and requires management approval.

**Analyst Note:** Criteria are defined and limited to specific teams. Disposition: **In Place.**

---

## AC-6(7) — Review of Privileged Access

**Q:** How frequently are privileged accounts reviewed for appropriateness? And who is responsible for conducting and approving these access reviews?

**A:** IAM role assignments are reviewed annually. Reports are generated listing all users and roles with elevated permissions (e.g., AdministratorAccess).

**Analyst Note:** Annual review is documented and conducted, but given the frequency of personnel changes and role transitions, this cadence may be insufficient. Access no longer needed could persist for up to 11 months undetected. Assessment method: **Tested.** Disposition: **Partially In Place.**

---

## AC-6(8) — Privilege Levels for Code Execution

**Q:** How does the organization ensure that software and applications execute using the lowest level of privilege necessary? Are elevated execution rights restricted and monitored?

**A:** Applications and services operate using IAM service roles with narrowly scoped permissions. EC2 instances and Lambda functions are configured with least-privileged IAM roles. Administrative permissions are not embedded in application code.

**Analyst Note:** Scoped IAM service roles for EC2 and Lambda with no embedded admin permissions. Disposition: **In Place.**

---

## AC-6(9) — Log Use of Privileged Functions

**Q:** Are actions performed using privileged accounts logged and retained? What monitoring mechanisms are in place to detect suspicious or unauthorized privileged activity?

**A:** All privileged activity is logged via AWS CloudTrail and monitored using CloudWatch. Alerts are configured for sensitive actions such as IAM policy changes, role creation, or privilege escalation attempts.

**Analyst Note:** CloudTrail + CloudWatch alerting on sensitive IAM actions is a strong implementation. Disposition: **In Place.**

---

## AC-6(10) — Prevent Privilege Escalation

**Q:** What safeguards exist to detect and prevent unauthorized privilege escalation? How does the organization mitigate risks associated with privilege misuse or role abuse?

**A:** The organization enforces IAM policy restrictions to prevent privilege escalation, including denying wildcard permissions and restricting `iam:PassRole` capabilities. MFA is required for privileged role assumption. CloudTrail alerts monitor suspicious privilege elevation behavior.

**Analyst Note:** `iam:PassRole` restriction and MFA for role assumption are strong technical controls. Periodic validation recommended. Disposition: **In Place.**
