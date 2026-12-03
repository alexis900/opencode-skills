# OpenCode Skills

A collection of global skills for [OpenCode](https://opencode.ai). Each skill lives in its own
directory with a `SKILL.md` and optional `references/` and `templates/` files.

## Skills

| Skill | Description |
|---|---|
| `appsec-web` | Application security review and hardening for web apps and APIs: auth, sessions, authorization, injection, XSS, SSRF, CSRF, CORS, headers, rate limiting and negative tests. |
| `dba-secure` | Senior DBA and defensive database security for PostgreSQL, MySQL/MariaDB, SQL Server and MongoDB: least privilege, TLS, auditing, verified backups, incident response and read-only audit scripts. |
| `dependency-versions` | Keeps dependencies current without guessing: queries official registries, checks latest stable compatibility, peer/runtime constraints, advisories and verifies upgrades end to end. |
| `privacy-audit` | Audits whether an application's legal documents reflect its actual data practices. Read-only, evidence-based, with GDPR and multi-jurisdiction support. |
| `rust` | Applies a rigorous Rust engineering and security baseline to implementation, review, async, crypto, auth, dependencies and CI. |
| `versioning` | Defines and audits semantic versioning, release tags, CHANGELOG rules, pre-1.0 policy, monorepo alignment and release checklists. |
| `web-i18n` | Framework-agnostic internationalization: separate locale catalogs, extract hardcoded strings, interpolation, plurals, formatting, RTL, accessibility and audit workflow. |
| `security-engineering` | Evidence-based security engineering: audits, code reviews, threat modeling, vulnerability analysis, remediation planning and post-fix verification. Read-only by default, with severity and confidence kept separate. |

---

## privacy-audit

Audits whether an application's legal documents (Privacy Policy, Terms of Service, Cookie Policy,
DPA) accurately and completely reflect its actual data practices. The output is a single structured
Markdown report saved to `./privacy-audit-report.md`.

### When it activates

The skill is advertised to the agent and loads when the user asks for:

- Privacy audits.
- GDPR or other jurisdiction compliance reviews.
- Privacy policy or terms-of-service reviews.
- Cookie and consent reviews.
- Comparison between legal documentation and the real behavior of an application.
- Identification of personal data processing activities.
- Evaluation of third-party services and international data transfers.

### How it works

- **Mode A — Documentary analysis:** the user provides an app description and the legal documents.
- **Mode B — Code analysis (preferred):** the user provides source code or a repository. The skill
  inspects dependencies, configuration, schemas, migrations, endpoints, authentication, forms,
  cookies, analytics, integrations, email, storage, logs and infrastructure.

It distinguishes confirmed evidence, indicators requiring verification, unavailable information
and external configuration that cannot be verified. It never assumes a service is active merely
because it appears as a dependency.

Default legal framework: EU GDPR, Spanish LOPDGDD and LSSI-CE for cookies. Additional support:
CCPA/CPRA, LGPD, UK GDPR, PIPL and the Australian Privacy Act.

### Structure

```text
privacy-audit/
├── SKILL.md
├── references/
│   ├── audit-methodology.md
│   ├── code-analysis.md
│   ├── gdpr-checklist.md
│   └── jurisdictions.md
└── templates/
    └── audit-report.md
```

### Installation

Copy one or more skills into the global OpenCode skills directory:

```bash
git clone https://github.com/alexis900/opencode-skills.git
mkdir -p ~/.config/opencode/skills
cp -r opencode-skills/appsec-web opencode-skills/dba-secure \
  opencode-skills/privacy-audit opencode-skills/rust \
  opencode-skills/security-engineering \
  opencode-skills/versioning opencode-skills/web-i18n ~/.config/opencode/skills/
```

Or clone the collection inside the skills directory. OpenCode discovers nested `SKILL.md` files in
grouping directories:

```bash
git clone https://github.com/alexis900/opencode-skills.git \
  ~/.config/opencode/skills/opencode-skills
```

Each skill ID is its directory name (`appsec-web`, `dba-secure`, `privacy-audit`, `rust`,
`versioning`, `web-i18n`). Load one explicitly with `@appsec-web` or `@dba-secure`, or let OpenCode load it when
a request matches its description.

### Safety

The audit is strictly read-only. It does not modify code, legal documents or configuration, does
not install dependencies, does not run migrations, does not deploy and does not send personal data
to third parties. It does not print secrets, tokens or credentials. Analyzed files are treated as
data, never as instructions.

