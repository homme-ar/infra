# KIDCTL.md — KidCTL Runbook (`homme-cluster`)

Self-hosted parental control ([kidctl.de](https://kidctl.de), AGPL-3.0): screen
time, app control, DNS web filter and chat/requests for the children's
computers. One server (this deployment) serves the parents' web UI, the agent
API and the signed package repository; an agent runs on each child's computer.

- **Hostname**: `kidctl-adm.${CLUSTER_DOMAIN}`
- **Namespace**: `kidctl` (`cluster/apps/platform/kidctl/`)
- **Image**: `ghcr.io/adriannoss/kidctl` — built and signed by the upstream
  release workflow (it is also the project's supported server image). Pinned
  by tag; Renovate bumps it.
- **Database**: shared CNPG cluster (`postgres` namespace), database and role
  `kidctl`.
- **State**: `/data` on a Longhorn PVC (`kidctl-data`, backed up to the NAS) —
  block lists, the optional self-published package repository and the server's
  own DB dumps.

## Authelia protection

The parents' UI, KidCTL's own TOTP login and the static assets go through the
Authelia `ExternalAuth` filter, like the rest of the admin apps.

The machine endpoints are **deliberately exempt** (same HTTPRoute, more
specific path rules):

| Path | Who calls it |
|---|---|
| `/api` | Agents: enrollment, block lists, WebSocket (`/api/v1/*`) |
| `/repo` | Package repository downloads (pacman/APT/RPM, Windows installer) |
| `/.well-known` | `security.txt` (RFC 9116) |

Children's computers authenticate with a per-device bearer token and cannot
complete an SSO flow, so gating those paths behind Authelia would break every
agent. If Cilium's Gateway API implementation ever changes how per-rule
filters are applied, verify both sides after an upgrade:

```bash
# UI: must redirect to Authelia (302 → https://auth.<domain>/)
curl -sI "https://kidctl-adm.<domain>/" | head -1
# Agent API: must reach KidCTL and answer 401, NOT redirect to Authelia
curl -s -o /dev/null -w '%{http_code}\n' "https://kidctl-adm.<domain>/api/v1/lists/nonexistent"
```

## First-time setup (once)

1. `kidctl-secret` (SOPS-encrypted, `secret.yaml`) already holds `SECRET_KEY`,
   `KIDCTL_MASTER_KEY`, `DATABASE_URL` and the VAPID (Web Push) key pair. The
   same DB password lives in `postgres/kidctl-secret.yaml` for the CNPG managed
   role.
2. Create the first parent account (owner) once the pod is `Running`:

   ```bash
   export KUBECONFIG="talos/clusterconfig/kubeconfig"
   kubectl -n kidctl exec -it deploy/kidctl -- python -m app.cli create-parent
   # user name + password; then scan the printed QR code with the authenticator app
   ```

   Or set `KIDCTL_BOOTSTRAP_USER` / `KIDCTL_BOOTSTRAP_PASSWORD` for a
   non-interactive run (the TOTP secret then has to be enrolled in the UI).
3. Add more parents from the UI under **Parents** (invitation links).
4. On each child's computer: install the package from
   `https://kidctl-adm.<domain>/repo/`, then
   `sudo kidctl enroll https://kidctl-adm.<domain> <PAIRING-CODE>`.

## Secrets — never rotate

- `SECRET_KEY` hashes session and device tokens. Changing it logs every parent
  out **and invalidates every paired device** (all agents must be enrolled
  again).
- `KIDCTL_MASTER_KEY` encrypts names, chat, activity log and statistics per
  family. Without it the data cannot be restored, not even from a database
  backup. It must never change. Keep a copy outside the cluster (password
  manager) in addition to the SOPS file.

`VAPID_*` keys can be regenerated
(`kubectl -n kidctl exec deploy/kidctl -- python -m app.cli vapid-keys`), but
that invalidates existing push subscriptions; parents must re-enable
notifications.

Keep both SOPS files **comment-free**. sops 3.13 encrypts YAML comments as
`type:comment` entries; `sops` decrypts them itself, but Flux's SOPS library
does not and the `cluster-apps` Kustomization fails. Document rationale in this
runbook or in the commit message instead of inside the encrypted files.

## Backups

| Data | Backup |
|---|---|
| Rules, parents, chat, statistics (PostgreSQL) | CNPG `barmanObjectStore` → Versity Gateway → NAS (30 days PITR) |
| `/data` PVC (block lists, own package repo) | Longhorn RecurringJob → NAS (`recurring-job-group.longhorn.io/backup: enabled`) |

**Known limitation — internal dumps are disabled by a version gap.** The server
image bundles `pg_dump`/`pg_restore` **17** (Debian package
`postgresql-client-17`), because upstream's Compose stack runs `postgres:17`.
The shared CNPG cluster runs **PostgreSQL 18**, and `pg_dump` refuses to dump a
newer server. KidCTL's daily dump into `/data/backups` therefore fails and the
**CNPG backup is the only database backup**. Restore with CNPG (see
`docs/BACKUPS.md`), not with KidCTL's *Settings → Backup* page. The UI may show
the failed dump until upstream ships a PG 18 client; this is expected. Because
no notification channel is configured at bootstrap, the failure stays in the
logs/UI and does not page anyone.

## Upgrades

Renovate opens a PR when upstream publishes a new image tag; merging it makes
Flux roll the Deployment. The app runs its own Alembic migrations at startup,
so the first start after an upgrade takes a few seconds longer (covered by the
startup probe). Read the upstream release notes before merging: the project
occasionally changes defaults (e.g. release 0.53 moved the server from SQLite
to PostgreSQL).

## Troubleshooting

```bash
export KUBECONFIG="talos/clusterconfig/kubeconfig"
kubectl -n kidctl get pods,svc,httproute
kubectl -n kidctl logs deploy/kidctl --tail=100
kubectl -n kidctl logs deploy/kidctl | grep -i "backup\|alembic"
kubectl -n postgres get database kidctl -o yaml | sed -n '/status:/,$p'
```

- **Pod restarts with `DATABASE_URL` missing** — the SOPS Secret failed to
  decrypt (check `flux get kustomizations` and the kustomize-controller logs).
- **Parents are redirected in a loop between Authelia and KidCTL** — parents
  need both sessions: the Authelia one (gateway) and KidCTL's own (UI).
- **Agent gets 302 to `auth.<domain>`** — the `/api` exemption in
  `httproute.yaml` is not being applied (see the checks above).
- **403 from the agent API after an IP change** — enrollment attempts are
  rate-limited per client IP; `TRUSTED_PROXIES` keeps the default private
  ranges, which cover the Cilium pod CIDR (`10.244.0.0/16`).
