---
name: homelab-container-updates
description: Weekly update sweep for the self-hosted container stacks on sycamore, willow and racknerd — find pending image updates, read release notes for breaking changes, upgrade whole stacks, verify health, and write a roundup of what's new. Use when the user asks to update their containers/services/homelab, or for "the Friday updates".
---

# Homelab container updates

Hosts and how each is managed:

| Host | Runtime | Stacks | Check | Upgrade |
|---|---|---|---|---|
| sycamore | rootless podman + compose CLI | `~/sycamore/<stack>` | Arcane API (env `Sycamore`) | Arcane API, except Quadlet stacks (`traefik`, `arcane`) and Quadlet jobs |
| willow | rootless podman + compose CLI | `~/sycamore/willow/<stack>` | Arcane API (env `Willow`) | Arcane API, except Quadlet stacks (`arcaneagent`) |
| racknerd | rootless Docker (`ssh ubuntu@racknerd`) | `~/sycamore/racknerd/<stack>` | Arcane API (env `Racknerd`) | Arcane API, except `arcaneagent` |

Scripts live in `scripts/` next to this file and run from samaritan. They read the Arcane API key from
`~/.config/arcane/api-key` (perms: environments:list, image-updates:check/read, projects:list/read/deploy,
images:list/read).

## Rules

- **Breaking changes need explicit approval.** If release notes contain a breaking change that affects this setup,
  stop and ask before upgrading that stack. Everything else proceeds without asking.
- **Always upgrade whole stacks** (`compose pull && compose up -d`, or Arcane's project `pull` + `up`), never single
  services or images.
- **Arcane cannot update itself or its agents**, so the manager and willow's agent are Quadlets (below):
  `arcane/arcane.container` (`ghcr.io/getarcaneapp/manager:v3`) on sycamore and
  `willow/arcaneagent/arcane-agent.container` (`ghcr.io/getarcaneapp/agent:v3`) on willow. Racknerd's agent
  (`racknerd/arcaneagent/compose.yaml`, same image) is a compose project that Arcane lists and checks, but it is
  upgraded over SSH, never through Arcane, since deploying it would cut the agent off mid-deploy. Since v3:
  - Every Arcane setting is an `ARCANE_`-prefixed env var, in the Quadlet or the host-only `.env` beside it. Arcane
    refuses to start if it finds a legacy unprefixed name, so check new settings from release notes against this.
  - The agent has no HTTP listener, published port or health check; it only dials out to the manager. It connects over
    gRPC through Traefik's `arcane-grpc` router (gRPC content type → `h2c://arcane:3552`) and falls back to websocket
    after 10s if that route breaks.
  - The API calls environments `agents` (`/api/agents/{id}/...`); `scripts/arcane-*.sh` already use the v3 routes.
  - If an agent can't authenticate after an upgrade (its environment stays `pending`, manager logs ask for
    re-enrolment), the user generates a new enrolment token in the Arcane UI and puts it in that host's agent `.env`
    as `ARCANE_AGENT_TOKEN`.
    Don't create tokens through the API yourself.
- **Quadlet stacks** (`<stack>/*.container`, run with `~/sycamore/quadlet.sh`) are invisible to Arcane's update
  check and are upgraded by `podman auto-update`. `podman-auto-update.timer` stays disabled so nothing updates before
  its release notes are read.
- **Quadlet jobs** are one-shot `.container`s with a same-named `.timer` or `.path` and no `AutoUpdate=` (sycamore:
  `pocketid-backup`, `downloads-audit`, `docs-build`, `readeck/autotag`). Neither Arcane nor `podman auto-update` sees
  them, because no compose project or running container holds their image. Each run uses whatever image is local, so
  upgrading one means pulling its image. `pocketid-backup` shares `pocket-id:v3` with the `pocketid` compose service, so
  upgrading that stack upgrades the job too. `downloads-audit` and `autotag` share `python:3.13-alpine`, so one pull
  upgrades both.
