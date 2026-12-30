# Research: Shared Softroad application platform

**Date**: 2026-12-30 | **Plan**: [plan.md](./plan.md)

Sources were read on this date. "Tested" means a local check with synthetic data and throwaway keys.
Nothing was tested on the VPS. Versions are the planning baseline; implementation locks exact
versions and checksums.

## R1 — Where to enforce authorization

- **Decision**: A verifier on the host, under its own account, between the SSH entry and the
  container runtime.
- **Rationale**: The host is the last point before a change and is outside contributor control. It
  needs no additional server or permanent GitHub credential.
- **Alternatives considered**: *Checks in the workflow* attest to themselves. *GitHub environment
  reviewers* add a second approval that the constitution excludes for releases, and do not bind the
  automation revision. *A separate authorization server* adds a host, credentials and another
  outage. *The host polls for releases* would remove inbound deployment keys, but the private image
  would need a long-lived registry credential, which the application contract forbids. It would
  also replace the reviewed SSH transport. Reconsider it if either condition changes.

## R2 — Evidence of the calling workflow

- **Decision**: GitHub OIDC token with an audience made from a host nonce, target and reference hash.
- **Rationale**: GitHub signs claims for repository, account, event, run, attempt, commit, workflow
  and environment, and the caller can choose the audience ([claims reference][oidc]). The
  [issuer metadata][issuer] lists RS256 as the only signing algorithm. The nonce makes each token
  usable in one session only.
- **Important detail**: Re-runs keep the privileges and commit of the original actor, and anyone with
  write access can start one ([re-run documentation][rerun]). `actor_id` alone is therefore not
  proof of the owner. The verifier accepts only attempt 1 and also checks `triggering_actor`.
- **Important detail**: Repositories created after 2026-07-15 use a different `sub` format. The
  verifier compares individual ID claims and does not parse `sub`.
- **Alternatives considered**: *SSH key only* proves possession, not workflow or commit. *Token ID
  list without a nonce* needs longer storage and still permits first use by a thief. *Build
  attestations* prove where an image was built, but not that this deployment is authorized now.
  They add a second trust system and can be added later.

## R3 — Identifying the automation revision

- **Decision**: SHA-256 over the exact `git ls-tree -r -z` output for the granted paths at the commit
  in the signed `sha` claim.
- **Rationale**: Application commits change on every release, but this value changes only with
  automation files. Amos can reproduce it with one command. Tested: an anonymous, blob-free fetch
  of the pinned public application commit works, and the synthetic revision stayed stable for an
  application change and changed for a helper change.
- **Alternatives considered**: *Commit SHA* would need a new grant for every release. *Workflow file
  hash only* misses helpers. *Reusable workflow in the platform repository* would provide a signed
  workflow commit, but moves application release rules out of the application repository, contrary
  to the constitution.

## R4 — Proof of owner decisions

- **Decision**: SSH signatures from two FIDO2 keys with PIN and touch, separate namespaces for grants
  and decisions, and explicit flag checks by the verifier.
- **Rationale**: Agents cannot create these signatures through an account, session or repository. The
  format is [documented][sshsig] and uses tools already present on the host.
- **Tested**: Debian 13's OpenSSH 10.0p2 accepts namespace limits, but rejects `verify-required` in a
  signer file as an unknown option. Support for these options was added in
  [OpenSSH 10.7][openssh], released on 2026-12-28. The verifier must parse the flags itself.
- **Alternatives considered**: *GitHub approval or comment* depends on an account that agents may be
  able to reach. *Software key or GPG key on the workstation* can be copied. *Owner dispatch without
  a signature* is simpler for previews and rollbacks, but leaves the requested content to the
  workflow and allows the head to change between review and dispatch.
- **Trade-off**: Each preview and rollback needs a signing step on the owner's workstation. Routine
  releases do not.

## R5 — Operating system and package pinning

- **Decision**: Debian 13 from a dated [snapshot archive][snapshot]; Docker and Caddy as exact
  versions with verified signatures or checksums.
- **Rationale**: One timestamp reproduces the complete base package set. Debian 13 has regular
  support until 2028-08-09 and LTS until 2030-06-30 ([release information][debian]). Updates become
  reviewable changes, as the constitution requires.
- **Trade-off**: Security updates do not install themselves. A weekly review and overdue alert are
  mandatory. If the snapshot service is unavailable, a rebuild may use the signed main archive
  with the recorded versions, or it stops.
- **Alternatives considered**: *Unattended upgrades* bypass review and create drift. *NixOS* offers
  stronger reproducibility but is harder for one operator to maintain. *A prebuilt image* still
  needs a build system and provider support.

## R6 — Configuration tool

- **Decision**: Ansible, run locally on the host by the owner. The same code performs preview, apply,
  drift check and rehearsal.
- **Rationale**: It needs no state server or resident agent, supports check mode and is readable. A
  local run uses one pinned version everywhere. Debian 13 supplies ansible-core 2.19.
