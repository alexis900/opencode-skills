# Secure development baseline

Rules for writing and reviewing code with security properties, by stack. Each rule names the
evidence that shows it holds. Framework-specific detail lives in the framework documentation and in
`appsec-web`; Rust-specific depth lives in `rust`.

## 1. Design rules

1. **Deny by default.** New routes, fields, roles and permissions start closed. Unknown input is
   rejected, not coerced.
2. **Fail closed.** Any error in an authorization, validation or crypto step aborts the operation.
   No `catch` that continues with a permissive fallback.
3. **Complete mediation.** Every access to a protected object passes through one policy layer. No
   handler decides permissions on its own.
4. **Least privilege.** Process, database role, token scope, container capability and CI permission
   are the minimum that the function needs.
5. **Separation of duties.** The actor who requests a privileged change is not the only approver.
6. **Economy of mechanism.** Fewer moving parts, one policy layer, one crypto library, one input
   parser per format.
7. **Secure defaults, explicit opt-out.** Timeouts, limits, TLS verification and CSRF protection are
   on; disabling them requires a comment and a test.
8. **No security by obscurity.** Hidden endpoints, unknown IDs and non-guessable URLs are not
   controls.

## 2. Input and output

- Validate at the boundary with an explicit schema; reject unknown fields on writes.
- Normalize before comparing (Unicode, case, path separators), and compare canonical values.
- Bound everything: body size, header size, upload size, array length, page size, recursion depth,
  query complexity, regex complexity, decompression ratio.
- Encode at the sink, not on input: HTML, attribute, URL, JS, CSS, SQL, shell and log contexts
  differ.
- Never build a query, command or path by string concatenation with external data.
- Serve files by identifier resolved server-side; never by client-supplied path.
- Errors returned to clients are generic plus a correlation ID; details go to logs without secrets.

## 3. Language notes

**Rust** — `#![forbid(unsafe_code)]` unless justified with `// SAFETY:`; no `unwrap`/`expect` in
request paths; typed errors; constant-time comparison for secrets (`subtle`); `secrecy`/`zeroize`
for key material; bounded channels and timeouts. See `rust`.

**TypeScript/JavaScript** — strict TypeScript, no `any` at trust boundaries, runtime validation
(zod/valibot) instead of type assertions, `Object.create(null)` or maps for untrusted keys, no
prototype pollution via `merge`, `child_process` with argument arrays, `URL` parsing for redirects
and SSRF targets, `helmet` plus an explicit CSP.

**Python** — no `eval`/`exec`/`pickle` on external data, parameterized DB access, `subprocess` with
argument lists and `shell=False`, `secrets` instead of `random`, pyyaml `safe_load`, path handling
via `pathlib` with an explicit base check, Jinja autoescape left on.

**SQL** — parameterized statements only, no dynamic identifiers from input, least-privilege roles,
row-level security where tenant isolation is claimed, `SELECT` of explicit columns.

**Shell/CI** — pass paths as arguments, quote expansions, avoid `eval`, never interpolate untrusted
values into a script, pin third-party actions by commit SHA.

## 4. Cryptography

- Use vetted libraries; never implement primitives or modes.
- AEAD (AES-GCM, ChaCha20-Poly1305) for confidentiality with integrity; unique nonce per key.
- Password storage: Argon2id with calibrated parameters; else scrypt or bcrypt with a work factor.
- Tokens: CSPRNG, at least 128 bits, stored hashed when used as bearer credentials, single-use for
  reset and invitation flows.
- Constant-time comparison for MACs, tokens and password hashes.
- Keys: generated in a CSPRNG, stored in a secret manager or KMS, separated by purpose and
  environment, rotated with a documented retirement path.
- TLS: verify certificates and hostnames, modern minimum version, no fallback to plaintext.

## 5. Secrets

- Never in VCS, container layers, client bundles, logs, crash reports or CI output.
- Environment variables are acceptable for runtime injection; files with restrictive permissions or
  a secret manager are preferred for long-lived material.
- Redact on serialization: no `Debug`/`to_string` of secret types; explicit redaction in logs.
- Rotate on exposure, and assume any secret that reached a build artifact is compromised.

## 6. Dependencies and supply chain

- Commit the lockfile; build reproducibly; pin container images by digest.
- Advisory scanning in CI (RustSec/`cargo audit`, `npm audit`, `pip-audit`), plus license and source
  policy (`cargo deny`) where available.
- Review new dependencies for maintenance, download counts, build scripts, network access at build
  time and transitive weight. A dependency is code you ship.
- Generate an SBOM for releases; sign artifacts when the pipeline supports it.
- Do not auto-merge dependency updates into security-sensitive paths without tests.

## 7. CI/CD

- Workflow tokens are read-only by default; elevate per job and per need.
- Never expose secrets to pull requests from forks; no `pull_request_target` with checkout of
  untrusted code and secret access.
- Pin third-party actions, and prefer official ones.
- Treat build logs as public: no debug dumps of environment or configuration.
- Security checks that can fail the build: tests, linters, advisory scan, secret scan.

## 8. Evidence per rule

| Rule | Evidence that it holds |
|---|---|
| Deny by default | A negative test that an unknown field/route/role is rejected |
| Fail closed | A test that forces the error path and asserts rejection, not fallback |
| Complete mediation | One policy entry point, plus tests for two roles across two tenants |
| Input bounds | A test with oversized input returning a bounded error |
| No injection | A test with a metacharacter payload that is treated as data |
| Secrets | A repository scan and a log inspection of the running service |
| Dependencies | The advisory scan output at the reviewed commit |

A rule without a test is a convention, not a control. Say so in the report.
