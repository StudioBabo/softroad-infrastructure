# Feature Specification: Shared Softroad application platform

**Feature Branch**: `spec/shared-platform`

**Created**: 2026-12-28

**Status**: Draft for owner review — targets are proposals, not operating commitments.

**Input**: Give Amos a repeatable way to host Workshop Inventory and future applications on one self-managed server. Keep development separate from production, prove recovery before replacing the existing installation, and keep live decisions with the owner.

[Platform constitution](../../.specify/memory/constitution.md) · [Quality checklist](checklists/requirements.md)

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Decide whether a clean rebuild is safe (Priority: P1)

As the owner, I need to know what would be lost, how to recover and exactly when I can still turn back. The existing host is not assumed empty.

**Why this priority**: A working replacement can be demonstrated without risking the original server.

**Independent Test**: Use a disposable target and a synthetic inventory with one retained file, one service and a dependency outside the server. Rehearse recovery without using the original host. Present a go/no-go record; do not perform a wipe.

**Acceptance Scenarios**:

1. **Given** an unclassified volume or missing dependency, **When** a rebuild is proposed, **Then** the owner sees the omission and the decision remains no-go.
2. **Given** a successful rehearsal, **When** writes resume after the final backup, **Then** the final check expires. Freeze writes again, reconcile the inventory and prove recovery of the new final state.
3. **Given** nothing must be retained, **When** Amos records that finding and accepts the specified loss, **Then** only the final data restore requirement falls away. The independent rebuild, recovery access, fallback, go/no-go and separate destructive authorization are still required.
4. **Given** a verified replacement, **When** the same approved configuration is applied again without changing inputs, **Then** no further change occurs and no one-time action repeats.
5. **Given** a rebuild rehearsal, **When** rescue access fails or the owner has not authorized this particular wipe, **Then** no destructive step starts. If a fault occurs before the point of no return, abort and return to the verified old host; afterwards follow the rehearsed, authorized fallback.

### User Story 2 - Run two environments without crossing boundaries (Priority: P1)

As the operator, I want to test a change at `dev.softroad.ch` without changing the version, data or authority of `softroad.ch`.

**Why this priority**: Sharing one server saves cost only if development cannot displace production or lock the owner out.

**Independent Test**: On an isolated replica, run distinct sample versions and disposable data for each environment. Exercise permitted and denied operations, including a development workload at its resource limit.

**Acceptance Scenarios**:

1. **Given** two versions, **When** either origin is opened over a secure connection, **Then** it serves only its assigned version, including direct container links. An unknown host does not serve either application.
2. **Given** development access, **When** it is used to read production data, change production, administer the host or control another workload, **Then** every attempt is denied and the protected state remains unchanged.
3. **Given** a proposed workload, **When** peak demand would consume the reserve or measurements are absent, **Then** admission stops with the limiting resource identified. Existing workloads remain unchanged.

### User Story 3 - Release only what the owner reviewed (Priority: P2)

As the owner, I want one application merge to release the same tested build through development and production, without granting platform administration to the release process.

**Why this priority**: Routine releases must not bypass the controls protecting every other workload.

**Independent Test**: Use a simulated approval record, two isolated targets and identifiable test builds. Exercise promotion, failed verification, expired authority and an overlapping preview. No live release is needed.

**Acceptance Scenarios**:

1. **Given** an active grant and the owner's application merge, **When** the tested version passes development checks, **Then** production receives that exact version without rebuilding or a second approval. A platform merge does nothing live.
2. **Given** a failed development check, changed version, unverified origin or expired grant, **When** promotion is attempted, **Then** it stops, reports what remains live and alerts Amos.
3. **Given** an owner-requested preview, **When** the next successful main release arrives, **Then** development switches to the release and a stale preview cannot replace it. A preview can never become a production release.
4. **Given** a maintenance or incident hold, **When** an old request is retried after recovery, **Then** the request must still be authorized and current or it is rejected.
5. **Given** a merge changes release automation without a matching grant, **When** the changed workflow asserts its own approval, **Then** a control outside the application repository rejects it even if all its checks are green. Neither target changes.

### User Story 4 - Detect trouble and restore service (Priority: P2)

