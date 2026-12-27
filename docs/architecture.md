# Architecture

This document describes how the homelab is structured, how data and
requests flow through it, and the reasoning behind key design choices.

## Overview

The homelab spans two sites:

- **Local site (my flat)** — the primary infrastructure:
  - A **primary TrueNAS Scale server** (`truenas`; pools `tank` (HDD
    mirror) + `apps` (NVMe mirror)) running the Docker Compose stacks
    managed by Dockhand.
  - A **Proxmox host** (HP ProDesk 400 G5 Mini) running a **Talos Linux
    Kubernetes cluster** (3 control plane + 2 workers, HA via Talos's
    native VIP), provisioned end-to-end with **OpenTofu** and managed
    in-cluster by Flux CD v2.
- **Off-site (a family member's house)** — a second **TrueNAS Scale
  server** (`Quack01`; pool `HDDs`) acting as the encrypted **ZFS
  replication target** (the off-site copy of a 3-2-1 strategy) plus a
  macOS Time Machine host. It was the *original* primary; services moved
  to the local box and it was repurposed to backup-only. Reached over
  Tailscale, with a **JetKVM** for out-of-band recovery (no physical
  access).

Remote access is via Tailscale; no services are exposed publicly
currently.

Keeping an off-site copy is deliberate: geographic redundancy for
storage, low-friction backups for family on that network, and it keeps
noisy/power-hungry hardware out of my flat. It also creates operational
constraints — notably no physical access for recovery — which have
shaped several design decisions (see ADRs).

## Physical and network topology

```mermaid
flowchart TB
    subgraph Remote[Remote site - family member's house]
        Router1[Router]
        TrueNAS["TrueNAS 'Quack01'<br/>backup target + Time Machine"]
        JetKVM[JetKVM<br/>out-of-band management]
        Router1 --- TrueNAS
        Router1 --- JetKVM
        JetKVM -.BIOS/IPMI.-> TrueNAS
    end

    subgraph Local[Local site - my flat]
        Devices[Laptop, phone, etc.]
        LocalTrueNAS["TrueNAS 'truenas'<br/>primary — compose stacks"]
        Proxmox[Proxmox host<br/>Talos K8s cluster]
    end

    subgraph Cloud[External services]
        Tailscale[Tailscale<br/>coordination]
        CF[Cloudflare DNS]
        LE[Let's Encrypt]
        CS[CrowdSec Central API]
    end

    Internet((Internet))

    Router1 <--> Internet
    Devices <--> Internet
    Internet <--> Cloud

    Devices <-.Tailscale mesh.-> LocalTrueNAS
    Devices <-.Tailscale mesh.-> TrueNAS
    Devices <-.Tailscale mesh.-> JetKVM
    LocalTrueNAS -.ZFS replication over Tailscale.-> TrueNAS
```

## Service access patterns

> **Status (2026-07):** SWAG is currently **disabled**. The TrueNAS web UI
> has been reverted to the default `443`, and web-facing Compose services
> are being migrated to per-service `tailscale/tailscale` sidecars (as
> already done for Immich) as part of the remote→local TrueNAS move. The
> SWAG-based paths below (2 and 5) are retained here for reference until
> that migration completes, at which point this section will be rewritten
> around the sidecar model.

All services are accessed via nice domain names (e.g.
`immich.tail.mateusharrington.com`) regardless of access path. There are
three ways a request can reach a service:

1. **Public** — no services currently exposed; SWAG + CrowdSec is in
   place for when this changes.
2. **Tailscale (personal devices, via SWAG)** — my own devices on the
   tailnet resolve domains via MagicDNS to the TrueNAS host's tailnet
   IP and hit SWAG.
3. **Tailscale (personal devices, via the Tailscale operator)** —
   Kubernetes-hosted services (e.g. Grafana) are exposed as individual
   Tailnet devices by the
   [Tailscale Kubernetes Operator](https://tailscale.com/kb/1236/kubernetes-operator),
   one device per `Ingress`. Access is then by MagicDNS name, e.g.
   `https://grafana.<tailnet>.ts.net`.
4. **Tailscale (shared, restricted)** — family members access Immich
   via Tailscale node sharing rather than user invites. Immich runs in
   its own Compose stack with a `tailscale/tailscale` sidecar, so it
   joins the tailnet as its **own device** (separate from the TrueNAS
   host). That single device is what gets shared with family — which
   limits blast radius to the Immich service if one of their devices
   is compromised, and works around the 3-user limit of the Tailscale
   free plan.
5. **LAN** — devices on the remote LAN resolve to the static LAN IP
   and hit SWAG directly.

```mermaid
flowchart LR
    Client[Client device]

    Client -->|*.mateusharrington.com| DNS{DNS resolution}
    DNS -->|Tailscale| TSIP[Tailnet IP]
    DNS -->|LAN| LANIP[LAN IP]
    DNS -->|Public| PubIP[Public IP via Cloudflare]

    TSIP --> SWAG
    LANIP --> SWAG
    PubIP --> Router --> SWAG

    SWAG -->|check| CrowdSec
    SWAG -->|proxy| Service[Target service]
```

The wildcard certificate (`*.mateusharrington.com`,
`*.tail.mateusharrington.com`, `*.local.mateusharrington.com`) is
issued via Let's Encrypt DNS-01 challenge through Cloudflare, so SWAG
never needs to be publicly reachable for cert renewal.

## Storage layout

### Primary TrueNAS (`truenas`, local)

- **Pool `tank`** — bulk HDD mirror
  - `tank/media` — arr media library: `movies/`, `tv/`, `downloads/`,
    plus `books/`, `manga/`, `comics/` (reading stack) and `games/`
    (RomM/ROMarr) as plain directories so imports hardlink; `music/` is a
    child dataset owned by the music stack
  - `tank/immich` — Immich photo/video originals
- **Pool `apps`** — NVMe mirror for latency-sensitive app data
  - `apps/arr-stack`, `apps/immich` (Postgres), `apps/dockhand`, …
- `tank/k8s/nfs` — democratic-csi PVCs for the Talos cluster (being
  migrated here from the off-site box — see `docs/storage-migration.md`)
- `tank/garage` — OpenTofu S3 state backend (Garage)

### Off-site TrueNAS (`Quack01`, backup target)

- **Pool `HDDs`**
  - `HDDs/backups/local/*` — **encrypted** ZFS replication of the
    primary's datasets (the off-site 3-2-1 copy)
  - `HDDs/Mateus work macbook timemachine` — macOS Time Machine share
  - Legacy self-hosted datasets (its own old Media/Immich) linger until
    cleaned up

- **Snapshots**: periodic pool-recursive tasks on both boxes;
  replication carries the primary's snapshots off-site.

## Trust boundaries

| Zone | Examples | Access control |
|------|----------|----------------|
| Public internet | n/a currently | Would be SWAG + CrowdSec |
| Tailnet | All services at `<svc>.<tailnet>.ts.net` via per-service sidecars | Tailscale ACLs (default-deny, tag-based) |
| Remote LAN | TrueNAS UI, services | Physical/network access at remote site |
| Out-of-band | TrueNAS BIOS, boot | JetKVM over Tailscale |

The JetKVM is critical given the off-site location: it provides BIOS
access, power control, and console output for recovery scenarios where
the OS is unreachable. Without it, any failure requiring BIOS
intervention would mean a trip to the remote site.

## External dependencies

| Service | Purpose | Failure impact |
|---------|---------|----------------|
| Cloudflare DNS | Authoritative DNS, DNS-01 cert challenge | Cert renewal fails after ~60 days |
| Let's Encrypt | TLS certificates | Existing certs valid for ~90 days |
| Tailscale | Remote access mesh | Lose remote access; LAN unaffected |
| CrowdSec Central API | Threat intel updates | Local bouncing still works on cached rules |

## Backup strategy

### Current state

- The **local primary** replicates **encrypted** ZFS snapshots to the
  **off-site TrueNAS** over Tailscale (the "Regular remote backup" task)
  — geographic redundancy for irreplaceable data (Immich, app/service
  configs).
- ZFS snapshots on each box protect against accidental deletion.
- Still missing: the third, off-line/cloud copy (below), so not yet
  fully 3-2-1.

### Planned: complete 3-2-1 with cloud backup

```
ZFS snapshots (primary TrueNAS)  →  ZFS replication to off-site TrueNAS [DONE]  →  encrypted cloud backup (Backblaze B2) [planned]
        copy 1                                    copy 2                                        copy 3
```

- **Tool**: `restic` for cloud backups — client-side AES-256 encryption,
  deduplication, snapshot semantics
- **Target**: Backblaze B2 (S3-compatible, ~$6/TB/month, no egress
  fees within reason)
- **Scope**: irreplaceable data only (photos via Immich, documents,
  service configs). Re-downloadable media is excluded.
- **Schedule**: nightly, with monthly integrity checks (`restic check`)
- **Key management**: restic repo password stored in password manager +
  printed offline copy in a sealed envelope (the "you got hit by a bus"
  recovery path)

### Cryptographic considerations

`restic` uses AES-256 for data encryption and `scrypt` for
password-based key derivation. Both are considered resistant to known
quantum attacks: Grover's algorithm halves effective symmetric key
strength, leaving AES-256 with ~128-bit post-quantum security, which
remains adequate. Post-quantum concerns primarily affect asymmetric
cryptography (TLS key exchange, SSH keys), not symmetric encryption of
backup data at rest.

## Planned evolution

The **two-site replication topology is now in place** — the local
TrueNAS is the primary and the off-site box is a ZFS replication target:

```mermaid
flowchart LR
    subgraph Local[Local site]
        NewTrueNAS[TrueNAS 'truenas'<br/>primary]
    end
    subgraph Remote[Off-site]
        OldTrueNAS[TrueNAS 'Quack01'<br/>replication target]
    end
    NewTrueNAS -->|ZFS send/receive over Tailscale| OldTrueNAS
```

The local server runs all services; the off-site server provides
geographic redundancy for snapshots without the latency of running
services remotely. (This was delayed for a while by high hard-drive
prices.)

Remaining:

- **Encrypted cloud backup** (restic → Backblaze B2) for the third copy.
- Continue migrating Docker Compose services into the Kubernetes cluster
  as they become candidates (Home Assistant, additional monitoring
  exporters, etc.).

---

## Kubernetes cluster (Talos + Flux)

A Talos Linux Kubernetes cluster runs on Proxmox VMs alongside the
TrueNAS server. Talos is an immutable, API-driven OS designed
specifically for Kubernetes — there is no SSH, no package manager, and
no shell; all configuration is applied declaratively via `talosctl`.

### Cluster topology

```
Proxmox host (HP ProDesk 400 G5 Mini)
└── Talos VMs
    ├── controlplane  (3x, HA via Talos native VIP at 192.168.1.36)
    └── workers       (2x)
```

The cluster runs three control planes for actual high availability —
etcd has two replicas to lose, and the Kubernetes API stays reachable
through a rolling Talos upgrade because the VIP holder fails over to
another CP within seconds. This replaced an earlier 1+2 topology in
June 2026 as part of the OpenTofu IaC cutover. Five VMs fit on 16 GiB
of host RAM with headroom for a worker bump.

The cluster is provisioned with OpenTofu — see
[`opentofu/README.md`](../opentofu/README.md) for the module structure
and design notes. The legacy hand-built machine configs live in
`proxmox/` (untracked — contains PKI material) and are retained
read-only as a frozen pre-cutover reference, to be deleted once the
new cluster has been stable for long enough.

The Talos installer image bundles four official system extensions,
defined in code in
[`opentofu/live/homelab/main.tf`](../opentofu/live/homelab/main.tf) and
turned into a deterministic Image Factory schematic ID by the
`talos-image` module:

| Extension | Purpose |
|-----------|---------|
| `siderolabs/iscsi-tools` | Required by democratic-csi for iSCSI volumes (currently unused, available for future) |
| `siderolabs/qemu-guest-agent` | Lets Proxmox observe and gracefully shut down the VM |
| `siderolabs/tailscale` | Joins each Talos node to the tailnet as `tag:k8s-node`, used by kubelet to mount NFS from off-site TrueNAS |
| `siderolabs/util-linux-tools` | NFS mount helpers required by democratic-csi |

The `tailscale` extension's runtime configuration is templated and
SOPS-encrypted via the `talos-cluster` module
(`patches/tailscale-extension.yaml.tftpl` + `secrets.enc.yaml`).
[`docs/talos-extensions-rollout.md`](talos-extensions-rollout.md)
captures the legacy runbook used on the 1+2 cluster; for the OpenTofu
cluster, extension changes are made by editing the `talos_extensions`
variable and re-applying.

### Flux GitOps flow

Flux CD v2 is the GitOps controller. It continuously reconciles the
cluster state with this repository:

```
git push (main branch)
  │
  ▼
Flux GitRepository (polls every 1 min)
  │
  ▼
flux-system Kustomization  →  kubernetes/clusters/talos/
  │                           (all *.yaml files here are raw manifests)
  │
  ├──▶ sources Kustomization (10-min interval)
  │      └── kubernetes/infrastructure/sources/
  │              └── HelmRepositories
  │                    (tailscale, prometheus-community,
  │                     democratic-csi, piraeus)
  │
  ├──▶ infrastructure Kustomization (10-min interval, prune: true)
  │      dependsOn: sources
  │      └── kubernetes/infrastructure/
  │              ├── snapshot-controller/  (CSI volume snapshot CRDs)
  │              └── democratic-csi/       (NFS provisioner → TrueNAS)
  │
  └──▶ apps Kustomization (10-min interval, prune: true)
         dependsOn: infrastructure
         └── kubernetes/apps/
                 ├── tailscale/    (Tailscale Operator)
                 └── monitoring/   (kube-prometheus-stack: Prometheus,
                                    Grafana, Alertmanager)
```

The layering — `sources` → `infrastructure` → `apps` — exists so that
cluster-wide prerequisites (CSI driver, snapshot CRDs, Helm
repositories) are reconciled before anything that depends on them. The
`dependsOn` + `wait: true` settings make Flux block on each layer
finishing before the next starts, which means a clean `kubectl
apply` rollout from an empty cluster comes up in the right order
without manual sequencing.

Key properties of this setup:

- **Prune enabled**: resources removed from git are deleted from the
  cluster on the next reconcile — the repo is always the single source
  of truth.
- **Wait + timeout**: the apps Kustomization waits for all resources to
  become Ready before considering a sync successful, with a 5-minute
  timeout before failing loudly.
- **HelmRelease remediation**: each HelmRelease is configured to retry
  failed installs/upgrades up to 3 times before giving up.

### Adding a new workload

```bash
mkdir -p kubernetes/apps/<namespace>/<app>
# Create: kustomization.yaml, namespace.yaml, and workload manifests
# If the app needs secrets, create an <app>-secret.sops.yaml and encrypt it
git add -A && git commit -m "feat: add <app>"
git push
# Flux picks it up on the next poll cycle
```

---

## Tailscale and the tag model

Every service and host on the tailnet carries a tag; only personal devices
(laptops, phones) are untagged and act as their owner. The policy is
**default-deny**: a tagged device can only open connections a grant
explicitly allows, and most service tags are granted nothing outbound. So a
compromised container's sidecar can't wander the tailnet. The live policy
file in the admin console is the source of truth; this is its shape.

| Tag | Applied to | Purpose |
|-----|-----------|---------|
| `tag:truenas` + `tag:truenas-primary` / `tag:truenas-backup` | The two TrueNAS hosts' `tailscaled` | Host access without tying it to a user. Primary vs backup split lets k8s reach only the primary, and the backup box pull replication over SSH one-way. |
| `tag:proxmox` | Both Proxmox hosts | Web UI via `tailscale serve`, Tailscale SSH for admin. |
| `tag:k8s-operator`, `tag:k8s`, `tag:k8s-readers` | Tailscale Kubernetes operator and its `Ingress` devices (Grafana, Loki/Prometheus ingest, democratic-csi) | Operator-provisioned devices, granted separately from the nodes. |
| `tag:k8s-node` | Talos nodes (`siderolabs/tailscale` extension) | Kubelet NFS + democratic-csi API access to `tag:truenas-primary` only. |
| `tag:monitoring-agent` / `tag:monitoring-ingest` | Alloy on each box / the cluster's push endpoints | Agents may push to ingest on 443, nothing else. |
| `tag:ts-apps` | Admin-only app sidecars: Sonarr, Radarr, Prowlarr, Bazarr, Profilarr, Suggestarr, Dispatcharr, slskd, explo, Navidrome, Frigate, RomM, ROMarr, Bookshelf, Suwayomi, docs site | Low-sensitivity UIs only `group:admin` uses. No outbound grants. |
| `tag:family-jellyfin` | Jellyfin and Seerr sidecars | Household members and the SHIELD (`tag:media-client`) reach them on 443. |
| `tag:family-reading` | Kavita's sidecar | Household members reach it on 443. |
| `tag:immich`, `tag:immichframe` | Immich and ImmichFrame sidecars | Household on 443; Immich is also node-shared to family outside the tailnet (`autogroup:shared`). |
| `tag:radicale` | Radicale sidecar | Household calendars (CalDAV) on 443. |
| `tag:paperless`, `tag:garage`, `tag:ev-tracker`, `tag:homepage`, `tag:uptime-kuma` | Their sidecars | Homepage and Uptime Kuma get read access to the services they watch; nothing else reaches out. |
| `tag:homeassistant` | Home Assistant (applied in the admin console, so the HA Tailscale app's *Advertise tags* option stays empty) | Household on 443/8123. |
| `tag:dockhand`, `tag:dockhand-offsite` | Dockhand's sidecar on each TrueNAS | Kept on their own tags: Dockhand is effectively root on the box. ACL tests assert nothing else can reach them. |
| `tag:jetkvm`, `tag:pfsense`, `tag:media-client` | Out-of-band KVM, the router, the SHIELD | Admin-only (KVM, pfSense) / Jellyfin client. |

Principals: `group:admin` (me) gets `*:*`, which is why admin-only UIs need
no per-service grant. `group:household` gets 443 on the family tags and Home
Assistant. The policy's `tests` block pins the important denials (k8s nodes
can't reach the backup box or Dockhand, household can't reach Dockhand or
the TrueNAS UI, and so on); add a test whenever a new tag is introduced.

Two subtleties:

- **Why `tag:k8s` and `tag:k8s-node` are separate.** The operator's
  `defaultTags` sets the tag on `Ingress` devices; Talos nodes advertise
  their own via `TS_EXTRA_ARGS`. Nodes need NFS to `tag:truenas-primary`;
  operator devices need to be reachable *from* personal devices. One tag
  would over-grant both ways.
- **What tags don't cover.** Tailscale only governs tailnet traffic. A
  container can still reach the LAN (TrueNAS UI, pfSense, Home Assistant)
  through Docker's bridge NAT. That gap is handled by container hardening
  (see "Container hardening and supply chain" below), not by the ACL.

### democratic-csi controller traffic to TrueNAS

The democratic-csi NFS driver needs to call the TrueNAS HTTPS API to
create/destroy datasets. With TrueNAS only reachable over Tailscale,
the controller pod also has to take that path. Two changes make this
work:

1. `controller.hostNetwork: true` on the democratic-csi Helm release,
   so the controller pod sits on the node's network namespace and
   can use the node's `tailscale0` interface.
2. An `ExternalName` `Service` (`truenas-tailscale`) in the
   `democratic-csi` namespace, annotated for the Tailscale operator
   to resolve to the TrueNAS tailnet IP. The driver's **HTTPS API host**
   points at that Service (keeping the IP out of the SOPS-encrypted
   config). Note the **NFS `shareHost` is still a bare tailnet IP** — it
   gets baked into each PV at provision time, which is why repointing
   storage to a different TrueNAS requires re-adopting the existing PVs
   (see `docs/storage-migration.md`), not just a config edit.

This is documented inline in
`kubernetes/infrastructure/democratic-csi/truenas-egress.yaml`.

---

## Container hardening and supply chain

Nothing is exposed to the internet, so the realistic ways in are a
malicious or hijacked image, or a parser bug in an app that handles files
from strangers (qBittorrent, the \*arrs, Jellyfin's ffmpeg, Kavita, RomM,
Paperless OCR). The layers, from "stop it arriving" to "limit the damage":

1. **Pinned images, reviewed updates.** Every image is pinned to an exact
   release in its `docker-compose.yml` (no `latest`, no `*_VERSION` in
   `.env`). [Renovate](../renovate.json) opens a PR per update at weekends
   with a 5-day `minimumReleaseAge`, so a hijacked release usually gets
   caught upstream before it's even proposed. That wait only works where the
   registry publishes release dates (Docker Hub, GitHub); ghcr.io and lscr.io
   don't, so their updates are proposed at once and the review is the gate.
   Merging is the deploy trigger
   (Dockhand's git sync; the Frigate LXC, outside Dockhand, pulls `main`
   with an hourly timer); Dockhand's own image auto-update is off. Databases
   stay on their current major; Immich's Postgres follows Immich's notes.
2. **Vulnerability scanning.** Dockhand scans images (Grype/Trivy) during
   its update checks; counts by severity feed the *Homelab – security*
   Grafana dashboard and the `dockhand` alert group. Scanners find known
   CVEs, mostly in base-image packages; they don't detect malware.
3. **Least privilege per container.** `no-new-privileges` on every service
   except Alloy (privileged by design, for node/cAdvisor metrics) and
   Frigate. Newer stacks (radicale, games, reading, docs-site) also drop all
   capabilities and run as 568 directly; extending `cap_drop: ALL` to the
   older linuxserver-based services is a per-service job, since their init
   needs CHOWN/SETUID/SETGID.
4. **Network containment.** Databases and caches (Immich, Paperless, RomM)
   sit on `internal: true` networks with no gateway: no internet, no LAN.
   On the tailnet, sidecars are tagged and the policy is default-deny (see
   above). The remaining gap is LAN egress from app containers, which Docker
   NATs as the TrueNAS host; closing it would need host firewall rules that
   TrueNAS updates overwrite, so it's accepted.
5. **Recovery.** ZFS snapshots can't be touched from inside a container, and
   replication carries them off-site: the backstop for anything that gets
   through.

Trust is uneven: small single-maintainer images (Suggestarr, ROMarr,
Bookshelf) get read before their updates are merged, and none of them
mount Immich or Paperless data.

## Secrets management

### Strategy overview

| Platform | Method | Where secrets live |
|----------|--------|--------------------|
| TrueNAS (Docker) | `.env` files (never committed) | On the host only |
| Kubernetes (Flux) | SOPS + age (encrypted in git) | Cluster only (private key) |

### SOPS + age: how it works

[SOPS](https://github.com/getsops/sops) encrypts individual YAML
values (not the whole file) using a recipient's public key. The
encrypted file is safe to commit; decryption requires the corresponding
private key, which lives only inside the cluster.

[age](https://github.com/FiloSottile/age) provides the key pair:

```
age-keygen -o age.agekey
# Public key:  age1sg49q...   ← stored in .sops.yaml (safe to commit)
# Private key: AGE-SECRET-...  ← stored only in the cluster as a K8s Secret
```

The private key is bootstrapped into the cluster once:

```bash
kubectl create secret generic sops-age \
  --namespace=flux-system \
  --from-file=age.agekey=./age.agekey
```

After that, the local copy is deleted (or stored in a password manager
as a break-glass recovery key). Flux's `decryption` stanza in
`apps.yaml` tells it to use this secret when reconciling:

```yaml
decryption:
  provider: sops
  secretRef:
    name: sops-age
```

### Secret lifecycle

```
1. Author creates secret file:
   kubernetes/apps/<ns>/<app>/<name>-secret.sops.yaml

2. Fill in plaintext values (DO NOT COMMIT at this stage)

3. Encrypt in place:
   sops --encrypt --in-place kubernetes/apps/<ns>/<app>/<name>-secret.sops.yaml

4. Commit the encrypted file — values are AES-256-GCM ciphertext,
   safe to store in a public repository.

5. On git push, Flux fetches the file, decrypts it in-cluster using
   the age private key, and applies the resulting Secret to Kubernetes.

6. To edit later:
   sops kubernetes/apps/<ns>/<app>/<name>-secret.sops.yaml
   # Opens $EDITOR with plaintext; re-encrypts on save.
```

### Defence in depth against accidental plaintext commits

Three independent layers protect against committing unencrypted secrets:

1. **Naming convention** — all Kubernetes secrets use the `.sops.yaml`
   suffix, making them visually distinguishable and easy to
   pattern-match in hooks and gitignore rules.

2. **`check-sops-encrypted` pre-commit hook** — deterministic check:
   any staged `*.sops.yaml` file that lacks the `sops:` block (which
   SOPS adds on encryption) causes the commit to fail with a clear
   error message. This is the primary safety net.

3. **Gitleaks** — catches other accidentally committed secrets using
   entropy analysis and known pattern matching. Complements the SOPS
   hook but is not SOPS-aware; the two hooks cover different failure
   modes.

### Trust boundaries

```
┌──────────────────────────────────────────────────────────────┐
│ Git repository (public)                                       │
│  *.sops.yaml  ← AES-256-GCM ciphertext, safe to store here  │
│  .sops.yaml   ← age PUBLIC key only, safe to store here      │
└──────────────────────────────────────────────────────────────┘
                              │ Flux pulls + decrypts
                              ▼
┌──────────────────────────────────────────────────────────────┐
│ Kubernetes cluster (flux-system namespace)                    │
│  Secret/sops-age  ← age PRIVATE key, never leaves cluster    │
│                                                               │
│  Flux decrypts *.sops.yaml in memory; plaintext Secret       │
│  objects are applied to the cluster but never written to git  │
└──────────────────────────────────────────────────────────────┘
```

The age private key is the only secret that cannot be rotated via git.
It should be backed up to a password manager as a break-glass recovery
key in case the cluster is destroyed and needs to be rebuilt from
scratch.