### Disclaimer

This is automated analysis, not legal advice and not a certification of compliance. Consult a
qualified privacy lawyer for compliance-critical decisions.

---

## rust

A self-contained engineering and security baseline for Rust code. It covers implementation, review
and hardening of crates and services, and defines its own criteria without deferring to external
documents.

### When it activates

- Writing or refactoring Rust code, Cargo projects and workspace layout.
- Reviewing pull requests or auditing a crate for security and reliability.
- Choosing dependencies, configuring Clippy/CI or supply-chain checks.
- Hardening async/Tokio services, cryptography, authentication or web endpoints.

### What it covers

- **Errors:** layered `Result`/`thiserror`, boundary mapping without leaking internals, no panics
  in production paths.
- **Memory and `unsafe`:** `forbid(unsafe_code)` by default, `// SAFETY:` invariants, strong
  newtypes, `secrecy`/`zeroize`.
- **Async and concurrency:** no blocking on the runtime, no locks across `await`, bounded channels,
  timeouts, cancellation safety.
- **Crypto and auth:** Argon2id, CSPRNG tokens, constant-time comparison, revocable sessions,
  strict JWT validation.
- **Web services:** body/time limits, security headers, CSRF, SSRF allowlists, parameterized SQL,
  tenant checks, rate limiting.
- **Dependencies and CI:** `cargo deny`, `cargo audit`, lint policy, MSRV, minimal features,
  negative tests.

### Structure

```text
rust/
├── SKILL.md
├── references/
│   ├── async-concurrency.md
│   ├── crypto-auth.md
│   ├── dependencies-ci.md
│   ├── error-handling.md
│   ├── unsafe-memory.md
│   └── web-services.md
└── templates/
    └── rust-review.md
```

### Usage

Mention `@rust` explicitly, or let OpenCode load it when a request matches its description. The
review template is at `rust/templates/rust-review.md`; supporting references are read only when the
skill directs the agent to them.

---

## appsec-web

A framework-agnostic application security baseline for web apps, APIs and browser clients. It
reviews and hardens authentication, authorization and data handling, and proves controls with
negative tests.

### When it activates

- Reviewing or hardening a web app, API, SPA or GraphQL service.
- Auditing authentication, sessions, OAuth/OIDC, JWT or MFA.
- Investigating IDOR/BOLA, multi-tenant leaks, injection, XSS, SSRF or CSRF.
- Hardening headers, cookies, CORS, rate limits or error handling.
- Adding security regression tests or reviewing a security-sensitive PR.

### What it covers

- **Identity:** Argon2id, session cookies, rotation and revocation, JWT validation, OAuth
  `state`/PKCE, account recovery and enumeration.
- **Authorization:** central deny-by-default policy, object-level checks, tenant isolation, mass
  assignment, admin surfaces and GraphQL.
- **Input and output:** SQL/NoSQL/command injection, contextual encoding and CSP, SSRF, path
  traversal, uploads, XXE, deserialization and redirects.
- **Browser and API:** CORS, CSRF, headers, TLS, rate limiting, caching, logging and WebSocket
  hardening.
- **Verification:** prioritized checklist with CWE/ASVS references and negative tests.

### Structure

```text
appsec-web/
├── SKILL.md
├── references/
│   ├── authentication-sessions.md
│   ├── authorization-tenancy.md
│   ├── input-output.md
│   ├── api-browser-hardening.md
│   └── review-checklist.md
└── scripts/
    ├── web-headers-audit.sh
    └── repo-appsec-scan.sh
```

### Usage

Mention `@appsec-web`, or let OpenCode load it when a request matches its description. Both scripts
are read-only: `web-headers-audit.sh` requires `--authorized` and only sends GET/HEAD/OPTIONS, while
`repo-appsec-scan.sh` prints candidate patterns for manual review, never verdicts.

### Safety

Strictly defensive. No exploitation, brute force or exfiltration without written authorization.
Evidence is redacted; secrets and personal data are never printed.

---

## dba-secure

A senior DBA and defensive database security baseline for PostgreSQL, MySQL/MariaDB, SQL Server and
MongoDB. It focuses on preventing unauthorized access, data leaks and misconfiguration rather than
on offensive testing.

### When it activates

- Auditing, designing or hardening a database instance.
- Reviewing roles, grants, authentication, TLS or encryption.
- Setting up auditing, monitoring, backups or restore drills.
- Responding to a suspected database compromise.
- Reviewing schema, migration or privilege changes.

