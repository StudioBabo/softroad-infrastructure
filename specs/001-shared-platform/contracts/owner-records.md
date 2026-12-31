# Contract: Owner records and private inputs

**Used by**: [release-authorization.md](./release-authorization.md), [recovery.md](./recovery.md),
[operations.md](./operations.md) | Requirements: FR-001, FR-002, FR-005, FR-010, FR-016, FR-019

Every approval that a machine acts on is a small file signed by Amos's hardware key. A repository
merge, chat message, GitHub comment or green check is never such a record.

## Signing

- **Keys**: two FIDO2 hardware keys, each with its own non-exportable `ed25519-sk` key created with
  `verify-required`. One is in daily use, the other is stored separately. These keys are used only
  for signing and are different from the SSH login keys.
- **Format**: detached SSH signature over the exact file bytes, made with `ssh-keygen -Y sign`.
- **Namespaces**: `softroad-grant-v1` and `softroad-decision-v1`. A record signed for one is invalid
  for the other.
- **Trusted signers**: `/etc/softroad/authz/allowed_signers`, root-owned, installed by a platform
  change. Amos compares both fingerprints with his own offline note during bootstrap.

The verifier MUST do all of the following:

1. run `ssh-keygen -Y verify` with the fixed identity, namespace and signer file;
2. parse the verified signature and require key type `sk-ssh-ed25519@openssh.com` with both the
   user-presence (`0x01`) and user-verification (`0x04`) flags set;
3. parse the JSON strictly: at most 16 KiB, no duplicate or unknown fields, exact schema version.

Step 2 is separate because Debian 13's OpenSSH 10.0 rejects `verify-required` in a signer file.
OpenSSH added that option in 10.7. Tested on 2026-12-30.

`softroad-decide` on the owner's workstation builds each record, shows a plain summary of what will
be authorized, then requests PIN and touch. Every accepted record triggers an alert to Amos, so an
unexpected signature is visible.

## Grant (standing authorization)

One file per application and target, for example `workshop-inventory.development.json`. All values
below are synthetic.

```json
{
  "schema": "softroad.grant/v1",
  "grant_id": "00000000-0000-4000-8000-000000000001",
  "serial": 7,
  "ledger_epoch": "00000000-0000-4000-8000-0000000000aa",
  "issued_at": "2027-01-10T09:00:00Z",
  "review_by": "2027-04-10T09:00:00Z",
  "application": "workshop-inventory",
  "target": "development",
  "operations": ["release", "preview", "redeploy"],
  "github": {
    "repository_id": 1001,
    "repository_owner_id": 2002,
    "owner_actor_id": 3003,
    "trusted_main_sha": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "owner_rule_id": 4004,
    "owner_rule_updated_at": "2027-01-10T08:00:00Z",
    "sole_owner_bypass_checked_at": "2027-01-10T08:30:00Z",
    "required_jobs": ["proto", "verify", "build", "publish", "test", "promote"]
  },
  "automation": {
    "paths": [".github", "deploy", "scripts"],
    "revision": "sha256:b7f3bbab651697119477d64cccaf3f5b97ba0e9e4436705f66f0e193f0cd22aa"
  },
  "platform": {
    "commit": "3333333333333333333333333333333333333333",
    "verifier_sha256": "4444444444444444444444444444444444444444444444444444444444444444",
    "executor_sha256": "5555555555555555555555555555555555555555555555555555555555555555",
    "compose_sha256": "6666666666666666666666666666666666666666666666666666666666666666"
  },
  "image_repository": "ghcr.io/studiobabo/workshop-inventory",
  "limits": {"authorized_per_hour": 6, "authorized_per_day": 20, "min_free_disk_mib": 1024},
  "stop_conditions": ["production_failure", "drift", "review_overdue"],
  "disable": "sudo softroad-authz hold development --reason manual"
}
```

Rules:

- `review_by` is at most 90 days after `issued_at`. Alerts start 14 days before. After the deadline
  the grant is refused.
- `production` never lists `preview`. The schema rejects it.
- `serial` must be higher than any accepted before for that application and target.
- Revoking means deleting the file or setting a hold. Neither needs a signature.
- `required_jobs` applies to `release`. Preview evidence is defined separately by the verifier.
- A grant never covers a destructive operation. The schema has no field for one.

**Host jobs** (backup, drift check, health checks, development suspension) use the same envelope
with `schema: softroad.host-grant/v1`: job name, platform commit, unit hash, allowed inputs and
targets, limits, stop conditions, disable command and `review_by`. Each unit checks its grant
before running. An overdue review therefore stops backups too, which is why alerts start 14 days
early. The off-host checker uses its own grant and identity, separate from the backup writer.

