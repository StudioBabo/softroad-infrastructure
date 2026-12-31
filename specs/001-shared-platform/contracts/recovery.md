# Contract: Backup, recovery and rebuild

**Plan**: [../plan.md](../plan.md) | **Records**: [owner-records.md](./owner-records.md) |
Requirements: FR-003, FR-013–016 | Outcomes: SC-001, SC-005, SC-006

Workshop Inventory items, photos and history exist only in users' browsers. No platform backup
contains them and no platform recovery can restore them.

## Protected state

| Data | Source of recovery | Maximum loss | Backup |
|---|---|---|---|
| Platform definitions | Git commit | None | Git, plus the owner's clone |
| Private rebuild inputs | Owner's encrypted bundle | None after each change | On every change |
| Grants, decisions, holds, release ledger | Host backup | 24 hours | Every 12 hours |
| Service and capacity evidence | Host backup | 24 hours | Every 12 hours |
| TLS keys and certificates | Issued again | Not applicable | None |
| SSH host keys | Created again; owner updates pinned keys | Not applicable | None |
| Application images | Private registry, by digest | Not applicable | None |
| Raw operational logs | Not recovered | Accepted | None |

Amos must approve this classification. The current host has **not** been classified. Its inventory
is a separate private task before any rebuild.

## Backup format

Each backup is one self-contained, encrypted archive. There is no shared repository or
deduplication, so no later backup depends on an older object whose lock has expired. The state is
small enough for this.

1. Start at 00:00 and 12:00 UTC. Take a consistent SQLite copy and collect the listed state.
2. Write a manifest with schema, host ID, platform commit, ledger epoch, snapshot start time, entry
   counts, file sizes, SHA-256 values and the backup method fingerprint.
