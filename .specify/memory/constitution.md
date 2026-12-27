# Softroad Infrastructure Constitution

This constitution governs the shared Softroad platform: one small, self-managed VPS intended
to host multiple applications with separate development and production environments. It sets
rules, not tools or service targets. Those belong in reviewed specifications and plans.

## Core Principles

### I. Human Authorization (NON-NEGOTIABLE)

- Only Amos may approve or merge pull requests, authorize live work or accept risk. Agents
  MUST NOT approve or merge PRs, dispatch or re-run releases, or record decisions for Amos.
  Agent reviews are advisory. These limits cover both platform and application repositories.
- For each decision, including adoption, Amos MUST record the scope, exact revision where
  applicable, and date through a channel agents cannot write to or impersonate him on.
  An agent-accessible account cannot prove his decision. For initial adoption under such an
  account, Amos MUST first record the exact PR head in an owner-only channel, then personally
  merge it. Thereafter owner and agent accounts MUST be separate.
- Merging to this repository approves its content only. It MUST NOT trigger or authorize an
  apply, restart, reinstall, wipe or any other live change.
- Amos MUST explicitly authorize each planned live infrastructure change before execution. The
  record MUST name the reviewed commit, target, operations, expected effect, abort criteria
  and recovery path. Disruptive work MUST have an agreed maintenance window and downtime estimate.
  A one-time authorization expires after execution or if the commit, scope, target or expected
  effect changes.
- Destructive operations MUST be authorized separately and by name. These include wiping,
  reinstalling, deleting data, volumes or backups, and removing the last working access path.
- Standing authorization for recurring automation MUST identify the approved automation revision,
  allowed inputs and targets, limits, stop conditions, disable procedure and review deadline.
  Workload versions may vary within that grant. Changes outside it, revocation or overdue
  review MUST stop execution until Amos renews the grant. Each run MUST record its result
  and alert on failure. Only scheduled log and backup expiry under separately approved
  retention rules may use standing authority for destructive operations.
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
- Agents MUST NOT receive platform, provider, DNS or deployment credentials, use authenticated
  or non-public platform access, deploy, or perform live operations, even in incidents.
  Read-only checks of public DNS and unauthenticated public HTTPS endpoints are permitted
  within the assigned role. They MUST NOT change state or use an owner's session.
- Treat any ability to cause or alter a production release or obtain its secrets as production
  access. This includes direct pushes, merges, workflow edits, dispatches and re-runs, package
  writes, settings changes, and access via Amos's credentials, devices or signed-in sessions.
- Before provisioning deployment secrets or enabling deployments, whichever comes first,
  Amos MUST verify that no agent has production access, including via indirect paths.
  Agents needing repository access MUST use distinct, limited contributor identities.
  Enforce this technically and test denials. If separation fails, disable affected automation
  and revoke affected credentials. Proposed changes MUST NOT take effect without owner review.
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
- If the CI service cannot separate environment secrets, the entire shared repository and
  its privileged workflows form one production trust boundary. Before enablement, Amos MUST
  record the residual risk, controls and review date. This does not permit dev jobs, untrusted
  code or agents to obtain production privileges. If that cannot be enforced, block deployment.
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
  deletion or alteration even if the VPS or any workload is compromised. Retention enforcement
  and recovery keys MUST be independent of the VPS.
- Provider backups alone are not proof of recovery. Each backup job MUST report success or
  failure. A recovery method is proven only by a test restore to an isolated target independent
  of the original VPS. Evidence MUST record backup age, integrity and application checks,
  elapsed time and whether recovery targets were met.
- Restore tests MUST be repeated on a schedule defined in a specification and after any change
  to backup method, data layout or keys. Restored copies MUST inherit the source's protections
  and be securely removed after testing under an explicit cleanup authorization.
- Before deleting any persistent data, including volumes or databases, Amos MUST verify a
  restorable copy or explicitly accept the specified loss. Neither substitutes for destructive
  authorization. Approved retention rules MUST document accepted loss at expiry; they MUST NOT
  remove the last copy still required for recovery.
- Before a wipe or reinstall, all of the following MUST be shown for the affected host:
  1. a complete inventory of data, workloads, configuration and external dependencies;
  2. stop writes and verify the inventory. Before the point of no return, test-restore a final
     backup of all data to retain or, only if nothing needs preserving, obtain Amos's recorded
     confirmation of that finding and acceptance of the loss. Resumed writes invalidate this check;
  3. a successful rebuild from this repository on a disposable target independent of the VPS;
  4. working recovery access that does not depend on the host;
  5. an ordered runbook with checks, a point of no return and a fallback;
  6. Amos's explicit go/no-go decision after reviewing this evidence, with separate
     destructive authorization under Principle I required to proceed.
