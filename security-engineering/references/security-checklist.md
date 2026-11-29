# Security checklist and routing

An index, not a substitute for the dedicated skills. Each area states what to verify, what evidence
closes it, and where the detail lives. Apply only the areas that exist in the target; mark the rest
as "not applicable" with a reason.

Evidence codes: **C** code path, **T** test executed, **R** runtime/config observation, **D** design
review. A control is only "verified" with at least one of C/T/R, not by absence of complaints.

## Identity and access

| Area | Verify | Evidence | Detail |
|---|---|---|---|
| Authentication | Password hashing (memory-hard, per-user salt), credential stuffing resistance, enumeration-safe login and recovery | C, T | `appsec-web` |
| Sessions | Rotation on privilege change, revocation, idle and absolute timeout, fixation resistance, cookie flags | C, T | `appsec-web` |
| MFA | Enrollment, verification, recovery codes, per-tenant enforcement, bypass paths, reauth for sensitive actions | C, T | `appsec-web` |
| OAuth 2.0 / OIDC | PKCE, `state`/`nonce`, exact redirect URI match, token validation (iss, aud, exp, alg, nbf), account linking, scope minimization | C, D | `appsec-web` |
| Authorization | Central deny-by-default policy, object-level checks, function-level checks, admin plane separation | C, T | `appsec-web` |
| Multi-tenancy | Tenant derived from the authenticated context, never from client input; isolation at query, cache and file level | C, T | `appsec-web`, `dba-secure` |
| Service identity | Scoped tokens, audience binding, rotation, mTLS where claimed | C, R | `infrastructure-security` |

## Input, output and logic

| Area | Verify | Evidence | Detail |
|---|---|---|---|
| Validation | Type, length, range, format, encoding; allowlist over denylist; canonicalization before comparison | C, T | `appsec-web` |
| Injection | SQL/NoSQL/ORM, OS commands, LDAP, templates, headers, logs; parameterization at every sink | C, T | `appsec-web`, `dba-secure` |
| XSS and CSP | Contextual encoding per sink, no `innerHTML` with untrusted data, CSP as defense in depth | C, T | `appsec-web` |
| CSRF, CORS, clickjacking | Token or SameSite strategy, explicit origin allowlist, frame ancestors | C, T | `appsec-web` |
| SSRF and redirects | Destination allowlist, DNS rebinding, metadata endpoints, redirect target validation | C, T | `appsec-web` |
| Deserialization, uploads, XXE | Untrusted format handling, size and type limits, external entity resolution disabled | C, T | `appsec-web` |
| Path traversal | Normalize and confine to a base directory; no client-controlled paths | C, T | `appsec-web` |
| Business logic | Abuse of quotas, coupons, invitations, state machines; TOCTOU; double-spend | D, C, T | this file + `appsec-web` |

## Data and cryptography

| Area | Verify | Evidence | Detail |
|---|---|---|---|
| Crypto primitives | AEAD for confidentiality, vetted libraries, no custom constructions, no ECB, no static IVs | C, D | `rust`, `appsec-web` |
| Key management | Generation source, storage (KMS/HSM/secret store), separation by purpose, rotation and retirement | R, D | `infrastructure-security` |
| Password and token derivation | Argon2id/scrypt/bcrypt parameters, random token length, constant-time comparison | C, T | `rust`, `appsec-web` |
| Secrets | No secrets in VCS, images, logs, CI output or client bundles; rotation path exists | R, C | `infrastructure-security` |
| Data exposure | Response field filtering, mass-assignment protection, over-fetching in APIs, error verbosity | C, T | `appsec-web` |
| Privacy | Personal data inventory, retention, third-party transfers, log minimization | D | `privacy-audit` |

## Persistence and concurrency

| Area | Verify | Evidence | Detail |
|---|---|---|---|
| Database access | Least-privilege roles per function, no DDL from the app, RLS where claimed | R, C | `dba-secure` |
| Transactions | Correct isolation level, atomic multi-step writes, rollback on partial failure | C, T | `dba-secure` |
| Race conditions | Locking or unique constraints for uniqueness invariants, idempotency keys, lost updates | C, T | `appsec-web`, `dba-secure` |
| Migrations | Expand/contract, reversibility, no destructive step without a backup | D, C | `dba-secure`, `versioning` |
| Backups and restore | Encryption, off-host copy, immutability, tested restore with measured RPO/RTO | R, T | `dba-secure` |
| Caching | Key includes tenant and authorization scope; no cache poisoning via unkeyed headers | C | `appsec-web` |

## Platform, dependencies and operations

| Area | Verify | Evidence | Detail |
|---|---|---|---|
| Rate limiting and quotas | Applied per identity and per IP at the right layer, including auth and expensive endpoints | C, R | `appsec-web`, `infrastructure-security` |
| Audit logging | Security events recorded with actor, action, target, outcome, correlation ID; tamper-resistant; no secrets | C, R | `infrastructure-security` |
| Dependencies | Lockfile committed, advisory scan, unused or abandoned crates/packages, build scripts, provenance | C | `standards`, `rust` |
| Containers | Non-root, read-only rootfs, dropped capabilities, no privileged mode, digest-pinned images | R | `infrastructure-security` |
| Production config | Debug off, default credentials absent, admin surface restricted, TLS enforced, headers set | R | `infrastructure-security` |
| CI/CD | Least-privilege tokens, pinned third-party actions, no secret exposure in forks, signed artifacts | R, C | `infrastructure-security` |
| Network | Segmentation, ingress/egress rules, no management plane exposed, metadata service reachable only when needed | R, D | `infrastructure-security` |

## Review order

1. Trust boundaries and entry points (`references/threat-model.md`).
2. Authorization and tenancy on the highest-value read and write paths.
3. Identity: session lifecycle, recovery, MFA, token validation.
4. Injection and deserialization on paths that reach a sink with external input.
5. Secrets and configuration in the deployed artifact.
6. Dependencies and supply chain.
7. Everything else, time permitting, recorded as not reviewed.
