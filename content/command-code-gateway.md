---
title: "Pooling Cheap Command Code Accounts Behind One Router"
date: "2026-10-31"
description: "Three VPSes, two low-cost accounts, and one bridge per host. OpenCode sees a single endpoint."
category: 'Writeup'
writing: false
published: true
tags: ["ansible", "tailscale", "opencode", "selfhosted"]
---

Command Code's Go plan costs a dollar. Its limits count against one account over a rolling window, so two accounts mean two windows. Putting both keys on one box looks simpler. Both accounts would then share one source IP, which makes it easy for the provider to link them.

So each account needs its own egress. That constraint decides the whole layout.

## The layout

Three VPSes sit on one Tailscale tailnet. All run Ubuntu 24.04 and are reached over Tailscale SSH as `opc`.

`loki` is the router. It runs aarch64 with 23.4G RAM and 4 vCPU. Every request passes through it, and it holds the per-key bookkeeping.

`heimdall` and `thor` are the bridges. Each is an Oracle AMD box with 0.9G RAM and an 8G swapfile, and each holds exactly one Go account key. One key per bridge, one bridge per host, and one host per IP keep the two accounts apart.

`loki` is the router, not a third bridge. Throughput would be the same either way, because quota counts per account. If a third account arrives, `loki` has room to host its bridge too.

## The router

`commandcode-router` ships in the same upstream repository as the bridge. It listens on `:9992`, takes a comma-separated list of `id=url` backends, and spreads requests across them. When a backend fails, it cools that backend for a flat 60 seconds and moves on. The laptop never learns that more than one machine exists.

One secret covers three roles. `shared_secret` in the vault becomes the credential OpenCode presents to the router, the credential the router presents to each bridge, and each bridge's own `BRIDGE_API_KEY`. One string, three places.

## Compose per host

Every box runs Docker Compose. Every container uses `network_mode: host` instead of published ports. That avoids rootless port publishing and lets `HOST=0.0.0.0` bind. The two bridge compose files are identical, which keeps the fleet easy to reason about.

The router needs a different entrypoint, so it gets its own file and runs `node dist/router-index.js`.

## The Ansible side

One playbook drives the fleet. For each host, it installs Docker CE with compose and buildx. It clones the upstream bridge at a pinned release tag, not `main`. It renders an env file from Ansible Vault at mode `0600` with `no_log: true`, builds the image, starts the container under compose, and asserts that the container is running.

A tag makes the deploy reproducible. Moving the tag back is the rollback.

The env template is the only per-host difference. It picks the key for the host it runs on:

```
HOST=0.0.0.0
BRIDGE_API_KEY={{ vault_data.shared_secret }}
COMMANDCODE_API_KEY={{ vault_data.cc_keys[inventory_hostname] }}
COMMANDCODE_CLI_VERSION={{ cc_cli_version }}
```

The playbook also handles a version mismatch. When I wrote this, the bridge used CLI version `1.74.0`, but the published version was `1.84.0`. The mismatch produced a 403 that named the version. It looked nothing like a rate limit. Each run reads `npm view command-code version` on the controller. The VPSes have no npm, so the controller makes the request and writes the result into every env file. The pin updates when you run the playbook, not on a timer. No cron job, workflow, host-side script, or registry is involved.

The first run is a test. On one vCPU with an 8G swapfile, the upstream project's full verify suite may run slowly or swap heavily. Run `--limit heimdall` first. The version pin sits inside the fleet play, so the limit does not skip it.

## The laptop

OpenCode on the laptop uses one custom provider at `http://100.98.210.60:9992/v1`. No per-account switching and no second config are needed. The models block has to be written by hand, because OpenCode only auto-discovers models from Ollama, LM Studio and vLLM.

## What this costs

Failover happens one layer up. Each bridge holds one key, so no local failover exists. Failover falls to the router, and the router ignores `Retry-After`. An account whose window is spent gets probed every minute until its window resets. Requests still succeed through the other account, but the probing adds retry traffic.

A single container holding both keys would stop probing the spent account. It would also put both accounts behind one address, which this design exists to avoid.

## The risk

This works around per-account limits. Each account still runs on its own quota. Pooling accounts to gain throughput may violate Command Code's terms. The provider can suspend or ban accounts without warning or a useful error message. Separate egress IPs and project slugs do not hide the setup from the provider.

Do not use this to farm free capacity or resell access. If one account no longer covers your work, buy a paid plan.

The playbook, the compose files and the full design notes are in [command_code_gateway](https://github.com/rishavnandi/command_code_gateway).