Certificate renewal requires a distinct `softroad.host-grant/v1` for the pinned renewal job,
issuer, approved names, challenge method, allowed output paths, retry limits and narrow proxy
reload. Check on each run and before replacing a certificate. The job cannot change routing or DNS.
Disable autonomous proxy renewal; use only explicitly supplied certificates. On missing, revoked,
changed or expired authority, deny renewal, record and alert immediately, and keep serving the
existing valid certificate. Never bypass validation or fall back to another origin. A current
standing grant needs no per-renewal decision. Monitor expiry independently of the job.

## Decision (one-time authorization)

Common fields: `schema` (`softroad.decision/v1`), `decision_id` (random UUID), `ledger_epoch`,
`type`, `issued_at`, `expires_at`, `scope` and `reason`.

| `type` | Required scope | Maximum validity |
|---|---|---|
| `preview` | application, PR number, head commit | 2 hours |
| `redeploy` | application, target, full image reference, `rollback` or `retry`, event-compatibility result | 2 hours |
| `resume` | held targets, reason for the hold, evidence IDs for health, isolation and access checks | 2 hours |
| `platform-change` | platform commit, host ID, operations, preview hash, private-input hash, window, downtime estimate, abort criteria, recovery path | End of window, at most 7 days |
| `destructive` | exactly one named operation and object, host ID, evidence-set hash, point of no return, window | End of window, at most 24 hours |
| `record` | subject, revision, text of an approval, classification or risk acceptance, review date | Not executable |

- `preview` and `redeploy` decisions are consumed at authorization (V12), even if the final
  check at V13 denies execution. Other executable decisions are consumed when execution starts,
  even if it fails. Amos withdraws any unused superseded decision before signing a replacement.
- Any difference between scope and actual request is a denial. There is no partial match.
- `destructive` and `platform-change` cannot be combined. A platform change whose preview contains
  a deletion of persistent data, a volume, a backup or the last access path is refused.
- The first change on a new host uses `ledger_epoch: "bootstrap"`. This value is accepted only while
  no ledger exists.
- `record` files hold decisions such as adoption, data classification and go/no-go. The software
  checks their signature but never executes them.

## Submission and storage

Amos submits records over his own administrative SSH login:
`softroad-decide preview --pr 42 --head <commit>` signs locally and pipes the record and signature
to `sudo softroad-authz submit`. No agent, workflow or deployment account has this path.

| Copy | Location | Access |
|---|---|---|
| Active grants and signatures | `/etc/softroad/authz/grants/` | Root writes; verifier reads; mode 0640 |
| Pending decisions | `/var/lib/softroad-authz/decisions/` | Submitted by root; verifier consumes |
| Owner's originals | Encrypted private store outside any repository | Amos only |
| Protected copy | Encrypted, locked off-host backup | [recovery.md](./recovery.md) |

Records contain no secrets, but they are not published. Pull requests cite only the decision ID,
date, revision and result.

## Private rebuild inputs

The repository contains a schema and synthetic example for every required input. Real values live
in the owner's private store.

| Set | Contents | Goes to the host |
|---|---|---|
| `host-inputs.yml` | Host name and addresses, owner login public keys, deployment public keys, alert endpoints, backup endpoint and put-only credential | Yes, `/etc/softroad/inputs.yml`, root, mode 0600 |
| `owner-only.yml` | Provider and DNS account references, rescue procedure, storage-reader credential reference, inventory of the current host, secret register | Never |

- Both sets are encrypted to two offline `age` recovery keys. The encrypted bundle is stored in the
  owner's private store and in a locked bucket prefix that host credentials cannot read or write.
- The SHA-256 of the plaintext `host-inputs.yml` is part of every `platform-change` decision. Changed
  inputs therefore need a new decision.
- Decrypt only on the owner's workstation, in memory-backed storage. Transfer over the owner's SSH
  session. Never pass values as command arguments.
- The secret register lists owner, purpose, scope, rotation procedure and last rotation date for each
  secret, never its value.
- Agents see the schema and synthetic example only. Tests must pass with those alone.

## Acceptance tests

1. Accept a record signed by each enrolled key.
2. Deny a software key, a missing touch flag, a missing PIN flag, a wrong namespace, an unknown key,
   a changed byte, a duplicate field, an unknown field and an oversize file.
3. Deny an expired, reused, wrong-epoch, lower-serial or wrong-target record.
4. Deny a grant that lists `preview` for production or a review date beyond 90 days.
5. Deny a platform change with a different commit, host, preview or input hash.
6. Attempt submission from every deployment, workload and monitoring account.
7. Search the repository, logs, results and test evidence for planted synthetic secrets.
