# Audit process, agents and remediation lifecycle

The operating manual for `security-engineering`. It defines what you may do, who does what, and the
gates between phases. If a request conflicts with this file, the stricter rule wins.

## 1. Authorization contract

Before any active step, establish in writing:

| Item | Required content |
|---|---|
| Target | Repository, commit SHA, branch, environment, URLs or hosts |
| Allowed actions | Static only / build and test locally / authorized dynamic testing |
| Window | Start and end, timezone |
| Data handling | What may be captured, where it is stored, what must be redacted |
| Stop conditions | Who to contact, what halts the engagement (e.g. real user data found) |
| Prohibited | Production writes, load tests, social engineering, third-party systems |

Defaults when unspecified: **static analysis only**, no code execution against shared environments,
no traffic to non-local endpoints, no changes to the audited repository, no installs.

Never assume that "read the code" authorizes running the application, sending requests, fuzzing,
brute forcing or touching a database.

## 2. Phases and gates

| Phase | Output | Gate |
|---|---|---|
| 0. Intake | Scope record, commit SHA, mode | User confirms scope |
| 1. Map | Component and boundary map, entry-point inventory | Coverage plan agreed |
| 2. Review | Candidate findings with evidence | Adversarial review done |
| 3. Classify | Severity, confidence, CWE/ASVS, fix effort | Refutation passed |
| 4. Report | `templates/audit-report.md` + findings | User reads the report |
| 5. Plan | `templates/remediation-plan.md` | User approves the plan |
| 6. Implement | Diff, tests | User authorizes the change |
| 7. Verify | Re-test evidence, residual risk | Finding closed or reopened |

Phases 0-4 never modify the target. Phase 6 is the first phase allowed to write code, and only with
explicit approval for that specific finding set.

## 3. Agent roles

Use subagents when the codebase is large enough that one pass would be shallow, or when independent
review adds value. Each role is a **prompt contract**, not a persistent agent: give it the scope
record, its remit and its deliverable, and require read-only behavior.

| Role | Remit | Deliverable | Must not |
|---|---|---|---|
| Security Architect | Components, boundaries, data flows, threat model, design flaws | Boundary map + threat table | Audit line-level code |
| Application Security | Business logic, endpoints, validation, injection, browser and API risks | Candidate findings with paths | Score severity alone |
| Identity Security | Authentication, sessions, MFA, OAuth 2.0/OIDC, recovery, account linking | Identity findings and abuse cases | Test against real accounts |
| Infrastructure Security | Deployment, network, containers, secrets, TLS, backups, CI/CD | Config findings with evidence | Touch live infrastructure |
| Database Security | Schema, grants, RLS, isolation, transactions, migrations | DB findings + query evidence | Run writes or migrations |
| Dependency Security | Lockfiles, advisories, provenance, build scripts, unpinned artifacts | Dependency inventory + risk notes | Bulk-upgrade anything |
| Testing Engineer | Missing tests, negative tests, reproduction harness | Test gap list + proposed tests | Modify the repository without approval |
| Adversarial Reviewer | Refute every candidate finding; find false positives | Verdict per finding: upheld / downgraded / discarded | Add new scope |

Selection rules:

- Small service: Application Security, plus Identity or Database if present.
- Identity product: add Identity Security and Adversarial Reviewer.
- Deployed system: add Infrastructure Security; add Database Security when a database is in scope.
- Always run Adversarial Reviewer before publishing findings above LOW.

The Adversarial Reviewer is not a second opinion that agrees. Its job is to break the finding:

1. Is the source actually attacker-controlled, or internal/trusted?
2. Is the sink reachable through a real request path, including middleware and routing?
3. Is an equivalent control enforced elsewhere (gateway, ORM, policy layer, framework default)?
4. Is the code path live, or dead, feature-flagged off or test-only?
5. Does the exploitation scenario require a precondition that already implies higher privilege?
6. Is the described impact the actual impact, or a chain of assumptions?

If any answer is unknown, the finding becomes *probable* or *potential*, never *confirmed*.

## 4. Evidence standard

Minimum evidence for a confirmed finding:

- Commit SHA and file with line range.
- The relevant code, redacted, quoted narrowly.
- Data path: entry point, validation or authorization points, sink.
- Preconditions: role, tenant, configuration, feature flag, version.
- Reproduction: exact steps and observed result, or an explicit "static only".
- What was checked and found correct nearby (shows the analysis was not superficial).

Do not paste secrets, tokens, session identifiers, personal data or weaponized payloads. Describe
them.

## 5. Remediation lifecycle

1. **Detect.** Finding recorded with ID and evidence.
2. **Investigate.** Confirm scope: which endpoints, tenants, versions and deployments are affected.
3. **Collect evidence.** Preserve before-state; keep the reproduction deterministic.
4. **Reproduce** when the environment allows; otherwise document why not.
5. **Classify.** Severity, confidence, CWE, ASVS reference.
6. **Propose the fix.** Minimal correct change, plus the safer design if the minimal change is a
   patch over a structural flaw. Name alternatives and trade-offs.
7. **Assess regressions.** Compatibility, migrations, performance, observability, fail-closed
   behavior under error.
8. **Request approval** for the specific plan. Silence is not approval.
9. **Implement** only what was approved.
10. **Run tests**: the new regression test, the surrounding suites, linters and any security checks
    the project defines.
11. **Review the diff**: scope creep, removed checks, weakened validation, new error leakage.
12. **Verify the finding is no longer reproducible**, and state residual risk.

Never, without explicit authorization: commit, push, merge, open or close issues, tag, release,
change protected branches, run destructive tests, rotate credentials or alter production data.

## 6. Stop and escalate

Stop the engagement and report immediately when you find: live credentials or private keys in the
repository, evidence of active compromise, real personal data exposed, a vulnerability that is
already being exploited, or a finding whose fix requires urgent production action. Do not continue
the audit as if nothing happened, and do not attempt the fix yourself.
