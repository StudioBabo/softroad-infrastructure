# Softroad Infrastructure Constitution

This constitution governs the shared Softroad platform: one small, self-managed VPS intended
to host multiple applications with separate development and production environments. It sets
rules, not tools or service targets. Those belong in reviewed specifications and plans.

## Core Principles

### I. Human Authorization (NON-NEGOTIABLE)

- Merging to this repository approves its content only. It MUST NOT trigger or authorize an
  apply, restart, reinstall, wipe or any other live change.
- Amos MUST explicitly authorize each planned live infrastructure change before execution. The
  record MUST name the reviewed commit, target, operations, expected effect, abort criteria
  and recovery path. Disruptive work MUST have an agreed maintenance window and downtime estimate.
  Authorization covers one execution unless it explicitly permits recurring automation. It lapses
  if the approved scope, commit, target or expected effect changes.
- Destructive operations MUST be authorized separately and by name. These include wiping,
  reinstalling, deleting data, volumes or backups, and removing the last working access path.
- Recurring automation MAY run under a standing authorization from Amos that states its scope,
  limits, stop conditions and how to disable it. Each run MUST record its result and alert on
  failure. Standing authority MUST NOT cover destructive operations except
  scheduled expiry of backups and logs under separately approved retention rules.
- Silence, a green check, an agent's recommendation or a relayed message is not authorization.

Rationale: on a single host, one mistaken action can take down every application at once.

### II. Reproducible Infrastructure and Visible Drift

- Host and platform configuration MUST be defined in this repository. Steps that cannot be
  automated, such as provider or DNS actions, MUST have a versioned runbook with a check.
- External dependencies MUST be pinned to reviewed versions, with integrity verified where the
  source supports it.
- Each planned apply MUST include a preview of its effect before authorization. Applying the
  same desired state twice with unchanged inputs MUST produce no further change. One-time
  migrations MUST instead detect prior completion and refuse unsafe repetition.
- Drift MUST be checked before each apply and on a schedule defined in a specification. Checks
  MUST be read-only and MUST NOT correct drift automatically.
- Detected drift MUST be recorded and then either adopted through review or reverted through an
  authorized change. Unexplained drift MUST be treated as a possible security incident.

Rationale: a host that cannot be recreated from reviewed sources cannot be recovered reliably.

### III. Least Privilege and Secret Safety

- Every person, service and automation MUST have its own identity with only the access its
  documented purpose needs. Shared administrator credentials MUST NOT be used.
- Agents MUST NOT receive or use platform, DNS, provider or deployment credentials, connect
  to live systems, trigger deployments or perform live operations, even during incidents.
- Repository access that can change a deployment workflow or obtain its secrets MUST be treated
  as production access. Before enabling deployments, remove such agent access or document
  Amos's explicit, time-bound acceptance of the indirect risk and compensating controls.
  Acceptance never permits an agent to obtain secrets, bypass review or merge a release.
- Secrets, private keys, live inventories, infrastructure state, unredacted logs and backup data
  MUST NOT enter Git, prompts, tickets or review evidence. Examples MUST use fake values.
- Each secret MUST have a recorded owner, purpose, scope and rotation procedure, without its value.
- An exposed secret MUST be revoked or rotated. Deleting it from a file or from history is not
  sufficient.
- Network exposure MUST be denied by default. Each public entry point MUST be listed and justified.

Rationale: narrow, attributable access limits the damage from one leaked key or compromised app.

### IV. Isolation Within Measured Capacity

- Each application environment MUST have separate identities, secrets, storage, network
  boundaries and deployment permissions. Access across them MUST be denied by default.
- Development MUST NOT be able to read, change or deploy to production, or use production data
  or secrets.
- Plans MUST test isolation with attempts that are expected to fail, not only successful paths.
- Every workload MUST declare limits for compute, memory, storage and log growth. Development
  MUST NOT be able to exhaust resources reserved for production or host administration.
- Before a workload is added or enlarged, its plan MUST compare measured host usage and the
  declared limits, including backup and deployment peaks, with a headroom limit approved in a
  specification. If it does not fit, it MUST NOT be deployed.
- Plans MUST state that environments on one VPS share the host, kernel, provider and outages.
  Logical separation MUST NOT be described as high availability or full security isolation.

Rationale: sharing one host is economical only while neighbours cannot harm or starve each other.

### V. Proven Recovery and Safe Rebuild

- Before relying on the platform, its specification MUST define recovery time and acceptable
  data loss for the host and shared services. Before a workload stores persistent data, its
  specification MUST list that data, its owner, acceptable data loss, recovery time and
  retention. Amos MUST approve these targets.
- Specifications MUST also name data the platform does not hold and therefore cannot restore,
  such as data kept only in users' browsers.
- Backups MUST be encrypted, stored outside the VPS and its failure domain, and protected from
  deletion by workloads. Recovery keys MUST be available without the VPS.
- Provider backups alone are not proof of recovery. Each backup job MUST report success or
  failure. A recovery method is proven only by a test restore to an isolated target independent
  of the original VPS. Evidence MUST record backup age, integrity and application checks,
  elapsed time and whether recovery targets were met.
- Restore tests MUST be repeated on a schedule defined in a specification and after any change
  to backup method, data layout or keys.
