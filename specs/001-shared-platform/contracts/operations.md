# Contract: Changes, checks and maintenance

**Plan**: [../plan.md](../plan.md) | **Records**: [owner-records.md](./owner-records.md) |
Requirements: FR-002–004, FR-012, FR-017–019 | Outcomes: SC-001, SC-007, SC-008

## Platform change

Amos runs every step. A merge starts none of them.

| Step | Command (interface to implement) | Result |
|---|---|---|
| 1 | `softroad-stage <commit>` | Confirms that the commit is on platform `main` and copies it, root-owned, to the host |
| 2 | `softroad-plan <commit>` | Read-only drift check and change preview; prints commit, input hash and preview hash |
| 3 | `softroad-decide platform-change …` | Signed decision for exactly that preview |
| 4 | `softroad-apply <commit> --decision <id>` | Checks the decision, repeats step 2, stops if the preview differs, then applies |
| 5 | `softroad-verify <commit>` | Service, isolation, access and drift checks; second preview must be empty |

- The preview hash covers a sorted list of changed resources and actions. It excludes times and
  secret values.
- Before changing SSH, firewall or network settings, keep the current owner session open, test the
  rescue path, and schedule an automatic return to the previous settings. Cancel that return only
  after a new owner login succeeds.
- Before step 4, Amos confirms in the outside monitor that last-good age is at most 13 hours and that no
  restore test is overdue. Exceptions are the first apply on a new host, a change needed to repair backup or
  restore, and an urgent security fix for which Amos records the added risk in the decision. No exception
  applies to destructive work.
- One-time migrations store a completion marker and refuse to run again.
- `softroad-apply` refuses to delete persistent data, volumes, backups or the last access path.

## Drift

Every day, and before each apply, compare the host with the last applied commit in check mode.
Every managed task must support check mode; tests reject tasks that change state while checking.

- Report resource names and counts, never file contents or secret values.
- Never correct automatically. Any difference blocks planned changes. A difference in SSH, the
  verifier, grants or the executor also holds all releases.
- Amos records whether to adopt the difference through review or revert it. An unexplained
  difference is handled as a possible incident.
- A compromised host can hide its own drift. The rebuild rehearsal and outside checks are the
  independent controls.

## Checks and alerts

An outside monitoring service, independent of the VPS and its provider, evaluates all results.
The host only sends signals, so silence is itself an alert.

