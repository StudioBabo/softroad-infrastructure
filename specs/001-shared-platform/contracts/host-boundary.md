# Contract: Host boundary, routing and capacity

**Plan**: [../plan.md](../plan.md) | Requirements: FR-005–009 | Outcomes: SC-002–004

Both environments share one kernel, provider, disk and network connection. These controls separate
accounts and limit resource use. They are not full security isolation or high availability. A
kernel or root compromise affects everything on the host.

## Accounts

| Account | Purpose | Denied |
|---|---|---|
| Owner admin | Interactive administration with a hardware login key and `sudo` | Password and agent login |
| `rel-wi-dev`, `rel-wi-prod` | SSH entry with one forced command | Shell, forwarding, file transfer, Docker, executor socket |
| `softroad-authz` | Verify requests, own the ledger | Docker, root, writing grants |
| `run-wi-dev`, `run-wi-prod` | Rootless Docker daemon and executor for one environment | SSH login, `sudo`, other account's files and sockets |
| `caddy` | Public web entry and certificates | Docker, ledger, private inputs |
| `softroad-backup` | Encrypt and upload the host state set | Reading, listing or deleting remote copies |
| `softroad-mon` | Read health and capacity, send results | Changing services, except through a granted job |

Each runtime account has its own home, subordinate ID range, systemd user manager, daemon socket,
network namespace and file system. No account belongs to a `docker` group. Rootless daemons run as
systemd **user** services with lingering, because Docker does not support running them as system
services. `softroad-exec@<env>` is a system service that acts only as a client of that daemon.

## External entry points

Default policy is deny, identical for IPv4 and IPv6.

| Port | Purpose | Justification |
|---|---|---|
| 443/tcp | `softroad.ch`, `dev.softroad.ch` | Public applications |
| 80/tcp | Permanent redirect to the same host and path; certificate challenge | Required by FR-006 |
| 22/tcp | Owner login and restricted release entry | GitHub-hosted runners have no fixed address |

SSH allows only the listed accounts, public keys and pinned algorithms. Passwords, root login and
forwarding are off. Attempts are rate-limited. The provider console is the independent recovery
path and must be tested before relying on the host.

Outbound traffic from runtime accounts may reach DNS and TCP 443 only. Block the other environment's
port, host services, provider metadata and private ranges. Application containers get no outbound
route; only the daemon needs one for image pulls.

## Routing

| Request | Response |
|---|---|
| `https://softroad.ch/*` | Production container on its loopback port, path unchanged |
| `https://dev.softroad.ch/*` | Development container, plus `X-Robots-Tag: noindex, nofollow` |
| `http://` on either name | 308 to `https://` on the same host and path |
| Unknown or missing host name, or bare IP address | TLS handshake failure on 443; 404 without content on 80 |
| Container unavailable | 502 for that name only. Never the other environment |

- Pass `Cache-Control`, CSP and other application headers through unchanged. Do not cache.
- Send HSTS on both names, first with `max-age=300`, then `31536000` after validation. No
  `includeSubDomains`.
- Preserve `/c/<containerId>` exactly. Never redirect production to development.
- Write no access log, because paths contain container IDs. Keep error counts without paths.
- Do not expose the proxy's admin API.

Before exposure, Amos completes the application's DNS checks: zone control, delegation, independent
answers for both names, DNSSEC, CAA for the chosen issuer, and renewal. The application contract
recorded both names as failing on 2026-12-27. That must be fixed first.

## Resource limits

Reported capacity (2 cores, 8 GB, 100 GB) is unverified. The table uses 2.0 CPU, 8192 MiB and
93 GiB (100 GB) as a planning basis. Replace it with measured usable values before admission. All values
are proposed hard limits, not measurements.

