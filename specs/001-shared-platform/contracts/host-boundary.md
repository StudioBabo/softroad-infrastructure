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
| `caddy` | Public web entry, read-only access to installed TLS material | Autonomous issuance, Docker, ledger, private inputs |
| `softroad-acme` | Granted renewal for approved names, isolated challenge directory and certificate installation via a fixed reload helper | Proxy configuration, DNS, containers, ledger |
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
93 GiB (100 GB) as a planning basis. Replace it with measured usable values before admission. The
table is an **illustrative upper allocation**. It is neither a measurement nor proof of safe headroom.

| Allocation | CPU | Memory MiB | Disk GiB |
|---|---:|---:|---:|
| Operating system, SSH, logs, owner access | 0.30 | 1024 | 16 |
| Web proxy | 0.15 | 256 | 1 |
| Verifier and executor client | 0.10 | 256 | 2 |
| Workshop Inventory production, including daemon, deploy overlap and rollback image | 0.40 | 768 | 10 |
| Workshop Inventory development, including daemon, deploy overlap and previous image | 0.25 | 512 | 6 |
| Backup, drift check and maintenance, never run together | 0.20 | 768 | 5 |
| **Total** | **1.40** | **3584** | **40** |
| Admission ceiling (75%) | 1.50 | 6144 | 69 |
| **Unallocated on paper** | **0.60 (30%)** | **4608 (56%)** | **53 (57%)** |

- The total already includes the operating system, proxy, verifier and backup. Count each of them once.
- 1.40 CPU is not a guaranteed maximum. The operating-system row is an estimate, kernel and network
  work is not fully covered by quotas, and the provider may deliver less than two full cores.