As the sole operator, I want to know about outages even when the server cannot send a message and to have a recovery procedure I can use without it.

**Why this priority**: Provider backups and a running process do not demonstrate recoverability.

**Independent Test**: Simulate total loss of a test host, a missed backup and an expiring certificate. Verify notification at an independent destination and recover on another isolated target using only approved records and protected copies.

**Acceptance Scenarios**:

1. **Given** the test server is unreachable, **When** the outside check fails, **Then** the owner receives the affected service, time, impact and first recovery action within the proposed alert limit.
2. **Given** a corrupt latest copy, **When** a restore is attempted, **Then** the failure is recorded and an older verified copy is evaluated against the loss limit. A missed target is reported, not marked successful.
3. **Given** unexplained configuration drift, **When** a scheduled comparison runs, **Then** it reports the difference without fixing it. Planned changes stop pending investigation and owner review.

### Edge Cases

- A failed or suspected compromised host is preserved for investigation; use a new host and the constitution's incident recovery rules. Emergency containment never authorizes a wipe.
- Lost primary administrative access must not prevent recovery. Removing the last working access path is a separately authorized destructive action.
- A full development disk, a runaway log or an unavailable backup destination must not consume the administration reserve. Stop new admissions and notify Amos.
- If name ownership, routing or certificate validity is uncertain, stop public rollout and real label printing. Never redirect production links to development.
- If the owner cannot be reached, no approval is inferred. Only existing, valid and bounded automation may continue.

## Requirements *(mandatory)*

### Functional Requirements

**Authority and repeatability**

- **FR-001**: Only Amos may approve, merge, accept risk or authorize live operations. Record date, scope and applicable revision in an owner-only channel agents cannot write to or impersonate. Verify constitution adoption evidence before relying on it. No repository merge grants permission to administer or reinstall the host.
- **FR-002**: Each planned live change MUST identify the reviewed revision, target, actions, effect preview, abort conditions and recovery path. Disruptive changes need a window and estimated downtime. A one-time decision expires on execution or any change of scope, target, revision or expected effect. Destructive actions require separate named authorization.
- **FR-003**: The owner MUST be able to rebuild from versioned, reviewed definitions and checked instructions for external dependencies. Pin dependencies and verify integrity where supported. Repeating unchanged work MUST have no effect. Detect and refuse unsafe repeats of migrations.
- **FR-004**: Compare intended and actual state before each apply and at least daily. Report differences without automatic correction. Record the owner's decision to adopt or revert through review; investigate unexplained differences before proceeding.
- **FR-005**: Each person, service and automation MUST have a separate limited identity. No agent may use an owner session, have live credentials or exercise direct or indirect production authority. Before adding deployment secrets or enabling deployments, whichever comes first, Amos MUST verify denials covering repository writes, workflow edits, package publication, release controls, devices and authenticated sessions. Repeat denial tests after changes to access, settings or credentials before resuming automation. A contributor may propose a change but MUST NOT be able to release it. Failed separation requires disabling affected automation and revoking affected credentials.

**Hosting and isolation**

- **FR-006**: Deny external access unless listed and justified. The only proposed public application entry points are secure web access at `softroad.ch` (production) and `dev.softroad.ch` (development), with plain web requests redirected to the same secure host and path. Preserve `/c/<containerId>` and the application root. Keep development out of search indexes. Administration and recovery are owner-only, never public application routes.
- **FR-007**: Verify domain control, independent name resolution, certificate issuance and renewal, correct routing and the application’s security, caching and version checks before exposure. Neither environment may serve the other's content as a fallback. Additional applications require separately reviewed origins.
- **FR-008**: Separate identities, credentials, storage, network reach and release rights per application and environment. Development uses disposable data only. The host MUST enforce the allowed application, environment and operations for each deployment identity regardless of workflow content. Deny cross-target reads, changes, credential use and host administration by workloads and deployment identities. If the delivery service cannot isolate environment secrets, treat its entire privileged repository as production. Record controls, risk and review date; block enablement unless denial is proven for agents, untrusted code and development.
- **FR-009**: For every new or enlarged workload, compare measured host use and declared compute, memory, disk and log limits with the proposed reserve, including combined operating system, overlapping release, backup and maintenance peaks. Limit or suspend development first to preserve the reserve; an automated response requires a valid grant. Block on absent evidence or inadequate capacity. Limit development independently so production and owner access remain available.

