# Reolink → reostream → Frigate (NVR video path)

The five Reolink cameras are no longer read from their own RTSP/HTTP-FLV
servers. A small `reostream` deployment pulls each camera over Reolink's
Baichuan protocol (TCP 9000) and serves RTSP to Frigate's bundled go2rtc. This
removed the RTSP/FLV instability that forced the cameras to be run at reduced
resolution and frame rate.

## Components

| Component | Location | Role |
|---|---|---|
| `reostream` | `cluster/apps/iot/reostream/` (namespace `reostream`, pinned to `ser-n100wk1`) | Baichuan → authenticated RTSP 8561 + HTTP MPEG-TS 8560. One connection per camera stream; no decode/re-encode. |
| go2rtc | bundled in Frigate (`ghcr.io/blakeblackshear/frigate:0.18.4`, ffmpeg 8.0) | Restreams reostream's RTSP to Frigate/live view; runs the **only** transcode (Duo 3 rotation). |
| Frigate | `cluster/apps/iot/frigate/` | Records main streams (stream copy), detects on extern streams, MQTT/HA, UI. |

Stream names in go2rtc match the camera names in Frigate (`fre_cam1` …
`pag_cam2`) so the Frigate UI and the Home Assistant Advanced Camera Card keep
working unchanged. For every camera:

```
go2rtc <cam>       <- reostream <cam> (or QSV transcode for pag_cam1)
                    + reostream <cam>_opus + reostream <cam>_extern
go2rtc <cam>_sub   <- reostream <cam>_extern + reostream <cam>_opus
```

`_opus` is reostream's on-demand Opus feed for WebRTC live audio and two-way
talk echo handling. `_extern` is the camera's balanced H.264 stream (the same
stream the old FLV setup used for detection). **All five cameras have a
speaker**, so every Main stream also lists `<cam>_extern`: it supplies the
ONVIF backchannel that makes Frigate's talk button appear (`audio, sendonly`
on one of the live stream's go2rtc producers) and gives WebRTC an H.264 source
when the main is H.265. The extern stream is already open for detection, so
this adds no camera session. On the H.264 mains the main source already has
the backchannel; the Duo 3 transcode is one-way and needs extern for it.

## Duo 3 rotation (the only transcode)

The Duo 3 PoE delivers its full **7680×2160** main picture turned 90°: the
encoded frames are **2160×7680** (sideways). reostream passes that through
unchanged and logs the orientation. Its `rotate` option only adds an H.265
display-orientation SEI, which ffmpeg decode honours but recordings/browsers
ignore, so it is not used here.

Instead, go2rtc runs one hardware transcode for `pag_cam1` only:

```
ffmpeg:rtsp://…@reostream.reostream.svc.cluster.local:8561/pag_cam1
  #input=qsvinput
  #raw=-vf vpp_qsv=transpose=2
  #video=-c:v hevc_qsv -preset:v veryfast -low_power:v 1 -async_depth:v 8
         -b:v 16M -maxrate:v 16M -bufsize:v 24M -g:v 40 -bf:v 0
  #audio=copy
```

- `qsvinput` is a go2rtc ffmpeg input template defined under
  `go2rtc.ffmpeg` in Frigate's config. Frigate keeps custom templates and
  forces its own ffmpeg binary; it only rejects such additions through the
  config API.
- `vpp_qsv=transpose=2` rotates 90° counter-clockwise (the upright direction).
- Output: **7680×2160 HEVC, 20 fps, ~16 Mbps, AAC copy**, upright.
- Frigate records that restream with the normal `generic-audio-copy` preset.
  Detect and live `Sub` keep using the camera's upright `extern` stream.
