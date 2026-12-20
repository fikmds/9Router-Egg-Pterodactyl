# 9Router Egg for Pterodactyl

**Author:** Fik Project &lt;fikxzmodss@gmail.com&gt;

A ready-to-import Pterodactyl egg that runs [9Router](https://www.npmjs.com/package/9router) inside a container with an automatic Cloudflare Tunnel and an interactive CLI in the panel console. Start the server and the dashboard is reachable through the tunnel URL printed in the console — no port forwarding, no reverse proxy setup.

The Docker image lives in its own repository: [fikmds/9router-yolk](https://github.com/fikmds/9router-yolk) (`ghcr.io/fikmds/9router-yolk:latest`, Node.js 24 + 9Router + cloudflared baked in, multi-arch amd64/arm64).

## Features

- **Auto Cloudflare Tunnel** — quick tunnel by default (instant `*.trycloudflare.com` URL), or a named tunnel with your own domain via token.
- **Interactive console CLI** — colored status banner with clickable links, numbered menu (status, URL, upgrade, settings, restart, logs, shell, language), real-time detection of router/tunnel process, version, health, RAM, disk and uptime. No static status files.
- **Upgrade / downgrade** — defaults to auto-tracking the latest 9Router release from npm on every start. Pin an exact version to downgrade; installs are atomic with a database snapshot and automatic rollback if the new version fails its health check.
- **Two languages** — English by default, switchable to Bahasa Indonesia from the console menu (`10 language`); the choice persists across restarts.
- **Password sync** — the dashboard password always follows `INITIAL_PASSWORD`: change it in Startup settings, restart, and the new password is applied and verified automatically.
- **Loopback only** — 9Router binds to `127.0.0.1:<allocation port>` inside the container; the tunnel is the only way in. API keys are always required (`/v1/models` without a key returns 401).

## Install

1. Download `egg-9router.json` from this repository.
2. In your Pterodactyl panel go to **Admin → Nests → Eggs → Import Egg** and upload the file.
3. Create a server using the **9Router Eggs** egg. Suggested limits: 768 MiB RAM or more, 1024 MiB disk or more (2048 MiB recommended for version snapshots), 100% CPU.
4. Set `INITIAL_PASSWORD` in the server's **Startup** tab to a strong password (16+ characters). The tunnel will not start with a weak or empty password.
5. Press **Start**. The console shows the boot steps, the dashboard/API URLs, and the CLI menu.

## Startup variables

| Variable | Default | Description |
| --- | --- | --- |
| `INITIAL_PASSWORD` | *(required)* | Dashboard password. Source of truth: change it here and restart to rotate the password. |
| `TUNNEL_MODE` | `quick` | `quick` (temporary trycloudflare URL), `named` (your domain + token), or `off`. |
| `TUNNEL_TOKEN` | *(empty)* | Cloudflare Tunnel token, required for `named` mode. Keep it secret. |
| `PUBLIC_URL` | *(empty)* | Public URL for named mode, e.g. `https://router.example.com`. |
| `NINEROUTER_VERSION` | `latest` | `latest` to auto-track npm releases, or an exact version such as `0.6.2` to pin/downgrade. |
| `UPDATE_ON_START` | `true` | Check for and apply updates on start. Set `false` to disable auto-update. |
| `CLI_MODE` | `menu` | `menu` for the interactive console CLI, `headless` to run without it. |
| `LANGUAGE` | `en` | Console language: `en` (English) or `id` (Bahasa Indonesia). The in-console language menu overrides this after first use. |
| `CLI_COLOR` | `true` | Colored console output. `NO_COLOR` also disables it. |
| `TUNNEL_PROTOCOL` | `http2` | cloudflared protocol: `http2`, `auto`, or `quic`. |
| `ENABLE_REQUEST_LOGS` | `false` | Log API requests. Sensitive — leave off unless debugging. |
| `HEAP_MB` | `0` | Node heap limit in MiB; `0` = auto from container RAM. |

## Cloudflare Tunnel

### Quick tunnel (default)

Nothing to configure. On start, cloudflared creates a temporary `https://*.trycloudflare.com` URL and prints it in the console. The URL changes on every restart, anyone who knows it can open the login page, and streaming (SSE) is not supported. Good for testing; use a named tunnel for anything permanent.

### Named tunnel with token (your own domain)

1. Open the [Cloudflare dashboard](https://dash.cloudflare.com/) → **Zero Trust → Networks → Tunnels → Create a tunnel**.
2. Choose **Cloudflared**, name the tunnel (for example `9router`), and save.
3. On the install step, copy the **tunnel token** from the connector command. Treat it like a password — do not share it or commit it anywhere.
4. Add a **public hostname**: pick your subdomain and domain (for example `router.example.com`), service type **HTTP**, URL `127.0.0.1:<allocation port>` — the port is the server's primary allocation port shown in the panel.
5. In the server's **Startup** tab set:
   - `TUNNEL_MODE` = `named`
   - `TUNNEL_TOKEN` = the token you copied
   - `PUBLIC_URL` = `https://router.example.com`
6. **Restart** the server. The console banner shows `named` mode and your domain; the URL stays the same across restarts and streaming works.

Verify: `https://router.example.com/api/health` returns `{"ok":true}`, and `/v1/models` without an API key returns `401`.

To rotate a leaked token, delete/recreate the tunnel in Zero Trust (or refresh its token), paste the new token into `TUNNEL_TOKEN`, and restart.

## Upgrade and downgrade

- **Auto (default):** `NINEROUTER_VERSION=latest` with `UPDATE_ON_START=true` checks npm on every start and upgrades when a newer 9Router exists. If the check fails, the installed version keeps running.
- **Pin / downgrade:** set `NINEROUTER_VERSION` to an exact version (for example `0.6.2`) and restart, or use console menu `3 upgrade` to switch interactively.
- Versions install side-by-side in the server volume without touching the image; a database snapshot is taken before switching and a failed health check rolls back automatically.
- The image itself is updated by pulling a newer `ghcr.io/fikmds/9router-yolk` tag on the node and restarting the server.

## Console CLI

The panel console is the control surface: boot progress, a live status banner (router version, mode, tunnel, language), clickable dashboard/API links, and a numbered menu — status, URL, upgrade, settings, restart, restart tunnel, logs, shell, clear, language, help. Type `stop` to shut down cleanly. Status values are detected live each time they are shown.

## Related

- Docker image (Yolk): [github.com/fikmds/9router-yolk](https://github.com/fikmds/9router-yolk) — `ghcr.io/fikmds/9router-yolk:latest`

## License

MIT © Fik Project &lt;fikxzmodss@gmail.com&gt;. See [LICENSE](LICENSE).