- For a failed or compromised host, recover on a new host and preserve the original for
  investigation unless Amos records why that is infeasible. Only where information or data
  is unrecoverable or untrustworthy may Amos satisfy the affected parts of items 1–2 by
  recording the available inventory, missing evidence, alternatives and explicit acceptance
  of the resulting loss. Preserve and verify recoverable data. Items 3–6 still apply.
- If any applicable condition is missing, stale or failed, the wipe or reinstall MUST NOT start.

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
  recording. Containment is limited to isolating systems, stopping services, revoking access
  or preserving evidence. It never waives destructive authorization or Principle V. Amos MUST
  record actions afterwards and reconcile drift through review before resuming routine changes.
- Each incident MUST produce a redacted record of impact, timeline, cause if known and follow-up.

Rationale: one operator needs early warnings and written procedures, not reliance on memory.

## Roles and Boundaries

| Role | Responsibility | Limit |
|---|---|---|
| Amos (owner) | Administration, provider account, DNS, secrets, merges, risk acceptance, all live actions | Live actions follow Principle I |
| Jasper | Coordinates work, evidence and reviews | Cannot authorize or operate the platform |
| Ops agent | Advises on plans, runbooks, capacity and recovery | Advisory only; no live access |
| SecOps agent | Reviews security independently of the change's authors | No live access; cannot accept risk |
| Other agents | Propose specifications, code and tests as assigned | Cannot authorize or operate the platform |

**Application releases.** Application code and release rules stay in the application repository.
Release automation requires standing authorization under Principle I. The platform MUST enforce
which application, environments and operations each deployment identity can use. It MUST deny
host administration, platform changes and access to other workloads. An application contract
cannot widen these rights. Widening them requires a reviewed platform change and a new grant.
Any platform change affecting a release contract MUST be checked against it before authorization.

Within that grant, the application MUST follow its verification, release and rollback contract.
For Workshop Inventory, Amos's merge to application `main` authorizes automatic promotion of
one tested digest through healthy development to production without a second approval. Only
Amos may request a preview or manual rollback. Previews are development-only; the next successful
main deployment replaces them. A platform merge MUST NOT start an application release.

Before disruptive maintenance, Amos MUST block affected releases, previews and rollbacks and
verify that in-flight work has stopped. Resume only after verifying platform health, isolation
and release readiness. Revalidate queued requests against current approvals; reject stale work.

## Development Workflow and Quality Gates

For platform features, Amos MUST review and merge each Spec Kit stage in a separate pull
request before the next begins: specification, plan, tasks, then implementation with convergence
checks. Documentation-only changes require review but not a live change record.

Routine and urgent security patches within existing scope MAY use one focused PR instead
of four stages. Record the advisory or reason, scope, risk, tests, rollback and verification
in that PR. Expedite urgent fixes by prioritizing review, not skipping it. SecOps review,
applicable checks, owner merge and separate live authorization remain mandatory. This path
cannot expand privileges, introduce features or amend policy.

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
  review date, before a live change. This cannot override the non-waivable rules below.
- Evidence MUST identify the commit, environment, date and result. Checks that were not run MUST
  be reported as not run. Templates cannot make tests of applicable controls optional.
- Review gates that the hosting service does not enforce still apply and MUST be checked manually.

## Governance

- This constitution takes precedence over other practices in this repository. It does not replace
  an application's own constitution or release contract. Conflicts between them MUST be resolved
  by Amos before the affected change proceeds.
- **Adoption**: this proposal takes effect only on Amos's merge with Principle I evidence.
  Adoption does not authorize any live change.
- **Amendments**: changes MUST be proposed in a pull request that states the reason, the effect on
  existing specifications, plans and operations, and any migration steps. SecOps MUST review
  every substantive change, including emergency powers, exceptions and governance, regardless
  of its label. Only purely editorial PATCH changes are exempt. Amendments require Amos's merge.
- **Versioning**: MAJOR removes or incompatibly redefines a principle or governance rule. MINOR
  adds a principle or section or materially expands guidance. PATCH clarifies without changing
  meaning.
- **Exceptions**: an exception MUST be recorded in the plan's Complexity Tracking table with its
  reason, scope, risk, rejected alternative, expiry date and reference to Amos's approval.
  Expiry is non-compliance and blocks related changes until resolved or explicitly renewed.
  Neither exceptions nor risk acceptance may waive owner authorization, independent review,
  agent access limits, platform-enforced release boundaries or destructive safeguards. Changing
  these rules requires an amendment.
- **Compliance**: every plan and pull request MUST be checked against this constitution. Compliance
  of the running platform MUST be reviewed after each incident or rebuild and on a schedule
  defined in a specification.

**Version**: 1.0.0 | **Proposed**: 2026-12-27 | **Last Amended**: 2026-12-27

**Ratification date**: the UTC merge date of the initial adoption pull request on `main`.