**Release controls**

- **FR-010**: Require a standing grant identifying the automation revision, allowed inputs and targets, limits, stop conditions, disable procedure and review deadline. A control outside the application repository MUST enforce the grant against the actual automation revision. Changed automation MUST NOT deploy until Amos grants authority for that revision. Stop on revocation, expiry, unverified authority or out-of-scope inputs. Record version, target and outcome per run. Alert on failure. Do not accept a standing grant for destructive operations except constitution-permitted scheduled expiry.
- **FR-011**: Within that grant, honor the reviewed Workshop Inventory release contract. Only the owner's application merge may initiate automatic release. Verify the identical tested artifact and public version in development before promotion and verify production afterwards. Missing or stale evidence blocks promotion. Only Amos may request a development preview or a rollback to a proven compatible release. Verify the owner decision independently of the requesting workflow, including previews and rollbacks. A rollback does not restore browser data.
- **FR-012**: Before disruptive maintenance or on declaration of an incident, block affected releases, previews and rollbacks, confirm in-flight work has stopped and reject stale queued requests. Recheck platform health, isolation, current permissions and request freshness before resuming.

**Data and recovery**

- **FR-013**: Before relying on the platform, classify host and shared-service state by owner, recovery priority, maximum loss, recovery time and retention. Before any application stores persistent data, require separate approved targets. Workshop Inventory records, photos and event history stay on the user's device; the platform cannot recover them.
- **FR-014**: Keep encrypted, independently restorable copies outside the server and its failure domain. A compromised server or workload MUST NOT be able to alter, expire or delete protected copies. Keep recovery keys and retention enforcement independent. Report each backup outcome, including missed runs. Expiry requires separate approval and must never destroy the last required copy.
- **FR-015**: Prove recovery on an isolated target independent of the original server before reliance, on the agreed schedule and after changes to keys, backup method or data layout. Verify copy age, integrity, service behavior, isolation and elapsed time. Protect restored copies equally and obtain explicit cleanup authorization before removal.
- **FR-016**: Before a planned wipe or reinstall, require a complete private inventory of workloads, data, configuration and external dependencies. Amos must classify each entry for retention or explicitly accepted loss. Freeze writes and recheck the inventory. Take a final off-host backup and test-restore retained data independently with integrity and workload checks, or obtain Amos's recorded confirmation that nothing needs retention and acceptance of the loss. Require a successful independent rebuild from this repository, tested out-of-band access, ordered checks, point of no return, fallback, final owner go/no-go and separate destructive authorization. Missing or stale evidence means no-go. Verify owner access, isolation, workloads at their original origins and restored data before writes resume. A new origin could strand browser data and invalidate printed links.

  Before scheduling, Amos must approve the freeze and outage limits, evidence age, disposable rehearsal target and tested fallback for provider unavailability. Abort before the point of no return if the remaining window cannot accommodate completion and fallback.

**Operations and evidence**

- **FR-017**: Check service health, total host loss from outside, capacity, backup freshness and certificate expiry. Test independent delivery and escalation to a second owner-controlled destination before production. Escalate if delivery cannot be confirmed within five minutes. Suppress only named, expected failures during pre-authorized maintenance; continue monitoring and alert on unresolved failures at window end. Every alert MUST identify impact and an actionable response. Maintain bounded logs without inventory content, sensitive request details or credentials.
- **FR-018**: Assign maintenance ownership, track support deadlines and security fixes, and document update, failure, recovery and compromise procedures for the host and each production service. Record redacted incident impact, timeline, cause if known and follow-up. Review compliance after incidents and rebuilds and on the agreed schedule.
- **FR-019**: Keep secrets, private keys, actual inventories, private state, raw logs and backups out of source control, chat and review materials. Record only sanitized evidence with revision, date, environment and result, distinguishing failed, blocked and unrun checks. Track secret owner, purpose, scope and rotation procedure separately from values. Revoke or rotate exposed credentials.

### Key Entities

