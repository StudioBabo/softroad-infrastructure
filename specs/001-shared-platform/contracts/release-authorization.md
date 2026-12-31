# Contract: Release authorization

**Plan**: [../plan.md](../plan.md) | **Records**: [owner-records.md](./owner-records.md) |
**Host**: [host-boundary.md](./host-boundary.md) | **Application changes**: [workshop-inventory.md](./workshop-inventory.md)

This is the platform control that the application contract is waiting for. It decides, on the
host and before any pull or restart, whether one request may change one target. Requirements:
FR-005, FR-008, FR-010–012. **Interface version: `v1`.**

## Trust model

| Source | Trusted for | Not trusted for |
|---|---|---|
| Owner signature (hardware key, PIN and touch) | Grants, previews, redeploys, resuming after a hold | — |
| GitHub OIDC issuer | Which repository, commit, workflow, event, account, run and attempt is calling | Whether the call is allowed |
| Public Git objects and refs of the application repository | Content of the calling commit, current `main`, current PR head | Approval |
| GitHub REST API | Run and job results, PR state, merger identity and effective public rule state | Owner approval or undisclosed bypass membership |
| Host ledger | What was authorized, used and deployed before | — |
| Deployment SSH key, registry token, image tag, workflow output | Transport and registry access only | Any authorization |

The verifier never accepts a workflow's statement about its own revision, approval or operation.
It derives all three. GitHub remains trusted to identify accounts and runs. If Amos's GitHub
account is taken over, an attacker could merge and release application code within the grant.
They could not change the automation, preview, roll back or lift a hold. That residual risk
needs Amos's recorded acceptance.

## Components

```text
GitHub deploy job ──ssh──> rel-wi-<env>            entry account, forced command only
                             │ unix socket (group rel-wi-<env>)
                             ▼
                           softroad-authzd          verifier account; owns ledger, reads grants
                             │ unix socket (owner softroad-authz, mode 0600)
                             ▼
                           softroad-exec@<env>      runs wi-deploy as run-wi-<env>
                             │ rootless Docker socket of that account only
                             ▼
                           application container
```

The entry account cannot reach a Docker socket or the executor. Execution continues under the
verifier's supervision if the SSH connection drops, and its result is still recorded.

## Transport

One SSH session per request, `ssh -T`, pinned host key. The key's forced command fixes the target:
`restrict,command="/usr/local/libexec/softroad/gate wi development"`.

| Step | Direction | Content |
|---|---|---|
| 1 | runner → host | Remote command: exactly one image reference (grammar below) |
| 2 | host → runner | `SOFTROAD-AUTHZ v1 <target> <nonce> <expires-unix>` and LF |
| 3 | runner | Checks target and version. Requests an OIDC token with the audience below |
| 4 | runner → host | Three LF-terminated lines: OIDC token, registry username, registry token. Then EOF |
| 5 | host → runner | One JSON result line, then exit |

- **Nonce**: 32 random bytes, base64url without padding (43 characters). It exists only in the
  memory of that session and expires after 60 seconds or on disconnect.
- **Audience**: `softroad-authz:v1:<target>:<nonce>:<sha256 hex of the reference bytes>`.
  This binds the GitHub-signed token to this session, target and digest.
- **Limits**: reference 256 bytes, OIDC token 8 KiB, username 39 and registry token 4 KiB. Printable
  ASCII only. Extra lines, extra arguments, CR, NUL or oversize input are denied.
- Tokens are never written to disk by the verifier, logged or passed as arguments. The registry
  token goes only to the executor over its socket.

Reference grammar (full match, taken from the application contract):

```regex
ghcr\.io/studiobabo/workshop-inventory:sha-[0-9a-f]{40}@sha256:[0-9a-f]{64}
ghcr\.io/studiobabo/workshop-inventory:pr-[1-9][0-9]*-[0-9a-f]{40}@sha256:[0-9a-f]{64}
```

The second form is valid only for target `development`.

Result line, for example:

```json
{"v":1,"decision":"deny","class":"STALE","entry":"01JSYNTHETIC","outcome":"not_started","live":{"version":"1111111111111111111111111111111111111111"}}
```

`outcome` is `not_started`, `succeeded`, `failed` or `unknown`. Exit status is 0 only for
`allow` with `succeeded`. Actions logs are public, so the runner sees only the class. The exact
check and reason go to the host journal and the owner alert.

