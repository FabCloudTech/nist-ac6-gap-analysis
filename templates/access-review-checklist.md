# IAM Privilege Access Review Checklist

**Organization:** Orion Analytics
**Review Period:** [Q1 / Q2 / Q3 / Q4] [YEAR]
**Reviewer:** ___________________________
**Date Completed:** ___________________________

*This checklist supports compliance with NIST SP 800-53 AC-6(7): Review of User Privileges.*

---

## Instructions

For each IAM user, role, or group listed, verify that the current access level is still necessary for the individual's job function.

Mark each entry as:
- **RETAIN** — Access is appropriate and necessary for current role
- **MODIFY** — Access should be reduced or changed
- **REVOKE** — Access should be removed (no longer needed, role change, or departed employee)

---

## IAM User Review

| IAM Username | Full Name | Department / Role | Current Permissions / Groups | Business Justification | Last Activity | Decision | Notes |
|---|---|---|---|---|---|---|---|
| | | | | | | | |
| | | | | | | | |

---

## Privileged Role / Admin Account Review

List all users with administrator-level access, PowerUser policies, or AdministratorAccess policy attachments:

| IAM Username | Privilege Level | Justified by Role? | Last Used | MFA Enabled? | Decision |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |

---

## Service Account and Role Review

| Role / Service Account Name | Used By (System / Application) | Permissions Scoped? | Last Active | Decision |
|---|---|---|---|---|
| | | | | |
| | | | | |

---

## Review Checklist

- [ ] All IAM users compared against current employee roster (HR-confirmed)
- [ ] All departed employees identified — access revocation confirmed or submitted
- [ ] All users who changed roles reviewed for privilege creep
- [ ] All AdministratorAccess policy attachments have documented business justification
- [ ] All service accounts and Lambda execution roles reviewed for scope
- [ ] Any accounts with no activity in 90+ days flagged for review
- [ ] MFA enabled on all privileged accounts
- [ ] MODIFY and REVOKE decisions submitted to Cloud Security team for action

---

## Actions Required

| IAM User / Role | Action | Reason | Assigned To | Due Date | Completed |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |

---

## Sign-Off

**Reviewer Signature:** ___________________________ **Date:** ___________

**Security Review Signature:** ___________________________ **Date:** ___________

---

*Retain completed checklists for a minimum of 3 years per records retention policy.*
*Reviews conducted per AC-6(7) quarterly schedule.*
