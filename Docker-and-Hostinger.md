[Home](Home) / For people / Install a server

<a name="build-the-public-source"></a>

## Run with Docker

**1. Pull the public image** on your Docker host. No GitHub login or build required. Supports Linux AMD64 and ARM64.

```sh
docker pull ghcr.io/jaburges/toodle-do:latest
```

**2. Start a new server.** Run this once in a private folder using a POSIX shell with OpenSSL. Already installed? [Update in place](Server-care#update) instead.

```sh
(umask 077; set -C; printf 'TOODLE_TOKEN=%s\n' "$(openssl rand -hex 32)" > toodle.env) &&
docker run -d --name toodle-do --restart unless-stopped \
  --env-file toodle.env -v toodle-data:/data \
  -p 127.0.0.1:8765:8765 --cap-drop ALL --security-opt no-new-privileges \
  ghcr.io/jaburges/toodle-do:latest
```

Save the owner token from `toodle.env` in a password manager. Reuse that private file and the `toodle-data` volume on updates.

**3. Check the server** on the Docker host:

```sh
curl -fsS http://127.0.0.1:8765/health
```

Expect `{"status":"ok"}`. [Connect the app](Human-instructions#connect-a-server) using `http://127.0.0.1:8765` on the same computer or [set up HTTPS](#connect-another-device-over-https) for other devices.

## Hostinger VPS

Run the same commands **in the VPS terminal**, not on your laptop. Use a VPS with Docker and persistent storage, not shared website hosting. The VPS is a paid service. Keep port 8765 private and follow the HTTPS steps below.

## Docker Compose alternative

Instead of `docker run`, save [compose.yaml](https://raw.githubusercontent.com/jaburges/Toodle-Do/main/compose.yaml) in its own folder. In that directory run:

```sh
(umask 077; set -C; printf 'TOODLE_TOKEN=%s\nTOODLE_TZ=UTC\n' "$(openssl rand -hex 32)" > .env)
docker compose config --quiet
docker compose up -d --pull always --wait
curl -fsS http://127.0.0.1:8765/health
```

Keep `.env` private. Compose prefixes its volume with the project name, so don't switch between installation methods or rename the project without migrating data. **Do not run `docker compose down -v`**: it removes the volume.

## Connect another device over HTTPS

Both installation methods bind only to the host's loopback address. On the same machine you can use `http://127.0.0.1:8765`. For a phone, a cloud agent or a second computer:

1. Choose a hostname you control and point it at the proxy. Restrict access to your trusted network where possible. Don't publish port 8765 directly.
2. Configure a trusted HTTPS reverse proxy on the host. For example, if you already run [Caddy](https://caddyserver.com/docs/quick-starts/reverse-proxy) directly on that host, add a site block with your actual hostname:

   ```caddyfile
   tasks.example.org {
       reverse_proxy 127.0.0.1:8765
   }
   ```

   This example forwards the entire service, including MCP. Limit the routes and clients to those you need. A separate container's loopback is **not** the host. Keep paths, query strings, `Authorization`, `If-Match` and `Idempotency-Key` intact.
3. Edit `toodle.env` (Docker) or `.env` (Compose). Set `TOODLE_TZ` to your IANA time zone. For remote agents add `TOODLE_MCP_HOSTS=tasks.example.org` with the actual forwarded host, including a non-standard port if present. [Recreate the container](Server-care#update) to apply changes.
4. Check `https://tasks.example.org/health` from the other device. [Connect the app](Human-instructions#connect-a-server) with the root URL. Only [agent clients](Connect-an-agent) append `/mcp`.

Next: [Backups and upgrades](Server-care) · [Unraid](Unraid) · [Home Assistant](Home-Assistant) · [Developer builds](https://github.com/jaburges/Toodle-Do/blob/main/docs/hosting.md#advanced-build-from-source)
