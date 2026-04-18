# Gap Analysis Report: NIST SP 800-53 AC-6 Least Privilege

**Organization:** Orion Analytics
**Assessment Date:** February 2026
**Analyst:** Fabella Terry
**Evidence Collection:** Interview (CISO Susan Waters, IT Manager George Adams) + Testing (AC-6(7))

---

## 1. Assessment Summary

| Control | Name | Status | Likelihood | Impact | Risk Score |
|---|---|---|---|---|---|
| AC-6 | Least Privilege | Partially In Place | 2 | 2 | 4 |
| AC-6(1) | Authorized Access to Security Functions | In Place | 0 | 0 | 0 |
| AC-6(2) | Non-Privileged Access for Non-Security Functions | **Not In Place** | **5** | **5** | **25** |
| AC-6(3) | Network Access to Privileged Commands | In Place | 0 | 0 | 0 |
| AC-6(4) | Separate Processing Domains | In Place | 0 | 0 | 0 |
| AC-6(5) | Restrict Privileged Accounts | In Place | 0 | 0 | 0 |
| AC-6(6) | Privileged Access by Defined Personnel | In Place | 0 | 0 | 0 |
| AC-6(7) | Review of User Privileges | Partially In Place | 2 | 5 | 10 |
| AC-6(8) | Privilege Levels for Code Execution | In Place | 0 | 0 | 0 |
| AC-6(9) | Log Use of Privileged Functions | In Place | 0 | 0 | 0 |
| AC-6(10) | Prevent Privilege Escalation | In Place | 0 | 0 | 0 |

Risk scores calculated per NIST SP 800-30 Rev. 1: **Risk = Likelihood × Impact**

---

## 2. Detailed Findings

---

### AC-6 — Least Privilege (Base Control)
**Status: Partially In Place | Risk Score: 4 (Low)**

**Control Requirement:** Employ the principle of least privilege, allowing only authorized accesses for users (or processes acting on behalf of users) that are necessary to accomplish assigned organizational tasks.

**Finding:** Orion Analytics enforces least privilege using AWS IAM with RBAC policies aligned to documented job functions. IAM policies are scoped to specific services and resources. However, the CISO stated that wildcard permissions are avoided "whenever possible" — this language is conditional and no evidence was provided to validate enforcement. Without documentation or technical controls enforcing a wildcard prohibition, this control cannot be assessed as fully implemented.

**Risk Explanation:** Wildcard permissions are reportedly avoided; however, no enforcement evidence was provided. Moderate risk assigned due to control ambiguity.

**Related Controls:** AC-2, AC-3, AC-5, AC-16, CM-5

---

### AC-6(1) — Authorized Access to Security Functions
**Status: In Place | Risk Score: 0**

**Control Requirement:** Explicitly authorize access to security functions and security-relevant information.

**Finding:** Access to security-sensitive functions — including IAM policy management, CloudTrail configuration, and security group modification — is restricted to designated Security and Cloud Infrastructure personnel. Administrative roles require documented approval and are provisioned through IAM roles with enforced MFA.

**Risk Explanation:** Control is in place. No gaps identified.

---

### AC-6(2) — Non-Privileged Access for Non-Security Functions
**Status: Not In Place | Risk Score: 25 (HIGH)**

**Control Requirement:** Require users with access to security functions or security-relevant information to use non-privileged accounts or roles when accessing non-security functions.

**Finding:** Elevated IAM privileges are **continuously assigned** to administrative personnel. The organization has not implemented a just-in-time (JIT) privilege model, and there is no requirement for administrators to use non-privileged accounts when performing routine non-administrative tasks such as email, collaboration tools, or general system access.

**Threat:** Unauthorized changes to systems — certain users could disrupt critical data at any point in time.

**Vulnerability:** Persistent elevated access without separation means that any compromise of an admin account (e.g., via phishing, malware during routine browsing) immediately yields full administrative access. The attacker does not need to escalate privileges.

**Mitigating Factor:** Only 5 IT employees currently hold elevated access, which limits the scope of exposure.

**Risk Explanation:** This risk can possibly severely damage business operations. The combination of persistent elevated access and no separation of duties creates a high-severity gap.

---

### AC-6(3) — Network Access to Privileged Commands
**Status: In Place | Risk Score: 0**

