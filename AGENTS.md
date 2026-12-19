# AGENTS.md — Homme Kubernetes Infrastructure (`homme-ar/infra`)

This file is the entry point for AI coding agents working in this repository. It assumes no prior knowledge of the project.

## Project Overview

This is **not an application codebase** — it is an Infrastructure-as-Code / GitOps repository for a homelab. There is no compiled code, no test suite, and no package manifest (`package.json`, `pyproject.toml`, etc.). The "build" is configuration generation (Nix, talhelper, Kustomize) and the "deployment" is reconciliation by FluxCD.

The repository manages three distinct things:

1. **A 4-node Kubernetes cluster** running on Talos Linux (`homme-cluster`), defined in `talos/` and `cluster/`.
2. **Three auxiliary NixOS hosts** (Raspberry Pi: an NTP server, a DNS server, and a UPS monitor), defined as a standalone Nix flake in `nixos/`.
3. **A reproducible dev environment** (Nix flake + direnv) providing all CLI tools, defined in the root `flake.nix`.

### Hardware & topology

- **Kubernetes nodes**: 3 × Minisforum MS-A2 (`ser-msa2cp1`, `ser-msa2cp2`, `ser-msa2cp3`), all control-plane, with a shared VIP (API endpoint `https://<vip>:6443`; node IPs and VIP live in `env.sops.yaml` as `TALOS_NODE_*_IP` / `TALOS_VIP`). Scheduling on control planes is allowed. Plus one dedicated worker: 1 × Minisforum UN100C Intel N100 (`ser-n100wk1`, NIC `enp3s0`, Talos extensions `intel-ucode` + `i915`) running the Frigate NVR with 2 USB Coral TPUs. It carries label `role=nvr` and taint `dedicated=nvr:NoSchedule` so only Frigate (plus system DaemonSets) schedules there, and `node.longhorn.io/create-default-disk=false` so Longhorn ignores its disk. Gotchas: k8s NodeRestriction blocks Talos `machine.nodeTaints` on workers (apply the taint once with `kubectl taint` at enrollment — the config stays the source of truth), Cilium `devices` must list every node's NIC name, and the same holds for the `interfaces` list of the `CiliumL2AnnouncementPolicy` (a node holding the announce lease for a LoadBalancer IP whose NIC is missing there silently never answers ARP for that IP), and Longhorn volumes cannot attach on it (its manager DaemonSet doesn't run there) — use node-local `hostPath` for pod state pinned to it.
- **Versions**: Talos `v1.14.5`, Kubernetes `v1.37.1` (pinned in `talos/talconfig.yaml`).
- **Auxiliary hosts**: `ser-ntp1` (GPS-disciplined NTP stratum 1 via chrony), `ser-dns1` (AdGuard Home) and `ser-serial1` (UART jump box for rack devices: SSH serial tools + ser2net on tcp/7001-7004), all Raspberry Pi 4, plus `ser-ups1` (apcupsd for the APC Smart-UPS over USB; NIS on tcp/3551 for Home Assistant, Prometheus exporter on :9162), a Raspberry Pi 3 — all running NixOS (see `nixos/`).

## Repository Layout

