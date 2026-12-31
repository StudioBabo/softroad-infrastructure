# Quickstart: Validate the shared platform

**Plan**: [plan.md](./plan.md) | **Status**: Interface for implementation. No scenario below has been
run, and the commands do not exist yet.

All scenarios use disposable virtual machines, synthetic applications and synthetic secrets. Never
run them against the VPS, the production names, the real registry or real storage. Scenarios marked
**Owner** also need a later run by Amos with real services before reliance.

## Prerequisites

- A workstation with Git, Python 3.13, OpenSSH, `age` and a virtual machine tool
- Two clean Debian 13 machines: the *replica* (2 cores, 8 GB, 93 GiB) and an independent *restore* target
- A test OIDC issuer, a synthetic Git repository and simulated GitHub responses from `tests/contract`
- Two spare FIDO2 keys for signature tests. A software key is used only to prove rejection
- Local S3-compatible storage with Object Lock for development. It does not prove a provider
- A separate process and account for the backup checker, and a test clock for deadlines

```sh
python3 -m venv .venv && . .venv/bin/activate
pip install --require-hashes -r requirements-dev.txt
pytest tests/unit tests/contract
ansible-lint ansible/
bin/softroad-replica up --config tests/replica/example.yml
```

Expected: all tests pass without network access to GitHub or any private value.

## Q1 — Owner records

```sh
pytest tests/contract/test_records.py
git ls-tree -r -z --full-tree <synthetic-commit> -- .github deploy scripts | sha256sum
```