| Check | Where | Interval | Alert when |
|---|---|---:|---|
| Both origins: TLS, `/healthz`, expected version | Outside | 1 min | 3 consecutive failures |
| Host heartbeat | Host → outside | 1 min | No signal for 3 min |
| Unknown name serves no application | Outside | 1 day | Any content |
| CPU (five-minute average), memory, and space and inodes per file system | Host | 1 min | 30% or less remaining: warning. Less than 25%: block. Both at the first evaluation, see [states](./host-boundary.md#runtime-states) |
| Backup job result | Host → outside | Each attempt | Failure at once. Success never resets the age below |
| Newest good copy | Checker → outside | 10 min | Rejected copy, missed deadline, age over 13 h, again at 18 h and 24 h, or no signal for 20 min |
| Weekly deeper backup check | Owner → outside | 7 days | Failure, difference or no result |
| Full restore test | Outside | 1 day | 14 days before the 90-day limit, then daily; failure at once |
| Certificate expiry, both names | Outside | 1 day | Less than 21 days |
| Drift | Host → outside | 1 day | Difference, failure, or missing after 2 h |
| Release result, hold, accepted decision, `unknown` state | Host → outside | Event | Every denial after V4, failure or hold |
| Grant review date | Host | 1 day | 14 days before, then daily |
| Time synchronization | Host | 5 min | Offset over 10 s |
| Support and security updates | Owner | 7 days | Review overdue |

Alert rules:

- Send **every** alert at the same time to two owner-controlled destinations that use different
  providers. This meets the five-minute escalation rule without depending on delivery receipts. A
  design that alerts one destination first must reach the second within five minutes.
- Proposed time limits run from onset to delivery at both destinations: 10 minutes for outages and
  failed health checks, 30 minutes for failed or missed backups. Escalation does not extend them.
- Each alert names the service, start time, impact and first action, with a link to the runbook. It
  contains no secrets, item data, container IDs or private addresses.
- Start the backup delivery clock at the first failed attempt or missed verification deadline,
  whichever comes first. Retries never restart that clock or cancel the original notification,
  even on success. Detect silence independently of the host and checker. At 24 hours of last-good
  age, record a recovery-point breach, not a warning. See [deadlines](./recovery.md#deadlines).
- A capacity alert clears only under the [clearing rules](./host-boundary.md#runtime-states). A backup alert
  clears only when a newer good copy exists.
- Maintenance suppresses only named checks for a fixed window. Unresolved checks alert when it ends.
  It never suppresses the 18-hour and 24-hour backup alerts.
- Signal addresses are secrets. Store them in the private inputs.

Amos selects the service. It must be independent of the backup checker and support 1-minute outside HTTPS
checks, missing-signal alerts, two independent destinations and an export of delivery times. Test it
before production.

## Logs and evidence

- Host journal: at most 14 days and 1 GiB, whichever comes first. Containers log to the journal and
  share this limit. Verify that on the replica; if it fails, disable container logging.
- No access logs. The application image must also disable its own, see
  [workshop-inventory.md](./workshop-inventory.md).
- Capacity samples: 1-minute interval, 14 days. Keep sanitized summaries with the evidence.
- Evidence states commit, environment, UTC time, test, expected and actual result, and `passed`,
  `failed`, `blocked` or `not run`. Raw logs stay private.

## Maintenance

1. Set the hold and confirm that nothing is running.
2. Follow the platform change steps.
3. Verify host health, isolation, both origins, capacity, monitoring and access separation.
4. Sign `resume`. Runs created before this moment stay rejected; a new merge or a signed redeploy
   is required.

| Component | Maintainer | Source and pin | Update | Failed update |
|---|---|---|---|---|
| Debian 13 | Amos | Signed archive snapshot timestamp | Weekly review; one focused PR | Previous snapshot on a replica; rebuild if packages cannot be downgraded |
| Docker Engine and Compose | Amos | Exact versions from Docker's signed repository | Weekly review | Reinstall previous exact versions |
| Caddy | Amos | Exact release and checksum | Weekly review | Previous binary and configuration |
| ACME client and reload helper | Amos | Exact version, checksum, unit and separate renewal grant | Weekly review; test lapse and failure alerts | Keep valid certificate; revert to reviewed tooling under a current grant |
| Verifier and tools | Amos; agents propose changes | Platform commit | Pull request | Previous commit; grants must match |
| Backup checker (after D10) | Amos; agents propose changes | Platform commit | Pull request; failure tests before use | Previous commit. Copies count as unchecked meanwhile |
| Application image | Application repository | Digest | Application release | Signed rollback |

Urgent security fixes use one focused PR, but still need SecOps review, the owner's merge and a
signed decision. Unattended upgrades are off because they would bypass that rule. Amos must
therefore keep the weekly review; an overdue review alerts.

Review compliance at least every 90 days and after each incident or rebuild. Repeat all access
denial tests after changes to accounts, settings or credentials, before lifting the hold.

## Owner recovery after a capacity denial

A capacity denial blocks even a signed rollback. Keep the current version running if healthy;
never bypass the verifier. Amos checks the journal, remaining outage budget and actual resource
pressure. Restore telemetry if missing. Reduce development load only under the appropriate grant
or separately authorized owner action. Do not remove rollback data to make room.

Wait for valid measurements and normal clearance (`BLOCK` to `WARN` requires at least 15
consecutive qualifying minutes). Recheck health, target limits, isolation and holds. A V13 denial
consumed the decision. Discard the old request, verify consumption, invalidate any unused decision,
then sign a fresh one for the proven digest and use a new run. Existing holds require their own
resume checks. If clearance and rollback cannot fit, escalate immediately to the incident plan;
never treat the disaster recovery target as additional maintenance time.

## Incident

1. Amos may isolate the host, stop services, revoke access or preserve evidence immediately. He may
   not wipe.
2. Set the hold if the host is trustworthy. Otherwise disable the deployment environment in GitHub,
   revoke deployment keys and use the provider firewall.
3. Preserve the host. Recover on a new one.
4. Record impact, timeline, cause if known, actions and follow-up without private data. Reconcile
   changes through review before lifting the hold.

Required runbooks: total loss, failed release, failed update, backup failure, rejected copy, silent
backup checker, last-good age over 18 hours, overdue restore test, certificate failure,
DNS failure, capacity breach, unexplained drift, lost owner key, lost admin access, exposed secret,
suspected compromise, planned rebuild.

## Acceptance tests

1. Merge a platform change and confirm that nothing live changes.
2. Apply with no, expired, reused and mismatched decisions; change an input after signing.
3. Apply twice. Interrupt an apply and confirm that recovery is documented and repeatable.
4. Introduce drift in an ordinary file and in a verifier file. Confirm report, block and no repair.
5. Stop the test host, one origin, the monitor signal and one alert destination. Measure delivery.
6. Run the backup failure tests in [recovery.md](./recovery.md#acceptance-tests), including every silent
   failure. Use a certificate close to expiry.
7. Generate more than 14 days and 1 GiB of synthetic logs.
8. Lock out SSH with a bad change and confirm the automatic return.
