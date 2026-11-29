# Security testing methodology

Tests are the difference between a claim and a control. This reference defines which tests prove
which property, how to write tests that actually fail closed, and what may and may not be called a
penetration test.

## 1. Evidence rules

Every test claim in a report includes: the command, the commit, the environment, the result and the
relevant output lines. "Tests pass" is not evidence; `cargo test --test authz` with its summary is.

| Claim | Minimum evidence |
|---|---|
| "The control exists" | Code path cited |
| "The control works" | A test that exercises it and asserts the safe outcome |
| "The control fails closed" | A test that forces the error path and asserts rejection with no side effect |
| "No regressions" | The surrounding suites executed at the reviewed commit |
| "Fixed" | The regression test fails before the change and passes after |
| "Pentested" | An authorized engagement with a scope, a window and a report, not a code read |

## 2. Test levels and what each can prove

| Level | Proves | Cannot prove |
|---|---|---|
| Unit | A validation, encoder, policy decision or crypto wrapper behaves as specified | That the handler calls it, or that routing reaches it |
| Integration | Handler + middleware + data layer enforce the policy | Deployment configuration, proxy behavior |
| End-to-end | The deployed path enforces the control from the client's perspective | Absence of bypasses through other entry points |
| Negative | The system rejects the attack instead of accepting it | That no other attack works |
| Authorization matrix | Every role/tenant/object combination is decided correctly | Runtime config, caching layers |
| Concurrency | Invariants hold under parallel execution | Load behavior, resource exhaustion |
| Static analysis | Patterns exist or are absent | Reachability and real impact |
| Dynamic analysis (DAST) | Observed behavior of a running instance | Logic flaws requiring business context |
| Pentest | Exploitable impact within an authorized scope | Completeness |

## 3. Negative tests that mean something

A negative test must assert all three: the rejection, the absence of side effects, and the absence of
information leak.

```text
Given tenant A's user and tenant B's object id
When  the user requests the object
Then  the response is 404 or 403, consistently
And   no fields of the object appear in the body
And   no record is created, updated or deleted
And   the audit log records a denial
```

Failure modes to avoid: asserting only the status code while the body leaks data; asserting `!= 200`
when the endpoint returns 500 with a stack trace; tests that pass because the route does not exist;
tests disabled in CI; tests that mock the policy layer they were supposed to verify.

## 4. Authorization matrix

Build a table of role × object ownership × tenant and fill every cell with the expected outcome
before writing tests. At minimum: anonymous, member, tenant admin, platform admin, service account,
across own object, another user's object in the same tenant, and an object in another tenant. Include
list, read, create, update, delete and bulk endpoints.

## 5. Multi-user and multi-tenant harness

- Two tenants with distinct data, two roles per tenant, two sessions alive at once.
- Assert isolation on reads, writes, search, exports, caches and file storage, not only on `GET /x`.
- Verify that switching tenant in the session invalidates stale caches and tokens.
- Verify that an invitation or shared link cannot be replayed into another tenant.

## 6. Concurrency and atomicity

Tests should target invariants, not threads: double-spend, duplicate registration, coupon reuse,
seat over-allocation, lost updates. Use barriers or repeated parallel requests, and assert the
invariant plus the audit trail. A flaky race test is worse than none: make it deterministic with
locks, transactions or injected delays.

## 7. Static analysis in a security audit

Useful and fast, but strictly pattern-level: `cargo clippy`, `cargo deny`, `cargo audit`,
`cargo geiger`, `semgrep`, `eslint` security plugins, `bandit`, `gitleaks`/`trufflehog`, dependency
advisory scans, `hadolint`, IaC scanners.

Rules: results are candidates, not findings. Confirm reachability before reporting. State the tool,
version and rule used. Never present a scanner summary as the audit's verdict, and never claim a
scanner proves the absence of a class of bug.

## 8. Dynamic testing and pentest boundaries

Local dynamic testing is allowed when scope permits: run the app in an isolated environment with test
data, send requests to it, inspect responses and logs. Keep it local, keep it non-destructive.

A penetration test requires: written authorization, defined targets and exclusions, a time window, an
agreed data-handling rule, and a report. Without that, do not send attack traffic to any host you do
not own. Do not scan third-party services, do not test production with destructive payloads, do not
attempt credential attacks against real accounts.

Calling a code review a pentest is a misrepresentation. So is calling a scanner a pentest.

## 9. Regression proof for a fix

1. Write the test that encodes the finding. Confirm it fails against the unfixed code.
2. Apply the fix.
3. Confirm the test passes, and that the surrounding suites still pass.
4. Check adjacent paths that shared the flawed pattern.
5. Record residual risk: inputs, configurations or entry points not covered by the test.

If step 1 is impossible, the finding was never reproducible; say so explicitly instead of implying
verification.

## 10. Minimum test set to request in a remediation plan

| Area | Requested test |
|---|---|
| Authorization | Matrix row for the fixed endpoint, including cross-tenant denial |
| Authentication | Negative case for the bypass path that was found |
| Input handling | Payload treated as data, plus an oversized-input case |
| Session | Rotation or revocation asserted after the triggering event |
| Race condition | Invariant held under parallel execution |
| Crypto/config | Assertion that insecure mode cannot be enabled silently |
| Regression | The original reproduction, now failing to reproduce |