**Control Requirement:** Authorize network access to privileged commands only for compelling operational needs and document the rationale in the security plan.

**Finding:** Privileged administrative access requires secure authentication and is restricted through IAM policies and VPC-based controls. Production EC2 instances are accessed via bastion host architecture. All API activity is logged in AWS CloudTrail.

**Risk Explanation:** Control is in place. No gaps identified.

---

### AC-6(4) — Separate Processing Domains
**Status: In Place | Risk Score: 0**

**Control Requirement:** Provide separate processing domains to enable finer-grained allocation of user privileges.

**Finding:** The organization implements network segmentation using separate VPCs and subnets for production, development, and administrative environments. Security groups and network ACLs restrict cross-environment access. Access between environments requires documented change approval.

**Risk Explanation:** Control is in place. No gaps identified.

---

### AC-6(5) — Restrict Privileged Accounts
**Status: In Place | Risk Score: 0**

**Control Requirement:** Restrict privileged accounts on the system to organization-defined personnel or roles.

**Finding:** Privileged access is assigned through IAM roles aligned with defined job responsibilities. Direct root account usage is prohibited. Elevated permissions are limited to approved personnel and documented within the Access Control Policy.

**Risk Explanation:** Control is in place. No gaps identified.

---

### AC-6(6) — Privileged Access by Organizationally Defined Personnel
**Status: In Place | Risk Score: 0**

**Control Requirement:** Prohibit privileged access to the system by non-organizational users.

**Finding:** Only members of the Cloud Security and Infrastructure teams are eligible for privileged IAM roles. Eligibility is reviewed annually and requires management approval.

**Risk Explanation:** Control is in place. No gaps identified.

---

### AC-6(7) — Review of User Privileges
**Status: Partially In Place | Risk Score: 10 (Moderate)**
**Assessment Method: Tested**

**Control Requirement:** Review privileges assigned to roles or classes of users at an organization-defined frequency to validate continued need; reassign or remove privileges if no longer appropriate.

**Finding:** Management indicated that privileged IAM role assignments are reviewed **annually**. Reports are generated once per year identifying users with elevated permissions (e.g., AdministratorAccess). However, given the frequency of personnel changes and role transitions, an annual review cycle may not be sufficient to ensure timely removal of unnecessary privileged access.

**Threat:** Unauthorized access — due to frequent personnel and role changes, users may retain access to systems and privileges no longer required for their job responsibilities.

**Mitigating Factor:** Not mitigated. No compensating controls are in place to detect stale access between annual reviews.

**Risk Explanation:** Partially in place. The gap between review cycles leaves a window where unnecessary privileged access persists undetected.

---

### AC-6(8) — Privilege Levels for Code Execution
**Status: In Place | Risk Score: 0**

**Control Requirement:** Prevent defined software from executing at higher privilege levels than the users executing that software.

**Finding:** Applications and services operate using IAM service roles with narrowly scoped permissions. EC2 instances and Lambda functions are configured with least-privileged IAM roles. Administrative permissions are not embedded in application code.

**Risk Explanation:** Control is in place. No gaps identified.

---

### AC-6(9) — Log Use of Privileged Functions
**Status: In Place | Risk Score: 0**

**Control Requirement:** Audit the execution of privileged functions.

**Finding:** All privileged activity is logged via AWS CloudTrail and monitored using CloudWatch. Alerts are configured for sensitive actions such as IAM policy changes, role creation, and privilege escalation attempts.

**Risk Explanation:** Control is in place. No gaps identified.

---

### AC-6(10) — Prevent Privilege Escalation
**Status: In Place | Risk Score: 0**

**Control Requirement:** Prevent non-privileged users from executing privileged functions.

**Finding:** The organization enforces IAM policy restrictions to prevent privilege escalation, including denying wildcard permissions and restricting `iam:PassRole` capabilities. MFA is required for privileged role assumption. CloudTrail alerts monitor suspicious privilege elevation behavior.

**Recommendation:** Continue periodic review of IAM policies to ensure wildcard restrictions and `iam:PassRole` limitations remain enforced. Validate MFA enforcement and maintain CloudTrail alert monitoring.

**Risk Explanation:** Control is in place. No gaps identified.
