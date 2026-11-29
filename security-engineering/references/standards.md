# Standards and references

Cite standards with their version, and use each for what it is actually for. A list of links is not
a methodology; this table states the contribution and the moment to reach for it.

| Standard | Current reference | What it gives you | Use it when | It does not |
|---|---|---|---|---|
| OWASP ASVS | 5.0.0 (May 2025) | Verifiable requirements per security domain, with three assurance levels | You need coverage that can be checked requirement by requirement, or an audit structure | Prove a system is secure; replace threat modeling |
| OWASP Top 10 | 2025 edition | Awareness and prioritization of the most common web risk categories | Framing a report for stakeholders, or sanity-checking coverage | Serve as a test plan or a complete checklist |
| OWASP API Security Top 10 | 2023 edition | API-specific risk lens: object-level authorization, property-level authorization, inventory, resource consumption, unsafe consumption | Reviewing or designing an API | Cover browser or infrastructure risks |
| OWASP WSTG | Web Security Testing Guide (4.2 stable line) | Concrete test cases per area | Planning the checks behind a finding | Certify results on its own |
| OWASP Cheat Sheets | Per topic | Implementation recipes for specific controls | Writing the fix after the finding is confirmed | Substitute for reading the framework's own security docs |
| CWE | Top 25 (2025 edition), individual entries | Weakness taxonomy and root-cause vocabulary | Naming a finding, grouping findings by root cause | Express impact or exploitability |
| CVSS | 4.0 (FIRST) | Severity scoring with base, threat and environmental metrics | Assigning severity with a reproducible vector | Measure business risk or replace judgment |
| NIST SSDF | SP 800-218 (with SP 800-218A for generative AI) | Process practices for secure development across the lifecycle | Reviewing the engineering process, CI and release controls | Audit a specific code path |
| NIST CSF | 2.0 | Organizational governance: govern, identify, protect, detect, respond, recover | Positioning technical findings in an organizational program | Provide implementation detail |
| RustSec advisory database / `cargo audit` / `cargo deny` | Current database | Known vulnerable crates, license and source policy | Any Rust dependency review | Detect logic flaws in your code |
| Rust security guidance | Secure coding guidelines, `unsafe` code guidelines, `secrecy`/`zeroize` docs | Language-specific pitfalls and idioms | Reviewing or writing Rust | Cover architecture |
| Framework security docs | The framework's own security chapter (Django, Rails, Axum/Tower, Express/helmet, Spring Security) | Defaults, escaping rules and configuration traps | Reviewing a framework-specific control | Generalize to another framework |

## Citation rules

- Write the version next to the identifier: `ASVS v5.0.0-1.2.5`, `CWE-639`, `CVSS 4.0`, `CWE Top 25
  (2025)`.
- Requirement identifiers are version-specific. Never cite an identifier from memory without the
  version, and never paraphrase a requirement as if quoting it.
- Do not attach a standard to a finding when it is only vaguely related; it reads as padding and
  undermines the credible references.
- When a standard and the project's own policy disagree, the project's policy wins if it is stricter;
  otherwise record the discrepancy as a finding.

## Freshness

These editions change. Before relying on a version-sensitive claim in a report, confirm the current
edition of ASVS, the OWASP Top 10 and the CWE Top 25, and state the edition you used. If you cannot
confirm it, cite the domain instead of a number.

## Mapping findings to standards

| Finding type | Useful mapping |
|---|---|
| Missing object-level authorization | CWE-639 / CWE-862, API1:2023, ASVS authorization chapter |
| Broken authentication or session | CWE-287 / CWE-384, API2:2023, ASVS authentication chapter |
| Injection | CWE-89 / CWE-78 / CWE-94, A03 (as applicable), ASVS encoding and injection requirements |
| SSRF | CWE-918, API7:2023 |
| Secret exposure | CWE-798 / CWE-522 |
| Dependency risk | CWE-1104, SSDF PW.4 |
| Missing audit trail | CWE-778, ASVS logging requirements |
| Race condition in business logic | CWE-362 / CWE-367, API6:2023 |
| Infrastructure misconfiguration | CWE-16, CIS Benchmarks for the specific product |

A mapping is a pointer, not an argument. The evidence and the impact statement carry the finding.
