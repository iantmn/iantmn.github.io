---
title: "🔄 Keeping 60+ containers up to date with Renovate and a git deploy loop"
description: "A practical guide to automating Docker image updates in a compose-based homelab: Renovate opens a pull request per image, merging it is the only manual step, and a small deploy loop redeploys just the projects that changed."
date: 2026-11-15
permalink: /posts/2026/11/RenovateAutodeploy/
categories: [Guides, 🐳 Docker]
tags: [Renovate 🔄, Docker 🐳, GitOps 📜, Automation ⚙️, DevOps ⚙️]
pin: false
published: true
---

# Keeping 60+ containers up to date with Renovate and a git deploy loop

## Introduction

Every homelab guide ends at "and now it runs". Mine included. What none of them tell you is what year two looks like: 67 project directories, 139 image references, and a nagging feeling that some of them have not been pulled since you wrote the compose file.

The usual answer is [Watchtower](https://containrrr.dev/watchtower/): it watches your running containers and pulls new images automatically. It works, and for a handful of stateless services it is genuinely fine. But it has two properties I could not live with at this scale. It updates *containers*, not *files*, so your compose files drift out of sync with what is actually running and your git repo stops describing your server. And it gives you no say in the matter: a major Postgres release lands at 04:00 and you find out when the container refuses to start on a data directory it can no longer read.

What I wanted instead:

- Updates arrive as **pull requests**, one per image, with release notes attached
- The compose files in git stay the single source of truth
- **Merging is the only manual step**: no SSH, no `docker compose pull`, no forgetting which host it was on
- Databases get a longer leash than the stateless stuff
- Nothing, ever, touches a volume

This guide builds that. [Renovate](https://docs.renovatebot.com/) reads the repo and opens the PRs, and a small `autodeploy` container watches `origin/main` and redeploys only the projects whose files actually changed. Both run in one compose stack.

## The architecture

```
┌──────────────┐   opens PRs    ┌────────────────────┐
│   renovate   │ ─────────────► │    GitHub repo     │
│  (container) │                │  docker-compose-   │
└──────┬───────┘                │       server       │
       │ reads every            └─────────┬──────────┘
       │ image: line                      │ you review & merge
       └──────────────────────────────►   ▼
                                ┌────────────────────┐
                                │     origin/main    │
                                └─────────┬──────────┘
                                          │ git fetch, every 120s
                                          ▼
                                ┌────────────────────┐
                                │     autodeploy     │
                                │    (container)     │
                                └─────────┬──────────┘
                                          │ compose pull + up -d
                                          ▼
                                ┌────────────────────┐
                                │ only the changed   │
                                │ project directories│
                                └────────────────────┘
```

The loop closes on GitHub. Renovate never touches Docker, and autodeploy never talks to GitHub's API; it just fast-forwards a checkout. The only thing connecting them is a merge button, which is exactly where I want the human to sit.

### What this never does

The single biggest objection to automated deploys is "something will eat my database". So it is worth being explicit about the guardrails, which live in `deploy.sh`:

- It only ever runs `docker compose up -d`. There is no `down`, no `-v`, no `--volumes`, and no call to `docker volume` anywhere in the script. `up -d` recreates containers in place; named volumes and bind mounts are untouched.
- `--remove-orphans` is off by default.
- With `DEPLOY_ONLY_RUNNING=true` (the default) it names each running service explicitly, so a service you deliberately stopped stays stopped instead of being helpfully resurrected at 03:00.
- If the working copy has local commits, or uncommitted edits to a file the new commits also change, the fast-forward fails and it deploys **nothing** rather than guessing.

## Prerequisites

- A git repository containing your compose files, one directory per project, pushed to GitHub.
- Docker and Docker Compose v2 on that host.
- A GitHub personal access token. A classic token needs `repo` (plus `workflow` if Renovate should also update files in `.github/workflows`). A fine-grained one needs Contents: read/write, Pull requests: read/write, Issues: read/write (the dependency dashboard is written as an issue) and Commit statuses: read/write (Renovate sets status checks on its branches, and without this permission it fails with a 403 and opens no PRs). Add Workflows: read/write if it should update GitHub Actions.
- A free Docker Hub account. Optional, strongly recommended: anonymous manifest lookups are rate limited and a repo this size blows through the limit in one run.
- An external `traefik` network if you follow my [Traefik guide](/posts/2025/2/traefik/), or drop the `networks:` blocks entirely.

## Step-by-Step Setup

### Step 1: Get off `latest` first

This step is not optional, and it has to come first. Renovate can keep `postgres:17.6` current because it can see what `17.6` means. It cannot do anything useful with `postgres:latest`, because there is no version to compare against, so the best it can offer is a digest pin, which tells you nothing at a glance.

So before the bot runs at all, every floating tag has to become a concrete one. Doing that by hand across 139 image references is exactly the kind of job you start and abandon, so I wrote `pin-tags.py` for it.

The approach is: for every floating tag, resolve the digest that tag points at *right now*, list the repository's other tags, find which of them carry the same digest, and pick the most informative one. Because the match is by digest, **the pinned tag is byte-identical to what you are already running**. Pinning changes nothing at runtime; it only names it.

```python
def resolve(ref, pin_majors=False):
    """Return (concrete_tag_or_None, note)."""
    parsed = parse_ref(ref)
    if not parsed:
        return None, "skipped (variable or already digest-pinned)"
    registry, repo, tag = parsed

    if tag in LOCAL_TAGS:
        return None, "built locally, not a registry image"
    if is_release(tag) or (not pin_majors and has_version(tag)):
        return None, "already versioned"

    token = registry_token(registry, repo)
    target = digest_of(registry, repo, tag, token)
    if not target:
        return None, "could not read the current digest"

    wanted = variant_tokens(tag)
    tags = list_tags(registry, repo, token)
    candidates = [(t, d) for t, d in tags if t != tag]
    matches = [t for t, d in candidates if d and d == target]
    ...
```

Two details did most of the work. The first is that a tag only counts as a pin if a version number sits at the start or right after a separator:

```python
RELEASE_RE = re.compile(r'(?:^|(?<!\d)[-_./])v?(\d+(?:\.\d+){1,3})(?![\d.])')
```

That accepts `18.6-alpine` and `alpine-v19.3.1`, and rejects `alpine3.24`, which today shares a digest with `18.6-alpine3.24`, but is still a floating tag wearing a number. Swapping `latest` for `alpine3.24` would look like progress and achieve nothing.

The second is authentication discovery. Rather than hardcoding endpoints per registry, it probes `/v2/`, reads the realm out of the `WWW-Authenticate` header on the 401, and fetches a pull token from there. Docker Hub, GHCR, quay.io, gcr.io and `registry.gitlab.com` all work without special cases. Docker Hub also returns digests inline with its tag listing, which turns the whole match into a handful of requests instead of hundreds.

It ships as a one-shot compose service behind a profile, so it never joins the running stack:

```yaml
  pin-tags:
    image: python:3.13-alpine
    profiles: ["tools"]
    volumes:
      - ${REPO_DIR:-/root/docker}:${REPO_DIR:-/root/docker}
      - ./pin-tags.py:/pin-tags.py:ro
    working_dir: ${REPO_DIR:-/root/docker}
    entrypoint: ["python", "/pin-tags.py"]
```

Run it in report mode first. Nothing is written without `--apply`:

```bash
docker compose run --rm pin-tags
```

```bash
docker compose run --rm pin-tags --apply
```

Then read `git diff` before committing. Images it cannot resolve are listed separately under "Needs a manual decision", usually projects that publish only `latest`, where a digest pin really is the only option.

### Step 2: Tell Renovate what you want

There are two configuration files and it is worth being clear about which is which. `renovate.json` at the **root of the repository being updated** defines what happens to that repo. `config.js` next to the compose file configures the **bot itself**. Renovate reads the first one out of the checkout it clones.

Here is the policy half, `renovate.json`:

{% raw %}
```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["config:recommended", ":dependencyDashboard", ":semanticCommitsDisabled"],
  "timezone": "Europe/Amsterdam",
  "schedule": ["* 1-5 * * *"],
  "labels": ["renovate"],
  "commitMessagePrefix": "chore(deps):",
  "prConcurrentLimit": 15,
  "prHourlyLimit": 0,
  "commitMessageTopic": "{{packageFileDir}} / {{{depName}}} Docker tag"
}
```
{% endraw %}

The `schedule` is cron syntax for "any minute between 01:00 and 05:59". Renovate also still understands the older English-like form (`after 1am and before 6am`), but that is deprecated and its docs recommend cron. Note that Renovate only works in whole hours, so the minute field must always be `*`.

`commitMessageTopic` is a small thing that matters a lot at this scale. The default message names the image, and when you run Postgres in six different projects, six identical-looking PRs is a recipe for merging the wrong one. Including `packageFileDir` makes every PR title say which project it belongs to.

The interesting part is `packageRules`, which is where the risk tiering lives:

```json
{
  "packageRules": [
    {
      "description": "Let a release sit for a few days before proposing it.",
      "matchDatasources": ["docker"],
      "minimumReleaseAge": "3 days",
      "minimumReleaseAgeBehaviour": "timestamp-optional"
    },
    {
      "description": "Only ever propose general releases - no rc/beta/nightly builds.",
      "matchDatasources": ["docker"],
      "allowedVersions": "!/(alpha|beta|rc\\d*|dev|nightly|snapshot|canary|preview|insiders|next|edge)/i"
    },
    {
      "description": "Patches are low risk - one PR a week for all of them.",
      "matchUpdateTypes": ["patch"],
      "groupName": "patch updates",
      "schedule": ["* 1-5 * * 1"]
    },
    {
      "description": "Majors get their own PR, a longer soak, and a loud label.",
      "matchUpdateTypes": ["major"],
      "labels": ["renovate", "major"],
      "minimumReleaseAge": "7 days"
    },
    {
      "description": "A datastore major usually means an on-disk format change.",
      "matchDatasources": ["docker"],
      "matchPackageNames": [
        "/postgres/", "/postgis/", "/pgvector/", "/mariadb/", "/mysql/",
        "/mongo/", "/redis/", "/valkey/", "/meilisearch/",
        "/elasticsearch/", "/opensearch/", "/clickhouse/", "/minio/"
      ],
      "matchUpdateTypes": ["major"],
      "dependencyDashboardApproval": true,
      "labels": ["renovate", "major", "needs-data-migration"]
    },
    {
      "description": "Reverse proxy and SSO take everything else down with them.",
      "matchDatasources": ["docker"],
      "matchPackageNames": ["/^traefik$/", "/goauthentik/", "/traefik-forward-auth/"],
      "groupName": null,
      "minimumReleaseAge": "7 days",
      "labels": ["renovate", "edge-critical"]
    },
    {
      "description": "Nothing automerges. Approving is what triggers the deploy.",
      "matchPackageNames": ["*"],
      "automerge": false
    }
  ]
}
```

Reading that from the bottom up: nothing ever automerges, because in this setup merging *is* deploying. Traefik and Authentik are never batched with anything, since they are the two services that take the rest of the stack down with them when they break. Database majors do not even open a PR until you tick a box on the dependency dashboard, and that is the rule that stops an on-disk format change from auto-deploying into an unreadable data directory. Everything else gets a three-day soak, and the weekly patch roll-up keeps the noise to one PR on Monday morning instead of fifteen a day.

That soak has a catch, and it is the one line in the first rule that is easy to miss. Renovate can only measure a release's age if it knows when the tag was pushed, and for Docker images it only gets that date from **Docker Hub**. GHCR, `lscr.io`, quay.io, gcr.io and every other registry give it no timestamp at all. By default (`minimumReleaseAgeBehaviour: "timestamp-required"`) Renovate treats a release without a timestamp as never old enough, so every image from those registries silently stops getting updates: no PR, no warning, just a quiet "pending" on the dependency dashboard. Setting it to `timestamp-optional` lets those through. The trade-off is that images outside Docker Hub get no soak at all and arrive as soon as they are released, so keep an eye on the ones that matter.

One more useful touch is `prBodyNotes`, which appends a line to every PR description reminding future-you what merging actually does:

```json
  "prBodyNotes": [
    "Merging this PR to `main` will be picked up by `autodeploy` within ~2 minutes, which runs `docker compose pull` + `docker compose up -d` in the affected project directories only. Volumes are never removed."
  ]
```

### Step 3: Run the bot

The official image is a one-shot: it runs, scans, opens PRs, exits. That is perfect for CI and slightly awkward for a homelab, so the compose service wraps it in a sleep loop:

```yaml
services:
  renovate:
    image: renovate/renovate:44.51.2
    container_name: renovate
    restart: unless-stopped
    networks:
      - traefik
    env_file:
      - .env
    environment:
      RENOVATE_PLATFORM: github
      RENOVATE_REPOSITORIES: ${RENOVATE_REPOSITORIES:-iantmn/docker-compose-server}
      RENOVATE_CONFIG_FILE: /usr/src/app/config.js
      RENOVATE_BASE_DIR: /tmp/renovate
      LOG_LEVEL: ${RENOVATE_LOG_LEVEL:-info}
      TZ: Europe/Amsterdam
    volumes:
      - ./config.js:/usr/src/app/config.js:ro
    entrypoint: ["/bin/bash", "-c"]
    command:
      - |
        while true; do
          echo "=== renovate run $(date -u '+%Y-%m-%dT%H:%M:%SZ') ==="
          renovate || echo "!! renovate exited non-zero"
          sleep ${RENOVATE_INTERVAL:-3600}
        done
```

It wakes every hour, but the `schedule` in `renovate.json` means it only *acts* between 01:00 and 06:00. The other runs are cheap no-ops. The interval has to be shorter than that window: the schedule does not make Renovate run, it only decides what a run is allowed to do. With a six-hour loop, the runs can drift to 00:30 and 06:30 and skip the five-hour window entirely, and the Monday-only patch window even more often. Renovate's docs make the same point: keep the window at least 3 to 4 hours wide, or run more often than that. The `|| echo` matters: without it, one failed run (a rate limit, a flaky registry) kills the container and the loop with it.

The bot config, `config.js`:

```javascript
module.exports = {
  platform: 'github',
  endpoint: 'https://api.github.com/',

  // The repo already ships a renovate.json, so skip the onboarding PR.
  onboarding: false,
  requireConfig: 'optional',

  gitAuthor: 'Renovate Bot <renovate@iantiemann.nl>',
  dependencyDashboard: true,
  persistRepoData: false,

  hostRules: [
    ...(process.env.DOCKERHUB_USERNAME
      ? [{
          hostType: 'docker',
          matchHost: 'https://index.docker.io',
          username: process.env.DOCKERHUB_USERNAME,
          password: process.env.DOCKERHUB_TOKEN,
        }]
      : []),
  ],
};
```

Using the `.js` form rather than JSON is what makes that conditional `hostRules` block possible: credentials come from the environment if they are set, and the rule disappears entirely if they are not. Authenticated Docker Hub lookups lift the manifest rate limit, and with this many images you will hit it on the very first run without them.

### Step 4: Build the deploy loop

Now the other half. `autodeploy` is a small bash script in a container that has the Docker socket and the repo mounted. The image is built locally from `docker:29.7.2-cli`, which already contains a Docker client:

```dockerfile
FROM docker:29.7.2-cli

RUN apk add --no-cache \
      bash \
      curl \
      git \
      tini \
      docker-cli-compose

COPY deploy.sh /usr/local/bin/deploy.sh
RUN chmod +x /usr/local/bin/deploy.sh

ENTRYPOINT ["/sbin/tini", "--"]
CMD ["/usr/local/bin/deploy.sh"]
```

`tini` is there so `docker compose restart autodeploy` actually stops the sleep loop instead of waiting out the timeout.

The script starts by authenticating git without ever writing a token to disk. It writes a `GIT_ASKPASS` helper using a **quoted** heredoc delimiter, so `$GITHUB_TOKEN` is written literally into the helper and only resolved when git runs it, so the file on disk contains the variable name, not the secret:

```bash
setup_git() {
  git config --global --add safe.directory "$REPO_DIR"
  if [ -n "${GITHUB_TOKEN:-}" ]; then
    cat > /tmp/askpass <<'ASKPASS'
#!/bin/sh
case "$1" in
  Username*) echo "x-access-token" ;;
  Password*) echo "$GITHUB_TOKEN" ;;
esac
ASKPASS
    chmod 700 /tmp/askpass
    export GIT_ASKPASS=/tmp/askpass
  fi
  export GIT_TERMINAL_PROMPT=0
}
```

Next, mapping a changed file back to the project that owns it. A change to `traefik/conf/netalertx.yml` has to redeploy `traefik`, so it walks up the tree until it finds a compose file:

```bash
compose_in() {
  local f
  for f in docker-compose.yml docker-compose.yaml compose.yml compose.yaml; do
    [ -f "$REPO_DIR/$1/$f" ] && return 0
  done
  return 1
}

project_dir_for() {
  local d
  d="$(dirname "$1")"
  while [ "$d" != "." ] && [ "$d" != "/" ]; do
    if compose_in "$d"; then printf '%s\n' "$d"; return 0; fi
    d="$(dirname "$d")"
  done
  return 1
}
```

Then the deploy itself, which is where the guardrails from earlier actually live:

```bash
deploy_project() {
  local dir="$1" path="$REPO_DIR/$1"
  local -a args=(up -d)
  local -a services=()

  if [ "$ONLY_RUNNING" = "true" ]; then
    local found
    if ! found="$(running_services "$path")"; then
      log "  !! $dir: could not read container state, skipping"
      return 1
    fi
    [ -n "$found" ] && mapfile -t services <<< "$found"
    if [ "${#services[@]}" -eq 0 ]; then
      log "  -- $dir: nothing running, left alone"
      return 0
    fi
    # Naming the services explicitly stops compose from starting the ones you
    # deliberately took down; --no-deps stops it pulling them in sideways.
    args+=(--no-deps)
  fi

  # Only pass --build to projects that actually declare a build context.
  if grep -qE '^[[:space:]]+build:' "$path"/docker-compose.y*ml "$path"/compose.y*ml 2>/dev/null; then
    args+=(--build)
  fi
  args+=("${services[@]}")

  log "  -> $dir: docker compose pull ${services[*]}"
  ( cd "$path" && docker compose pull --ignore-pull-failures "${services[@]}" ) \
    || log "  ~~ $dir: pull reported errors, continuing to up"

  log "  -> $dir: docker compose ${args[*]}"
  ( cd "$path" && docker compose "${args[@]}" )
}
```

Running services are read from the daemon rather than `docker compose ps --status`, whose output format is not consistent across Compose versions:

{% raw %}
```bash
running_services() {
  local path="$1" ids
  ids="$(cd "$path" && docker compose ps -q 2>/dev/null)" || return 1
  [ -n "$ids" ] || return 0
  docker inspect \
    -f '{{.State.Running}} {{index .Config.Labels "com.docker.compose.service"}}' \
    $ids 2>/dev/null | awk '$1 == "true" { print $2 }' | sort -u
}
```
{% endraw %}

And the main pass, which refuses to act on anything it does not fully understand:

```bash
run_once() {
  git -C "$REPO_DIR" fetch --quiet "$REMOTE_URL" "$BRANCH"

  local current head remote
  current="$(git -C "$REPO_DIR" rev-parse --abbrev-ref HEAD)"
  if [ "$current" != "$BRANCH" ]; then
    log "!! working copy is on '$current', expected '$BRANCH' - refusing to touch it"
    return 0
  fi

  head="$(git -C "$REPO_DIR" rev-parse HEAD)"
  remote="$(git -C "$REPO_DIR" rev-parse FETCH_HEAD)"
  [ "$head" = "$remote" ] && return 0

  log "new commits on $BRANCH: ${head:0:8} -> ${remote:0:8}"

  local -a changed=()
  mapfile -t changed < <(git -C "$REPO_DIR" diff --name-only "$head" "$remote")

  if ! git -C "$REPO_DIR" merge --ff-only --quiet FETCH_HEAD; then
    log "!! fast-forward failed - local commits or a dirty tree. Nothing deployed."
    notify "autodeploy: fast-forward failed on $BRANCH, manual fix needed"
    return 0
  fi
  ...
}
```

Note that the file list is captured *before* the merge, while both commits are still reachable, and that the fetch uses an explicit HTTPS URL rather than `origin`. The checkout on the host almost certainly has an SSH remote, and this container has neither the key nor `github.com` in `known_hosts`, and mounting your private key in here to fix that would be the wrong trade.

### Step 5: Wire up the compose service

```yaml
  autodeploy:
    build:
      context: .
      dockerfile: Dockerfile
    image: docker-autodeploy:local
    # Built locally and never published, so `docker compose pull` must not try
    # to fetch it from a registry.
    pull_policy: build
    container_name: autodeploy
    restart: unless-stopped
    env_file:
      - .env
    environment:
      REPO_DIR: ${REPO_DIR:-/root/docker}
      DEPLOY_BRANCH: ${DEPLOY_BRANCH:-main}
      DEPLOY_INTERVAL: ${DEPLOY_INTERVAL:-120}
      DEPLOY_IGNORE: ${DEPLOY_IGNORE:-}
      DEPLOY_DRY_RUN: ${DEPLOY_DRY_RUN:-false}
      DEPLOY_SELF_DIR: renovate
      DEPLOY_SELF_IMAGE: docker-autodeploy:local
      TZ: Europe/Amsterdam
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      # Host path and container path MUST match. Compose resolves relative bind
      # mounts (./config, ./data) against the compose file's own path before
      # handing them to the daemon, which then interprets them on the host.
      - ${REPO_DIR:-/root/docker}:${REPO_DIR:-/root/docker}
    working_dir: ${REPO_DIR:-/root/docker}
    healthcheck:
      test: ["CMD-SHELL", "test $$(( $$(date +%s) - $$(stat -c %Y /tmp/autodeploy.heartbeat) )) -lt 900"]
      interval: 2m
      timeout: 10s
      retries: 3
      start_period: 1m
```

That comment on the bind mount is the single most important line in the file; see the Challenges section below.

The healthcheck watches a heartbeat file the loop touches on every pass, so a wedged `git fetch` shows up as an unhealthy container rather than as silence. The doubled `$$` is not a typo: Compose interpolates `$` in the file itself, and a bare `$(` makes it refuse the whole file with an "invalid interpolation format" error. `$$` passes a literal `$` through to the shell.

And finally `.env`:

```bash
RENOVATE_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxx
RENOVATE_REPOSITORIES=iantmn/docker-compose-server
RENOVATE_INTERVAL=3600
DOCKERHUB_USERNAME=
DOCKERHUB_TOKEN=

REPO_DIR=/root/docker
DEPLOY_BRANCH=main
DEPLOY_INTERVAL=120
DEPLOY_REMOTE_URL=https://github.com/iantmn/docker-compose-server.git
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxx
DEPLOY_IGNORE=
DEPLOY_DRY_RUN=true
DEPLOY_ONLY_RUNNING=true
DEPLOY_REMOVE_ORPHANS=false
```

### Step 6: Dry run, then go live

`DEPLOY_DRY_RUN=true` is in that file deliberately. Start there:

```bash
docker compose up -d --build && docker compose logs -f autodeploy
```

Merge one harmless PR and watch. You should see the commit range, the list of affected projects, and a `(dry-run) would deploy ...` line for each. When the projects it names match the ones you expected, flip the flag to `false` and restart.

If some project is too important to hand over, name it in `DEPLOY_IGNORE`:

```bash
DEPLOY_IGNORE=traefik,authentik
```

Those still get PRs from Renovate; you just deploy them yourself.

## Challenges & Learnings

📁 **The bind mount path has to be identical on both sides**: `- ${REPO_DIR}:${REPO_DIR}`, not `- ${REPO_DIR}:/repo`. Compose resolves relative bind mounts like `./data` against the compose file's own directory *before* handing them to the daemon, and the daemon then interprets that path on the host. Mount the repo at `/repo` inside autodeploy and every nested project's `./data` volume resolves to `/repo/immich/data`, which does not exist on the host, so Docker helpfully creates it, empty, and your service comes up with no data. Nothing is lost, but it is a genuinely alarming five minutes. Dockge has the same constraint for the same reason, and that is why both point at `/root/docker`.

🔁 **A deploy loop cannot redeploy itself**: the first time Renovate bumped the `docker:29.7.2-cli` base image, autodeploy dutifully started `docker compose up -d` on its own project and was killed halfway through by the container it was recreating. The fix is to notice and delegate:

```bash
redeploy_self() {
  log "  -> $SELF_DIR changed; handing its redeploy to a detached container"
  docker run --rm -d \
    --name "autodeploy-self-$(date -u +%s)" \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -v "$REPO_DIR:$REPO_DIR" \
    -w "$REPO_DIR/$SELF_DIR" \
    --entrypoint /bin/sh \
    "$SELF_IMAGE" \
    -c 'sleep 5; docker compose up -d --build' >/dev/null
}
```

A detached one-shot container sleeps five seconds, then rebuilds the stack. The original process is replaced while the helper watches from outside, and the helper removes itself when done.

🐳 **`pull_policy: build` is not optional for locally built images**: autodeploy's own image never exists in any registry. Without that line, any `docker compose pull` touching this project tries to fetch `docker-autodeploy:local` from Docker Hub and fails the whole run.

⏳ **`minimumReleaseAge` is the highest-value setting in the file**: three days of soak on every image means the `.0` release that gets yanked six hours later never reaches a PR, let alone your server. It costs nothing and removes an entire category of problem, at least on Docker Hub.

🕳️ **...unless the image is not on Docker Hub**: without `minimumReleaseAgeBehaviour: "timestamp-optional"`, images from GHCR, `lscr.io` and other registries simply never get a PR. Nothing fails and nothing is logged as an error, so it looks as if those projects are not releasing. Only Docker Hub tells Renovate when a tag was pushed, and without a timestamp a release is never "old enough". If your dependency dashboard shows updates stuck as pending for weeks, check where those images come from.

🔢 **Renovate cannot fix what it cannot read**: this is the reason Step 1 exists at all. It is tempting to install the bot first and clean up the tags later, but you will get a dependency dashboard full of digest pins and conclude the tool is useless. Pin first, then let the bot in.

🤖 **Reviewing PRs is a real habit, not a formality**: fifteen concurrent PRs is a lot of merge buttons, and the honest failure mode of this setup is rubber-stamping. The risk tiering in `packageRules` exists to make that safe: if you are going to skim, at least ensure the things worth reading carefully arrive alone, labelled, and a week late.

## Troubleshooting

If Renovate logs `Repository is not enabled` or finds nothing, check the token scopes first. A fine-grained token without Issues permission fails specifically on writing the dependency dashboard, which looks like a config problem and is not.

If the dependency dashboard is full of `docker.io/library/...` digest pins instead of version bumps, those images are still on floating tags. Run `pin-tags` again; its report mode lists exactly which ones and why.

If autodeploy logs `fast-forward failed - local commits or a dirty tree`, someone (probably you, probably via Dockge) committed on the host, or edited a file on the host that the new commits also change. Commit and push it, or `git stash` it, and the next pass picks up cleanly. Uncommitted edits to *other* files do not block the fast-forward, so `git status` on the host is worth a look now and then. It will not force anything on its own, which is the point.

If a project redeploys but nothing changes, check whether the service was actually running. With `DEPLOY_ONLY_RUNNING=true`, a stopped service is left alone and logged as `nothing running, left alone`. Set it to `false` for the first deploy of a newly added compose file.

If Docker Hub lookups fail with 429s, `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` are missing or empty. The conditional in `config.js` silently drops the host rule when they are unset, so there is no error, just rate limits.

## Next Steps

- Point `NTFY_URL` at an ntfy instance so every deploy posts its summary to your phone; the `notify()` helper is already in the script and no-ops when the variable is empty
- Scrape the autodeploy logs into [Loki](/posts/2026/6/LokiAlloy/) and alert when a deploy reports failures, instead of finding out from the dashboard
- Add a smoke test after `up -d`: even `docker compose ps` plus an HTTP check on the Traefik router would catch the "container is up and the app is broken" case
- Extend Renovate beyond Docker: it reads GitHub Actions workflows, Dockerfiles and most package manifests with no extra configuration
- Run the same loop against a second host by pointing a second autodeploy at its own subdirectory of the repo

## Conclusion

Two containers, a shell script and a JSON policy file turn "60-odd services I should really update sometime" into a pull request queue that I clear on Monday morning. The compose files in git stay the truth about what is running, database majors cannot surprise me, and nothing in the loop is capable of removing a volume.

The part I did not expect is that the boring step, pinning tags by digest so Renovate could see version numbers at all, was where most of the work went. Automation is usually like that.

💡 Want to learn more about GitOps for homelabs, or need help adapting this to a multi-host setup? Feel free to reach out!
