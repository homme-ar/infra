# Media Stack Runbook

Operational guide for the media stack: `bazarr`, `jellyfin`, `maintainerr`,
`seerr`, `lidarr`, `prowlarr`, `radarr`, `sabnzbd`, `sonarr` (manifests under
`cluster/apps/media/`).

## Architecture

- **Media library**: lives on the QNAP NAS, mounted over **NFS** (single share, RWX) as
  `/data` in every pod. One static `PersistentVolume` + `PersistentVolumeClaim` (`nas-media`)
  per app namespace, all pointing at the same NFS export (`${NAS_IP}:${NAS_SHARE_PATH}`).
  NFS is used because it is file-level, supports concurrent mounts from all pods, and
  supports hardlinks — which is what makes `*arr` imports instant ("atomic moves").
  SMB (fragile UID mapping, poor hardlink support) and iSCSI (block-level, RWO — a single
  mount point, useless for a shared library) were considered and rejected.
- **App configs / internal databases** (SQLite): Longhorn RWO PVCs (`<app>-config`),
  `strategy: Recreate` to avoid multi-attach errors, same as the other stateful apps.
- **Privilege model**: the LinuxServer images start as root (their s6-overlay init
  requires it) and drop to the unprivileged `abc` user (PUID/PGID 1000) before launching
  the app — do not add `runAsNonRoot` or capability drops to those pods, the init crashes
  without CHOWN/SETUID/SETGID. seerr (non-LSIO image) runs fully non-root.
- **Ingress**: `HTTPRoute` per app on the shared `envoy-gateway`, hostname
  `<app>-apps.${CLUSTER_DOMAIN}` (covered by the existing wildcard DNS + TLS cert).
- **Jellyfin transcode scratch**: `emptyDir` at `/config/data/transcodes` so transient
  segments never touch the Longhorn PVC.

## QNAP one-time setup (manual, outside GitOps)

1. **Control Panel → Network & File Services → Win/Mac/NFS/WebDAV → Linux NFS**: enable
   NFS v4.
2. On the shared folder that holds the media (e.g. `/share/Media`): enable NFS access,
   allow the cluster node IPs (`192.0.2.2`, `192.0.2.3`, `192.0.2.4`), and set the squash
   option to **no_root_squash** (or map all users to a QNAP user with UID/GID 1000).
   All containers run as UID/GID 1000 and the share must allow that user to write.
3. Create the directory layout inside the share (mounted as `/data` in the pods):

   ```
   /data/media/movies
   /data/media/tv
   /data/media/music
   /data/usenet/complete
   /data/usenet/incomplete
   ```

   A single share for media + downloads is deliberate: hardlinks only work within the
   same filesystem, so imports from `usenet/complete` into `media/...` are instant and
   consume no extra space.

4. Set `NAS_IP` and `NAS_SHARE_PATH` in `cluster/cluster-vars.yaml` (they ship as
   `CHANGE_ME` placeholders).

## Authentication (Authelia at the gateway)

`sonarr`, `radarr`, `lidarr`, `prowlarr`, `bazarr` and `sabnzbd` are protected by
**Authelia** via an `ExternalAuth` filter on their HTTPRoutes (same pattern as
headlamp/zigbee2mqtt/waha). Their namespaces are listed in
`cluster/apps/platform/authelia/reference-grant.yaml`. The wildcard access-control rule
(`*.${CLUSTER_DOMAIN}` → `two_factor`) already covers their hostnames, so no Authelia
config change is needed.

`maintainerr` is also protected by Authelia at the gateway (namespace listed in
the same reference grant), but unlike the `*arr` apps it **keeps its built-in
login enabled** — it has no external-auth mode, so after passing Authelia you
still log in with the Maintainerr admin account created on first run.

