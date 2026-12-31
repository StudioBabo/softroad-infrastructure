# Data Model: Shared Softroad application platform

**Plan**: [plan.md](./plan.md) | Record formats: [owner-records.md](./contracts/owner-records.md)

The platform stores operating records, not application data. All identifiers in examples are synthetic.

## Relationships

```text
Workload 1──2 Environment 1──n Release entry n──1 Run evidence
                  │                    │
                  │                    └──0..1 Decision (preview, redeploy)
                  ├──1 active Grant ──1 Automation revision
                  └──0..n Hold ──1 Decision (resume)

Platform commit 1──n Platform change ──1 Decision (platform-change)
Host 1──1 Ledger epoch        Host 1──n Resource state
Host 1──n Backup slot 1──n Recovery point 1──n Copy check
                                  └──0..n Restore test
Rebuild evidence set ──1 Decision (record: go/no-go) ──1 Decision (destructive)
```

## Workload

| Field | Rule |
|---|---|
| `name` | `workshop-inventory`; unique |
| `owner` | Amos |
| `image_repository` | One exact repository |
| `persistent_host_data` | `none`. Any other value needs approved recovery targets first |
| `external_data` | Browser inventory; not recoverable by the platform |
| `limits` | CPU, memory, processes, disk and logs per environment; all required |

## Environment

| Field | Rule |
|---|---|
| `target` | `development` or `production` |
| `origin` | `https://dev.softroad.ch` or `https://softroad.ch`; fixed |
| `entry_account`, `runtime_account`, `port`, `file_system` | Unique; never shared |
| `allowed_operations` | Development: release, preview, redeploy. Production: release, redeploy |
| `live` | Latest observed reference and version, or `unknown` |

## Grant

