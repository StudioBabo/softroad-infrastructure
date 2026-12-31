# Contract: Workshop Inventory integration

**Checked against**: `StudioBabo/workshop-inventory` at
`4204d08ed3dbca2627cafa4be2255d8f76865db8`, files `ci-cd.md` and `container-image.md` in
`specs/001-inventory-app/contracts/` | **Platform interface**:
[release-authorization.md](./release-authorization.md) v1

The platform contract limits what the application may do on the host. It does not change the
application's build, test or release rules. The changes below need a separate reviewed pull request
in the application repository, which records the approved platform commit. Until that is merged,
application tasks T024, T027–T032 and T072–T074 remain blocked.

## Required application changes

| # | Current contract | Required change | Reason |
|---|---|---|---|
| A1 | Forced command runs `/usr/local/bin/wi-deploy <target>` | Forced command runs the platform gate. `wi-deploy` is called only by the platform executor | Authorization before pull or restart |
| A2 | Runner sends actor and registry token on stdin | Read one challenge line. Then send OIDC token, registry username and registry token | Fresh, bound proof of the calling run |
| A3 | Deploy job permissions | Grant `id-token: write` only to the deployment call jobs in `ci.yml` (main push only) and `preview.yml` (owner dispatch only), and to the token-requesting deployment job in `deploy.yml`. No workflow-wide grant, PR builds or application test jobs | A called workflow cannot elevate the caller’s permissions |
| A4 | Deploy job uses a GitHub environment | Use the exact names `development` and `production` | Compared with the `environment` claim |
| A5 | `wi-deploy` reads `SSH_ORIGINAL_COMMAND` | Read reference, username and token as three stdin lines; keep the target as fixed argument. Print one JSON line with the live version | It no longer runs in the SSH session |
| A6 | Re-runs partly described | Never deploy from a re-run. Use a new merge or an owner-signed redeploy | GitHub re-runs keep the original actor |
| A7 | Preview needs only an owner dispatch | Amos first signs a `preview` decision for the exact head. The `pr` input stays unchanged | Independent owner decision; closes the gap between review and dispatch |
| A8 | Rollback needs only an owner dispatch | Amos first signs a `redeploy` decision for the exact reference and target | Same |
| A9 | Compose file has no resource limits | Add memory, CPU and process limits, bounded `/tmp` and the journal log driver | FR-009 and log limits |
| A10 | nginx access log is on by default | Set `access_log off` for the whole server | Paths contain container IDs |
| A11 | Public smoke test after each deploy | Production must be requested within 30 minutes of development success | Limits stale promotion |
| A12 | Helper paths are not listed | Keep privileged helpers and tool pins under `.github`, `deploy` or `scripts` | Coverage by the automation revision |
| A13 | Auto-merge and merge queue not mentioned | Disable both, use squash-only owner merges and enforce `main-owner-only` separately from quality gates | One attributable commit per PR since the trusted baseline |
| A14 | `ci-cd.md` includes pinned dependencies without distinguishing app and privileged tools | Include privileged tools and transitive pins in the grant. Owner reviews the app Dockerfile, dependencies, tests and package scripts. Tests affect promotion and may use `packages: read` on main. Never run app inputs in write, OIDC or deployment jobs | Preserve the automation boundary even when application checks change |

`wi-deploy` keeps its application-owned duties: full reference match, private temporary Docker
configuration, login by stdin, tag and digest check, pull, `up --pull never --no-build --wait
--wait-timeout 60`, logout and cleanup on every path, and a per-target lock.

Amos installs `wi-deploy` and `compose.yaml` through a platform change that pins their SHA-256
values. The grant names the same values. A changed file therefore needs an application merge, a
platform change and a new grant.

## Compatibility

| Application rule | Platform behavior | Result |
|---|---|---|
| Merge to `main` is the release decision | Require protected history and owner-attributed merges in addition to the push and current `main`; no second approval | Compatible |
| One tested digest, development then production | Same run and digest required; development checked independently by the host | Compatible |
| Preview is development-only and is replaced by the next release | Enforced by grammar, grant and ledger | Compatible |
| Preview needs a successful development release of current `main` | Checked in the ledger | Compatible |
| A main release always writes development, even with the same digest | Uniqueness is per run, not per digest | Compatible |
| Rollback only to a prior successful main release | Checked in the ledger | Compatible |
| Deployment groups are not assumed to be first-in, first-out | Host checks `main` and run order itself | Compatible |
| Cancelled runner may leave a host process | Verifier supervises to completion and records the result | Compatible |
| Private package, public repository | Registry token from the job; public Git and run data read without credentials | Compatible |
| Separate rootless daemons, no `sudo`, root-owned files | Same, with separate SSH and runtime accounts | Compatible, stricter |
| Proxy provides TLS, redirect, HSTS, unchanged headers and root path | [host-boundary.md](./host-boundary.md#routing) | Compatible |
| Separate Bitwarden project and identity per environment | Unchanged; these hold transport keys only | Compatible |
| Weekly rescan of deployed digests | Release results contain version and digest; no host access is granted | Compatible |
| Publication switch is off by default | Outside host control; still required | Application gate |

If the repository becomes private, the verifier denies all requests. GitHub environments and the
anonymous evidence checks would no longer work as designed. That change needs a new review.

## Automation renewal

These changes need a new grant for each target: any edit under `.github`, `deploy` or `scripts`,
including pinned action updates; a new verifier, `wi-deploy` or Compose file; and the 90-day review.

Merge an automation change alone. The revision depends only on file content, so Amos can compute it
from the reviewed PR head once that branch is up to date with `main`. He signs and submits both
grants, then merges. Between those steps, releases of the old automation are denied. If he merges
first, that release is denied and needs a new merge, because a denied run is not retried. Install a
changed `wi-deploy` or Compose file through its platform change before signing the grants.

Combine routine workflow updates into one weekly pull request to limit renewals.

## Joint acceptance

On an isolated staging host, using a synthetic repository or simulated evidence:

1. Run the application's host, preview and smoke tests through the platform gate.
2. Repeat every denial in [release-authorization.md](./release-authorization.md#acceptance-tests).
3. Show that an automation change is denied without new grants and accepted when they are signed first.
4. Verify every row in the application's HTTP table through the proxy, plus HSTS and `noindex`.
5. Review the result with SecOps before adding deployment credentials.