- Before a wipe or reinstall, all of the following MUST be shown for the affected host:
  1. a complete inventory of data, workloads, configuration and external dependencies;
  2. a current, successfully test-restored backup of all data to retain, or Amos's recorded
     confirmation after inventory review that nothing needs preserving;
  3. a successful rebuild from this repository on a disposable target independent of the VPS;
  4. working recovery access that does not depend on the host;
  5. an ordered runbook with checks, a point of no return and a fallback;
  6. Amos's explicit go/no-go decision after reviewing this evidence, with separate
     destructive authorization under Principle I required to proceed.
- If any item is missing, stale or failed, the wipe or reinstall MUST NOT start.

Rationale: an untested backup or rebuild procedure is an assumption, not a recovery path.

### VI. Observable and Maintained Operations

- Before production use, each workload and the host MUST have health, capacity, backup and
  certificate checks where applicable, plus an alert path that Amos has tested.
- Total host failure MUST be detectable from outside the VPS.
- Logs MUST support investigation without exposing secrets or unnecessary personal data. Their
  size and retention MUST be limited.
- Supported versions, security updates and expiry dates MUST be tracked. Each plan MUST define
  who maintains the component, how it is updated and how a failed update is recovered.
- Every production service MUST have a runbook for failure, recovery and suspected compromise.
- In an incident, only Amos MAY take emergency containment action before normal review and
  recording. This never waives destructive authorization or Principle V. Amos MUST record the
  action afterwards and reconcile any drift through review before resuming routine changes.
- Each incident MUST produce a redacted record of impact, timeline, cause if known and follow-up.

Rationale: one operator needs early warnings and written procedures, not reliance on memory.

## Roles and Boundaries

| Role | Responsibility | Limit |
|---|---|---|
| Amos (owner) | Administration, provider account, DNS, secrets, merges, risk acceptance, all live actions | Live actions follow Principle I |
| Jasper | Coordinates work, evidence and reviews | No live access; cannot authorize |
| Ops agent | Advises on plans, runbooks, capacity and recovery | Advisory only; no live access |
| SecOps agent | Reviews security independently of the change's authors | No live access; cannot accept risk |
| Other agents | Write specifications, code and tests as assigned | No live access; cannot authorize |

**Application releases.** Application code and release rules stay in the application's repository.
Release automation separately authorized by Amos MAY deploy without a further approval under this
constitution, provided that it:

- changes only its own application, in the environments its contract allows;
- cannot administer the host, change platform configuration or reach other workloads;
- follows its application's release, verification and rollback contract.

A merge in this repository MUST NOT start an application release, and an application release MUST
NOT apply infrastructure. A platform change that affects a release contract MUST be reviewed
against that contract before authorization. Creating or widening an automation's host access is a
live infrastructure change under Principle I.

## Development Workflow and Quality Gates

For platform features, Amos MUST review and merge each Spec Kit stage in a separate pull
request before the next begins: specification, plan, tasks, then implementation with convergence
checks. Documentation-only changes require review but not a live change record.

| Gate | Required evidence |
|---|---|
| Specification | Scope, owner, data, exposure, and measurable targets approved by Amos |
| Plan | Constitution Check for Principles I–VI, threat and capacity assessment, recovery approach |
| Tasks | Traceable tests, failure cases, verification steps and operator-only work identified |
| Implementation | Convergence against the specification, test results, effect preview and runbooks |
| Every merge | Applicable checks passed, reviews recorded and unresolved risks identified |
| Planned live change | Merged commit, drift check, effect preview, recovery path, authorization record |
| After execution | Verified live result, drift check, redacted evidence and open risks |

- SecOps MUST review changes to access, secrets, network exposure, isolation, backups, deployment
  boundaries or destructive procedures. A change's author MUST NOT be its independent reviewer.
- Ops MUST be consulted on changes to capacity, maintenance, monitoring, recovery or rebuild.
- Open security findings MUST be resolved or explicitly accepted by Amos, with a reason and a
  review date, before a live change.
- Evidence MUST identify the commit, environment, date and result. Checks that were not run MUST
  be reported as not run.
- Review gates that the hosting service does not enforce still apply and MUST be checked manually.

## Governance

- This constitution takes precedence over other practices in this repository. It does not replace
  an application's own constitution or release contract. Conflicts between them MUST be resolved
  by Amos before the affected change proceeds.
- **Adoption**: this version takes effect only when Amos merges it. Until then it is a proposal.
  Adoption does not authorize any live change.
- **Amendments**: changes MUST be proposed in a pull request that states the reason, the effect on
  existing specifications, plans and operations, and any migration steps. SecOps MUST review
  changes to Principles I–V or to Roles and Boundaries. An amendment takes effect when Amos merges it.
- **Versioning**: MAJOR removes or incompatibly redefines a principle or governance rule. MINOR
  adds a principle or section or materially expands guidance. PATCH clarifies without changing
  meaning.
- **Exceptions**: an exception MUST be recorded in the plan's Complexity Tracking table with its
  reason, scope, risk, rejected alternative and expiry date, and approved by Amos. The rules on
  explicit authorization, agent access to live systems and pre-wipe safeguards allow no
  exceptions, only amendments.
- **Compliance**: every plan and pull request MUST be checked against this constitution. Compliance
  of the running platform MUST be reviewed after each incident or rebuild and on a schedule
  defined in a specification.

**Version**: 1.0.0 | **Proposed**: 2026-12-27 | **Last Amended**: 2026-12-27

**Ratification date**: the UTC merge date of the initial adoption pull request on `main`.
