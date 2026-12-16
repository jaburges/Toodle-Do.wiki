[Home](Home) / For people / Install a server

## Choose where Docker runs

- **At home:** use a computer with persistent local storage. It must be on when agents need it.
- **In the cloud:** use a **Hostinger VPS** with Docker Engine and Compose v2, not a shared website plan. A VPS is a separate paid service. Use its terminal and a persistent disk. You manage operating system updates, HTTPS and backups. The steps below run **on the VPS**, not on your laptop.

This runs one personal server. It is not a multi-user service. For other installation paths see [Unraid](Unraid) or [Home Assistant](Home-Assistant).

## Run with Docker

Use the [public image](https://github.com/users/jaburges/packages/container/package/toodle-do) on Linux AMD64 or ARM64. No Git, GitHub login or build tools required. For a **new installation**, open a POSIX shell with Docker and OpenSSL in a private directory. Already have a server? [Update it in place](Server-care#update).

```sh
docker pull ghcr.io/jaburges/toodle-do:latest &&
(umask 077; set -C; printf 'TOODLE_TOKEN=%s\nTOODLE_TZ=UTC\n' "$(openssl rand -hex 32)" > toodle.env) &&
docker run -d --name toodle-do --restart unless-stopped \
  --env-file toodle.env -v toodle-data:/data \
  -p 127.0.0.1:8765:8765 --cap-drop ALL --security-opt no-new-privileges \
  ghcr.io/jaburges/toodle-do:latest
```

Save `TOODLE_TOKEN` from `toodle.env` in a password manager. Keep the file private. The command won't overwrite an existing file. To reuse it, repeat **only** the `docker run` portion after removing the stopped container. Don't regenerate the token on restart.

After startup run `curl -fsS http://127.0.0.1:8765/health`. Expect `{"status":"ok"}`. This checks the service, not authentication or remote connectivity. The API has no web dashboard. SQLite lives in the named `toodle-data` volume mounted at `/data`.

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

Next: [back up, upgrade or diagnose a connection](Server-care) · [Hosting reference](https://github.com/jaburges/Toodle-Do/blob/main/docs/hosting.md)

## Build the public source

Optional for developers only. See [advanced local builds](https://github.com/jaburges/Toodle-Do/blob/main/docs/hosting.md#advanced-build-from-source) to run a modified backend without pulling the release.
