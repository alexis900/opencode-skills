# Infrastructure, deployment and supply chain

Review the deployed shape, not only the repository. Every claim here needs a config file, a manifest
or an observed runtime state as evidence. Database-engine detail lives in `dba-secure`.

## 1. Network and exposure

- Inventory of exposed listeners per environment, with the intended audience for each.
- No management, database or metrics plane reachable from the internet; verify by configuration,
  not by assumption.
- Segmentation between edge, application, data and admin planes; egress restricted where the service
  does not need arbitrary outbound access.
- TLS terminated with a modern policy; plaintext internal traffic acknowledged or eliminated; mTLS
  only claimed when certificates are actually verified.
- DNS and certificate ownership documented; no wildcard certificate for unrelated services.
- Cloud metadata endpoints blocked from workloads that do not need them.

## 2. Containers and orchestration

| Check | Failure to look for |
|---|---|
| User | Image runs as root, or `USER` declared after the process starts |
| Filesystem | Writable rootfs, secrets baked into layers, build context including `.env` |
| Capabilities | `privileged: true`, `CAP_SYS_ADMIN`, host namespaces, host paths mounted |
| Base image | Unpinned tag, no digest, EOL distribution, unsupported runtime |
| Resources | No CPU/memory limits, no healthcheck, no restart policy |
| Secrets | Secrets in `ENV`, in compose files committed to VCS, in image history |
| Registry | Unauthenticated pull, mutable tags in production, no signature verification |
| Orchestration | Over-broad service accounts, no network policies, no pod security standards, secrets as plain env |

Read-only checks: `docker history`, `docker inspect`, image config JSON, manifests. Do not run
containers from untrusted images to "see what happens".

## 3. Hosts and base operating system

- Patching cadence and evidence of recent updates; EOL kernels and runtimes.
- SSH: key-only, no root login, restricted source addresses, non-default port is not a control.
- Privilege: `sudo` rules scoped, no passwordless full sudo for service accounts, no shared accounts.
- Firewall default-deny inbound, explicit egress where practical.
- Time synchronization, because token validation, TLS and audit trails depend on it.
- Local logs forwarded off-host; disk-full conditions do not silently drop audit events.

## 4. Configuration in production

- Debug and development modes off; stack traces and actuator/debug endpoints disabled or restricted.
- Default credentials absent; first-run setup not reachable after provisioning.
- Admin interfaces behind authentication plus network restriction.
- Security headers applied at the edge and not stripped by the app.
- Proxy trust configured correctly (client IP, forwarded headers), otherwise rate limits and audit
  logs record the proxy address.
- Feature flags and experimental routes reviewed as production surface.
- Error pages, health checks and metrics do not leak version, hostnames or environment details.

## 5. Secrets and identity for workloads

- Secret store or KMS in use, with access scoped per service and environment.
- No long-lived static credentials where workload identity is available.
- Rotation path documented and exercised at least once.
- Secrets never in build logs, crash dumps or telemetry.
- Service accounts per workload, audience-bound tokens, short lifetimes.

## 6. Backups and recovery

- Encrypted at rest and in transit; stored off-host and in a separate failure domain.
- Immutable or versioned so a compromised credential cannot delete history.
- Restore tested, with measured RPO and RTO; an untested backup is a hypothesis.
- Backup access separated from production application credentials.
- Retention consistent with privacy obligations.

## 7. Observability and audit

- Security events: authentication success and failure, authorization denial, privilege change,
  secret access, configuration change, data export, admin action.
- Logs carry actor, action, target, outcome, correlation ID and timestamp; no secrets or personal
  data beyond what is necessary.
- Centralized, tamper-resistant, with retention and alerting. Logs that only exist on the host that
  was compromised are not evidence.
- Alerts exist for the events that matter, and someone owns them.

## 8. Supply chain and CI/CD

- Build inputs pinned: lockfiles, base image digests, third-party actions by SHA.
- CI tokens least-privilege; secrets unavailable to forked pull requests.
- Artifacts signed and verified at deploy time where the toolchain supports it; SBOM produced.
- Deployment credentials scoped per environment; production deploys auditable.
- Dependency sources restricted; no installs from arbitrary URLs or unverified registries.
- Build cache and artifacts treated as potentially poisoned: a compromised build step can modify
  output.

## 9. Read-only evidence commands

Prefer inspection over execution: read the manifest, the compose file, the CI workflow, the
Dockerfile, the firewall configuration, the reverse proxy config and the secret store policy. When a
runtime check is needed, use a read-only query with a dedicated low-privilege identity, and record the
exact command and its output in the report.

Never: change firewall rules, restart services, rotate secrets, run migrations, truncate logs, or
query production tables for sample data.
