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

1. Every 12 hours, take a consistent SQLite copy and collect the listed state.
2. Write a manifest with schema, host ID, platform commit, ledger epoch, time, file sizes and
   SHA-256 values.
3. Pack and encrypt to the two offline `age` recovery keys. The host has only the public keys and
   cannot decrypt earlier backups.
4. Upload under `host/<host-id>/<UTC time>-<random>.tar.age` with a checksum. Report success only
   after the storage service confirms the write.
5. Report failure immediately. The outside monitor reports a missing success signal.

Storage requirements:

- a provider and account independent of the VPS and its provider;
- S3-compatible storage with versioning and Object Lock in **compliance** mode, default 30 days;
- a host credential limited to writing new objects under its own prefix. No read, delete, retention
  or bucket permission;
- a separate owner-only read credential, never on the host, used for restores and the weekly check.

A write credential can still add a newer version or hide an object by name on some services. It
cannot remove the locked version. Restore therefore lists **all versions**, ignores delete markers
and checks the manifest.

**Independent integrity check (proposed, weekly).** Amos runs it outside the VPS with the read
credential, because a compromised host could report false success:

1. compare all object versions with the 12-hour schedule and the reported backups;
2. download each new archive and compare it with the checksum held by the storage service;
3. confirm that each lock lasts at least 30 days from creation.

This check does not decrypt. An archive that was already unusable when it was uploaded is found only
by the restore test, so the restore test remains the proof of recovery.

### Expiry

Nothing expires automatically. After the 30-day lock, Amos may delete old copies during a review:
list the exact objects, sign a `destructive` decision, then delete. The tool refuses if the
deletion would leave fewer than two copies with a successful test restore or would remove the
newest copy. Extra storage is the accepted cost of never deleting the last usable copy.

## Restore test

At least every 90 days (the proposed quarterly rehearsal), before first reliance, and after any change
to keys, method or data layout:

1. Start on a disposable target outside the VPS and its provider account.
2. Fetch with the read credential. Decrypt with a recovery key that is not stored on the VPS.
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
| R3 | Final off-host backup test-restored independently with workload checks, **or** a signed record that nothing needs to be kept and the loss is accepted | Any resumed write |
| R4 | Rebuild of the exact commit and input hash on a disposable independent target; second run changes nothing | 30 days or any material change |
| R5 | Provider console or rescue access tested without the host's own SSH or network configuration | 30 days or any access change |
| R6 | Ordered runbook with checks, a named point of no return and measured step times | Any material change |
| R7 | Fallback at an alternative provider rehearsed with the same commit | 30 days |
| R8 | Release hold active and no deployment running | Continuous |
| R9 | Capacity, DNS and certificate prerequisites confirmed | 24 hours |
| R10 | Signed go/no-go record covering the hash of R1–R9 | Any evidence change |
| R11 | Separate signed `destructive` decision naming this host and operation | End of window |

R3's loss acceptance replaces only the final data restore. All other items still apply.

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