```
├── flake.nix              # Root dev-shell flake (dev tools only, NOT the NixOS configs)
├── .envrc                 # direnv: `use flake` + SOPS_AGE_KEY_FILE
├── .sops.yaml             # SOPS encryption rules (Age recipients per path pattern)
├── talos/                 # Talos Linux cluster definition (talhelper)
│   ├── talconfig.yaml     #   Main cluster config: nodes, VIP, patches, versions
│   ├── talsecret.sops.yaml#   SOPS-encrypted cluster PKI/secrets
│   ├── patches/           #   Talos machine patches (global/, nodes/)
│   └── clusterconfig/     #   Generated: kubeconfig, talosconfig, node manifests
├── cluster/               # FluxCD GitOps state (the live cluster reconciles from here)
│   ├── flux-system/       #   Flux bootstrap + Kustomizations that drive everything
│   ├── cluster-vars.yaml  #   ConfigMap for Flux post-build variable substitution
│   ├── infrastructure/    #   networking/, security/, storage/, observability/
│   └── apps/              #   platform/, iot/, media/, ai/ (shared AI runtimes: ollama)
├── nixos/                 # Standalone Nix flake: NixOS configs for the RPi4 hosts
│   ├── flake.nix          #   Own inputs (nixpkgs nixos-26.05, comin, sops-nix, ...)
│   ├── hosts/             #   Per-host entry points: ser-ntp1/, ser-dns1/, ser-ups1/, ser-serial1/
│   ├── modules/           #   Shared modules: common/, rpi4/, chrony-gps/, adguard/, apcupsd/, uart/
│   ├── pkgs/              #   Custom packages not in nixpkgs (gpsd-prometheus-exporter)
│   └── secrets/           #   SOPS-encrypted host secrets (comin deploy key, ...)
├── scripts/               # Helper CLI scripts (added to PATH by the dev shell)
│   ├── wireguard-config   #   Print a WireGuard peer config from the cluster secret
│   └── wireguard-qrcode   #   Render a peer config as a QR code
└── docs/                  # Operational runbooks (bootstrap, backups, migrations, upgrades)
```

## Technology Stack

