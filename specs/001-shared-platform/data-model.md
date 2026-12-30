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
Host 1──1 Ledger epoch        Host 1──n Recovery point 1──n Restore test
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

## Recovery point

| Field | Rule |
|---|---|
| `object`, `version_id`, `created_at` | From storage, checked against the manifest |
| `platform_commit`, `ledger_epoch`, `sha256` | From the manifest |
| `locked_until` | At least 30 days after creation |
| `status` | `written`, `integrity-checked`, `restore-tested`, `corrupt`, `deleted by decision` |

The newest copy and two restore-tested copies can never be deleted.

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