- **Limit**: Check mode is only as good as each task. Tests reject unsupported or state-changing
  checks.
- **Alternatives considered**: *Terraform or OpenTofu* suits provider resources, but adds state that
  may contain secrets, and one existing VPS has little to manage. *Shell scripts* provide no
  dependable preview or drift check.

## R7 — Container isolation and limits

- **Decision**: One rootless Docker daemon per environment, started as a systemd user service. Limits
  apply to the whole account slice. Each environment has its own fixed-size file system.
- **Rationale**: This matches the application contract. Docker states that rootless mode as a
  system-wide service is unsupported even with `User=`, and that resource limits need cgroup v2,
  systemd and delegated controllers ([rootless documentation][rootless]).
- **Important detail**: Containers write files under subordinate user IDs. A normal user quota would
  miss them, so a separate file system is required.
- **Alternatives considered**: *One shared daemon* joins both environments. *Podman* fits systemd well
  but would require new application deployment tooling. *Virtual machines* isolate better but use
  too much of an 8 GB host and may not be supported by the provider.

## R8 — Web entry

- **Decision**: Caddy with fixed host rules, automatic certificates, no cache and no access log.
- **Rationale**: Small configuration for two names, with certificate renewal included. Debian 13's
  own package is 2.6; use an exact current upstream release (2.11.9 on this date) with checksum.
- **Alternatives considered**: *nginx with a certificate client* has more parts to renew and monitor.
  *Traefik* normally discovers containers through a Docker socket, which this design does not expose.

## R9 — Backup format and storage

- **Decision**: A complete `age`-encrypted archive every 12 hours, written once to independent
  S3-compatible storage with compliance-mode Object Lock.
- **Rationale**: Compliance retention cannot be shortened or removed before it ends
  ([provider example][b2]). Each archive stands alone, so an expired lock on an old object cannot
  damage a newer backup. The host holds only a public encryption key.
- **Important detail**: Some write-only credentials can hide the latest version by name. Restore must
  inspect all versions.
- **Alternatives considered**: *restic or Borg* save space by sharing data between backups, which
  complicates immutable retention for very little data here. *Provider snapshots* share the
  provider's failure domain. *Automatic lifecycle expiry* could delete the last copy if backups stop.
- **Open to Amos**: provider choice. The contract states the required properties and tests.

## R10 — Monitoring

- **Decision**: Outside HTTPS checks, missing-signal checks and host-sent results, with every alert
  sent to two destinations at once.
- **Rationale**: Silence from a failed host becomes an alert. Sending to both destinations avoids
  depending on delivery confirmation for escalation.
- **Alternatives considered**: *Prometheus and Alertmanager on the host* fail with the host and use
  scarce memory. *Scheduled GitHub jobs* share a dependency with releases and offer no suitable
  timing guarantee.
- **Open to Amos**: service choice against the contract's requirements.

## R11 — GitHub availability and limits

- **Decision**: Read refs and commits through anonymous Git, and use the REST API only for run, job
  and PR records. Deny when evidence is unavailable.
- **Rationale**: Unauthenticated REST access is limited to 60 requests per hour per address
  ([rate limits][rate]). The expected maximum is four calls per request, after local and token
  checks. No GitHub credential is stored on the host.
- **Trade-off**: A GitHub outage stops releases and rollbacks, but not the running applications. If
  measured use approaches the limit, a read-only public-data token needs a separate review.

## R12 — Rebuild method

- **Decision**: Plan for an in-place reinstall after a complete rehearsal, with a new host at an
  alternative provider as fallback.
- **Rationale**: This follows the specification's one-server scope and four-hour downtime limit.
- **Alternative worth considering**: Build a second VPS, switch DNS and later wipe the old one. It
  offers a safer return path and less downtime, but needs temporary extra spending. Amos can choose
  it without changing the verifier or backup design.

## Checks to complete during implementation

These are test obligations, not open design choices:

- confirm the claims in a real token from `deploy.yml`, both when called and when dispatched;
- confirm that containers have no outbound route while published ports still work;
- confirm that container logs reach the host journal and follow its retention limits;
- confirm file-system and cgroup limits on the selected VPS kernel;
- confirm storage credential restrictions with the chosen provider;
- measure memory use of both daemons and image overlap.

[oidc]: https://docs.github.com/en/actions/reference/security/oidc
[issuer]: https://token.actions.githubusercontent.com/.well-known/openid-configuration
[rerun]: https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs
[sshsig]: https://raw.githubusercontent.com/openssh/openssh-portable/master/PROTOCOL.sshsig
[openssh]: https://www.openssh.com/releasenotes.html
[snapshot]: https://snapshot.debian.org/
[debian]: https://www.debian.org/releases/stable/
[rootless]: https://docs.docker.com/engine/security/rootless/tips/
[b2]: https://www.backblaze.com/docs/cloud-storage-configure-immutable-storage-for-reseller-and-msp-customers
[rate]: https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api
