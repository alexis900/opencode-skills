# Application security review guide

What to trace and what evidence to demand for each application-level area. Control implementations
and framework recipes live in `appsec-web`; this file defines the review questions and the failure
modes that are usually missed.

## 1. Authentication

Trace: credential submission → rate limiting → verification → session issuance.

- Hashing: memory-hard, per-user salt, parameters recorded; no MD5/SHA-1/bcrypt-truncation bugs.
- Enumeration: identical timing and response for unknown user, wrong password and disabled account;
  same rule for registration and recovery.
- Recovery: single-use token, bound to account, short expiry, invalidated after use and after
  password change; no token in a referrer-leaking URL.
- Lockout: adaptive, per account and per IP, without becoming a denial-of-service vector against a
  known username.
- Provisioning: invitation tokens scoped to the invited identity and tenant.
- Impersonation and "login as": audited, time-boxed, consent-based, never silently available.

## 2. Sessions and tokens

- Issued after successful authentication only, rotated on login, MFA completion and privilege change.
- Server-side revocation exists for logout, password change, role change and admin action.
- Idle and absolute timeouts; expiry enforced server-side, not by the client.
- Cookies: `HttpOnly`, `Secure`, `SameSite` chosen deliberately, `__Host-` prefix when applicable,
  narrow `Path` and `Domain`.
- Stateless tokens: signature verified with a fixed algorithm allowlist, `iss`, `aud`, `exp`, `nbf`
  checked, no `none`, no key confusion, revocation strategy stated.
- Tokens are never stored in `localStorage` when an HttpOnly cookie is viable; if stored there, the
  XSS impact must be acknowledged.

## 3. MFA

- Enrollment requires a fresh authentication; the secret is shown once.
- Verification is server-side with replay protection (TOTP window and used-code tracking).
- Recovery codes are hashed, single-use and revocable.
- Enforcement is per tenant and per role, applied at login **and** at step-up for sensitive actions.
- Bypass paths exist or not: API tokens, OAuth logins, support flows, "remember this device". Each
  must be enumerated, not assumed absent.
- Downgrade: a user cannot disable MFA without reauthentication if policy requires it.

## 4. OAuth 2.0 and OpenID Connect

As client: `state` bound to the session, PKCE for public and confidential clients, exact redirect URI
match, `nonce` for OIDC, code exchanged server-side, tokens validated (issuer, audience, signature,
time), no implicit flow, no token in the fragment for a server-rendered app.

As provider: registered redirect URIs compared exactly, consent screen shows the real client and
scopes, refresh tokens bound to the client and rotated, scope minimization, token audience
restriction, revocation endpoint, no open registration of privileged clients.

Account linking: link only after proving control of both identities; never auto-link by email
address; existing sessions of the linked account are reviewed.

## 5. Authorization

- One policy layer; handlers ask "may this actor do this action on this object?".
- Object-level checks on every read, write and delete, including nested resources and bulk endpoints.
- Tenant identity comes from the authenticated context, never from a request parameter.
- Function-level checks on admin and internal endpoints; no reliance on the UI hiding the button.
- Deny by default: unknown role, unknown scope, missing tenant claim, expired membership all deny.
- Mass assignment: writes map to an explicit allowlist of fields.
- GraphQL: field-level authorization, depth and complexity limits, introspection disabled in
  production, no authorization in resolvers duplicated inconsistently.
- Tests: role × object × tenant matrix, at least one negative case per endpoint.

## 6. Injection and unsafe sinks

For any external input, trace to each sink:

| Sink | Safe form | Common failure |
|---|---|---|
| SQL | Parameterized statement | Identifier or `ORDER BY` concatenation |
| NoSQL | Typed query, operator allowlist | Passing a request object as a filter (`$ne`, `$gt`) |
| OS command | Argument array, no shell | `sh -c` with interpolated value |
| Template | Autoescaping, logic-only templates | User-controlled template source |
| Header/log | Structured logging, encoding | CRLF injection, log forging |
| Deserialization | Schema-validated format, no polymorphic types | `pickle`, native object mapping, `__type` |
| File path | Resolved base directory + allowlist | `..` traversal, symlink escape |
| Redirect | Allowlisted target or relative path only | Open redirect via `next`/`returnTo` |
| URL fetch | Allowlist of hosts and schemes, resolved IP check | SSRF to metadata, internal services, DNS rebinding |

XSS: encode per context; DOM sinks (`innerHTML`, `dangerouslySetInnerHTML`, `eval`, `new Function`)
are reviewed individually; CSP is a mitigation, not a fix.

CSRF: state-changing requests protected by token or `SameSite` plus origin check; JSON-only endpoints
are not automatically immune when CORS is permissive.

## 7. Business logic and concurrency

- State machines: transitions enforced server-side, no skipping steps by calling an endpoint out of
  order.
- Money and quotas: atomic conditional updates (`UPDATE ... WHERE balance >= ?`), idempotency keys
  for retries, unique constraints for uniqueness invariants.
- TOCTOU: check and act in one transaction or under a lock.
- Enumeration through side channels: counts, existence of email, seat limits, invitation acceptance.
- Abuse: unlimited invitations, coupon reuse, negative quantities, refunds, trial resets.
- Rate limits on expensive and security-sensitive operations: login, reset, verification, exports,
  search, AI or third-party proxying.

## 8. API surface

- Inventory: every route, including deprecated, internal and debug endpoints. Improper inventory is
  itself a finding.
- Authorization per object and per function, not per route prefix.
- Response shaping: no over-fetching of fields the caller cannot see; no internal IDs when they leak
  structure.
- Pagination, filtering and sorting are bounded and cannot be used for injection or full dumps.
- Errors: consistent shape, no stack traces, no SQL fragments, no internal hostnames.
- Webhooks: signature verification, timestamp window, replay protection.
- File upload and download: content-type validation, storage outside the web root, signed URLs with
  short expiry, no user-controlled filename in responses.

## 9. Review closing checklist

- Every finding names the entry point and the sink, or states that no path was found.
- Authorization was checked on the highest-value object, not only on the list endpoint.
- At least one negative test exists or is proposed per control claimed.
- Areas not reviewed are listed explicitly, so the report cannot be read as full coverage.