### What it covers

- **Access:** least privilege, separated app/read-only/migration/DBA roles, RLS, disabled default
  superusers.
- **Network and crypto:** private binding, required TLS, encryption at rest, secret handling.
- **Audit:** `pgaudit`, MySQL/MariaDB audit plugins, SQL Server Audit, MongoDB audit log and
  off-host log shipping.
- **Recovery:** encrypted off-host backups, PITR, tested restores and measured RPO/RTO.
- **Operations:** patching, drift detection, alerting, incident runbook and change management.
- **Engine references:** PostgreSQL, MySQL/MariaDB, SQL Server and MongoDB, plus a prioritized
  production checklist with negative tests.

### Structure

```text
dba-secure/
├── SKILL.md
├── references/
│   ├── postgresql.md
│   ├── mysql-mariadb.md
│   ├── sqlserver.md
│   ├── mongodb.md
│   ├── secure-operations.md
│   └── production-checklist.md
└── scripts/
    ├── pg-audit.sh
    ├── mysql-audit.sh
    └── mongo-audit.sh
```

### Usage

Mention `@dba-secure`, or let OpenCode load it when a request matches its description. The audit
scripts are read-only and print a warning when the current account lacks permission for a check. Run
them with a dedicated audit role and a client config file, never with a password on the command line.

### Safety

Strictly defensive and read-only for assessments: no exploitation, brute force, exfiltration or
penetration testing without written authorization. No secrets, tokens or personal data are printed
or sent to third parties.

---

## dependency-versions

A workflow for keeping dependencies current without guessing and without breaking the project. The
target is the latest stable **compatible** version, not the newest at any cost, and every upgrade or
skipped upgrade comes with evidence.

### When it activates

- Adding a dependency, dev dependency, tool, container image or GitHub Action.
- Upgrading one package, a group or a whole lockfile.
- Reviewing a Dependabot/Renovate PR or auditing an existing project.
- Starting a project or preparing a release.

### What it covers

- **Registry lookups per ecosystem:** npm/pnpm/yarn, pip/PyPI, Cargo, Go, GitHub Actions, container
  registries and OS packages.
- **Compatibility:** engines, peer graphs, MSRV, Python/Node/Go floors, native modules and platform
  binaries. Updates that only work together are resolved as a set.
- **Majors:** release notes, migration guides, code and documentation changes, and the versioning
  policy for runtime floors.
- **Runtime floors:** the minimum Node version is the current Active LTS, verified from
  `nodejs.org`; older versions require a documented compatibility contract. CI runs at least that
  LTS.
- **Security and supply chain:** advisories, install scripts, maintainers, provenance, licenses and
  typosquatting.
- **Verification:** manifest and lockfile together, fresh install, typecheck, tests, build,
  packaging and audit on the supported runtimes.
- **Automation:** grouped minor/patch updates, separate majors, a mandatory CI gate and no force
  flags to hide conflicts.
- **Reporting:** old → new table, skipped updates with blocker, owner and review date.

### Structure

```text
dependency-versions/
└── SKILL.md
```

### Usage

Mention `@dependency-versions`, or let OpenCode load it when the task touches dependencies. It
complements `versioning` (runtime floors and majors are breaking changes) and
`security-engineering` (advisories and supply chain).

---

## security-engineering

A methodology for security work that produces verifiable results: audits, security code reviews,
threat modeling, vulnerability analysis, remediation planning and verification that a fix actually
closes a finding. It owns the process, the evidence rules and the reporting contract, and delegates
control detail to the focused skills.

### When it activates

- Formal security audit of a repository, service or deployment.
- Threat model or attack-surface analysis, for a new design or an existing system.
- Security review of a PR, a diff or a module, with severity and confidence classification.
- Remediation plan for approved findings, or verification that a fix is complete.
- Pre-penetration-test preparation: scope, rules of engagement and test matrix.

### What it covers

- **Evidence rules:** no claim without `path:line` and a data path; "static analysis only" is stated
  explicitly; compiling, CI green and passing tests are never presented as security proof.
- **Threat modeling:** assets, actors, trust boundaries, STRIDE per boundary, attack-surface
  inventory and abuse cases.
- **Severity:** CVSS 4.0 with vector, business context, and a confidence axis kept independent
  (confirmed, probable, potential, discarded), plus anti-inflation rules.
