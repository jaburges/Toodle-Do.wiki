[Home](Home) / For people / Server care

## Back up before an update

1. Sync the devices, then stop the server so it is no longer writing. Keep the running version, settings and owner token separately.
2. Copy the **entire** data directory, including any SQLite WAL and SHM files, into protected storage. For Compose use `docker compose stop`, then `docker compose cp -a toodle-do:/data/. /path/to/new-backup/` with an empty destination. On Unraid copy the full appdata folder. For Home Assistant OS, make an encrypted backup including the stopped app.
3. Restart the current service if not updating immediately. Test a restore in isolation with outbound notifications disabled, using a new empty volume and the original version. Preserve ownership `10001:10001` for the database. On Home Assistant OS use Supervisor to restore the matching app backup.
4. Verify `/health`, list names, completed items and agent access. Never run two schedulers against one database. Ordinary backups can contain readable task data; the Apple vault has a separate recovery process.

## Update

- **Docker:** run `docker pull ghcr.io/jaburges/toodle-do:latest`. Stop and back up the old container's data. After confirming you have `toodle.env` and the named volume, run `docker rm toodle-do` on the stopped container. Repeat only the [docker run command](Docker-and-Hostinger#run-with-docker) from the same directory. Keep the same named volume and owner token.
- **Compose:** from the original project directory with the [current Compose file](https://github.com/jaburges/Toodle-Do/blob/main/compose.yaml), run `docker compose up -d --pull always --wait` after backing up. Keep the existing `.env`, project name and volume. Don't remove volumes.
- **Unraid:** [registry updates or local rebuilds](Unraid) depend on how you installed.
- **Home Assistant:** [rebuild the local app](Home-Assistant) when updating the backend. Updating HACS only updates the connector.

## Troubleshoot

- **Health check fails on the host:** check `docker compose ps`, then inspect local service logs for a port conflict, missing owner token or unwritable data directory. Keep logs private. A missing dashboard at `/` isn't a failed health check.
- **Host works, iPhone fails:** test `https://your-host/health` on the phone. Check trusted certificates, proxy routing and [the base URL](Docker-and-Hostinger#connect-another-device-over-https). Don't expose the HTTP port or disable certificate checks.
- **Health works but sync fails:** verify the server root and owner token. Check that the proxy forwards the authorization and concurrency headers. Don't discard pending edits or switch servers as a first step.
- **Agent connection fails:** use the exact `/mcp` path and an enabled agent token, not the owner token. Verify Streamable HTTP, the forwarded host and `TOODLE_MCP_HOSTS`. If tools appear but edits fail, check `whoami` and the requested role.
- **A suggestion won't apply:** refresh the affected tasks and compare versions. Dismiss stale proposals and request a fresh one.
- **No Home Assistant tasks:** confirm the integration has selected lists and an active credential, then allow a polling interval. Installing the add-on alone doesn't add entities.
- **Missed or duplicate alerts:** check the reminder time, device permissions, server time zone and quiet hours. Open the app to refresh device schedules or apply widget actions. Check for a linked Reminders copy and duplicate webhook delivery.

If you need help, [open an issue](https://github.com/jaburges/Toodle-Do/issues) with the platform, version, install method, reproducible steps and sanitized error. Never attach `.env`, tokens, real task archives or private backups.
