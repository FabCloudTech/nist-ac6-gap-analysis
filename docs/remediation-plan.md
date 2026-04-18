# Remediation Plan: Orion Analytics — AC-6 Findings

**Based on:** AC-6 Gap Analysis (February 2026)
**Analyst:** Fabella Terry

---

## P0 — Immediate Priority

### Finding: AC-6(2) — No Separation of Privileged and Non-Privileged Accounts
**Risk Score: 25 (High)**

**Problem:** Elevated IAM privileges are continuously assigned to the 5 members of IT staff with admin access. There is no requirement to use non-privileged accounts for non-administrative tasks such as email, browsing, or routine work.

**Remediation Steps:**

1. **Implement Just-in-Time (JIT) privilege model**
   - Use AWS IAM Identity Center (SSO) or temporary credential vending to grant elevated access on-demand for defined task windows
   - Access requests should include justification, duration, and approver

2. **Create non-privileged accounts for all admin staff**
   - Provision standard IAM or IAM Identity Center accounts for daily use
   - Enforce that admin accounts are not used for non-security functions

3. **Update Access Control Policy**
   - Formally document the separation requirement
   - Define which functions qualify as "security functions" requiring elevated access

4. **Train IT staff**
   - Communicate the policy change and rationale
   - Provide guidance on when to assume elevated roles vs. operate as standard user

**Target Timeline:** 30 days
**Owner:** CISO / Cloud Security Team

---

## P1 — Address Within 60 Days

### Finding: AC-6(7) — Annual Privilege Review Cadence Insufficient
**Risk Score: 10 (Moderate)**

**Problem:** IAM role assignment reviews are conducted annually. Given role changes and personnel transitions, access that is no longer required may persist for up to 11 months before being caught.

**Remediation Steps:**

1. **Move to quarterly access reviews**
   - Schedule reviews in January, April, July, and October
   - Assign a named owner responsible for each review cycle

2. **Automate reporting**
   - Use AWS IAM Access Analyzer and AWS Config rules to generate role assignment reports automatically
   - Configure alerts for accounts that have not been used in 90+ days

3. **Implement offboarding procedure**
   - Add immediate IAM access revocation as a step in the HR offboarding process
   - Do not wait for the next scheduled review for terminated employees

4. **Document review results**
   - Maintain a record of each access review including what was reviewed, what was changed, and who approved

**Target Timeline:** 60 days
**Owner:** IT Manager / Security Team

---

## P2 — Address Within 90 Days

### Finding: AC-6 (Base) — Wildcard Permission Controls Not Validated
**Risk Score: 4 (Low)**

**Problem:** The CISO stated wildcard permissions are avoided "whenever possible," but no enforcement documentation or technical validation was provided during the assessment.

**Remediation Steps:**

1. **Deploy AWS IAM Access Analyzer**
   - Enable Access Analyzer to continuously flag overly permissive policies
   - Set up findings alerts in CloudWatch

2. **Formalize wildcard prohibition policy**
   - Document a written policy explicitly prohibiting `*:*` and broad resource wildcards in IAM policies
   - Include exceptions process for any justified use

3. **Conduct one-time policy audit**
   - Review all current IAM policies for wildcard usage
   - Remediate any violations found

**Target Timeline:** 90 days
**Owner:** Cloud Security Team

---

## Summary Tracker

| Finding | Control | Risk | Action | Owner | Due | Status |
|---|---|---|---|---|---|---|
| No privilege separation | AC-6(2) | High (25) | Implement JIT model | CISO | 30 days | Open |
| Annual review insufficient | AC-6(7) | Moderate (10) | Move to quarterly | IT Manager | 60 days | Open |
| Wildcard policy not validated | AC-6 | Low (4) | Deploy IAM Analyzer + document policy | Cloud Security | 90 days | Open |
