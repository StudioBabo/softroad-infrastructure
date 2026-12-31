# Implementation Plan: Shared Softroad application platform

**Branch**: `plan/shared-platform` | **Date**: 2026-12-30, revised 2026-12-31 | **Spec**: [spec.md](./spec.md)

**Input**: Merged specification at `0706f45754ee95253f6bc901e3ab21e0fbc6786f`

**Status**: Proposed for owner review. Nothing here has been implemented, provisioned or tested on a
host. Approval of this plan authorizes no live action, purchase or grant.

## Summary

Run Workshop Inventory's development and production environments on one Debian server, defined
entirely in this repository. Amos applies changes himself, using signed one-time decisions. The
platform can be rebuilt on another host from a commit, encrypted private inputs and a protected
backup. Every backup copy is checked outside the host. How far that check may go is an open owner
decision, [D10](./contracts/recovery.md#open-decision-d10), which blocks reliance on the platform.

The central part is a **release verifier on the host**. For each deployment it combines three
independent facts: a standing grant signed by Amos's hardware key, an identity token signed by
GitHub that is bound to this session and image digest, and the automation revision that the
verifier computes itself from the calling commit. A changed workflow cannot approve itself, and a
captured request cannot be replayed. Previews and rollbacks also need a signed one-time decision.

| Artifact | Content |
|---|---|
| [research.md](./research.md) | Decisions, evidence and rejected alternatives |
| [data-model.md](./data-model.md) | Records, states and data classification |
| [release-authorization.md](./contracts/release-authorization.md) | Verifier protocol, checks, replay protection and denials |
| [owner-records.md](./contracts/owner-records.md) | Grants, decisions, signing and private inputs |
| [host-boundary.md](./contracts/host-boundary.md) | Accounts, network, routing and capacity |
| [recovery.md](./contracts/recovery.md) | Backup, restore, disaster recovery and rebuild gate |
| [operations.md](./contracts/operations.md) | Changes, drift, alerts, maintenance and incidents |
| [workshop-inventory.md](./contracts/workshop-inventory.md) | Compatibility and required application changes |
| [quickstart.md](./quickstart.md) | Validation scenarios and evidence |

## Technical Context

**Language/Version**: Ansible (ansible-core 2.19 from Debian 13) for configuration; Python 3.13 for
the verifier and owner tools; POSIX shell only for the forced command

**Primary Dependencies**: Debian 13, systemd, nftables, OpenSSH, rootless Docker Engine 29.x with the
Compose plugin, Caddy 2.11.x, `python3-jwt` and `python3-cryptography` from Debian, Git, `age`,
SQLite. Exact versions and checksums are locked during implementation

**Storage**: SQLite release ledger and signed record files on the host; encrypted archives in
independent storage with a compliance-mode lock. No application data

**Testing**: pytest for contracts and records; ansible-lint and check mode; pytest-testinfra and
end-to-end scenarios on disposable virtual machines; synthetic GitHub issuer and repository

**Target Platform**: One amd64 VPS, reported as 2 cores, 8 GB memory and 100 GB disk. Usable values
are unverified

**Project Type**: Infrastructure as code with a small host service and owner command-line tools

**Performance Goals**: Authorization decision within 30 s excluding image pull; outage alert within
10 min; recovery within 24 h

**Constraints**: At least 25% of each resource free; no agent credentials or live access; no
unattended change; GitHub Free features only; at most 60 unauthenticated GitHub API requests per hour

**Scale/Scope**: One owner, one application, two environments, a few releases per day. A second
application needs a new admission check; CPU is the limiting resource

One trust decision, D10, remains open. Facts and purchases that only Amos can supply are listed
under [Owner dependencies](#owner-dependencies).

## Constitution Check

*Gate: passed for design before research and rechecked after the contracts were written.
"Pass" means that the design meets the rule. Operational proof is still required.*

| Principle | Design response | Before | After |
|---|---|---|---|
| I. Human authorization | Hardware-signed grants and decisions; separate destructive type; merges trigger nothing live; the software cannot wipe | Pass | Pass |
| II. Reproducibility and drift | One Ansible definition for rehearsal, apply and drift; pinned sources; preview hash bound to the decision; daily read-only comparison | Pass | Pass |
| III. Least privilege and secrets | Separate accounts per role and environment; agents see only schemas and synthetic data; private inputs encrypted outside Git | Pass | Pass |
| IV. Isolation and capacity | Separate daemons, file systems, networks and limits; tests that expect denial; allocation within 75% | Pass | Pass, subject to measured capacity |
| V. Recovery and rebuild | Independent locked copies, checks for every copy, restore tests and an eleven-item gate with separate destructive decision | Pass | Pass for design. **Reliance blocked** until D10 is decided |
| VI. Operations | Outside monitoring, two alert destinations, bounded logs, named maintainers and runbooks | Pass | Pass, subject to service selection |
| Roles and release boundary | Host enforces application, target and operation regardless of workflow content | Pass | Pass |

No exception is requested.

**Revisions for independent review, not findings of compliance**

1. A push identifies a run initiator, not the merger of each change. Require active owner-only
   protection, verified bypass membership and [merge history](./contracts/release-authorization.md#owner-merge-evidence)
   from a trusted commit. Protection gaps block deployment. No second approval for routine promotion.
2. Require a separate [standing grant](./contracts/owner-records.md#grant-standing-authorization)
   for certificate renewal. A one-time proxy change cannot authorize recurring work.
3. Cover privileged workflows, helpers, tools and their pins in the automation revision. Keep app
   inputs in merge review, never executing them in write or deployment jobs. The application must
   align its contract and restrict OIDC to deployment callers and their called jobs (A3, A12–A14).
4. D10 remains open. Before live use, Amos must record the scope of checker access and the
   cleanup interpretation in [D10](./contracts/recovery.md#open-decision-d10). No exemption is assumed.
   Use synthetic fixtures only until the decision; do not provision a checker identity or key.
5. Check current capacity at admission and again before execution. Missing or blocked capacity
   denies deployment independently of manual holds. This check does not authorize load shedding.

## Threat assessment

| Threat | Main controls | Remaining risk |
|---|---|---|
| Contributor or agent changes release automation | Host-computed revision must match a signed grant | Owner approves a harmful change |
| Contributor re-runs an owner run | First attempt only; both actors checked | — |
| Stolen deployment SSH key | Forced command; useless without a matching GitHub token and grant | Denied requests create noise |
| Stolen or replayed OIDC token | Session nonce, target and digest in its audience | — |
| Owner's GitHub account taken over | Cannot change automation, preview, roll back or lift a hold | Harmful application code could be merged and released |
| Owner's workstation compromised | PIN and touch for each signature; alert for each accepted record | Owner could be misled into signing |
| Container escape in development | Rootless account, own file system, limits and network rules | Shared kernel vulnerability |
| Host root compromised | Off-host locked backups, outside monitoring, rebuild on a new host | Full control of both environments until detected |
| Compromised host reports false backup success | Checks of every copy outside the host, last-good age, weekly deeper check and restore tests | Well-formed false data; with option B also unreadable content until the next restore test, up to 90 days |
| Backup checker broken or compromised | Read-only access, silence alert and weekly comparison by Amos | Weekly checks cover storage discrepancies only. A false readability result can persist until a restore (up to 90 days); option A exposes retained host backups if compromised |
| Backup storage account compromised | Compliance lock and client-side encryption | New uploads could be disrupted |
| GitHub, registry or DNS unavailable | Fail closed; running versions stay up | No releases; recovery may miss its limit |

## Capacity assessment

Proposed allocations total 1.40 of 2 cores, 3.5 of 8 GiB and 40 of 93 GiB. They **already include** the
operating system, proxy, verifier and backup. On paper this leaves 30%, 56% and 57% unallocated. It is an
illustrative upper allocation on reported capacity, not measured or safe headroom. Admission stays
blocked until Amos supplies usable values and the combined load test passes. See
[host-boundary.md](./contracts/host-boundary.md#resource-limits).

The following gates include Ops feedback. They are **proposals for Amos's approval, not measurements**:

| Area | Proposed gate | Contract |
|---|---|---|
| Reserve | At least 0.5 CPU, 2 GB memory and 25 GB disk free, nominally; inodes by percentage | [Admission](./contracts/host-boundary.md#proposed-admission-gates) |
| Thresholds | Warn at 30% remaining or less; block below 25%; no delay before either | [States](./contracts/host-boundary.md#runtime-states) |
| Clearing | 28% to leave block and 33% to leave warning, each for 15 minutes | Same |
| Load | 30 minutes of maximum mixed development load with production, backup, deployment and rollback | [Load test](./contracts/host-boundary.md#combined-load-test) |
| Backup | Every 12 hours, kept 30 days; each copy checked within 60 minutes; last-good age at most 13 hours in normal operation | [Evidence](./contracts/recovery.md#evidence-for-each-copy) |
| Weekly | Deeper check by Amos, independent of the checker | [Weekly check](./contracts/recovery.md#weekly-deeper-check) |
| Restore | Every 90 days, after every recovery change, and no older than 30 days before destructive work | [Restore](./contracts/recovery.md#restore-test) |
| Alerts | Outside outage notice in 10 minutes; backup failure or silence in 30; escalation in 5 | [Operations](./contracts/operations.md#checks-and-alerts) |

## Recovery approach

Rebuild definitions from Git, private inputs from the owner's encrypted bundle, and ledger state
from a locked backup. The target is state at most 24 hours old, which is not demonstrated until D10 is
resolved. Applications are redeployed by digest. Failed or suspect hosts are preserved and replaced. A
planned reinstall needs the full rebuild gate. See [recovery.md](./contracts/recovery.md).

## Project Structure

### Documentation (this feature)

```text
specs/001-shared-platform/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── checklists/requirements.md
├── contracts/
│   ├── release-authorization.md
│   ├── owner-records.md
│   ├── host-boundary.md
│   ├── recovery.md
│   ├── operations.md
│   └── workshop-inventory.md
└── tasks.md                     # next stage, not part of this plan
```

### Source Code (repository root)

```text
ansible/
├── site.yml
├── inventory/example.yml        # synthetic values only
├── versions.yml                 # snapshot time, exact versions and checksums
└── roles/{base,ssh,firewall,proxy,runtime,authz,backup,monitoring}/
src/softroad/
├── authz/                       # verifier, policy, claims, revision, ledger
├── records/                     # schemas, strict parsing, signature checks
├── ops/                         # stage, plan, apply, verify, drift, capacity
└── recovery/                    # archive, copy checks, restore, rebuild gate
bin/                             # thin command entry points
libexec/gate                     # SSH forced command
schemas/                         # grants, decisions, inputs, evidence
docs/runbooks/
tests/
├── unit/
├── contract/                    # synthetic issuer, repository and API
├── replica/                     # isolation, combined load, routing, operations
└── recovery/
.github/workflows/ci.yml         # read-only checks; no secrets or deployment
```

**Structure Decision**: One repository holds the host definition, verifier and owner tools, because a
grant must name one platform commit for all of them. Application code and its `wi-deploy` helper stay
in the application repository. Platform CI has no credentials and no route to the host.

## Delivery sequence

Each step is a reviewable change. Steps 1–6 need no live host and no real credentials.

1. **Records and verifier**: schemas, signatures, claims, revision, ledger and the denial suite.
2. **Host definition**: base, accounts, network, proxy, runtimes and limits on a replica.
3. **Release path**: gate, executor and synthetic releases across both targets.
4. **Change control**: preview, apply, drift, holds and maintenance.
5. **Recovery**: backup, copy checks, deadlines, restore, rebuild gate and disposable rebuild with
   synthetic storage. Build C3 only after Amos chooses option A.
6. **Operations**: checks, alerts, runbooks, load and outage tests on replicas.
7. **Application integration**: reviewed change in the application repository, then joint staging.
8. **Owner readiness**: dependencies below, private inventory, real backup destination, timed recovery.
9. **Live rebuild or first apply**: only through the rebuild gate and separate signed decisions.
10. **Enable releases**: verify agent denial first, then add deployment credentials, then sign grants.

## Requirement coverage

| Requirement | Design | Proof |
|---|---|---|
| FR-001, FR-002 | Owner records; platform change | Q1, Q7 |
| FR-003, FR-004 | Pinned definition, preview, drift | Q7, Q8 |
| FR-005 | Separate accounts, signatures, denial tests | Q1, Q2, Q3 |
| FR-006, FR-007 | Entry points, routing, DNS preconditions | Q4 |
| FR-008 | Runtime boundary and forced target | Q2, Q3 |
| FR-009 | Limits, admission, development suspension | Q5 |
| FR-010, FR-011 | Verifier, grants, ledger | Q2, Q6 |
| FR-012 | Holds and signed resume | Q6 |
| FR-013, FR-014 | Data classification; locked archives; evidence for each copy | Q9, Q11 |
| FR-015 | Independent restore test | Q9, Q10 |
| FR-016 | Rebuild gate | Q8 |
| FR-017 | Outside checks and two destinations | Q11 |
| FR-018 | Maintenance table, reviews, runbooks | Q12 |
| FR-019 | Private inputs, redaction, evidence format | Q1, Q12 |

| Outcome | Proof |
|---|---|
| SC-001 | Q7, Q8 |
| SC-002 | Q1, Q2, Q3, Q9 |
| SC-003 | Q2, Q4, Q6 |
| SC-004 | Q5 |
| SC-005 | Q10 |
| SC-006 | Q9 |
| SC-007 | Q11 |
| SC-008 | Q7, Q12 |

## Owner dependencies

| # | Needed from Amos | Blocks |
|---|---|---|
| D1 | Owner-only record of constitution adoption, specification targets and this plan | Reliance on any approval |
| D2 | Two PIN-protected FIDO2 keys, separate GitHub accounts, verified owner-only protection and trusted history baseline | Grants and releases |
| D3 | Private inventory, usable capacity, disk layout and rescue access of the current VPS | Admission and rebuild |
| D4 | Independent storage with compliance lock and separate write, owner-read and checker identities | Reliance |
| D5 | Outside monitoring service and two alert destinations | Production |
| D6 | Disposable target and an alternative provider, including spending approval | Rebuild and recovery proof |
| D7 | Review and merge of the application contract changes | Application tasks T024, T027–T032, T072–T074 |
| D8 | Working DNS, DNSSEC and CAA for both names | Public exposure |
| D9 | Acceptance or rejection of the remaining risks above, with review dates | Enablement |
| D10 | **New trust decision**: backup checker account and option A or B, recorded by Amos after SecOps review | Reliance, any 24-hour recovery claim, and tasks for C3 |

D1–D9 do not block the tasks stage after this plan is approved. D10 should be decided with this plan. If it
stays open, tasks may cover everything except C3.

## Complexity Tracking

No constitution violation requires justification.