Standing authorization for one application and target. Fields and limits are defined in the
[contract](./contracts/owner-records.md#grant-standing-authorization).

```text
signed ──submit──> active ──review_by passed──> expired
                     ├──higher serial accepted──> superseded
                     ├──file removed───────────> revoked
                     └──new ledger epoch───────> invalid
```

Only `active` permits a request. No state leads back to `active`; Amos issues a new grant.
The grant binds a trusted `main` baseline and the owner's check of the sole bypass actor to the
repository, owner rule ID and revision. A protection gap invalidates this evidence. Cache verified
merge facts only by repository, grant serial, target, epoch and commit, never as a substitute for
current rule or capacity checks. Host jobs such as certificate renewal use separate scoped grants.

## Decision

One-time authorization or signed statement. Types: `preview`, `redeploy`, `resume`,
`platform-change`, `destructive`, `record`.

```text
signed ──submit──> pending ──matched and authorized──> consumed
                      ├──expires_at passed───────────> expired
                      ├──withdrawn by Amos───────────> withdrawn
                      └──new ledger epoch────────────> invalid
```

`consumed` is final, whatever the result. `record` has no executable state.

## Release ledger

| Field | Rule |
|---|---|
| `entry_id` | Unique, sortable |
| `epoch` | Random UUID of the current ledger; replaced on restore |
| `application`, `target`, `operation` | Derived by the verifier |
| `reference`, `commit`, `digest` | Exact validated values |
| `run_id`, `run_number`, `run_attempt`, `jti` | From verified claims; attempt is always 1 |
| `grant_id`, `grant_serial`, `decision_id` | Decision required for preview and redeploy |
| `automation_revision` | Value computed by the verifier |
| `requested_at`, `authorized_at`, `finished_at` | UTC |
| `state`, `failed_check` | See below; detail is never sent to public logs |
| `live_version` | Observed after execution |

Unique: `jti`; `decision_id`; and `(application, target, run_id)` among authorized entries.

```text
received ──any check fails──> denied
    └──all checks pass──> authorized ──V13 fails──> denied
                              └──> executing ──healthy──> succeeded
                                       ├──unhealthy────> failed
                                       └──interrupted──> unknown ──> target held
```

- `authorized` already consumes the run and decision. A later V13 denial does not return them.
- There is no automatic transition out of `failed` or `unknown`.
- A preview entry can never satisfy a production check.
- `highest_serial` per application and target is stored separately and never decreases in an epoch.

## Hold

| Field | Rule |
|---|---|
| `scope` | One target or all |
| `reason` | `maintenance`, `incident`, `manual`, `production_failure`, `drift`, `epoch` |
| `set_at`, `set_by` | Owner or named automatic check |
| `lifted_at`, `decision_id` | Requires a consumed `resume` decision |

Several holds may exist together. All must be lifted. `lifted_at` is also the earliest accepted
creation time for later runs.

## Platform change

`commit`, `host_id`, `inputs_sha256`, `preview_sha256`, `decision_id`, start and end time, changed
resources, result and result of the second preview.

```text
staged → previewed → authorized → applying → verifying → complete
              any mismatch or failure ──> stopped (owner decides next step)
```

## Resource state

One per resource: CPU, memory, and space and inodes for each file system. Rules are in
[host-boundary.md](./contracts/host-boundary.md#runtime-states).

| Field | Rule |
|---|---|
| `usable`, `remaining` | Integers. CPU `remaining` uses the five-minute average |
| `state` | `OK`, `WARN`, `BLOCK` or `UNKNOWN` |
| `last_known_state` | Preserve the last valid severity across missing samples; no prior state means admission stays blocked until a complete valid window exists |
| `cpu_samples` | Timestamped one-minute values retained with rolling results for peak review; never fill gaps with zero |
| `entered_at`, `clear_count` | `clear_count` returns to 0 after any value below the clearing limit or any gap |

```text
OK ──30% or less──> WARN ──less than 25%──> BLOCK      (first evaluation; OK may go straight to BLOCK)
OK <──33% or more, 15 in a row── WARN <──28% or more, 15 in a row── BLOCK
any ──missing or invalid sample──> UNKNOWN ──valid samples──> worse of previous and measured state
```

## Backup slot

| Field | Rule |
|---|---|
| `slot` | 00:00 or 12:00 UTC |
| `deadline` | `slot` plus 60 minutes |
| `attempts` | One recovery point per upload; an attempt never overwrites another |
| `result` | `pending`, `good` or `missed`. A copy that becomes good later updates last-good age but does not erase `missed` |

## Recovery point

| Field | Rule |
|---|---|
| `object`, `version_id`, `uploaded_at` | From provider metadata; require an exact match to the archive version named by the receipt |
| `receipt_object`, `receipt_version` | Separately locked under `receipts/<host-id>/`. B reads only receipts and provider metadata, never archive bytes |
| `snapshot_at` | From the receipt; compared with `uploaded_at` and, in C3, with the manifest and content |
| `platform_commit`, `ledger_epoch` | From the manifest |
| `sha256`, `size`, `method_fingerprint` | From the receipt; compared with storage and the approved value |
| `locked_until` | At least 30 days after upload |
| `checks` | C1 reported by the host; C2 and C3 by the checker; each `passed`, `failed` or `not run` |
| `status` | See below |

```text
uploaded ──receipt and every required check passed──> good ──full restore passed──> restore-tested
    ├──no receipt by the deadline──> incomplete
    └──any check failed────────────> rejected
good or restore-tested ──later damage or failed restore──> rejected
any ──separate destructive decision──> deleted
```

- Required checks are C1–C3 with option A and C1–C2 with option B. Until
  [D10](./contracts/recovery.md#open-decision-d10) is decided, no copy may be `good` for live reliance.
- `last_good_age` is now minus the `snapshot_at` of the newest `good` or `restore-tested` copy. With no such
  copy it is `unknown`, which alerts and blocks like an exceeded limit.
- The newest good copy and two restore-tested copies can never be deleted.

## Restore test

`recovery_point`, `method_fingerprint`, `recovery_key` (primary or spare), target, copy age, elapsed time,
service and isolation results, `passed_at`. It expires after 90 days, after 30 days as evidence for destructive
work, and at once when the method fingerprint changes.

## Evidence record

`id`, `subject`, `commit`, `environment`, `at`, `expected`, `actual`, `result`
(`passed`, `failed`, `blocked`, `not run`), `expires_at` and reviewer. Evidence that belongs to the
rebuild gate also carries the hash of its private source. It never contains the source.

## Data classification

Proposed for Amos's approval before reliance:

| Data | Owner | Priority | Maximum loss | Recovery time | Retention |
|---|---|---:|---|---|---|
| Platform definitions | Amos | 1 | None after merge | 24 h | Permanent in Git |
| Private inputs and secret register | Amos | 1 | None after change | 24 h | Current plus two earlier versions |
| Grants, decisions and ledger | Amos | 2 | 24 h | 24 h | Active ledger; backups at least 30 days |
| Sanitized evidence | Amos | 3 | 24 h | 7 days | 1 year |
| Capacity samples and raw logs | Amos | 4 | Accepted | None | 14 days |
| Certificates and SSH host keys | Amos | 2 | Recreated | 24 h | Not retained |
| Application images | Application | 2 | Recreated or pulled | 24 h | Registry policy |
| Existing content of the current VPS | Amos | **Unclassified** | **Blocks rebuild** | — | — |
| Browser inventory and photos | App user | Outside platform | Not recoverable here | — | User's device |