- **Two-way talk on `Main`**: the ffmpeg transcode is one-way and cannot carry
  the camera's backchannel, so the `pag_cam1` go2rtc stream also lists
  reostream's upright `pag_cam1_extern` (backchannel/H.264 fallback) and
  `pag_cam1_opus` (WebRTC audio). Video/audio still come from the transcode;
  the microphone track goes to the extern source's ONVIF backchannel (`audio,
  sendonly, OPUS/PCMU/PCMA/L16`). Frigate decides talk availability from the
  selected live stream's go2rtc producers, so `pag_cam1` Main reports two-way
  audio exactly like the other four cameras. The extern stream is already open
  for detection, so this costs no extra camera session; if the transcode fails,
  go2rtc falls back to the upright 2560×720 extern. Without that second source
  the transcode only advertised `video/audio recvonly`, which is why Frigate
  showed *Two-way talk unavailable for this stream* on `pag_cam1` Main while
  all other cameras (and `pag_cam1` Sub) had it.
- Measured on the N100 with the camera at native 7680×2160/20 fps: the QSV
  path makes ~23 fps during encode, ~0.2 core of CPU for ffmpeg plus GPU
  decode/encode; the first frame takes ~4 s to appear (transcode start).
  The N100 iGPU is at ~55–60 % and `reostream` itself is ~0.25 core / ~50 MiB.

### Why Frigate detects on CPU, not VA-API

Running VA-API detect decoders alongside the QSV transcode caused
`AVHWFramesContext Failed to sync surface` / `hwdownload` errors and detect
ffmpeg restarts. The detect streams are small extern H.264 streams (896×512 –
2560×720), so `ffmpeg.hwaccel_args` is `[]` in `configmap.yaml`: Frigate
decodes them on the CPU and reserves the iGPU for the Duo 3 transcode. Measured
software decode is ~0.4 core total at 20 fps; the `/dev/dri` hostPath stays
for go2rtc's QSV transcode (and is still required by the pod).

If the 16 MP HEVC main is too heavy to play in a browser or the GPU cannot keep
up, lower the target in the go2rtc source (and consider H.264 instead of HEVC):

- `raw=-vf vpp_qsv=transpose=2,scale_qsv=w=5120:h=1440` → 5120×1440 HEVC
  (~7.4 MP; measured ~23 fps encode on the N100).
- `raw=-vf vpp_qsv=transpose=2,scale_qsv=w=3840:h=1080` and
  `video=-c:v h264_qsv …` → 3840×1080 H.264 (browser-compatible; measured
  ~26 fps encode).
- 16 MP H.264 is not possible: H.264 encoders top out at 4096 px wide.

The Duo 3 can also be left at **4096×1152 upright** and use no transcode at
all (camera main at 20 fps); that is the fallback if the iGPU path is not
wanted. Do not run the transcode and another main transcode in parallel.

## Camera settings (not in git)

Camera settings live in the Reolink cameras, not in this repository. Current
settings after the cutover (restore in the Reolink app or via the camera CGI
API):

| Camera | Model | Main | Main bitrate | Detect stream |
|---|---|---|---|---|
| `fre_cam1` | Doorbell PoE (D340P) | 2560×1920 H.264 @ 20 fps | 6144 kbps | extern 896×672 H.264 @ 20 fps |
| `fre_cam2` | RLC-811A (H.264 main) | 3840×2160 H.264 @ 25 fps | 8192 kbps | extern 896×512 H.264 @ 20 fps |
| `fre_cam3` | RLC-811A (H.264 main) | 3840×2160 H.264 @ 25 fps | 8192 kbps | extern 896×512 H.264 @ 20 fps |
| `pag_cam1` | Duo 3 PoE | 7680×2160 H.265 @ 20 fps | 12288 kbps | extern 2560×720 H.264 @ 20 fps |
| `pag_cam2` | Duo 2 PoE | 4608×1728 H.265 @ 20 fps | 10240 kbps | extern 1536×576 H.264 @ 20 fps |

The sub streams are also at the cameras' maximum: doorbell and 811A sub are
640×480 / 640×360 H.264 @ 15 fps (512 kbps), Duo 3 sub is 1536×432 H.264 @
20 fps (2048 kbps), Duo 2 sub is 1536×576 H.264 @ 20 fps (2048 kbps). Detect
still uses the extern stream, which on the Duo 2 follows the sub stream
(frame rate 15 → 20 fps raised extern/detect accordingly).

Before the cutover every main stream was at **15 fps**: the Duo 3 main was
4096×1152 H.265 8192 kbps, the 811A mains were 6144 kbps, the doorbell was
4096 kbps, the Duo 2 main was 8192 kbps and all sub streams were 4 fps. Those
are the settings to restore for a rollback to the old no-transcode setup.

Set **Frame Rate Mode = Constant** in the Reolink app for each camera: on Auto
the camera may halve its frame rate in low light. In the Reolink app the Duo 3
main resolution option that is upright without transcoding is **4096×1152**;
the full 7680×2160 option is the sideways one. The Reolink Duo 2's sub stream
setting controls its extern/detect frame rate (4 → 15 fps raised detection from
~4 to ~15 fps).

A camera serves its main stream to at most **two viewers**. Do not point the
old go2rtc sources and reostream at the same camera at the same time (and keep
the Reolink app/HA Reolink integration in mind during talk tests); otherwise
the third main session is refused.

## Deployment and secrets

- New namespace `reostream`, enforcing the restricted Pod Security Standard.
- `reostream-config` ConfigMap: read-only TOML, camera IPs from
  `${CAMERA_IP_n}` and credentials via `$ENV` references. The control page is
  enabled; ONVIF, MQTT/Frigate events, FTP and HomeKit are intentionally
  disabled.
- `reostream-secret` (SOPS): camera credentials, the RTSP login and the
  control-page password for reostream. `frigate-secret` (SOPS) also stores
  `FRIGATE_REOSTREAM_RTSP_USER`/`FRIGATE_REOSTREAM_RTSP_PASSWORD`; Frigate's
  `{FRIGATE_*}` placeholders resolve only names with the `FRIGATE_` prefix.
- `reostream` RTSP requires that login. The Service is ClusterIP-only; the
  only route through the Gateway is the admin page on port 8562 (see below).
  RTSP 8561 is never exposed outside the cluster.
- **Admin page** at `https://reostream-adm.${CLUSTER_DOMAIN}/` (HTTPRoute in
  `cluster/apps/iot/reostream/httproute.yaml`). It is behind Authelia like
  the other `*-adm` services, and reostream asks for its own control password
  as a second gate because the page can change camera settings. Read it with:

  ```bash
  sops -d --extract '["stringData"]["REOSTREAM_CONTROL_PASSWORD"]' \
    cluster/apps/iot/reostream/secret.yaml
  ```

  The route is in Authelia's `reference-grant-2.yaml` (the main grant is at
  its 16-entry cap). Because `config.toml` is GitOps-owned and read-only, the
  page's status, live view, logs and per-camera settings work, while actions
  that rewrite `config.toml` (adding/removing a camera, light/sound rules)
  fail; add cameras in git instead. The control page's live view uses
  `/stream/` on the same 8562 origin and talk uses a WebSocket on the same
  host, so both work through the Gateway without extra ports.