- **Workload**: an application with an owner, resource limits, data classification and allowed external exposure.
- **Environment**: one development or production instance with a distinct address, access boundary and running version.
- **Owner decision**: a dated, independently attributable approval with a defined scope and expiry conditions.
- **Recovery point**: a protected copy with creation time, integrity evidence and a tested recovery procedure.
- **Operational record**: a sanitized result linking an event or verification to an environment and revision.

## Success Criteria *(mandatory)*

### Measurable Outcomes

**Proposed for Amos's review.** These are acceptance targets, not measurements, grants, retention approvals or permission to purchase services.

| ID | Acceptance outcome | Evidence |
|---|---|---|
| **SC-001** | A clean rehearsal reproduces the approved host and shared services; the second unchanged run produces zero changes. Every missing rebuild prerequisite stops the rehearsal before destruction. | Independent rebuild record and one negative case per prerequisite. |
| **SC-002** | All tested unauthorized operations are denied, including cross-environment access, direct or indirect agent release authority and deletion of protected copies. No protected state changes. | Per-role allowed and denied results, independently reviewed. |
| **SC-003** | Both names serve the assigned version and preserve direct links. No unknown name serves either workload. All failed development, expired-grant, unapproved automation change and stale-preview cases leave production unchanged. | Routing tests and release histories, including one successful promotion of the identical build. |
| **SC-004** | At least 25% of usable processor capacity, memory and disk remains free after measured peak demand and proposed allocations. Measure the busiest rolling five-minute CPU average and lowest available memory and usable free disk at one-minute intervals. Under maximum allowed development load for 30 minutes, production checks and owner access succeed throughout. | Per-resource budget, peak observation during backup and release, and timed load rehearsal. |
| **SC-005** | Following total loss, recover host and shared services including both application origins within 24 hours of detection, using independently recoverable state no more than 24 hours old at the time of loss. Stop timing only when service and isolation checks pass. Include replacement provisioning and external dependencies in elapsed time. | Timed independent restore with service and isolation checks. A missed limit is a failure. |
| **SC-006** | Create a protected copy at least every 12 hours; retain recovery points for 30 days subject to authorized expiry. Test an independent restore at least every 90 days and after each material recovery change. | Copy and restore history with age and integrity results. Provider status alone is insufficient. |
| **SC-007** | Amos receives notice of total outage or failed health checks within 10 minutes of onset and failed or missed backups within 30 minutes of failure or deadline. Measure delivery, not human acknowledgement; the same deadlines apply to escalation, subject to FR-017. Warn when any reserve drops below 30% and at least 14 days before certificate expiry. | Timestamped test deliveries including a simulated offline server. |
| **SC-008** | Review support status and outstanding security updates at least weekly, drift at least daily, and compliance at least every 90 days and after each incident or rebuild. Limit routine operational logs to 14 days and the approved storage budget. | Dated review records and verified limits. No unapproved automatic deletion. |

## Assumptions

- Amos administers one existing self-managed server and controls the domains. Reported capacity is two cores, 8 GB memory and 100 GB disk. Confirm usable capacity before admission. All environments share the host and its outages; this is not high availability.
- The first workload is a static offline application. Additional workloads, public services, user-data backup, multiple servers and live provisioning are outside this specification. A disposable rehearsal target is a prerequisite, not a second permanently running server.
- Before planning, Amos reviews the scope, data classes, exposure, proposed targets and shared outage risk. Before reliance, confirm a suitable independent backup destination, recovery access, replacement capacity and an alert destination. Verify provider backup coverage, retention, survival after reinstall, rescue access and replacement-host availability. No provider feature or current host condition is assumed verified.
- Proposed limits for a planned rebuild, distinct from disaster recovery: two hours of write freeze, four hours of downtime and a rehearsal no more than 30 days old. Any material change invalidates the rehearsal immediately. Use a disposable test host and prepare an alternative provider fallback. These proposals do not authorize spend, a freeze or a rebuild.
- The [constitution](../../.specify/memory/constitution.md) governs reviews, escalation and live authorization. Ops advises on feasibility and SecOps independently reviews boundaries. Only Amos can approve the specification. A separate reviewed plan and task list must precede implementation.