## Automation revision

The automation revision covers workflows and all helpers, tools and dependency pins used by jobs
with write, OIDC or deployment authority. Include their transitive executable inputs under the
approved paths or pin external tools by immutable reference there. Review and CI policy must
reject unknown or mutable privileged inputs before grants are issued. A tree hash detects a changed
reference, not a changed tool behind an unchanged reference. Ordinary application-only commits do
not change the revision.

```sh
git ls-tree -r -z --full-tree <commit> -- .github deploy scripts | sha256sum
```

- Input is the exact byte stream of that command: mode, type, object ID and path, NUL-terminated.
- `<commit>` is the `sha` claim. The verifier fetches it anonymously by ID with
  `--depth=1 --filter=blob:none` into its own bare repository. Git checks the object hashes.
- The path list is fixed in the grant. Every workflow file named by the grant must exist. Symlinks
  and submodules under these paths are denied. An empty result is denied.
- The verifier runs no hooks, checkout or repository code, and fetches only from the fixed URL.
- Application `Dockerfile`, dependencies, lockfiles, package scripts and tests outside these paths
  are covered by owner merge review. They influence promotion; the main test job may have
  `packages: read`. Never execute these inputs in write, OIDC or deployment jobs, including via
  hooks or artifacts. Only pinned privileged tools handle those artifacts as data.
- Git object IDs are SHA-1. The collision risk is accepted here because an attacker would also
  need an owner merge of the crafted content.

**Test vector** (synthetic repository; verified with Git on 2026-12-30):

| Mode | Object ID | Path |
|---|---|---|
| 100644 | `d9b416b7d489a4e8c3b71f875c7e8c6787e0b130` | `.github/workflows/ci.yml` |
| 100644 | `3287aafdf9751a41cc2999b3cc00dfb0956b8518` | `.github/workflows/deploy.yml` |
| 100644 | `524348a0063ec1823e71bf43cec0b7378db89abb` | `.github/workflows/preview.yml` |
| 100755 | `cb5120bf4601cc730550a29af7cf5aba51f8dade` | `deploy/smoke.sh` |
| 100644 | `c695b73e44726b81de21dfe07b3e5fecda83e23b` | `scripts/check-image.sh` |

Revision: `b7f3bbab651697119477d64cccaf3f5b97ba0e9e4436705f66f0e193f0cd22aa`. It stayed the same
after an application-only commit and changed after an edit to `scripts/check-image.sh`.

**Audience vector**: target `development`, nonce of 43 `A` characters, reference
`ghcr.io/studiobabo/workshop-inventory:sha-<40 × 1>@sha256:<64 × 2>` gives the final field
`9d9ff159ad8443f1a92a709c4fa81e3da0c1557dda232bdcb5c21bc2a282dac0`.

## Operations

The verifier derives the operation from signed claims. Nothing else is accepted.

| Operation | `event_name` | `workflow_ref` file | Targets | Owner decision |
|---|---|---|---|---|
| `release` | `push` | `ci.yml` | development, then production | Verified owner merge history plus the owner's first-attempt run |
| `preview` | `workflow_dispatch` | `preview.yml` | development | Signed `preview` record |
| `redeploy` | `workflow_dispatch` | `deploy.yml` | either | Signed `redeploy` record |

All workflow refs end in `@refs/heads/main`. For `release` and `preview`, `job_workflow_ref` must
name `StudioBabo/workshop-inventory/.github/workflows/deploy.yml@refs/heads/main`. GitHub documents
the `job_workflow_*` claims only for reusable workflows. For a directly dispatched `redeploy`,
`workflow_ref` must name `deploy.yml`, and any `job_workflow_*` claim present must agree with it.

## Verification order

Any failure, timeout or unavailable source is a denial. Local checks come first so that an
unauthenticated caller cannot use up the GitHub request allowance. No grant value is used before V2
has verified the grant.