- Both hardware keys are accepted. Every invalid case in
  [owner-records.md](./contracts/owner-records.md#acceptance-tests) is denied.
- The revision equals the [test vector](./contracts/release-authorization.md#automation-revision).
- Planted synthetic secrets do not appear in Git, output or evidence.
- **Owner**: enroll the real keys and compare fingerprints offline.

## Q2 — Release authorization

```sh
pytest tests/contract/test_authorization.py
pytest tests/replica/test_release_path.py
```

- One synthetic digest passes development and production without a second approval.
- Every denial in [release-authorization.md](./contracts/release-authorization.md#acceptance-tests)
  leaves both live versions unchanged.
- A re-run with the owner's `actor_id` is denied. A changed helper is denied until a new grant exists.
- Deny an owner push following a non-owner merge, an inactive rule, changed bypass evidence,
  incomplete history and missing capacity. Repeat with protection or capacity lost just before execution.
- Verify that only the eligible callers and deploy job can obtain deployment identity. Check that
  no privileged job runs application code, package hooks or tests. Verify the pinned helper set.
- **Owner**: repeat with a real token on isolated staging. On a disposable repository, confirm
  that a bypass-list edit changes `updated_at`, invalidates the grant and denies a queued request.
  Rehearse a team membership change without assuming a rule timestamp change. Require separation
  and denial evidence before enablement. Record request use against the anonymous API budget.

## Q3 — Isolation

```sh
pytest tests/replica/test_isolation.py --report evidence/isolation.json
```

- The report lists allowed and denied results for each account, container and release key.
- Any unexpected access fails the run. SecOps reviews the report independently.
- **Owner**: verify that no agent has repository, package, device, session or release authority
  before adding any deployment credential. Repeat after each access change.

## Q4 — Routing

```sh
pytest tests/replica/test_routing.py
```

- Each name serves only its assigned version, including `/c/<synthetic-uuid>`.
- HTTP keeps host and path when redirected. Development sends `noindex`.
- Unknown names and the bare address serve no application. A stopped container never falls back.
- Header and cache results match the application contract.
- Exercise a valid renewal in staging. Remove, revoke and expire its grant separately: no issuer
  request, no replacement, an immediate alert, and the existing valid certificate still served.
  Verify no proxy background renewal and no authority over DNS or routing.
- **Owner**: complete DNS, certificate and outside port checks before exposure.

## Q5 — Capacity

```sh
bin/softroad-capacity check tests/replica/proposals/within-limit.json
bin/softroad-capacity check tests/replica/proposals/at-warning.json
bin/softroad-capacity check tests/replica/proposals/cpu-too-large.json
bin/softroad-capacity check tests/replica/proposals/no-measurements.json
pytest tests/unit/test_capacity_states.py
pytest tests/replica/test_combined_load.py --duration 30m
```

- Results are `ADMIT`, `ADMIT-WARN` at exactly 30% free, `BLOCK` naming CPU, and `BLOCK` naming
  missing data. Exactly 25% free is not blocked; anything less is.
- Warnings and blocks start at the first evaluation. They clear only after 15 good evaluations in a row,
  and a gap restarts the count. Insert a gap after 14 clearing samples under `BLOCK`: require a
  fresh CPU window and the full clearing sequence. Verify that a one-minute saturation peak is
  retained and a production health regression fails the test despite an acceptable rolling average.
- The [combined load test](./contracts/host-boundary.md#combined-load-test) overlaps 30 minutes of maximum
  mixed development load with production peak, a backup, a deployment and a rollback.
- At least 25% of CPU, memory, space and inodes remains at every evaluation. Production checks and new
  owner logins succeed every minute, and the previous version is live after the rollback.
- Disk use includes live, incoming and rollback images, compressed and unpacked, plus an interrupted pull.
- **Owner**: replace planning values with measurements from the selected VPS.

## Q6 — Preview, rollback and holds

```sh
bin/softroad-decide preview --pr 42 --head <synthetic-commit>
bin/softroad-decide redeploy --target production --reference <synthetic-reference> --kind rollback
pytest tests/replica/test_races_and_holds.py
```

- A preview works only for the signed head and only in development. The next release replaces it.
- A rollback works only for a version that previously succeeded on that target. Trigger a capacity
  denial before and after decision consumption. Follow [owner recovery](./contracts/operations.md#owner-recovery-after-a-capacity-denial):
  no bypass or replay, fresh decision and run after clearance, actual wait included in the outage budget.
  Test the incident path when time is insufficient. With one-minute sampling, verify a delayed
  report at 120 seconds and rejection above that age. Known gaps or `BLOCK` always deny.
- A hold set at any point blocks new work. Runs created before `resume` stay rejected.
- Killing the runner, verifier or executor produces a recorded result, never a silent retry.

## Q7 — Change and drift

```sh
bin/softroad-plan <commit>
bin/softroad-decide platform-change --commit <commit> --preview <hash>
bin/softroad-apply <commit> --decision <id>
bin/softroad-verify <commit>
```

- Missing, expired, reused or mismatched decisions stop before any change.
- The second preview reports zero changes.
- Introduced drift is reported and blocks changes, but is not repaired.
- A bad SSH rule is reverted automatically.

## Q8 — Rebuild gate

```sh
bin/softroad-rebuild-gate tests/recovery/evidence-complete.json
pytest tests/recovery/test_rebuild_gate.py
pytest tests/recovery/test_clean_rebuild.py
```

- Complete evidence prints `READY FOR OWNER DECISION`. It performs no action.
- Each missing or expired item prints `NO-GO` and its name, including a restore test older than 30 days.
- A clean rebuild passes service and isolation checks, and its second run changes nothing.
- **Owner**: rehearse with private inputs on an independent target no more than 30 days before use.

## Q9 — Backup and restore

```sh
pytest tests/recovery/test_backup.py
pytest tests/recovery/test_backup_checker.py
pytest tests/recovery/test_backup_deadlines.py
bin/softroad-restore --target restore --version <synthetic-version-id>
```

- Every copy gets separate C1, C2 and C3 results. Without option A, C3 is `not run`, never `passed`.
- Every fault in [recovery.md](./contracts/recovery.md#acceptance-tests) is rejected, alerts and leaves
  last-good age rising. A false success message from the host changes nothing.
- A silent host, checker or storage service alerts within 30 minutes of the deadline.
- One missed slot with working retries stays under 24 hours. Without retries the test reports a missed limit.
- The host and checker identities cannot change, delete or unlock a copy. The host holds no private key or
  read credential.
- A copy made for a wrong recovery key passes C3 but fails the restore test.
- A hidden or overwritten object is restored from its original version.
- A corrupt newest copy is reported, and the next copy is evaluated against 24 hours.
- Old grants and decisions fail after a restore. The spare recovery key works.
- The weekly check catches a storage mismatch. A correctly stored but unreadable archive can pass
  that check. Simulate a false C3 success and require the independent restore to catch the failure.
- With synthetic storage, allow B to read receipts and version metadata but deny archive bodies,
  including ranged and older-version reads. Disable the checker independently of the VPS and verify
  loss of access, failed evidence and an external silence alert. No live checker before D10.
- For A, require proof of per-check isolation, no swap, disk writes, dumps or snapshots and no
  residual plaintext. An unsupported control blocks A. Record C3 separately from a full restore.
- **Owner**: decide [D10](./contracts/recovery.md#open-decision-d10), then repeat with the chosen provider and
  checker. Record copy age and elapsed time.

## Q10 — Timed total loss

Start the timer when the outage is detected. Do not use the original host.

1. Provision the restore target and transfer synthetic private inputs.
2. Apply the approved commit and restore the newest valid copy.
3. Issue new test grants and redeploy both environments.
4. Stop the timer only after service and isolation checks pass.
5. Add separately measured provider, DNS and certificate time.

Pass: no more than 24 hours, with state no more than 24 hours old at the time of loss.
**Owner**: complete once at the alternative provider before reliance.

## Q11 — Alerts

| Simulated event | Limit to both destinations |
|---|---:|
| Replica off or one origin failing | 10 min |
| Failed backup or rejected copy | 30 min |
| Missed backup, with or without a message | 30 min after deadline |
| Backup checker silent | 30 min after its last signal |
| Last-good age reaches 18 h or 24 h | 30 min |
| Capacity at 30% free or less, or below 25% | 10 min after the first evaluation |
| Certificate with fewer than 21 days left | Next daily check |

Fail an attempt, retry and succeed before the alert deadline. Verify delivery within 30 minutes of
that first failure and retain the failure record. For a missed verification, time from the original
slot deadline. At 24 hours since the last good snapshot start, assert a recorded breach.
Repeat with one destination unavailable or unacknowledged; the independent second destination must
be reached within five minutes. Repeat with maintenance ending while a check still fails.
**Owner**: use the real service and destinations.

## Q12 — Operations review

- Rehearse every required runbook in [operations.md](./contracts/operations.md#incident).
- Prove log limits of 14 days and 1 GiB with synthetic volume.
- Show that overdue support, drift, grant and compliance reviews alert.
- Search all evidence for secrets, addresses, item data and container IDs.

## Evidence

| Field | Example |
|---|---|
| Scenario and environment | `Q3`, `replica` |
| Platform commit | `3333333333333333333333333333333333333333` |
| UTC time | `2027-01-15T10:00:00Z` |
| Expected and actual result | `production read denied`; `permission denied` |
| Result | `passed`, `failed`, `blocked` or `not run` |
| Limits | `synthetic issuer; provider storage not tested` |

A replica result never counts as proof for the live platform. Production reliance requires every
**Owner** item, resolved SecOps findings and separate signed decisions.