| Allocation | CPU | Memory MiB | Disk GiB |
|---|---:|---:|---:|
| Operating system, SSH, logs, owner access | 0.30 | 1024 | 16 |
| Web proxy | 0.15 | 256 | 1 |
| Verifier and executor client | 0.10 | 256 | 2 |
| Workshop Inventory production, including daemon and image overlap | 0.40 | 768 | 10 |
| Workshop Inventory development, including daemon and image overlap | 0.25 | 512 | 6 |
| Backup, drift check and maintenance, never run together | 0.20 | 768 | 5 |
| **Total** | **1.40** | **3584** | **40** |
| Admission ceiling (75%) | 1.50 | 6144 | 69 |
| **Free after all limits** | **0.60 (30%)** | **4608 (56%)** | **53 (57%)** |

**CPU is the limiting resource.** Only 0.10 CPU can still be allocated on this basis. The table leaves
exactly 30% of CPU free, so the proposed limits already give `ADMIT-WARN` for CPU. A second
application probably needs measured evidence that existing use is lower, or a larger host.

Enforcement:

- systemd slices set `CPUQuota`, `MemoryMax`, `MemorySwapMax=0`, `TasksMax` and I/O weight per
  runtime account. They include the daemon, pulls and all containers. Delegate `cpu`, `io`,
  `memory` and `pids` so container limits also work, and verify that Docker reports the systemd
  cgroup driver.
- Each environment has its own fixed-size file system. User quotas are not enough because rootless
  containers write files under subordinate user IDs.
- The operating system and owner session have a protected minimum of CPU weight and memory.
- Container limits: memory, CPU, process count, read-only root and bounded temporary storage.

## Admission

For each resource: `committed = existing + proposed`, which must be at most 75% of usable capacity.

### Proposed admission gates

Ops proposed these gates; recorded 2026-12-30. They are **proposals for Amos's approval, not measurements**.

| Gate | Proposed value |
|---|---|
| Nominal minimum left free | 0.5 CPU, 2 GB memory and 25 GB disk |
| Warn | 30% or less remaining of any resource |
| Block | Less than 25% remaining of any resource |
| Load test before admission | 30 minutes of representative development load while production is running |

The nominal minimum is 25% of the *reported* 2 cores, 8 GB and 100 GB. Once usable capacity has been
measured, the percentages decide and the nominal values are recalculated. The backup, restore and
alert gates are in [recovery.md](./recovery.md) and [operations.md](./operations.md#checks-and-alerts).

### Calculation

- `existing` for memory and disk is the sum of hard limits. For CPU it is the higher of the measured
  busiest five-minute average and, for any workload without seven days of samples that include
  a backup and a release, its hard limit.
- `proposed` is always the declared hard limit.
- Samples are taken every minute. Evidence older than 30 days, or from before a material change, is
  absent evidence.
- `softroad-capacity check <proposal>` prints every value, the limiting resource and `ADMIT`,
  `ADMIT-WARN` or `BLOCK`. It changes nothing. Missing data is `BLOCK`. Compare thresholds as integers
  (thousandths of a CPU, MiB), because rounding would miss the exact 30% and 25% limits.

At 30% free or less, warn. At less than 25%, block releases that add load and, only with a valid
host grant, stop development containers. Never stop production automatically.

## Acceptance tests

Run on a disposable replica and record allowed and denied results for each account.

1. From each runtime account and from inside each container, try to read, signal, connect to and
   change the other environment, the ledger, grants, private inputs and host administration.
2. With each release key, try a shell, extra commands, SCP, SFTP, port and agent forwarding, and
   the other target.
3. Scan both address families from outside. Only the three listed ports may answer.
4. Request both names, an unknown name, no name and the IP address, with different versions in each
   environment. Stop one container and repeat.
5. For 30 minutes, run a representative development load (requests, image pull and restart), raised to
   the development limits as SC-004 requires. Overlap it with production traffic, a production release
   and a backup. Production checks and a new owner login must succeed every minute.
6. Fill the development file system and flood its log. Production and administration must be
   unaffected.
7. Propose workloads that exceed each resource in turn, and one with missing measurements.
