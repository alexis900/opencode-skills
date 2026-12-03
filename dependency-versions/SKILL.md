---
name: dependency-versions
description: Ensure projects use the latest stable compatible dependency versions. Use when adding, upgrading, reviewing or auditing dependencies, lockfiles, package manifests, container images, GitHub Actions or toolchains, and when starting a project or preparing a release; covers registry lookups, breaking changes, peer/runtime compatibility, security advisories and verification.
---

# Dependency freshness

A workflow for keeping dependencies current without guessing and without breaking the project.
The target is **the latest stable version that is compatible**, not the absolute latest at any cost.

If the repository defines its own policy, that policy wins. Otherwise apply this document.

## Non-negotiable rules

1. **Never trust memory for versions.** Model knowledge has a cutoff. Every version claim is
   checked against the canonical registry at the time of the task, and the command or URL used is
   reported.
2. **Manifest and lockfile move together.** A dependency change updates both. The lockfile is
   committed; CI installs from it (`npm ci`, `pnpm install --frozen-lockfile`, `cargo --locked`,
   `uv sync --frozen`, `go mod download`).
3. **No force flags to hide conflicts.** `--force`, `--legacy-peer-deps`, `overrides`,
   `resolutions` or `[patch]` are only acceptable with a documented reason, an upstream link and a
   review date.
4. **Latest compatible beats latest.** If the newest version requires an unsupported runtime,
   conflicts with a peer, or has a security or license problem, keep the newest compatible version
   and record why.
5. **Every added or changed dependency is verified.** Fresh install, tests, build and packaging
   pass before the change is considered done. Security fixes take priority over feature freezes.

## When this applies

- Adding a dependency, dev dependency, action, image or tool.
- Upgrading one dependency, a group, or a whole lockfile.
- Reviewing an existing project, PR or Dependabot/Renovate PR.
- Starting a project: choose current versions and set explicit runtime floors.
- Preparing a release: confirm nothing is stale or vulnerable.

Reviewing does not imply upgrading everything. Verify, report, and change only what is in scope;
escalate security issues even when the task is unrelated.

## Workflow

### 1. Inventory

Read the manifests and the lockfile before touching anything. Do not infer versions from memory or
from the manifest alone when a lockfile exists.

```bash
# Node
npm outdated --json || true
npm ls --depth=0
# Rust
cargo outdated --root-deps-only 2>/dev/null || true
# Python
python -m pip list --outdated --format=json 2>/dev/null || true
# Go
go list -m -u -json all
```

### 2. Query the latest version

Use the ecosystem's canonical source. Prefer stable releases; treat pre-releases, `next`/`canary`
tags and yanked versions as opt-in.

| Ecosystem | Command / source |
|---|---|
| npm | `npm view <pkg> version`, `npm view <pkg> dist-tags --json`, `npm view <pkg> versions --json` |
| pnpm / yarn | `pnpm view <pkg> version`, `yarn npm info <pkg> --fields version,dist-tags` |
| Python | `python -m pip index versions <pkg>`, `https://pypi.org/pypi/<pkg>/json` |
| Rust | `cargo search <crate>`, `cargo info <crate>`, `https://crates.io/api/v1/crates/<crate>` |
| Go | `go list -m -versions <module>`, `go list -m -u -json all` |
| GitHub Actions | `gh api repos/<owner>/<repo>/releases/latest --jq .tag_name` plus the action's changelog |
| Containers | `docker buildx imagetools inspect <image>:<tag>`, registry API; prefer an immutable digest |
| OS packages | The distribution's repository metadata; never upgrade blindly outside a maintenance window |

### 3. Classify the change

For each candidate, record old → new and the semver type (patch, minor, major, pre-release,
deprecated, yanked). Check the publish date and whether the release is suspiciously new for a
critical dependency.

### 4. Read before adopting

For every major, and for minors with behavior changes:

- Release notes, CHANGELOG and migration guide.
- Breaking changes that affect this codebase, not only the package's API.
- Engines, `peerDependencies`, MSRV (`rust-version`), Python `requires-python`, Node/Go floors.
- Native modules, platform-specific binaries, install scripts and optional dependencies.
- License changes, maintenance status, new maintainers, provenance/attestations, typosquatting.
- Open advisories: `npm audit`, `cargo audit`, `pip-audit`, `govulncheck`, OSV.

