[Home](Home) / For people / Install on Unraid

Enable Docker in Unraid and keep `appdata` on persistent local storage. Choose **one** image source.

## Public source build

1. Download the [source ZIP](https://github.com/jaburges/Toodle-Do/archive/refs/heads/main.zip) or clone the repository. Place the extracted project on the server. In the Unraid terminal, from the project root:

   ```sh
   docker build -t toodle-do:local ./backend
   ```

2. Follow the template steps below. Change **Repository** to `toodle-do:local` **before** applying. If your Docker Manager insists on pulling a registry image, use [Compose](Docker-and-Hostinger) with a Compose installation instead.
3. For updates, back up first, rebuild from the new source and recreate the container with the saved settings. Local builds don't receive registry updates.

## Private prebuilt image

Only accounts granted access to the [GHCR package](https://github.com/users/jaburges/packages/container/package/toodle-do) can pull it. The public source repository does not grant package access. Use the [private image instructions](https://github.com/jaburges/Toodle-Do/blob/main/unraid/README.md) to sign in to Docker on Unraid with package read access, then verify `docker pull ghcr.io/jaburges/toodle-do:latest`. Keep the registry credential out of the template.

## Install the template

1. From the project root, run `bash unraid/install.sh` as root in the Unraid terminal. Alternatively, extract the `Toodle-Do-Unraid` artifact from a [successful package build](https://github.com/jaburges/Toodle-Do/actions/workflows/backend-image.yml) into its own folder and run `bash install.sh` there. This installs the template and logo and prepares `/mnt/user/appdata/toodle-do` for UID/GID `10001:10001` if missing.
2. In **Docker → Add Container → User templates → Toodle-Do**, set the repository for your chosen path. Keep the persistent mapping to `/data`. Set your time zone and a separate **Owner token** generated with `openssl rand -hex 32`. Save it securely. Unraid stores the value in the saved template; protect your flash drive and backups.
3. Click **Apply** and optionally enable **Autostart**. On the host run `curl -fsS http://127.0.0.1:8765/health`. Expect `{"status":"ok"}`.
4. For other devices, [configure HTTPS](Docker-and-Hostinger#connect-another-device-over-https). For agents, set **MCP proxy hosts** under Advanced, then [invite the agent](Connect-an-agent).

With private package access, keep `ghcr.io/jaburges/toodle-do:latest` and use **Docker → Check for Updates → Update**. If unavailable after a reboot, check the registry login. Stop and back up the full appdata folder before updating. Keep the same data path and owner token.