- **Homepage**: the reostream card is auto-discovered from the HTTPRoute
  annotations (IoT group, weight 60, `mdi-cctv`). Frigate is also
  auto-discovered from its route and now carries the `frigate` widget
  (cameras/uptime/version + recent events) using the in-cluster Service.
- Credential rotation: the camera login lives in `reostream-secret` (and the
  legacy copy in `frigate-secret` if the direct-camera fallback is kept); the
  reostream RTSP login must match between `reostream-secret` and
  `frigate-secret` (`REOSTREAM_RTSP_*` vs `FRIGATE_REOSTREAM_RTSP_*`). Both
  are SOPS files.
- `reostream` is single-replica, `strategy: Recreate`, uid 65532,
  `terminationGracePeriodSeconds: 30`, with a 30 s SIGTERM clean shutdown so
  it can send stream-stop messages. A hard kill/node crash can leave cameras
  refusing a stream for minutes.
- The image is pinned to `v0.2.22` plus its index digest. Renovate groups the
  directory; do not auto-merge while the project is still releasing quickly.

## Verification

```bash
export KUBECONFIG="talos/clusterconfig/kubeconfig"

kubectl -n reostream get pods -o wide
kubectl -n reostream logs deploy/reostream --tail=20

# reostream per-stream health (fps, bitrate, restarts, last_error)
kubectl -n frigate exec deploy/frigate -- \
  wget -qO- http://reostream.reostream.svc.cluster.local:8560/api/status

# go2rtc live view/talk metadata and Frigate stats
kubectl -n frigate exec deploy/frigate -- \
  wget -qO- http://127.0.0.1:1984/api/streams
kubectl -n frigate exec deploy/frigate -- \
  wget -qO- http://127.0.0.1:5000/api/stats

# Latest recording segment (expect 7680x2160 hevc, 20/1, ~10 s, ~16 Mbps)
kubectl -n frigate exec deploy/frigate -- sh -c \
  'f=$(ls -1t /media/frigate/recordings/$(date +%Y-%m-%d)/*/pag_cam1/*.mp4 | head -1); \
   /usr/lib/ffmpeg/8.0/bin/ffprobe -v error -show_entries \
   stream=codec_name,width,height,r_frame_rate -show_entries \
   format=duration,bit_rate -of compact=p=0 "$f"'
```