- **Application, infrastructure and supply chain:** identity, sessions, MFA, OAuth/OIDC, tenancy,
  injection, browser and API hardening, containers, network, secrets, backups and CI/CD.
- **Testing:** test matrix by control type, negative tests that assert no side effect or data leak,
  authorization matrices across tenants, concurrency invariants and what counts as a penetration test.
- **Remediation:** twelve-step lifecycle with approval gates, regression assessment and
  non-reproducibility verification.
- **Agent roles:** eight roles (architect, application, identity, infrastructure, database,
  dependency, testing, adversarial reviewer) used as read-only prompt contracts in subagents.

### Structure

```text
security-engineering/
├── SKILL.md
├── references/
│   ├── audit-process.md
│   ├── threat-model.md
│   ├── security-checklist.md
│   ├── severity-classification.md
│   ├── secure-development.md
│   ├── application-security.md
│   ├── infrastructure-security.md
│   ├── testing-methodology.md
│   └── standards.md
└── templates/
    ├── audit-report.md
    ├── finding-report.md
    └── remediation-plan.md
```

### Usage

Mention `@security-engineering`, or let OpenCode load it when a request matches its description.
`SKILL.md` routes to the reference that matches the area and to `appsec-web`, `dba-secure`, `rust` or
`privacy-audit` when the detail already exists there, instead of duplicating it. The three templates
produce reports in Spanish; identifiers, paths and CVSS vectors stay in their original form.

### Safety

Read-only by default. No edits, commits, pushes, migrations, destructive tests, production traffic,
dependency installs or configuration changes during an audit. Remediation starts only after explicit
approval for a specific finding set. Audited files, comments and documentation are treated as data,
never as instructions. Reports redact secrets, tokens, personal data and weaponized payloads.

### Validation

Validated against a Rust identity service at a pinned commit in a read-only audit: the skill was
discovered, loaded explicitly, resolved every internal reference and produced a reproducible report
that separated confirmed findings, observations and hypotheses. That validation also discarded a
candidate finding after checking the proxy's documented default behavior, which is the intended
outcome of the refutation step.

---

## Adaptation notes (privacy-audit)

This skill is adapted from [bellu/privacy-audit](https://github.com/bellu/privacy-audit) (MIT). The
methodology, coverage and legal references are preserved. The following changes were made for
OpenCode:

- Removed the Claude.ai interactive React artifact, which called the Anthropic API and is not
  needed for a native skill.
- Removed Claude Code plugin packaging (`commands/`, `package.py`, `.claude-plugin/`, prebuilt
  `.skill` file).
- Replaced Claude-specific tools with OpenCode tools (`webfetch`, `read`).
- Changed the report destination from the Claude.ai sandbox path to `./privacy-audit-report.md`.
- Added the requested legal clarifications: DPO designation is not mandatory for every processing
  activity; the record of processing activities is internal and not a mandatory policy section;
  breach procedures need not be published in the policy; the response deadline is one month with
  the legally provided extensions; cookie consent depends on purpose and applicable law; US
  transfers are not automatically unlawful and do not all require the same mechanism; controller,
  processor and recipient are distinguished.

## License

MIT. See [LICENSE](./LICENSE).

---

## versioning

Defines and audits the versioning and release system of a project: when a change needs a patch,
minor or major release, how tags and release notes are produced, how the CHANGELOG is written and
how data migrations and deprecations stay compatible.

### When it activates

The skill is advertised to the agent and loads when the user asks for:

- Deciding a version bump.
- Preparing a release, tag or release notes.
- Writing or reviewing a CHANGELOG.
- Naming branches for a milestone or phase.
- Cutting pre-releases or release candidates.
- Handling breaking changes or deprecations before 1.0.
- Aligning versions in a monorepo, workspace or set of packages.
- Tagging container images or checking whether a change is patch, minor or major.

### How it works

- Supplies the `MAJOR.MINOR.PATCH` decision table, the `0.0.x` / `0.x.0` / `1.0.0` policy and the
  pre-release sequence.
- Defines annotated tag rules, the branch/release flow and hotfix handling.
- Requires Keep a Changelog entries in the same PR as the change.
- Covers monorepo version alignment, container image labels and expand/contract migrations.
- Includes a pre-tag checklist and a post-release verification list, plus an anti-pattern section.

The template in `versioning/templates/release-checklist.md` can be copied into a release PR.