3. Pack and encrypt to the approved public keys: two offline `age` recovery keys, and a separate
   verification key only if Amos chooses option A in [the open decision](#open-decision-d10).
4. Upload under `host/<host-id>/<UTC time>-<random>.tar.age` with a SHA-256 checksum that the storage
   service verifies.
5. After storage confirms the archive, write a locked receipt under the separate prefix
   `receipts/<host-id>/<UTC time>-<random>.json`. Bind the exact archive key and version ID,
   slot, snapshot start, size, SHA-256 and method fingerprint. Never include payload content.
   Missing, mismatched or ambiguous receipts do not count.
6. Report failure at once. After a failure, retry after 15 and 30 minutes, then hourly until the next
   slot. Every attempt takes a new snapshot and writes a new object.

The **method fingerprint** covers the backup code, recipient list, data layout and storage settings.
Amos approves a fingerprint only after a full restore test with it.

Storage requirements:

- a provider and account independent of the VPS and its provider;
- S3-compatible storage with versioning and Object Lock in **compliance** mode, default 30 days;
- a host credential limited to new writes under its own `host/<host-id>/` and `receipts/<host-id>/`
  prefixes. No read, delete, retention or bucket permission;
- a separate owner-only read credential, never on the host, used for restores and the weekly check;
- after D10 only, a checker identity limited to this host's receipts and provider metadata for
  exact archive versions (time, checksum, size and lock). Only A can also read archive bytes.
  If the provider cannot expose the required metadata without body access, B is unavailable with
  that provider. Neither option permits writes, deletion, changes to locks or private input access.

**The host never holds a recovery key, verification private key or storage read credential.**

A write credential can still add a newer version or hide an object by name on some services. It
cannot remove the locked version. Restore therefore lists **all versions**, ignores delete markers
and checks the manifest.

## Evidence for each copy

A weekly check cannot show that a usable copy from the last 24 hours exists. Every copy is therefore
checked when it is made. Each level proves only what its row says.

| Level | Check | Where | Proves | Does not prove |
|---|---|---|---|---|
| C1 Produced | Database integrity check, complete manifest, archive reread before encryption, approved fingerprint | Host, every copy | The job completed on valid input | Anything, if the host is compromised |
| C2 Stored | Archive and receipt exist; storage checksum and size match the receipt; compliance lock lasts at least 30 days from upload; upload time fits the snapshot time; approved fingerprint | Checker, every copy | The complete encrypted file is off the host and protected | That it can be decrypted or contains the right data |
| C3 Readable | Decrypt this copy, verify the manifest, load the databases, run integrity checks and compare epoch, entry counts and newest sample time with the snapshot and the last good copy | Checker, every copy, **option A only** | This copy opens and contains current, loadable state | That the recovery keys open it, or that services can be rebuilt in time |
| C4 Restored | [Full restore test](#restore-test) with a recovery key on an independent target | Owner, on schedule | The method, recovery key, services and recovery time work | Later copies, except through C1–C3 |

- The newest **good copy** passed C1, C2 and C3 with an approved fingerprint. Failed, incomplete and
  unchecked copies never count.
- **Last-good age** is the current time minus that copy's snapshot start, not its upload time.
- C2 and C3 rely partly on what the host reports. A compromised host can produce well-formed false
  data. The locked older copies, the weekly check and C4 limit that risk but do not remove it.
- `age` files do not show which keys can open them. In a local test, a copy made for the wrong recovery
  key still opened with the verification key. The approved fingerprint catches a wrong configuration;
  only C4 proves a recovery key.

## Backup checker

The checker is a small **scheduled job** outside the VPS. It uses an account that is independent of the
VPS provider, GitHub and the storage writer. It must not be a second permanently running server, which
the specification excludes. If only a server is suitable, the specification must be changed first.

- It runs every 10 minutes under its own signed standing authorization, using the host-job format in
  [owner-records.md](./owner-records.md#grant-standing-authorization). If that authorization expires,
  the job stops and its silence raises an alert.
- It sends `OK` to the outside monitor only if the last slot past its deadline has a good copy **and**
  last-good age is at most 13 hours. Otherwise it sends `FAIL`. An unreadable store is `FAIL`.
- Its signal address is unknown to the host. A success message from the host never resets the age.
- Under A, run each content check in a separate, short-lived isolated process. Require a runtime
  that prevents disk writes, swap, core dumps and memory snapshots, retains no plaintext after exit
  and exports only times, counts and results. Treat archives as hostile: enforce size limits, reject
  unsafe paths and links, and restrict outbound access to storage and the monitor. C3 never counts
  as a restore. If any control is absent or unproven, do not decrypt.
- It never changes, repairs or deletes a copy.
- **Disable from outside the VPS:** Amos revokes the storage identity, disables the schedule and
  grant, terminates outstanding runs and revokes verification-key access if applicable. Confirm
  access denial and the external silence alert. Mark new copies unchecked. If compromise is
  suspected, preserve evidence and assess all retained copies readable with that key. Re-enable
  only after owner authorization, fresh credentials, failure tests and any required restore.

### Deadlines

Times are proposals. `T` is the slot start.

| Time | Event |
|---|---|
| T | Snapshot starts |
| T + 60 min | Deadline: a copy from this slot is good. Normal last-good age is therefore at most 13 h |
| T + 75 min | `FAIL` delivered: up to 10 min until the next check and 5 min for delivery |
| T + 85 min | Alert delivered if the checker itself is silent: the monitor waits 20 min for a signal |
| T + 90 min | Latest permitted delivery under SC-007. About 10.5 h remain before a 24 h loss |
| Age over 13 h | Planned changes and destructive work are blocked, see [exceptions](./operations.md#platform-change) |
| Age 18 h | Urgent alert: 6 h remain |
| Age 24 h | Alert that the recovery-point limit is missed. Record it as missed |

A rejected copy alerts at once, even if a retry may replace it. The host retries only failures that it
can see. If the checker rejects a copy, Amos follows the runbook and starts a new backup. **Retries
matter:** if a whole slot is missed and the previous snapshot started on schedule, its age
reaches 24 hours at the next slot start, and 25 hours at that slot's verification deadline.

### Weekly deeper check

At least every seven days, Amos checks the checker from his workstation with the owner-only read
credential:

1. compare all object versions with the schedule, the host's results and the checker's results;
2. download every archive from the week and compare it with its receipt and the storage checksum;
3. confirm that each lock lasts at least 30 days from upload;
4. compare the fingerprint and recipient list with the approved platform commit;
5. confirm that the monitor has no unexplained gap of more than 20 minutes.

Any difference is a backup failure. The seven-day interval covers detectable storage discrepancies,
not readability. The weekly check never decrypts. If a checker falsely reports that an unreadable
archive opens, the fault could escape detection until a full restore, up to 90 days later. A restore
proves only the copy actually tested.

## Open decision D10

Until Amos decides, create no live checker account, credential or key. Use synthetic storage for
C1–C2 development only. **Reliance is blocked and the 24-hour recovery point is `not demonstrated`**
until Amos signs a `record` naming one option, SecOps reviews its controls and failure tests pass.
A decision does not authorize provisioning or replace the separate standing grant and C4 evidence.

| | Option A: check each copy's content (conditional recommendation) | Option B: no automated decryption |
|---|---|---|
| New authority | Archive read access and a separate online verification key | Read only receipts and provider metadata, never archive bodies |
| What it could expose | All retained host backups encrypted to that key, including grants, decisions and release history. No browser inventory, credentials or private rebuild inputs | Object names, versions, timestamps, sizes, checksums, lock and method metadata |
| Each copy | C1, C2 and C3 | C1 and C2; C3 is `not run` |
| 24-hour evidence | Age and readability as of the last successful check, not proof of recovery-key access | **Copy age only**. Usable content is inferred between restore tests |
| Extra owner work | Rotate the key; include it in access reviews | Accept the remaining risk in a signed record with a review date |

- The verification key is separate from both recovery keys, exists only in the checker's secret store
  and never opens the private rebuild inputs. Adding, changing or removing it requires a new restore test.
- With option B, "good copy" means C1 and C2 only. Every report must state that limit.
- For A, Amos must record the interpretation of Principle V and FR-015: C3 is transient verification,
  not a restored copy, only under **all** [isolation conditions](#backup-checker). If the service cannot
  guarantee them or the interpretation is not accepted, A is blocked under this constitution.
  Changing that rule requires a reviewed amendment. C4 still needs explicit cleanup authorization.
- Agents receive no checker account, key, result store or signal address.

### Expiry

Nothing expires automatically. After the 30-day lock, Amos may delete old copies during a review:
list the exact objects, sign a `destructive` decision, then delete. The tool refuses if the
deletion would leave fewer than two copies with a successful test restore, would remove the newest
good copy, or has no successful full restore test from the last 30 days. Extra storage is the accepted
cost of never deleting the last usable copy.

## Restore test

A full test is required:

- before first reliance;
- no more than 90 days after the last successful test (the proposed quarterly rehearsal);
- after any change to keys, recipients, method, storage or data layout, before relying on new copies;
- **no more than 30 days before** any wipe, reinstall or deletion of persistent data or backups. A final
  backup made for that work must also be restored, see [R3](#rebuild-gate).

If a test is overdue or failed, reliance lapses. Planned changes and destructive work stop until it passes,
with the same [exceptions](./operations.md#platform-change).

1. Start on a disposable target outside the VPS and its provider account.
2. Fetch with the owner's read credential. Decrypt with an offline **recovery key**. The verification key
   does not count.
3. Verify the manifest and database integrity. Restore into a new ledger epoch with a global hold.
4. Confirm that earlier grants and decisions are denied and that release history is readable.
5. Run service, isolation and denial checks.
6. Record the backup's age, integrity, elapsed time and each target as met, missed or not tested.
7. Delete restored copies only with a cleanup decision that names the target.

Use the backup recovery key and the spare recovery key alternately. If the latest copy fails, record
the failure and evaluate the next older copy against the 24-hour limit. Do not report a missed limit
as success.

## Disaster recovery

The 24-hour limit starts at detection. The values below are time limits per step, not measurements.

| Step | Limit |
|---|---:|
| Alert delivered and owner starts | 4 h |
| Preserve or isolate the old host; decide on a replacement | 1 h |
| Provision a replacement, including the alternative provider | 4 h |
| Bootstrap and apply the approved commit and private inputs | 2 h |
| Restore state; issue new grants; set new deployment host keys | 2 h |
| Change DNS and issue certificates | 2 h |
| Redeploy both environments and run all checks | 2 h |
| Reserve | 7 h |

- Use a new host. Keep the old one for investigation. Containment never permits a wipe.
- Rotate every credential the old host held if compromise is possible.
- Redeploy through signed `redeploy` decisions. If ledger history is lost, use a new owner merge.
- Both origins must keep their names. A new origin would strand browser data and break printed
  labels.
- GitHub, the registry, DNS, the certificate issuer and package sources are external dependencies.
  If one is unavailable at the same time, the limit may be missed and must be reported as missed.

## Rebuild gate

`softroad-rebuild-gate <evidence-file>` runs on the owner's workstation and reads private evidence.
It prints `NO-GO` with every missing item, or `READY FOR OWNER DECISION`. It has no code path that
wipes, reinstalls or contacts the provider.

| # | Evidence | Expires |
|---|---|---|
| R1 | Complete inventory of workloads, volumes, data, configuration and external dependencies. Every entry is classified as keep or accepted loss | Any change on the host |
| R2 | Writes frozen and inventory reconciled after the freeze | Any resumed write; 2 hours |
| R3 | Final off-host backup passed every required per-copy check and was test-restored independently with workload checks, **or** a signed record that nothing needs to be kept and the loss is accepted | Any resumed write |
| R4 | Rebuild of the exact commit and input hash on a disposable independent target; second run changes nothing. Full restore test passed with the current backup method | 30 days or any material change |
| R5 | Provider console or rescue access tested without the host's own SSH or network configuration | 30 days or any access change |
| R6 | Ordered runbook with checks, a named point of no return and measured step times | Any material change |
| R7 | Fallback at an alternative provider rehearsed with the same commit | 30 days |
| R8 | Release hold active and no deployment running | Continuous |
| R9 | Capacity, DNS and certificate prerequisites confirmed | 24 hours |
| R10 | Signed go/no-go record covering the hash of R1–R9 | Any evidence change |
| R11 | Separate signed `destructive` decision naming this host and operation | End of window |

R3's loss acceptance replaces only the final data restore. All other items still apply, including the
restore test of the backup method in R4, which may use synthetic state.

### Sequence

1. Set the hold. Freeze writes. Complete R1–R9 again where they have expired.
2. Before the point of no return, confirm that the time left in the four-hour downtime window covers
   the measured rebuild, the measured fallback and 30 minutes. Otherwise abort, verify the old host
   and lift the freeze.
3. Amos records R10 and R11. He then performs the reinstall himself in the provider console.
   **The point of no return is the provider's reinstall confirmation.**
4. Bootstrap from the approved commit. Verify owner access and rescue access before continuing.
5. Restore state and apply. Apply again and require zero changes.
6. Verify isolation, both origins, direct links, versions, monitoring and a new backup.
7. Only then sign `resume`. Record the results and open risks.

If a step after the point of no return exceeds its limit, stop and use the rehearsed fallback host.

### Rehearsal without touching production names

Use a disposable target with a private certificate authority and local name overrides for both
origins. Test public certificate issuance separately with a test name and the issuer's staging
service. Add the measured DNS and issuance time to the rehearsal result. Never point a production
name at a rehearsal target.

## Acceptance tests

1. Rebuild twice from clean; the second run reports zero changes.
2. Remove each of R1–R11 in turn; the gate must report `NO-GO` and name it.
3. Resume a write after the final backup; R2, R3 and R10 must expire.
4. With the host credential, try to read, delete, shorten retention, change the bucket and write
   outside the prefix. Overwrite and hide an object, then restore the original version.
5. Restore after corrupting the newest copy, and with only the spare recovery key.
6. Restore an older ledger and replay a grant and decision from before the backup.
7. Fail before and after the point of no return and follow the matching path.
8. Make each per-copy check fail separately: interrupted upload, missing receipt, changed or truncated
   archive, short or missing lock, unapproved fingerprint, wrong recipient, damaged database, valid
   archive with old content, falling entry count and unexpected epoch. No such copy may count as good.
9. Stop the host job, the checker, storage access and the monitor signal, one at a time and without an
   error message. Measure delivery against the deadlines. Repeat with an expired checker authorization.
10. Let the host report success while its upload is missing. Last-good age must keep rising.
11. Add an extra good copy between slots, then miss the next slot. The missed deadline must still alert.
12. Advance the age to 13, 18 and 24 hours, including during a maintenance window.
13. With the checker identity, try to write, delete, change a lock, read the private inputs and reach the
    host. Search the host for recovery keys, verification keys and read credentials.
14. Try destructive work with a restore test that is 31 days old, failed or made with another fingerprint.