- **Node OS**: Talos Linux, configured via `talhelper` from `talos/talconfig.yaml`. CNI is disabled in Talos (`cniConfig.name: none`) and kube-proxy is disabled; Cilium replaces both.
- **GitOps engine**: FluxCD. The cluster syncs from `ssh://git@github.com/homme-ar/infra.git` branch `main` (see `cluster/flux-system/gotk-sync.yaml`). This is a **public repository** — see Security. Reconciliation is also push-based: a GitHub webhook (`push` events) hits `flux-webhook.${CLUSTER_DOMAIN}` → `Receiver/flux-system` (manifests in `cluster/flux-system/webhook/`, HMAC token in the SOPS-encrypted `secret.yaml`) → the `flux-system` GitRepository reconciles immediately; the 10m polling interval remains as fallback. NOTE: the `webhook-receiver` endpoint sits behind the Gateway, and Cilium Envoy upstream connections carry the reserved `ingress` identity — the `CiliumNetworkPolicy/allow-gateway-webhooks` (same directory) must allow `fromEntities: [ingress, host, remote-node]` or same-node backends get 503s (the flux-bootstrap `allow-webhooks` NetworkPolicy only allows pod traffic).
- **CNI / networking**: Cilium (HelmRelease, kube-proxy replacement, L2 announcements, Hubble) + Gateway API (`gatewayClassName: cilium`, central `Gateway` named `envoy-gateway` in `kube-system`, TLS terminated with the `${CLUSTER_DOMAIN_SLUG}-tls` cert). Apps expose HTTP via `HTTPRoute` resources, not Ingress. Every app HTTPRoute must pin `sectionName: https` in its `parentRefs` so it only attaches to the TLS listener; the `http` listener (port 80) is served exclusively by the global `http-to-https-redirect` HTTPRoute in `cluster/infrastructure/networking/gateway/` (301 RequestRedirect to HTTPS).
- **Storage**: Longhorn (default `${STORAGE_CLASS}` = `longhorn`; `longhorn-singlenode` single-replica class for databases). A dedicated Kingston NVMe disk per node is reserved for Longhorn (see `talos/patches/global/storage.yaml`). After any Longhorn chart upgrade, verify the running **v2 instance-managers** actually moved to the new version (`kubectl -n longhorn-system get instancemanagers.longhorn.io` — pre-1.13 they are only replaced when drained to zero instances; see `docs/BACKUPS.md` troubleshooting). Since 1.13.0 the V2 engine supports live upgrade without detaching (requires upgrading from ≥1.12.2 and enabling `allow-instance-manager-automatic-upgrade`; single-replica volumes don't qualify). The chart's internal NetworkPolicies block Prometheus scraping of `longhorn-manager:9500` by default — the release sets `networkPolicies.metricsScrapeSources` to allow the kube-prometheus-stack Prometheus pods.
- **Databases**: CloudNativePG (CNPG) operator; per-app `Cluster`/database manifests live in `cluster/apps/platform/postgres/`.
- **Secrets**: SOPS + Age. Flux decrypts at reconcile time via the `sops-age` secret (`decryption.provider: sops` on the Kustomizations).
- **Config reload**: stakater/Reloader (`cluster/infrastructure/security/reloader/`, Helm chart) restarts annotated workloads when their ConfigMaps/Secrets change. Opt-in per workload via `reloader.stakater.com/auto: "true"` on the Deployment/StatefulSet metadata (currently: `homepage`, `gatus`, `frigate`, `reostream`). Annotate any workload whose config is mounted via subPath or consumed as env vars and changes frequently.
- **TLS**: cert-manager with Let's Encrypt (Cloudflare DNS-01), issuers in `cluster/infrastructure/security/cert-manager-config/`.
- **Observability**: kube-prometheus-stack, metrics-server, node-feature-discovery, Gatus (`observability/gatus`, status page at `status.${CLUSTER_DOMAIN}`, alerts to the in-cluster NTFY `uptime` topic — token in the SOPS-encrypted `gatus-ntfy` secret, interpolated into the Gatus config as `${NTFY_TOKEN}`; the placeholder lives in the `gatus-values` secret consumed via `valuesFrom` because Flux post-build substitution runs in strict mode and would fail on it inline), a Prometheus Pushgateway (`observability/pushgateway`) that receives `renovate-metrics` from the Renovate CronJob (its logs are piped through the binary via an initContainer/shared volume), plus ServiceMonitors for cilium/cnpg/flux/longhorn/adguard/pushgateway, and PrometheusRules (`observability/prometheusrules/`, reconciled by its own Flux Kustomization). Private ops alerts (backup/storage internals) carry the label `channel: ntfy` and Alertmanager routes them via webhook to the `ntfy-alertmanager` bridge (`observability/ntfy-alertmanager/`, kriegalex chart wrapping xenrox/ntfy-alertmanager), which publishes formatted notifications (severity → priority/tags) to the private ntfy `alerts` topic. The bridge config (scfg, holds the ntfy token) is the SOPS-encrypted `ntfy-alertmanager-config` secret; the ntfy `alertmanager` user has write-only access to that topic. Everything else falls through to the null receiver — public/user-facing alerting stays on Gatus → ntfy `uptime`.
- **VPN**: WireGuard via the wireguard-operator (CRs in `cluster/infrastructure/networking/wireguard/instance/`, one `WireguardPeer` per device).
- **NVR (Frigate)**: `cluster/apps/iot/frigate/`, pinned to `ser-n100wk1` via `nodeSelector` + toleration (see Hardware & topology). Deliberate exceptions to the usual pod conventions: the container is **privileged** and the namespace has `pod-security.kubernetes.io/enforce: privileged` (USB Coral via `/dev/bus/usb` + iGPU via `/dev/dri` for go2rtc's Quick Sync transcode), and config/DB live on a node-local `hostPath` (`/var/lib/frigate`) instead of Longhorn (Longhorn cannot attach on that node). Recordings go straight to the QNAP over NFS (PV `${NAS_SHARE_PATH}/nvr`, no Longhorn backup label — they are the backup destination themselves). Ports: `5000` pod-internal unauthenticated (probes), `8971` authenticated UI behind the Service; the `frigate` Service exposes `80` (UI/API) and `8554` (go2rtc RTSP, used by Home Assistant camera streams); `tls.enabled: false` in `config.yml` because the Gateway terminates TLS. Public UI at `frigate-adm.${CLUSTER_DOMAIN}` behind Authelia (`ExternalAuth` filter on the HTTPRoute + Frigate `proxy.header_map` SSO; role_map group `admins`). `config.yml` pins `version: "0.18-0"` (Frigate's `CURRENT_CONFIG_VERSION`): the read-only config cannot be migrated by Frigate, and without the version the HA Frigate integration treats the server as pre-0.18 and routes its go2rtc WebSocket proxy to the removed `/api/go2rtc/api/ws` (WebRTC 404 with the Sightline card); keep it in sync with the image on upgrades. Authelia ReferenceGrant note: the CRD caps `spec.from` at 16 entries — `reference-grant.yaml` is full, add new namespaces to `reference-grant-2.yaml`. Object detection runs on two USB Coral TPUs with the YOLOv9-s EdgeTPU model (`model_type: yolo-generic`, fixed 17-class coco17 labelmap); the `.tflite` + labelmap are **not in git** — they are downloaded into `/var/lib/frigate/model_cache/` on the node (see the download URLs in `configmap.yaml`'s model comment / docs.frigate.video object_detectors#yolov9) and must be re-fetched if that hostPath is wiped. Detection ffmpeg decodes the small extern H.264 streams on CPU (`hwaccel_args: []`) so the iGPU stays free for the QSV transcode; only the Duo 3 main is transcoded (upright 7680×2160 HEVC via go2rtc Quick Sync), all other mains are recorded with stream copy. Every go2rtc Main stream includes the camera's upright extern stream (ONVIF backchannel + WebRTC H.264 fallback) and an `_opus` feed; Frigate decides two-way talk per selected live stream from the producer's `audio, sendonly` capability.
- **Reolink proxy (reostream)**: `cluster/apps/iot/reostream/` (namespace `reostream`, pinned to `ser-n100wk1`) pulls all five cameras over Baichuan and serves authenticated RTSP; Frigate's go2rtc no longer talks to the camera RTSP/FLV servers. Camera IPs/credentials come from the `reostream-config` ConfigMap (`$ENV` refs) and the SOPS `reostream-secret`; Frigate gets the stream login from `FRIGATE_REOSTREAM_RTSP_USER`/`_PASSWORD` in `frigate-secret`. RTSP is ClusterIP-only; the admin page at `reostream-adm.${CLUSTER_DOMAIN}` is behind Authelia plus reostream's own control password (`REOSTREAM_CONTROL_PASSWORD` in `reostream-secret`), and the page is read-only for `config.toml` (GitOps owns cameras). No ONVIF/events. Cameras allow at most two main viewers: never run old and new main pulls in parallel. Details, camera settings, transcode tuning and rollback: `docs/NVR-REOSTREAM.md`.
- **GPU**: `ser-msa2cp1` has an NVIDIA RTX A2000 12GB. Drivers/container toolkit are Talos system extensions (`nonfree-kmod-nvidia-lts` + `nvidia-container-toolkit-lts` in `talos/talconfig.yaml`, node patch `talos/patches/nodes/ser-msa2cp1-gpu.yaml` loads the kernel modules and sets the `nvidia.com/gpu.present=true` label); the `nvidia-device-plugin` HelmRelease (`cluster/infrastructure/nvidia-device-plugin/`) exposes `nvidia.com/gpu` to Kubernetes. GPU workloads must request the resource **and** set `runtimeClassName: nvidia` (RuntimeClass created by the same component; the handler is registered by the toolkit extension).
- **Dependency updates**: Renovate self-hosted (CronJob via the official Helm chart in `cluster/infrastructure/renovate/`, hourly) opens PRs against `main` with Helm chart and container image updates. Authenticates to GitHub with a fine-grained PAT (in the SOPS-encrypted `renovate-github-token` secret). Updates are grouped into one PR per project (leaf directory) via `packageRules` in the HelmRelease values — when adding a new app/component directory, add a matching `matchFileNames` rule there.
- **Auxiliary hosts**: NixOS (aarch64) managed by **comin** (pull-based GitOps — each host polls this repo and switches to the `nixosConfigurations` output matching its hostname).

## Build & Run Commands

All CLI tools come from the Nix dev shell. **Always run commands inside it**: either with direnv active (`direnv allow` once, then tools are on `PATH`) or via `nix develop --command <cmd>`. Do not rely on system-installed versions of `kubectl`, `talosctl`, `flux`, `sops`, etc. The dev shell also prepends `scripts/` to `PATH`.

### Dev-shell environment variables (SOPS)

`env.sops.yaml` (repo root) holds dev-only environment variables that direnv decrypts and exports automatically when the shell is entered (see `.envrc`; it matches the `.*\.sops\.yaml$` rule in `.sops.yaml`). Edit it with `sops env.sops.yaml` — direnv reloads on save. Only dev-only, non-cluster variables belong here; cluster secrets stay in `cluster/` as SOPS-encrypted Kubernetes Secrets. Decryption happens in `.envrc` (never in the flake `shellHook`) so plaintext values are not persisted in the nix-direnv cache under `.direnv/`.

### Cluster access (always pass explicit config paths)

```bash
export KUBECONFIG="talos/clusterconfig/kubeconfig"    # kubectl / helm / flux / k9s
export TALOSCONFIG="talos/clusterconfig/talosconfig"  # talosctl
kubectl get nodes
talosctl health
```

### Talos (node-level) workflow

`talos/talconfig.yaml` uses `${TALOS_VIP}` / `${TALOS_NODE_*_IP}` environment
variable substitution (talhelper envsubst) for node IPs and the VIP — the real
values live in `env.sops.yaml` and are exported by direnv. If you edit
`env.sops.yaml`, run `direnv reload` before `talhelper genconfig`.

```bash
# Regenerate node manifests + talosconfig after editing talconfig.yaml
talhelper genconfig                 # decrypts talsecret.sops.yaml in memory

# Regenerate cluster secrets (only when rotating/bootstrapping anew)
talhelper gensecret | sops --encrypt --filename-override talsecret.sops.yaml /dev/stdin > talos/talsecret.sops.yaml

# Apply config to a node / bootstrap etcd (see docs/BOOTSTRAP.md for the full runbook)
talosctl apply-config --insecure --nodes <node-ip> --file talos/clusterconfig/homme-cluster-<hostname>.yaml
talosctl bootstrap --nodes <node-ip> --endpoints <node-ip>
```

### GitOps workflow (the ONLY way to change cluster state)

**Never** use `kubectl apply/create/edit/patch` or `helm install/upgrade` against the cluster. All changes are made declaratively under `cluster/` and committed to git; Flux reconciles them. To force a sync after pushing:

```bash
flux --kubeconfig=talos/clusterconfig/kubeconfig reconcile source git flux-system -n flux-system
flux --kubeconfig=talos/clusterconfig/kubeconfig reconcile kustomization <name> -n <namespace>
flux --kubeconfig=talos/clusterconfig/kubeconfig reconcile helmrelease <name> -n <namespace>
```

To validate manifests locally before committing, render them with Kustomize (client-side only):

```bash
kustomize build cluster/apps/platform/n8n
```

### NixOS auxiliary hosts (`nixos/` flake)

```bash
# Build an SD image for initial provisioning (impure; needs the decrypted comin
# deploy key and an aarch64 builder or binfmt emulation)
sops -d --extract '["comin_deploy_key"]' nixos/secrets/secrets.yaml > /tmp/comin_deploy_key
chmod 644 /tmp/comin_deploy_key
NIXOS_COMIN_DEPLOY_KEY=/tmp/comin_deploy_key nix build --impure --option sandbox false ./nixos#packages.aarch64-linux.sd-image-ser-ntp1   # or sd-image-ser-dns1 / sd-image-ser-ups1
# (the full `packages.aarch64-linux.` path is required on x86_64 build machines)
shred -u /tmp/comin_deploy_key
zstd -d result/sd-image/*.img.zst -o rpi.img   # then flash to SD

# Check the flake evaluates (fast sanity check for Nix edits)
nix flake check ./nixos --no-build   # or: nix eval ./nixos#nixosConfigurations.ser-ntp1.config.system.build.toplevel.drvPath
```

After first boot, hosts self-update via comin — changes are deployed by committing to this repo, not by SSHing in.

### WireGuard helpers

```bash
wireguard-config <peer>        # print a peer's config (from the vpn-peer-configs secret)
wireguard-qrcode <peer>        # same, rendered as a QR code
```

## Testing & Validation

There is **no automated test suite**. Validation is:

1. **Render locally**: `kustomize build <dir>` for Kubernetes manifests; `nix flake check`/`nix eval` for the `nixos/` flake.
2. **Secret hygiene**: before committing, confirm new secret files match a `.sops.yaml` pattern and are actually encrypted (`sops` metadata present in the file).
3. **Reconcile and observe**: after pushing, `flux reconcile ...` then check `flux get kustomizations -A`, `kubectl get pods -A`, and the app's HTTPRoute/Gateway status.

## Code & Config Conventions

- **Language**: everything (comments, docs, commit messages) is in **English only**.
- **Manifest style**: plain YAML, two-space indent, one resource per file named after the kind (`deployment.yaml`, `service.yaml`, `httproute.yaml`, `pvc-<name>.yaml`, `namespace.yaml`, `kustomization.yaml`). Each app is a directory with its own namespace and a `kustomization.yaml` listing its files; parent directories aggregate children the same way.
- **Labels**: `app.kubernetes.io/name` (plus `app.kubernetes.io/component` where useful).
- **Images**: pinned to explicit versions (e.g. `n8nio/n8n:2.25.5`), `imagePullPolicy: IfNotPresent`.
- **Pods**: non-root `securityContext`, dropped capabilities, resource requests/limits, liveness/readiness probes. Stateful apps use `strategy: Recreate` with RWO Longhorn PVCs to avoid multi-attach errors.
- **Helm apps**: a `repository.yaml` (HelmRepository) + `release.yaml` (HelmRelease) pair per component; plain-manifest apps use Deployments directly.
- **Variable substitution**: cluster-wide values are referenced as `${VARIABLE_NAME}` and injected via Flux `postBuild.substituteFrom`. Non-sensitive values (storage classes, NIC name, NAS share path) live in the public `cluster/cluster-vars.yaml` ConfigMap; sensitive values (domain, IPs, email) live ONLY in the SOPS-encrypted `cluster/cluster-vars-private-secret.yaml` ConfigMap (`cluster-vars-private`), listed after `cluster-vars` in every `substituteFrom` so its values win. Flux substitutes in strict mode: a variable missing from both ConfigMaps fails the Kustomization loudly. Use these variables instead of hardcoding IPs/domains, and never add real sensitive values to public files.
- **Flux ordering**: `gotk-sync.yaml` defines dedicated Kustomizations with `dependsOn`/`healthChecks` where CRDs must exist first (cert-manager-config after cert-manager, CNPG clusters after the operator, WireGuard CRs after wireguard-operator, ServiceMonitors after kube-prometheus-stack, all apps after infrastructure). When adding an operator + its CRs, follow this same two-phase pattern.
- **Backups**: the full policy lives in `docs/BACKUPS.md`. Longhorn volumes are backed up to the QNAP NAS **only if their PVC carries the label `recurring-job-group.longhorn.io/backup: enabled`** — add it to every new app PVC that should be backed up (exceptions: CNPG volumes, which use CNPG `barmanObjectStore` backups via the in-cluster Versity Gateway, and regenerable caches). etcd snapshots are taken daily by the `etcd-backup` CronJob (namespace `backup`).
- **Homepage config**: the dashboard (`cluster/apps/platform/homepage/`) mounts its ConfigMap files via `subPath`, so Flux updates do **not** hot-reload. The Deployment is annotated with `reloader.stakater.com/auto: "true"`, so Reloader restarts homepage automatically once the ConfigMap/`homepage-secret` change lands — no manual `rollout restart` needed. Widget credentials live in the SOPS-encrypted `secret.yaml` (edit with `sops`), injected via `envFrom` and referenced as `{{HOMEPAGE_VAR_*}}` — env substitution works both in `services.yaml` and in `gethomepage.dev/widget.*` discovery annotations. Two rules for that secret: keep it **comment-free** (sops 3.13 encrypts YAML comments and Flux cannot decrypt `type:comment` entries) and encrypt **only `stringData`** (`sops --encrypt --encrypted-regex '^(data|stringData)$'` — the `namespace:` field in the kustomization makes kyaml re-serialize the doc and mangle fully-encrypted metadata). Where to get each key: `JELLYFIN` (Dashboard → API Keys), `SEERR`/`SONARR`/`RADARR`/`LIDARR`/`BAZARR`/`PROWLARR`/`SABNZBD` (Settings → General → API Key), `HA_TOKEN` (HA profile → Long-lived access tokens), `UNIFI` (local read-only admin account), `ADGUARD` (web UI login), `QNAP` (QTS user), `GRAFANA_USERNAME`/`GRAFANA_PASSWORD` (copied from the `grafana-admin` secret in the `observability` namespace; the grafana widget uses basic auth, not a token).
- **Docs**: operational procedures go in `docs/` as Markdown runbooks (see `BOOTSTRAP.md`, `BACKUPS.md`, `MEDIA-STACK.md`, `KIDCTL.md`). **Never commit `docs/superpowers/`** — specs and plans the agent writes there (via the Superpowers skills) are local working documents, not project documentation. The directory is already in `.gitignore`; do not force-add or stage it.

## Security Considerations

- **This repository is public on GitHub.** Never commit plain-text secrets, tokens, private keys, or certs.
- **SOPS + Age rules** (`.sops.yaml`) — a secret file must match one of these patterns or it will NOT be encrypted:
  - `.*\.sops\.yaml$` — Talos secrets (e.g. `talos/talsecret.sops.yaml`)
  - `cluster/.*secret.*\.yaml$` — any Kubernetes/Flux secret under `cluster/` (filename must contain `secret` and end in `.yaml`, e.g. `secret.yaml`, `grafana-admin-secret.sops.yaml`)
  - `nixos/secrets/.*\.yaml$` — NixOS host secrets (comin deploy key; per-host Age keys are added as recipients when sops-nix host secrets are introduced)
- The local Age private key is expected at `$HOME/.config/sops/age/keys.txt` (exported by `.envrc`). Edit encrypted files with `sops <file>`; encrypt new ones with `sops --encrypt --in-place <file>`.
- The comin GitHub deploy key is read from a local decrypted file only during impure SD-image builds (`NIXOS_COMIN_DEPLOY_KEY`); it never enters the Nix store or the repo in plain text. Delete the decrypted copy with `shred -u` after building.
- `.gitignore` already excludes `*.key`, `*.pem`, `*.decrypted.*` — keep it that way.

## Agent Checklist Before Executing a Task

1. All comments/docs in **English**.
2. New secret files match a `.sops.yaml` pattern and are SOPS-encrypted.
3. Commands run inside the **Nix dev shell** (`direnv` or `nix develop --command`).
4. Cluster commands use explicit `--kubeconfig talos/clusterconfig/kubeconfig` / `--talosconfig talos/clusterconfig/talosconfig`.
5. Cluster changes are **declarative in `cluster/` + Flux reconcile** — never imperative `kubectl apply`/`helm install` (except explicitly authorized emergency debugging).
6. New manifests use `${VARIABLES}` from `cluster/cluster-vars.yaml` where applicable and follow the one-resource-per-file + kustomization convention.
