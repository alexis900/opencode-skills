# Severity, confidence and scoring

Two independent axes, never merged:

- **Severity**: how bad the impact is if the issue is real. CVSS 4.0 plus business context.
- **Confidence**: how sure you are that it is real. Confirmed, Probable, Potential, Discarded.

A CRITICAL/Probable finding is a warning. A HIGH/Confirmed finding is an incident. Never present a
hypothesis as a confirmed vulnerability, and never raise severity to make a report look serious.

## 1. Severity bands

| Band | Meaning | Typical example |
|---|---|---|
| CRITICAL | Direct, unauthenticated or single-request takeover of accounts, tenants or infrastructure; mass data exposure | Auth bypass on the tenant boundary; RCE from an unauthenticated endpoint |
| HIGH | Serious compromise requiring a normal account or a specific but reachable precondition | Object-level authorization missing on cross-tenant reads; SQL injection behind login |
| MEDIUM | Meaningful impact with constraints, or a weak control that enables a chain | Stored XSS limited to self-view; missing rate limit on reset; session not rotated after MFA |
| LOW | Limited impact, defense-in-depth gap, or exploitation requiring unlikely conditions | Verbose errors without secrets; missing cookie attribute on a non-sensitive cookie |
| INFO | Observation, hardening opportunity, or non-exploitable design concern | Outdated but unaffected dependency; missing CSP report-only |

Severity is about impact, not about effort to fix, and not about how interesting the bug is.

## 2. CVSS 4.0 use

Use the FIRST CVSS 4.0 specification and calculator. Practical rules:

- Score the **Base** metrics from the finding as described, then adjust with **Threat** (Exploit
  Maturity) only when there is real evidence, and with **Environmental** metrics for the deployment
  (mitigating controls actually present, data classification).
- Record the vector string next to the score (`CVSS:4.0/AV:N/AC:L/...`). A score without a vector is
  not verifiable.
- Do not invent metric values to reach a band. If the impact is conditional, model the condition.
- When CVSS and business context disagree, keep both: "CVSS 6.9 (Medium), business impact HIGH
  because the affected tenant is the payment boundary", with justification.
- CVSS is not applicable to: missing defense-in-depth controls with no demonstrated impact, policy
  or documentation gaps, and findings whose impact depends on an unverified chain. Use the bands and
  say why no vector was assigned.

## 3. Confidence

| Level | Definition | Required evidence |
|---|---|---|
| Confirmed | Reproduced, or the code path is unambiguous with no mitigating control on any layer | Source-to-sink trace + reproduction or complete control analysis |
| Probable | Reachable path found, no mitigating control identified, but reproduction was not possible | Trace + explicit statement of what could not be run |
| Potential | Suspicious pattern, incomplete information, or a precondition that may not hold in production | Pattern + what would confirm or refute it |
| Discarded | Investigated and refuted | Why it was refuted, kept for the record |

Rules:

- Cannot run the app? Then nothing is "Confirmed" unless the defect is purely structural (for
  example, a hardcoded secret committed to the repository, or authorization decided by a client
  header).
- Missing configuration is not proof of exploitability; a deployment default may mitigate it. Mark
  *Probable* until the effective configuration is observed.
- Never downgrade confidence to avoid an uncomfortable conversation, and never upgrade it because
  "it is probably exploitable".

## 4. Anti-inflation

Do not:

- Attach CVSS vectors to informational observations.
- Count the same root cause as several findings to inflate the total.
- Score a finding HIGH because a CVE exists for an older version, without checking the affected code
  path.
- Present an unreachable sink, dead code, test-only code or an admin-only path as remotely
  exploitable.
- Label a review "pentest" or "verified exploit" when only static analysis was performed.

Do:

- Report the number of findings investigated and discarded. It shows the analysis had depth.
- Separate root cause from manifestations: one finding, many affected endpoints, listed.
- State the fix that reduces risk the most, even if the finding is LOW.

## 5. Scoring block per finding

```text
Severity:      HIGH
CVSS 4.0:      8.3  CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N
Business:      Cross-tenant read of customer records
Confidence:    Probable (path traced; reproduction blocked by no local database)
Override:      none
SLA target:    7 days from approval
```

SLA targets are suggestions unless the project defines its own: CRITICAL 24-72 h, HIGH 7 days,
MEDIUM 30 days, LOW next planned maintenance, INFO backlog.

## 6. When business context overrides

Document the reason in the finding, not in a footnote: regulatory scope, contractual obligation,
data classification, blast radius across tenants, or a control that is load-bearing for several
other findings. An override without a stated reason is inflation.
