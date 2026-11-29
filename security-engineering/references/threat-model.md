# Threat modeling and attack surface

Use this reference for design reviews, new features that touch identity or data, and as phase 1 of
any audit. Output is a threat table tied to explicit boundaries, not a generic checklist.

## 1. Inputs

Collect before modeling: architecture or deployment diagram, entry points (HTTP, gRPC, CLI, jobs,
webhooks, queues), data classes and retention, identity model (who authenticates how), trust
assumptions ("the internal network is safe"), third-party integrations, and the deployment topology.

If the diagram does not exist, build it from the code: routes, proxies, workers, cron jobs and
external clients. A model built on assumptions is itself a finding.

## 2. Assets

| Class | Examples | Why it matters |
|---|---|---|
| Credentials | Passwords, API keys, session tokens, signing keys, DB credentials | Direct account or infrastructure takeover |
| Identity data | Accounts, MFA secrets, recovery codes, OAuth links | Impersonation, account takeover |
| Tenant data | Records, files, metadata, audit trails | Cross-tenant disclosure |
| Business state | Balances, entitlements, quotas, orders | Fraud, integrity loss |
| Availability | Request capacity, queues, storage | Denial of service, cost |
| Integrity of trust | Build artifacts, config, DNS, certificates | Supply-chain compromise |

## 3. Actors

Unauthenticated internet, authenticated user, tenant member, tenant admin, platform admin, internal
service, machine credential, insider operator, compromised dependency, and physical or hosting-level
attacker. State which actors are in scope; an admin-level attacker changes the severity of most
findings.

## 4. Trust boundaries

Draw them, then list what crosses each one and with which control:

```
Internet → edge/proxy → application → policy layer → data store
                                    ↘ job queue → worker → external API
Operator → admin console → privileged API → infrastructure
CI → registry → runtime
```

Boundaries that are commonly missing: browser to API, API to worker, service to service, app to
database, app to object storage, app to third-party API, CI to production, and the admin plane
versus the user plane.

## 5. STRIDE

Apply per boundary and per entry point, not once to the whole system. Each row needs a concrete
scenario, the existing control, the gap and the evidence.

| Threat | Question | Typical controls |
|---|---|---|
| **S**poofing | Can an actor claim another identity or service? | Strong authn, mTLS, audience/issuer checks, signed webhooks |
| **T**ampering | Can data or code be modified in transit or at rest? | Integrity checks, signatures, parameterized queries, least privilege |
| **R**epudiation | Can a sensitive action be denied or stay unaudited? | Append-only audit log, correlation IDs, trusted timestamps |
| **I**nformation disclosure | What leaks through responses, errors, logs, caches, timing? | Field-level filtering, generic errors, log redaction, cache headers |
| **D**enial of service | What is unbounded or cheap to trigger? | Limits, quotas, timeouts, backpressure, pagination caps |
| **E**levation of privilege | Can a low-privilege actor reach a higher-privilege action? | Deny-by-default policy, object-level checks, separation of duties |

For identity systems, extend STRIDE with: session fixation, token replay, recovery-channel abuse,
MFA downgrade, OAuth mix-up, consent phishing and account-linking takeover.

## 6. Attack surface inventory

Enumerate every reachable surface with its exposure and control:

- **Edge**: TLS termination, WAF, rate limits, header policy, host routing.
- **API**: routes, verbs, authn requirements, object-level authorization, pagination, file upload,
  webhooks, GraphQL introspection and depth limits, versioned or forgotten endpoints.
- **Browser**: cookies, CSP, CORS, storage of tokens, third-party scripts, postMessage, redirects.
- **Admin and internal**: privileged endpoints, debug routes, metrics, health checks, feature flags.
- **Asynchronous**: jobs, retries, idempotency, dead-letter queues, replay of messages.
- **Data**: schema, migrations, backups, replicas, exports, analytics pipelines.
- **Build and release**: CI permissions, secrets in pipelines, artifact signing, dependency sources.
- **Operational**: DNS, certificates, object storage permissions, metadata endpoints.

## 7. Abuse cases

Write at least three abuse cases per high-value boundary. Format: *actor + precondition + action +
undesired outcome + control that should stop it*.

Examples of the shape (not a checklist to copy):

- Authenticated user of tenant A requests an object ID from tenant B: cross-tenant read must fail
  with no existence leak.
- Unauthenticated client replays a password-reset token after use: the token must be single-use and
  bound to the account and expiry.
- Compromised worker calls the internal API with a stolen service token: the token must be scoped,
  audience-bound and short-lived.

## 8. Prioritization

Rank by exposure × impact × control gap, not by novelty. A missing object-level check on a
multi-tenant read path outranks an elegant but unreachable injection in dead code. Record what was
**not** modeled and why; a threat model without stated gaps is incomplete.

## 9. Anti-patterns

- STRIDE applied once at the top level, producing generic rows with no scenario.
- Boundaries copied from the architecture diagram while the code has extra hops (proxy, BFF,
  worker) that carry data.
- Treating "internal network" as a trust boundary control without evidence of segmentation.
- Listing threats with no mapping to code locations or config files, so nothing is verifiable.
- Modeling only the happy path and omitting error, retry and admin paths.
