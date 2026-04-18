# Risk Methodology: NIST SP 800-30 Rev. 1

This project uses the risk scoring framework from **NIST SP 800-30 Rev. 1 (Guide for Conducting Risk Assessments)** to quantify the risk associated with each control gap identified in the AC-6 assessment.

## Risk Formula

**Risk Score = Likelihood × Impact**

Both likelihood and impact are scored using NIST-defined scales. The resulting product represents quantified risk, which maps to a qualitative risk level (High, Moderate, Low).

---

## Likelihood Scale

### Adversarial Threats (e.g., external attacker, malicious insider)

| Score | Description |
|---|---|
| 10 | Adversary is almost certain to initiate the threat event |
| 8 | Adversary is highly likely to initiate the threat event |
| 5 | Adversary is somewhat likely to initiate the threat event |
| 2 | Adversary is unlikely to initiate the threat event |
| 0 | Adversary is highly unlikely to initiate the threat event |

### Non-Adversarial Threats (e.g., natural disasters, accidental misconfiguration)

| Score | Description |
|---|---|
| 10 | Almost certain to occur (100+ times per year) |
| 8 | Highly likely to occur (10–100 times per year) |
| 5 | Somewhat likely to occur (1–10 times per year) |
| 2 | Unlikely to occur (less than once per year) |
| 0 | Highly unlikely to occur (less than once every 10 years) |

---

## Impact Scale

| Score | Description |
|---|---|
| 10 | Catastrophic — severe operational disruption, major financial loss, or significant harm to individuals |
| 8 | Severe — major degradation of mission capability or significant damage to assets |
| 5 | Moderate — noticeable operational disruption or financial impact |
| 2 | Minor — limited operational impact with minimal financial loss |
| 0 | Negligible — minimal or no measurable effect on operations or assets |

---

## Risk Matrix

| | Impact 0 | Impact 2 | Impact 5 | Impact 8 | Impact 10 |
|---|---|---|---|---|---|
| **Likelihood 10** | 0 | 20 | 50 | 80 | 100 |
| **Likelihood 8** | 0 | 16 | 40 | 64 | 80 |
| **Likelihood 5** | 0 | 10 | 25 | 40 | 50 |
| **Likelihood 2** | 0 | 4 | 10 | 16 | 20 |
| **Likelihood 0** | 0 | 0 | 0 | 0 | 0 |

---

## Risk Legend

| Level | Score Range | Description |
|---|---|---|
| **High** | Upper range (e.g., 25–100) | Requires immediate remediation; significant potential for operational damage |
| **Moderate** | Mid range (e.g., 10–20) | Requires planned remediation; notable risk exposure |
| **Low** | Lower range (e.g., 1–9) | Monitor and address; limited risk exposure |
| **None** | 0 | Control is in place; no residual risk identified |

---

## How Risk Was Applied in This Assessment

| Control | Threat Type | Likelihood Rationale | Impact Rationale |
|---|---|---|---|
| AC-6 | Non-adversarial | Unlikely (2) — wildcard use is stated to be avoided, but unvalidated | Minor (2) — ambiguity rather than confirmed exposure |
| AC-6(2) | Adversarial | Somewhat likely (5) — persistent admin access is a known attack surface | Moderate (5) — compromise could damage business operations |
| AC-6(7) | Non-adversarial | Unlikely (2) — role changes happen but full exploitation is uncertain | Moderate (5) — stale access could result in unauthorized data exposure |
