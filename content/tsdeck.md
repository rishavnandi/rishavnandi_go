---
title: "TSDeck: Pick self-hosted apps, run one command"
date: "2026-10-31"
description: "Pick self-hosted apps, run one curl command, and get Docker containers served over Tailscale HTTPS."
category: 'Tutorial'
writing: false
published: true
tags: ["homelab", "docker", "tailscale", "cloudflare"]
---

TSDeck is a catalog of self-hosted apps. It writes a bash installer for the apps you pick. You choose apps in the browser, copy one `curl` command, and run it on a Linux server. Docker containers start, and each app answers on your tailnet over HTTPS.

No account, agent, or hand-copied YAML is required.

## Browse the catalog

The site at [tsdeck.rishavnandi.workers.dev](https://tsdeck.rishavnandi.workers.dev) lists 133 apps. They are grouped by category: media management, documents, networking, files, monitoring, home, security, AI, and a dozen more.

The catalog has a search box. Each entry shows a name, a description, and warnings where relevant. For example, Jellyfin warns that hardware transcoding needs a GPU passed into the container.

Selecting an app without its companion app does not block the command. The API returns a warning instead. For example, you can install Sonarr without Prowlarr.

## Generate the command

Press **Generate Install Command**. The frontend sends the selected app IDs to `POST /generate`.

The Worker checks that every ID is real. It applies a rate limit of ten requests a minute per IP. It writes the selection to Cloudflare KV under a random eight-character slug. The KV entry expires after 900 seconds, so the command is good for 15 minutes.

The response contains the slug, the full URL, and any warnings. The page prints:

```bash
curl -fsSL https://tsdeck.rishavnandi.workers.dev/s/<slug> | bash
```

That URL serves a plain bash script with `Content-Type: text/x-shellscript`. The Worker never contacts your server, so it stores nothing about it.

## What the bootstrap does

Run the command as root or as a user with sudo. The script starts with `set -euo pipefail`, so any failed step stops the run.

### Docker

The script checks for `docker`. If the binary is missing, it installs Docker with `get.docker.com`, enables the service through systemd or sysvinit, and adds the current user to the `docker` group.

Then it waits for the daemon. It tries `docker info` as your user, falls back to `sudo docker info`, and gives up after ten attempts with a hint about `newgrp docker`.

### Prompts

You type all secrets on your machine. The script does not send them anywhere.

The first prompt asks for a Tailscale auth key, read with hidden input. Create one at `login.tailscale.com/admin/settings/keys`.

Next, the script asks for each app's required environment variables. The generator collects these from every selected app and removes duplicates, so a shared `TZ` or `DATA_DIR` is asked once. A variable already exported in your shell is skipped. Any name containing `password`, `token`, `key`, or `secret` is read with hidden input. Pressing Enter accepts the default.

### Compose assembly

The script fetches `compose.yaml` for each app from `raw.githubusercontent.com/rishavnandi/tsdeck/main/apps/<app>/`.

It does not concatenate whole files. It copies the `services:` and `volumes:` blocks from each template, then writes them under one `services:` header in `/opt/tsdeck/docker-compose.yml`. Values go to `/opt/tsdeck/.env`.

It also writes `/opt/tsdeck/config/tsdproxy.yaml`, substituting your auth key into the Tailscale provider stanza.

### Start

The assembled file always includes a `tsdproxy` service. It uses the `almeidapaulopt/tsdproxy` image, mounts the Docker socket, and exposes port 8080 and the config directory. TSDProxy reads the `tsdproxy.enable` and `tsdproxy.name` labels on each container. It publishes each container on the tailnet with a TLS certificate.

Finally, the script runs `docker compose up -d --remove-orphans --force-recreate`, with a sudo retry.

## Access and re-runs

Apps appear at `https://app-name.your-tailnet.ts.net`, using the name in the label. Immich lands on `immich`, and Jellyfin lands on `jellyfin`.

Data lives in named volumes and bind mounts that the templates declare, not in the containers. Re-running a generated command recreates the containers but keeps those volumes. A config change or an added app does not wipe your library. `--remove-orphans` removes containers from apps you deselected, but their volumes stay on disk.

Set `DRY_RUN=1` to print every action without changing the system. Set `TSDECK_DIR` to install somewhere other than `/opt/tsdeck`. Read the script before piping it to bash. It is short and has no obfuscation.

## Architecture

- Static frontend, served by the same Worker as Cloudflare static assets.
- Hono API on Cloudflare Workers: `/apps`, `/generate`, `/s/:slug`.
- Cloudflare KV holds only the app ID list, with a 15-minute TTL. It holds no keys and no passwords.
- Compose templates and the TSDProxy config live in the GitHub repo.

The trust split is simple. The webapp chooses which templates to fetch. Your server decides everything else.

Code: [github.com/rishavnandi/tsdeck](https://github.com/rishavnandi/tsdeck). Live: [tsdeck.rishavnandi.workers.dev](https://tsdeck.rishavnandi.workers.dev).