`jellyfin` and `seerr` keep their own built-in authentication on purpose (they are
user-facing multi-user apps, and Jellyfin clients don't play well with SSO redirects).

### Disabling each app's built-in auth (one-time, in the UI)

The internal login of these apps lives in their config volume (`config.xml` /
`sabnzbd.ini`), which only exists after first boot — so it cannot be seeded from GitOps.
Do this once per app after the first login:

- **sonarr / radarr / lidarr / prowlarr**: Settings → General → Security →
  *Authentication Method* = **External** (the app trusts the gateway for auth and skips
  its own login form).
- **bazarr**: Settings → General → Security → *Authentication* = **Disabled**.
- **sabnzbd**: leave the username/password fields empty (Config → General) — with no
  credentials set, no login is required.

Note: inter-app traffic is unaffected either way — the `*arr` apps talk to each other and
to sabnzbd over in-cluster service URLs (e.g. `http://sonarr.sonarr.svc.cluster.local`),
which never traverse the gateway. Only browser access via `*-apps.${CLUSTER_DOMAIN}` goes
through Authelia. External API clients that hit the public hostnames (mobile apps like
nzb360) would need to authenticate through Authelia's `HeaderAuthorization` strategy
(Basic/Bearer), which is enabled on the ext-authz endpoint.

## Wiring the apps together (post-deploy, in each UI)

Because every pod mounts the same `/data`, **no remote path mappings are needed** anywhere.

- **sabnzbd**: set "Completed Download Folder" to `/data/usenet/complete` and
  "Temporary Download Folder" to `/data/usenet/incomplete`.
- **prowlarr**: add indexers, then use "Sync Apps" to push them to
  sonarr/radarr/lidarr/bazarr (app URLs are the in-cluster services, e.g.
  `http://sonarr.sonarr.svc.cluster.local`).
- **sonarr / radarr / lidarr**:
  - Download client: sabnzbd at `http://sabnzbd.sabnzbd.svc.cluster.local`, category per app.
  - Root folders: `/data/media/tv`, `/data/media/movies`, `/data/media/music` respectively.
  - Enable "Use Hardlinks instead of Copy" (Settings → Media Management) — works because
    downloads and library share one filesystem.
- **bazarr**: point it at sonarr/radarr; subtitle paths follow the same `/data/media/...` roots.
- **jellyfin**: libraries at `/data/media/movies`, `/data/media/tv`, `/data/media/music`.
  Its mount is read-only; metadata is stored in its Longhorn config PVC.
- **seerr**: connect to Jellyfin, then link sonarr/radarr for request fulfillment.
- **maintainerr**: on first login create the admin account, then connect the
  services with their in-cluster URLs — Jellyfin
  (`http://jellyfin.jellyfin.svc.cluster.local`, API key from Jellyfin →
  Dashboard → API Keys), sonarr/radarr (`http://sonarr.sonarr.svc.cluster.local`
  / `http://radarr.radarr.svc.cluster.local`) and optionally seerr
  (`http://seerr.seerr.svc.cluster.local`). It mounts no media share: deletions
  are executed through the sonarr/radarr APIs.

### Verifying hardlinks work

After an import completes, exec into any `*arr` pod and compare inode link counts:

```bash
kubectl exec -n sonarr deploy/sonarr -- ls -li /data/usenet/complete/<release>/
kubectl exec -n sonarr deploy/sonarr -- ls -li /data/media/tv/<series>/
```

Identical inode numbers with a link count > 1 mean the import was a hardlink, not a copy.

## Friend share (NZB feed + NNTP proxy)

`cluster/apps/media/nntp-share/` gives one external friend read access to the
usenet side without an account on any of our services:

- **NZB feed** at `nzbindex-apps.${CLUSTER_DOMAIN}` (public, deliberately not
  behind Authelia — API clients cannot do SSO). An nginx `feed-proxy` accepts
  only the friend's own feed key (`FRIEND_FEED_API_KEY`), swaps it for the real
  Prowlarr key, and exposes exactly one indexer: `1` (NZBGeek), both search
  (`/api`) and downloads (`/1/download`). Authentication is the feed key, so
  his IP changing is irrelevant: the only address the indexer sees is ours,
  the one our own `*arr` apps already use.
- **NZB downloads are fetched by the proxy, not by his client.** Prowlarr
  *always* answers a Usenet grab with a 301 to the indexer (`Redirect` is
  mandatory for Usenet indexers and cannot be disabled in the UI). That
  redirect embeds NZBGeek's own API key, which NZBGeek binds to our egress IP —
  so a client following it from another address gets
  `103 - IP Address <his> Not Approved`. The proxy intercepts the 301 and
  downloads the NZB itself (the fetch therefore leaves from the cluster IP,
  like searches), and never hands the indexer key to the client.
- **NNTP proxy** at `nntp.${CLUSTER_DOMAIN}:563` (dedicated Cilium L2
  LoadBalancer IP, port-forwarded by the router; the proxy terminates TLS
  itself). It validates the friend's credentials, dials the provider over TLS
  and rewrites `AUTHINFO` upstream, so he can download articles with his own
  client while the provider only ever sees our credentials.
  `MAX_CONNECTIONS` caps concurrent sessions.
- Both keys/credentials live in the SOPS-encrypted `nntp-share` Secret.

## Jellyfin hardware transcoding (NVIDIA NVENC)

Jellyfin transcodes on the RTX A2000 in `ser-msa2cp1`. The pod requests
`nvidia.com/gpu: 1` and runs with `runtimeClassName: nvidia` (driver libraries
are injected by the Talos `nvidia-container-toolkit` extension), and
`NVIDIA_DRIVER_CAPABILITIES=all` exposes the video engines (NVENC/NVDEC) to
ffmpeg. The device plugin is configured with time-slicing (`replicas: 10` in
`cluster/infrastructure/nvidia-device-plugin/release.yaml`), so other GPU
workloads (e.g. subgen) can share the card — there is no VRAM isolation, so
keep the total under the card's 12GB.

One-time setup in the UI (lives in `encoding.xml` on the config PVC, which
Jellyfin rewrites — it cannot be managed from GitOps):

1. Dashboard → Playback → Transcoding → **Hardware acceleration: NVIDIA NVENC**.
2. Enable hardware decoding for H.264, HEVC, VP9 and AV1 (the A2000 decodes AV1;
   it does NOT encode AV1 — AV1 encode requires an Ada Lovelace GPU).
3. Enable HEVC encoding.
4. Enable hardware tone mapping (HDR → SDR) — runs entirely on-GPU.

Verify: start a playback that requires transcoding — the Dashboard shows the
stream transcoding via NVENC, and `nvidia-smi` inside the pod (available because
of the injected driver utilities) lists the ffmpeg process:

```bash
kubectl exec -n jellyfin deploy/jellyfin -- nvidia-smi
```

## AI subtitle pipeline (subarr + subgen + lingarr + ollama)

For content where Bazarr's providers have no subtitles, an AI pipeline fills
the gap. **Bazarr never talks to Subgen directly** (avoids the blocking
Whisper-provider bottleneck) — Subarr is the only Subgen client.

- **subarr** (`subarr-apps.${CLUSTER_DOMAIN}`): walks the Sonarr/Radarr/Bazarr
  libraries, verifies real subtitle gaps, and feeds Subgen through a
  backpressured queue. Refreshes the Jellyfin item when a subtitle lands.
- **subgen** (`ghcr.io/coaxk/subarr-subgen`, internal only): faster-whisper
  `large-v3-turbo` on the RTX A2000 (`runtimeClassName: nvidia`,
  `nvidia.com/gpu: 1`). Writes `.<lang>.srt` next to the media on `/data`.
  `CLEAR_VRAM_ON_COMPLETE=true` frees VRAM when the queue drains.
- **lingarr** (`lingarr-apps.${CLUSTER_DOMAIN}`): translates the generated
  subtitles to Spanish using Ollama's OpenAI-compatible endpoint. Whisper
  itself cannot translate English audio to Spanish (its `translate` task only
  outputs English), which is why this second step exists.
- **ollama** (`cluster/apps/ai/ollama`, internal only): runs the shared
  `huihui_ai/qwen3.5-abliterated:4B` model on the GPU. `OLLAMA_KEEP_ALIVE=-1` keeps it resident
  (~4-5GB) so Lingarr, Home Assistant and the tarot app share one warm model;
  it still leaves room for Jellyfin NVENC and Whisper.

All four pods mount the same NFS share at `/data`, so no path mapping is
needed anywhere. Subarr's and Lingarr's SQLite databases live on Longhorn
PVCs (`/config`, `/app/config`) — never on NFS.

### Post-deploy one-time steps

1. **Pull the shared translation model**:
   `kubectl exec -n ollama deploy/ollama -- ollama pull huihui_ai/qwen3.5-abliterated:4B`
2. **API keys**: fill real values into the SOPS secrets
   (`sops cluster/apps/media/subarr/secret.yaml`,
   `sops cluster/apps/media/lingarr/secret.yaml`) — Sonarr/Radarr/Bazarr keys
   from each app's Settings → General, Jellyfin key from Dashboard → API Keys.
   Commit and reconcile (`flux reconcile kustomization cluster-apps -n flux-system`).
   Because the keys are injected as env vars from secrets, updating the secret
   does not restart the pods — restart them once:
   `kubectl rollout restart -n subarr deploy/subarr` and
   `kubectl rollout restart -n lingarr deploy/lingarr`.
3. **Subarr onboarding**: open `subarr-apps.${CLUSTER_DOMAIN}`, verify the
   auto-detected integrations (subgen/sonarr/radarr/bazarr/jellyfin), then run
   the first coverage walk from the Coverage tab.
4. **Lingarr**: open `lingarr-apps.${CLUSTER_DOMAIN}`, confirm Radarr/Sonarr
   show connected and that the `localai` service reports healthy.
5. **End-to-end check**: pick one episode with no subtitles, queue it in
   Subarr, and confirm a `.<lang>.srt` appears next to the media, followed by
   a `.es.srt` once Lingarr translates it.

## Upgrade procedure

Images are pinned (e.g. `lscr.io/linuxserver/sonarr:4.0.19`). To upgrade: bump the tag in
`cluster/apps/media/<app>/deployment.yaml`, commit, push, and reconcile:

```bash
flux --kubeconfig=talos/clusterconfig/kubeconfig reconcile kustomization cluster-apps -n flux-system
```