### 5. Choose a coherent set

Some updates only work together. Resolve peer graphs as a unit instead of forcing one package:

```bash
# Example: vitest 5 needs Vite 8, which needs esbuild >= 0.27 and Node >= 22.12.
npm install -D vitest@^5 esbuild@^0.28
```

Rules:

- One logical upgrade per change/PR. Do not mix unrelated majors with routine maintenance.
- Keep a single version per dependency across a workspace when possible; deduplicate.
- **Minimum runtime = current Active LTS.** For Node projects, the floor is the latest Active LTS
  line (verify `https://nodejs.org/dist/index.json`; never rely on memory). Declare it in
  `devEngines` or `engines` as appropriate, in CI, and in the README. CI runs at least that LTS.
  Supporting an older or EOL runtime requires a documented compatibility contract (for example, a
  VS Code extension host) and tests for it.
- Raising the runtime floor is a breaking change and follows the versioning policy.
- Update manifests and lockfiles with the package manager, not by hand.

### 6. Verify

Install from scratch and run the full gate on the oldest and newest supported runtimes. The oldest
supported Node runtime is the current Active LTS; do not keep EOL versions in the matrix unless a
documented compatibility contract requires them.

```bash
npm ci
npm run typecheck
npm test
npm run build
npm run package        # or the project's equivalent
npm audit --omit=dev   # and the full audit if acceptable
```

- Treat peer/engine warnings as errors until resolved or documented.
- Check that the packaged artifact still works (VSIX, wheel, binary, container).
- Run integration tests that exercise the dependency, not only unit tests.
- Re-run CI on the full matrix; never merge a dependency PR with a red or skipped gate.

### 7. Report

End with an explicit table. This is part of the deliverable, not optional noise.

| Dependency | Before | Latest stable | Type | Action | Reason / evidence |
|---|---|---|---|---|---|
| example | 2.1.0 | 5.1.2 | major | upgraded with peer X | tests green, Node floor raised to 22.12 |

Also list:

- Skipped updates and the concrete blocker (runtime floor, peer conflict, upstream bug, advisory).
- Follow-up issues with a review date.
- Any runtime/CI change and its compatibility impact.

## Majors and migrations

- Read the migration guide before editing code.
- Update code, configuration and docs in the same change.
- Add or adapt tests that prove the new behavior.
- Note the breaking change in the CHANGELOG and follow the versioning policy.
- If a migration cannot be completed safely, stay on the newest compatible major and document the
  upgrade plan; do not half-upgrade the tree.

## When the latest version cannot be adopted

Keep the newest compatible version and record:

- Current version and the version blocked.
- Exact blocker (error message, peer graph, advisory, upstream issue).
- Link to the upstream issue or release note.
- Review date and owner.
- Mitigation if the blocker is a security issue (patch, override with expiry, isolation).

Never silently downgrade or pin indefinitely without a trace.

## Automation

- Dependabot/Renovate: group minor and patch updates, keep majors separate, weekly cadence, and let
  the lockfile change in the same PR.
- Auto-merge only patch updates, only after a full green gate, and only for non-critical packages.
- Keep the CI gate mandatory (branch protection). A bot must not be able to merge around tests.
- Audit install scripts and new transitive packages in bot PRs; review the diff, not just the title.
- Pin GitHub Actions to a major tag or, for higher assurance, a commit SHA; read the action's
  release notes on major bumps.
- Container images use a version tag plus digest in production; never `latest`.

## Done criteria

- [ ] The latest stable compatible version was queried for every dependency touched or reviewed.
- [ ] Manifest and lockfile are consistent and committed.
- [ ] Fresh install, tests, build and packaging pass on the supported runtimes, starting at the
      current Active LTS.
- [ ] No unresolved peer/engine warnings or audit findings.
- [ ] Majors were read, migrated and documented.
- [ ] Skipped updates have a reason and a follow-up.
- [ ] CI is green before merge.