- Sequence netbird so the management server (racknerd) is upgraded before the peers on sycamore and willow.
- **If `gluetun` needs recreating** (image update or config change), don't use Arcane for the `arr` stack: several
  services share gluetun's network namespace, so podman refuses to remove it and compose leaves it half-renamed
  (`<id>_gluetun`) with the VPN-routed services down. Use SSH `docker-compose down && docker-compose up -d` in
  `~/sycamore/arr` instead, then confirm gluetun logs a public IP.
- **At most one `userns_mode: keep-id` service per stack.** Podman's Docker API gives all but one of several
  `keep-id` containers created in one deployment a one-entry ID map, and they sit in `Created` with `crun: mount
  devpts to dev/pts: Invalid argument`. Restarting reuses the bad map. If a compose change adds a second one, flag it;
  apps that can run as root inside (`PUID=0` or `user: "0:0"`) should do that instead, since rootless podman maps
  container root to `rodgers`.

## Procedure

1. **Find updates.**
   - `scripts/arcane-updates.sh --check` — forces a registry check on every enabled environment (sycamore, willow,
     racknerd), then prints one TSV row per service with an update or check error: host, project, status, service,
     image, update type.
   - Racknerd's agent checks the registry anonymously, and its Docker Hub quota is often exhausted. If its rows show
     check errors, `scripts/docker-updates.sh ubuntu@racknerd` compares its local digests with the registry from
     samaritan instead. `ratelimited` there means retry later.
   - Quadlet stacks: `ssh <sycamore|willow> podman auto-update --dry-run --format '{{.Unit}} {{.Image}} {{.Updated}}'`
     (`pending` means an update is available). Resolve versions with `image-versions.sh` as usual.
   - Quadlet jobs: `scripts/quadlet-job-updates.sh <sycamore|willow>` prints `current`, `update` or `error` per job
     image, comparing local digests with the registry.
   - Pinned tags (e.g. `crowdsec:v1.8.1`) never show as updates by digest. List their compose `image:` lines and Quadlet
     `Image=` lines (e.g. `homer/docs-build.container`'s pandoc) and compare with `gh release list -R <repo>
     --exclude-pre-releases -L 3`. For netbird's stack, also compare with the pins in upstream's
     `infrastructure_files/getting-started.sh`, which is where racknerd's pins came from.
   - Major-version tags (`manager:v3`, `agent:v3`, `pocket-id:v3`, `immich-server:v3`, …) only update within that
     major. Check `gh release list` for a new major (e.g. `getarcaneapp/arcane`) and treat moving to it as a breaking
     upgrade: read the notes, present the plan and wait for approval.

2. **Resolve versions.** Arcane only reports digests. `scripts/image-versions.sh <ssh-host> <image>...` prints
   local → registry versions from the `org.opencontainers.image.version` label. Where the label is missing or is a base
   OS version (`24.04`), get the running version from the app (`podman logs <c> | grep -i version`, `<bin> -v`) and
   the latest from `gh release list`. linuxserver tags like `6.4.4.10685-ls319 → -ls321` are image rebuilds of the
   same app version — no release notes to read.

3. **Read release notes** for every version skipped, not just the latest (`gh release view <tag> -R <repo> --json
   body -q .body`). Grep for `breaking|deprecat|migrat|removed|require|manual`, then judge each hit against this
   setup: check whether the affected integration/feature is actually in use before calling it breaking (e.g. grep
   Home Assistant's `.storage/core.config_entries` for an integration). Also check component compatibility (e.g. a
   beszel agent must not be newer than the hub on sycamore).

4. **Present the plan** — a table of host, stack, from → to, upgrade path, and any breaking change with whether it
   applies. If nothing applicable is breaking, proceed; otherwise wait for approval on those stacks.

5. **Upgrade.**
   - Arcane stacks: `scripts/arcane-deploy.sh <Sycamore|Willow|Racknerd> <project>...` (pull + up, then prints status
     and running/total counts).
   - Quadlet stacks: `ssh <host> systemctl --user start podman-auto-update.service`, which pulls and restarts
     every unit with `AutoUpdate=registry` and rolls back one that fails to start. Check the result with
     `journalctl --user -u podman-auto-update.service`.
   - Quadlet jobs: `ssh <host> podman pull -q <image>`, then run the job once to check it
     (`systemctl --user start <job>.service`; all four are safe to run off-schedule; `autotag` only labels bookmarks
     it hasn't tried before). For a pinned `Image=`, edit the file in the repo, commit, push, `git pull` on the host
     and pull the new image; pulling on sycamore also triggers `docs-build`.
   - SSH stacks on sycamore/willow (`docker` is only an interactive alias there):
     `ssh <host> 'export PATH=$HOME/.local/bin:$PATH DOCKER_HOST=unix:///run/user/$(id -u)/podman/podman.sock;
     cd ~/sycamore/<path> && docker-compose pull -q && docker-compose up -d'`
   - racknerd's `arcaneagent`: `ssh ubuntu@racknerd 'cd ~/sycamore/racknerd/arcaneagent && docker compose pull -q &&
     docker compose up -d'`. The same works for any racknerd stack if Arcane's deploy fails.
   - If racknerd's pull hits Docker Hub's 429, side-load from samaritan:
     `skopeo copy --override-os linux --override-arch amd64 docker://docker.io/<img> docker-archive:<scratch>/img.tar:<img>`,
     `ssh ubuntu@racknerd docker load < <scratch>/img.tar`, then `docker compose up -d --pull never`. A side-loaded
     image has no registry digest, so `docker-updates.sh` keeps reporting it as `update` until a normal pull.
   - Bumping a pinned tag means editing the compose file in this repo on sycamore, committing and pushing, then
     `git pull` in `~/sycamore` on the stack's host (racknerd pulls with a read-only deploy key) before deploying.
     racknerd's `netbird/config.yaml`, `dashboard.env` and `proxy.env` are git-ignored and stay on the host.

6. **Verify each stack** before moving to the next: containers up (healthy where a healthcheck exists), no
   `error|fatal|panic` in `logs --since 2m`, version label now matches, and the service answers over HTTP where it
   has a URL.
   - racknerd: `pgrep pasta` must still exist (see memory on the pasta crash), `https://netbird.makalila.org/` returns
     200, and `docker exec netbird-crowdsec cscli bouncers list` shows `netbird-proxy` with a fresh `last_pull`.
   - netbird-server runs DB migrations for ~30s after an upgrade; the proxy logs `connection refused` until then.
     Wait and recheck before treating it as a failure.
   - Quadlet jobs: the manual run's `systemctl --user show <job>.service -p Result --value` is `success`, and
     `quadlet.sh ps` in the stack's directory shows its trigger `linked` and `active`. `docs-build` should leave
     `docs.home.makalila.org` answering 200.
   - Arcane: `systemctl --user is-active arcane.service` and the container is `healthy`; `/api/version` shows the new
     version. After an agent upgrade, `arcane-agent.service` is `active` on willow, its log shows `Agent tunnel
     connected` with `transport=grpc` (websocket means Traefik's `arcane-grpc` route is broken); racknerd's
     `arcane-agent` container is up with the same log line, and every environment is `online` in `GET /api/agents`. Back up `~/containers/arcane` on each host before a major upgrade, since
     Arcane's database migrations are one-way.
   - On sycamore and willow, no container is stuck in `Created`: `ssh <host> 'podman ps -a --filter status=created
     --format "{{.Names}}"'`. For each one, check its map with `podman inspect <c> --format
     '{{json .HostConfig.IDMappings}}'`: a lone `1000:0:1` entry is the `keep-id` bug above. Recreate the affected
     services one at a time over SSH (`docker-compose up -d --force-recreate --no-deps <service>`), which gives them a
     full map.
   - Nothing new under `~/containers`, `~/sycamore` or `/mnt/storage` (sycamore) is owned by anyone but `rodgers`,
     apart from `~/containers/databasus`: `find <path> -path ~/containers/databasus -prune -o ! -user rodgers -print`.
     A hit usually means an image now runs as a non-root user; switch it to root inside or `keep-id`.

7. **Re-run step 1** to confirm nothing is left pending.

8. **Write a roundup** of what's new across every updated service, for the user: grouped by service, most noteworthy
   first; new features worth trying, behaviour changes, security fixes relevant to this setup, and any follow-up
   actions. Skip dependency bumps and fixes for integrations not in use; list unremarkable services in a one-line
   footer. Delegating this to a subagent with the downloaded notes keeps the main context small.
