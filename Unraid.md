[Home](Home) / For people / Install on Unraid

Enable Docker in Unraid and keep `appdata` on persistent local storage. Use `ghcr.io/jaburges/toodle-do:latest`. Docker Manager can pull the public image without a GitHub login or a local build.

## Install the template

1. Extract the [project ZIP](https://github.com/jaburges/Toodle-Do/archive/refs/heads/main.zip) on Unraid. From its root, run `bash unraid/install.sh` as root in the Unraid terminal. This installs the template and logo and prepares `/mnt/user/appdata/toodle-do` for UID/GID `10001:10001` if missing.
2. In **Docker → Add Container → User templates → Toodle-Do**, leave Repository set to `ghcr.io/jaburges/toodle-do:latest`. Keep the persistent mapping to `/data`. Set your time zone and a separate **Owner token** generated with `openssl rand -hex 32`. Save it securely. Unraid stores the value in the saved template; protect your flash drive and backups.
3. Click **Apply** and optionally enable **Autostart**. On the host run `curl -fsS http://127.0.0.1:8765/health`. Expect `{"status":"ok"}`.
4. For other devices, [configure HTTPS](Docker-and-Hostinger#connect-another-device-over-https). For agents, set **MCP proxy hosts** under Advanced, then [invite the agent](Connect-an-agent).

Stop and back up the full appdata folder before updating. Use **Docker → Check for Updates → Update**. Keep the same data path and owner token. If you previously used a local build, edit Repository to use the public `:latest` image for registry updates.
