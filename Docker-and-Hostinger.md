[Home](Home) / For people / Install a server

## Choose where Docker runs

- **At home:** use a computer with persistent local storage. It must be on when agents need it.
- **In the cloud:** use a **Hostinger VPS** with Docker Engine and Compose v2, not a shared website plan. A VPS is a separate paid service. Use its terminal and a persistent disk. You manage operating system updates, HTTPS and backups. The steps below run **on the VPS**, not on your laptop.

This runs one personal server. It is not a multi-user service. For other installation paths see [Unraid](Unraid) or [Home Assistant](Home-Assistant).

## Build the public source

Use a POSIX shell with Git, OpenSSL, curl and Docker Compose v2. Start in a fresh directory. No registry account is needed.

```sh
git clone https://github.com/jaburges/Toodle-Do.git
cd Toodle-Do
(umask 077; set -C; printf 'TOODLE_TOKEN=%s\nTOODLE_TZ=UTC\n' "$(openssl rand -hex 32)" > .env)
```

Save the generated owner token from `.env` in a password manager. Keep the file private. Don't regenerate it on restart. If `.env` already exists, stop and check the existing setup. Change `TOODLE_TZ` to an IANA zone such as `America/Los_Angeles`. If using an agent with a proxy, add `TOODLE_MCP_HOSTS=tasks.example.org` using your own hostname.

```sh
docker compose config --quiet
docker compose up -d --build --wait
curl -fsS http://127.0.0.1:8765/health
```

Expect `{"status":"ok"}`. This checks the service, not authentication or remote connectivity. The API has no web dashboard. SQLite lives in the `toodle-data` volume under `/data`. Keep the project name stable so updates reuse it. **Do not run `docker compose down -v`**: it removes the volume.

## Connect another device over HTTPS

Compose binds only to the host's loopback address. On the same machine you can use `http://127.0.0.1:8765`. For a phone, a cloud agent or a second computer:

1. Choose a hostname you control and point it at the proxy. Restrict access to your trusted network where possible. Don't publish port 8765 directly.
2. Configure a trusted HTTPS reverse proxy on the host. For example, if you already run [Caddy](https://caddyserver.com/docs/quick-starts/reverse-proxy) directly on that host, add a site block with your actual hostname:

   ```caddyfile
   tasks.example.org {
       reverse_proxy 127.0.0.1:8765
   }
   ```

   This example forwards the entire service, including MCP. Limit the routes and clients to those you need. A separate container's loopback is **not** the host. Keep paths, query strings, `Authorization`, `If-Match` and `Idempotency-Key` intact.
3. For remote MCP, the server's `TOODLE_MCP_HOSTS` must match the forwarded host, including a non-standard port if present. Apply `.env` changes with `docker compose up -d --wait`.
4. Check `https://tasks.example.org/health` from the other device. [Connect the app](Human-instructions#connect-a-server) with the root URL. Only [agent clients](Connect-an-agent) append `/mcp`.

Next: [back up, upgrade or diagnose a connection](Server-care) · [Hosting reference](https://github.com/jaburges/Toodle-Do/blob/main/docs/hosting.md)