| # | Check | Class |
|---|---|---|
| V1 | Input limits, reference grammar and target match the forced command | `POLICY` |
| V2 | Ledger is writable and the clock is synchronized. No hold blocks this target; holds that depend on the operation are applied at V6. The grant for this application and target has a valid owner signature, the current ledger epoch, the highest accepted serial and valid dates. Installed verifier, executor and Compose hashes equal the grant | `HELD` or `POLICY` |
| V3 | OIDC signature is RS256 with a key from GitHub's fixed JWKS URL. Issuer and audience match exactly. `nbf`, `iat` and `exp` are valid with 30 s skew, `iat` is no older than 120 s, and `jti` is unused | `AUTH` |
| V4 | `repository_id`, `repository_owner_id` and `actor_id` equal the grant. Visibility is `public`, `ref` is `refs/heads/main`, runner is `github-hosted`, `environment` equals the target, `run_attempt` is `1` | `AUTH` |
| V5 | Claims map to exactly one operation. `workflow_sha` equals `sha`. `job_workflow_sha` also equals it, and must be present for `release` and `preview` | `AUTH` |
| V6 | The grant allows the derived operation, and no hold blocks it | `POLICY` or `HELD` |
| V7 | Computed automation revision equals the grant | `POLICY` |
| V8 | `git ls-remote` shows `main` at `sha`; owner merge evidence below is valid | `STALE` or `EVIDENCE` |
| V9 | REST run record matches ID, path, event, commit and attempt. `actor` and `triggering_actor` are both the owner. The run was created after the last hold was lifted. For `release`, every job the grant requires concluded `success` | `EVIDENCE` |
| V10 | Operation rules below | `EVIDENCE` or `STALE` |
| V11 | Grant limits and target disk reserve pass, and the trusted local capacity report for host and target is current (at most 120 seconds from measurement, allowing reporting delay but never a known sampling gap), complete and `OK` or `WARN` for every resource. Deny `BLOCK` or `UNKNOWN` for every operation | `POLICY` |
| V12 | In one ledger transaction, record the authorization and consume the run, token ID and any owner decision | `REPLAY` |
| V13 | Holding the target's execution lock, repeat V2, V6, V8 and V11 immediately before execution. Count this request once. For production, also repeat V10. On denial record `not_started` and keep the request consumed | Class of the failed check |

### Owner merge evidence

`actor_id` is the run initiator, not proof of who merged earlier changes. Apply these conditions
also to the `main` workflow used by a preview or rollback, not to the unmerged preview content.

1. Before grants, Amos verifies the trusted baseline, the effective `main-owner-only` update
   restriction with himself as sole PR-only bypass, separate quality gates and denied agent merges.
   The signed grant binds the baseline, rule ID, rule update time and owner check time. The check
   must follow the rule revision and precede grant issue. Public rule responses do **not** establish
   private bypass membership. Before membership or access changes, hold releases and invalidate old
   evidence. Any protection gap or uncertain membership requires owner investigation, review of all
   intervening changes and fresh grants; never silently advance the baseline.
2. At each V8, check effective public rules for `main` and the named rule's active status, ID,
   update restriction and unchanged timestamp. Require the separate PR review gate and linear history.
   Deny on missing or conflicting evidence. No administrator or repository token on the verifier.
3. Walk single-parent history from `sha` back to `trusted_main_sha` using a separate bounded
   history fetch, not V7's shallow fetch. For each commit after the baseline, require one matching
   merged PR into this repository's `main` with that exact `merge_commit_sha` and `merged_by.id`
   equal to the granted owner ID. Use GitHub's associated-PR list and individual PR record, not Git
   authorship. Allow squash merges only. Reject direct pushes, gaps, ambiguous matches, non-owner
   merges and incomplete or rate-limited history. A later owner merge cannot cure a failed check.
   An automatic release must advance beyond the baseline. Do not release a bootstrap commit.

`run_attempt` matters: GitHub runs a re-run with the privileges of the original actor, so a
contributor's re-run of Amos's run would otherwise carry his `actor_id`.

### Operation rules (V10)

**`release` to either target**: the tag commit equals `sha`. No release with a higher `run_number`
has been authorized for this target.

**`release` to production**, also all of:

1. the development ledger entry for the same run and digest succeeded no more than 30 minutes ago;
2. it is still the latest development entry that reached the executor. Denied requests do not count;
3. the verifier itself fetches `https://dev.softroad.ch/healthz` and `/version.json` with normal
   DNS and certificate checks, and the version equals `sha`.

**`preview`**, all of:

1. exactly one unused, unexpired `preview` decision names this PR and head commit;
2. `refs/pull/<n>/head` equals the commit in the tag. The PR is open, targets `main` and comes from
   the same repository;