Healthy state: all five cameras `connection_quality: excellent`, zero
reconnects/stalls, zero detect ffmpeg errors, reostream streams at the camera
fps with `restarts: 0`, and `go2rtc` `fre_cam1` producer media including
`audio, sendonly, OPUS/48000/2, PCMU/8000, PCMA/8000, L16/16000` (talk
backchannel available). Full 16 MP H.265 playback in the Frigate UI depends on
the browser's HEVC support; live `Sub` is the upright 2560×720 H.264 extern
stream.

## Home Assistant integration

The Home Assistant Frigate integration (HACS, v5.16.0 at the time of writing)
connects to `http://frigate.frigate:80` for the API and builds camera stream
URLs as `rtsp://frigate.frigate:8554/<go2rtc stream>`. The `frigate` Service
therefore exposes both ports: `80` → Frigate API/UI (`8971` in the pod) and
`8554` → go2rtc RTSP. Without the `8554` Service port, HA camera streams fail
with `Error opening stream (Operation timed out, rtsp://frigate.frigate:8554/...)`
even though the Frigate API is reachable. Port 8554 is ClusterIP-only (go2rtc
RTSP has no auth); never expose it through the Gateway.

> Config schema version: `config.yml` is mounted read-only, so Frigate cannot
> write its own migration marker. The ConfigMap therefore pins
> `version: "0.18-0"` (Frigate's `CURRENT_CONFIG_VERSION` for 0.18.4). Without
> it `/api/config` omits `version`, the HA Frigate integration's
> `verify_frigate_version()` falls back to `0.14`, and its go2rtc WebSocket
> proxy (used by the Sightline Frigate card for WebRTC and two-way audio) sends
> requests to the removed `/api/go2rtc/api/ws` path → 404. With the version
> present it routes to `/live/mse/api/ws`; `/live/webrtc/api/ws` is the
> equivalent talkback path. Keep `version` in sync with the Frigate image on
> upgrades (`CURRENT_CONFIG_VERSION` in Frigate's `frigate/util/config.py`).
> Frigate still logs `Config file is read-only, unable to migrate config file.`
> at startup because its migration check tests writability before comparing the
> version; that warning is expected and harmless once `version` is pinned.
>
> Note: `/api/events/summary` returns one grouped entry per unique event — with
> roughly 48k retained events it is ~33 MB and can take 0.3–6 s (longer when
> queried concurrently). HA's integration has a 10 s request timeout, so a few
> `Timeout error fetching information .../api/events/summary` messages can
> appear during an HA restart/reload while multiple refreshes overlap; they are
> not a network or RTSP failure. If they become frequent, prune events/retention
> or raise the integration timeout (outside this repo).

## Rollback

The previous direct-camera go2rtc sources and the VA-API detect setting are in
git history before commit `33c959a`. To roll back:

1. Revert the Frigate config/secret commits (go2rtc sources back to
   FLV/RTSP, restore `hwaccel_args: preset-vaapi` and `apple_compatibility` on
   the 811A if needed).
2. Optionally delete `cluster/apps/iot/reostream/` and its entry in
   `cluster/apps/iot/kustomization.yaml`.
3. Reconcile Flux. Give the cameras time to release sessions before pointing
   the old sources back; never run old and new main pulls in parallel.
4. Restore the camera main settings if desired (4096×1152 on the Duo 3 if
   going back to no transcode).

`reostream` is a single pod for all cameras; a restart interrupts all streams
briefly. Keep the old go2rtc block in git history as the escape hatch.