- **CPU is the limiting resource.** On paper, 30% remains, which already gives `ADMIT-WARN`, and only
  0.10 CPU can still be allocated. Only the [combined load test](#combined-load-test) can show whether
  the reserve holds. A second application probably needs lower measured use or a larger host.

### Disk during a deployment

An environment's file system must hold all of this at the same time:

`live image + incoming image + rollback image + temporary layers + writable data`

- Count compressed **and** unpacked size for each image. Docker Engine 29 keeps both on new installations.
- Count one extra compressed copy of the incoming image for an interrupted or repeated pull.
- Count every image actually present. Do not assume that cleanup has run.
- Apply the reserve to **space and inodes**, for the host and for each file system. The lowest result
  decides. Use the values available to unprivileged users, so that blocks reserved for root are not
  counted as free. If a file system has no inode limit, record that and apply only the space rule.
- A full development file system blocks development only, unless a host-wide limit is also reached.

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
| Load test before admission | 30 minutes of mixed development load at its limits, with production, backup, deploy overlap and rollback |

The nominal minimum is 25% of the *reported* 2 cores, 8 GB and 100 GB. Once usable capacity has been
measured, the percentages decide and the nominal values are recalculated. The backup, restore and
alert gates are in [recovery.md](./recovery.md) and [operations.md](./operations.md#checks-and-alerts).

### Calculation

- `existing` counts each component once. Memory and disk use the hard limit or the measured peak,
  whichever is higher. CPU uses the measured peak if the component has seven days of samples that
  include a backup and a release; otherwise it uses the limit.
- `existing` is never lower than the measured peak of the whole host. That peak already contains the
  operating system, proxy and backup, so they are not added again.
- `proposed` is always the declared hard limit, including deploy overlap and rollback.
- Evidence older than 30 days, or from before a material change, is absent evidence.
- `softroad-capacity check <proposal>` prints every value, the limiting resource and `ADMIT`,
  `ADMIT-WARN` or `BLOCK`. It changes nothing. Missing data is `BLOCK`, and so is a current `BLOCK` or
  `UNKNOWN` state below.
- Compare integers (thousandths of a CPU, MiB, inodes): warn if `remaining × 100 <= usable × 30`, block
  if `remaining × 100 < usable × 25`. Exactly 30% warns. Exactly 25% warns but does not block.

### Runtime states

Evaluate every resource once a minute. CPU is the average of the last five one-minute samples, as
SC-004 requires. Count time taken by the hypervisor (`steal`) as used. Memory, space and inodes use the
latest sample without averaging.

| Change | Condition | Delay |
|---|---|---|
| Enter `WARN` | 30% or less remaining | None: first evaluation |
| Enter `BLOCK` | Less than 25% remaining | None: first evaluation |
| `BLOCK` → `WARN` | At least 28% remaining | 15 evaluations in a row |
| `WARN` → `OK` | At least 33% remaining | 15 evaluations in a row |
| Any → `UNKNOWN` | A missing or invalid sample, or fewer than five CPU samples | None |

- The waiting time applies only to clearing. One evaluation below the clearing value restarts the count.
- `UNKNOWN` blocks admission and never clears an alert. After valid samples return, use the state from
  before the gap or the newly measured state, whichever is worse. Alert after three missing samples.
- On a gap, retain the last known severity, reset the clearing count and rebuild the CPU window
  from consecutive valid samples. A prior `BLOCK` must still clear through `WARN`.
- Apply thresholds immediately to the calculated metric. Retain individual one-minute samples
  with the rolling results for peak assessment. Short saturation can be hidden by the average.

### Effect

- `WARN` alerts Amos. `BLOCK` alerts him and immediately stops new admissions and planned changes that
  add load. Development containers may be stopped only under a valid host grant. Never stop production
  automatically.
- The verifier denies new releases, previews and redeployments on `BLOCK` or `UNKNOWN` at V11
  and again at V13. This is a precondition, not a persistent hold. Clearing it cannot lift another
  hold or restart rejected work. A fresh authorized request is required.

### Combined load test

Run on a replica with the selected host's measured limits, and repeat after a material change.

| Minute | Activity |
|---:|---|
| −5 to 0 | Fill the five-minute CPU window. Live and rollback images are present |
| 0 to 30 | Development runs mixed requests, CPU, memory and disk work at its hard limits. Production receives its expected peak load |
| 5 | Start a complete backup, including its own checks and upload |
| 10 | Deploy a new production version while the backup and development load are running |
| 20 | Roll production back to the previous version |
| Every minute | Check both origins, open a new owner login, and record CPU, memory, space and inodes |

Pass only if all of these hold:

1. at least 25% remains for every resource at every evaluation, for the host and the production file
   system;
2. every production check and owner login succeeds, with no production health regression.
   Before the run, record a production-only baseline at the same peak traffic and agree latency
   and error-rate limits. Compare each minute, including short CPU peaks. Missing baseline,
   missing samples or a breach fails the test even if the rolling CPU reserve passes;
3. production reports the new version after the deployment and the **previous version after rollback**;
4. the backup completes before its deadline and its copy passes every required check;
5. the activities really overlapped, as shown by their start and end times. Otherwise repeat the test.

Record a warning as a warning. A result between 25% and 30% passes the reserve but remains `ADMIT-WARN`.

## Acceptance tests

Run on a disposable replica and record allowed and denied results for each account.

1. From each runtime account and from inside each container, try to read, signal, connect to and
   change the other environment, the ledger, grants, private inputs and host administration.
2. With each release key, try a shell, extra commands, SCP, SFTP, port and agent forwarding, and
   the other target.
3. Scan both address families from outside. Only the three listed ports may answer.
4. Request both names, an unknown name, no name and the IP address, with different versions in each
   environment. Stop one container and repeat.
5. Run the [combined load test](#combined-load-test). Repeat it with one activity missing and confirm that
   the result is rejected as incomplete.
6. Fill the development file system and flood its log. Production and administration must be
   unaffected.
7. Propose workloads that exceed each resource in turn, and one with missing measurements.
8. Feed synthetic samples at 30.1%, 30%, 25% and 24.9% remaining. Expect `OK`, `WARN`, `WARN` and
   `BLOCK` at the first evaluation. Then alternate around each clearing value and insert a gap; the
   state must not clear early.
9. Use up inodes while space remains free, and leave an interrupted pull behind. Both must be counted.