3. the latest `ci.yml` pull-request run for that commit succeeded, including `image`;
4. the ledger shows a successful development release of the current `main` commit;
5. no promotion is open. One is open from development success until the production result, for at
   most 30 minutes.

**`redeploy`**, all of:

1. exactly one unused, unexpired `redeploy` decision names this target and full reference;
2. the reference is a `sha-` release, never a preview;
3. for `rollback`, the ledger shows that this reference previously succeeded on this target through
   `release`. The decision records the stored-event compatibility check;
4. for `retry`, the ledger shows a fully verified release of this reference with result `failed`
   or `unknown`, or a production step that was never started. For production, it must also be the
   live, healthy development version.

If no such ledger entry exists, the only route is a new owner merge.

## Replay, races and crashes

| Threat | Control |
|---|---|
| Captured session or token reused | Session nonce in the signed audience; unique `jti` |
| Same run asks twice | Unique `(application, target, run_id)` for authorized entries |
| Agent re-runs an owner run | `run_attempt` must be 1 and `triggering_actor` must be the owner |
| Old queued run after a newer merge | `main` is checked at V8 and again under the execution lock |
| Old run after maintenance | Run creation time must be later than the resume time |
| Owner decision used twice | Consumed in the same transaction as the authorization |
| Old grant restored | Highest accepted serial is stored per application and target |
| Old ledger restored from backup | Restore creates a new random epoch and a global hold. All earlier grants and decisions stop working; deployment history remains usable as evidence |
| Digest swapped after tests | Digest is inside the signed audience and in the run's approved automation |
| Verifier or host stops mid-deployment | Entry becomes `unknown`, the target is held and Amos is alerted. No automatic retry |

`main` can still advance after V13 while the executor runs. The newer release then waits for the
lock and replaces the older one, as the application contract requires.

## Ledger

SQLite, mode 0600, owned by `softroad-authz`, full synchronous writes. Entries are appended;
only the state of an open entry changes. Each entry stores target, operation, reference, commit,
run ID and number, `jti`, grant serial, decision ID, times, state, failed check and live version.
No tokens. See [data-model.md](../data-model.md#release-ledger).

## Holds

`sudo softroad-authz hold <target|all> --reason maintenance|incident|manual` takes effect
immediately and needs no signature, because it only removes authority. The command returns only
after in-flight execution has ended, or reports what is still running.

| Hold | Set by | Blocks |
|---|---|---|
| `maintenance`, `incident`, `manual` | Amos | Everything |
| `production_failure` | Verifier, after a failed or unknown production result | `release` and `preview`; a signed `redeploy` is allowed |
| `drift` | Daily check, when verifier, SSH, grant or executor files differ | Everything |
| `epoch` | Ledger creation or restore | Everything |

Lifting any hold requires a signed `resume` decision after health, isolation and access checks.
Requests from runs created before that moment stay rejected.

## Acceptance tests

Contract tests use a test issuer, a synthetic repository and simulated API responses. The issuer,
JWKS and repository URLs are constants in the production policy, and a test proves that the
production policy rejects the test issuer. For every denial, assert no pull, no restart, no change
to the live version, and one ledger or journal record.

1. Accept one complete release through both targets and one signed preview and rollback.
2. Alter each claim in V3–V5 one at a time; each must be denied.
3. Change a workflow, `deploy/smoke.sh` and a script separately; each must be denied by V7.
   An application-only commit must still pass.
4. Replay a token, a session transcript, a run, a decision, an old grant and an old ledger.
5. Submit a re-run that carries the owner's `actor_id`.
6. Attempt `pr-` to production, production before development, production after 30 minutes and
   production after a preview has replaced development.
7. Advance `main` before V8 and between V8 and V13. Set a hold at the same two points.
8. Use a development key against production, and call the executor socket from every other account.
9. Make each remote source time out, return an error, rate-limit or return malformed data.
10. Kill the runner, verifier and executor during a deployment. Verify the recorded result and hold.
11. Expire and revoke a grant between the development and production steps.
12. Deny an owner push after a non-owner merge, missing or ambiguous PR attribution, a disconnected
    baseline, a changed or disabled owner rule, and missing or expired owner evidence. Repeat the
    protection checks after authorization but before execution.
13. Inject `BLOCK`, `UNKNOWN` and stale or missing capacity at V11 and V13 for every operation.
    Confirm that an otherwise valid `WARN` can proceed, and recovery cannot replay a denial.
