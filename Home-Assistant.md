[Home](Home) / For people / Home Assistant

The **add-on** (now called an app) runs the server. The **integration** connects Home Assistant to a server. If you're already running Toodle-Do on Docker, a VPS or Unraid, [skip to the integration](#connect-with-hacs). Two servers would have separate lists and separate reminder schedules.

## Host on Home Assistant OS

Use this local build if you don't have private container access. You'll need Home Assistant OS with Supervisor, a free port 8765 and a computer with Python 3.

1. From a [source checkout](Human-instructions#start-with-one-device) run `python3 add-ons/stage_local.py /tmp/toodle_do`. The destination must not exist. The script collects the app wrapper, backend and dependencies for a local build.
2. Copy the generated directory to the local apps share so the file is `/addons/toodle_do/config.yaml`. Refresh the app store, select **Toodle-Do** under **Local apps** and install. Supervisor needs internet access for the build.
3. Generate a private owner token with `openssl rand -hex 32`, save it securely, set **Configuration → token**, save and start. Check the logs. The server uses Supervisor's time zone and persists data under `/data/db`. There is no ingress page.
4. Home Assistant OS Core can use `http://127.0.0.1:8765`. For a phone or another computer, use [HTTPS with a proxy that can reach the host loopback](Docker-and-Hostinger#connect-another-device-over-https). Don't use the phone's `localhost`.
5. Before upgrading, stop the app and make an encrypted Home Assistant backup including it. Stage the updated source in a new directory, replace only the local app source and rebuild. Don't put a database in the build folder.

## Connect with HACS

Requires Home Assistant Core **2026.12 or later**.

1. In **HACS → Custom repositories**, add `https://github.com/jaburges/Toodle-Do` as **Integration**. Download Toodle-Do and restart Core. Without HACS, copy `custom_components/toodle_do` into `/config/custom_components/toodle_do` and restart instead.
2. [Create a dedicated credential](Connect-an-agent) named Home Assistant. Choose **Read** for display or **Write** to add and complete tasks. Allow deletion only if you need it. The integration calls the REST API, not MCP.
3. Under **Settings → Devices & services → Add integration → Toodle-Do**, enter the **base URL** without `/v1` or `/mcp` and that agent token. Select lists explicitly; the default selection is empty.
4. Open **To-do lists**. Add the resulting `todo` entity to a built-in To-do list dashboard card. To use Assist, explicitly expose a non-sensitive list to it. No special card is required.

## Try it

With write access, use **Developer tools → Actions** with your actual entity ID:

```yaml
action: todo.add_item
target:
  entity_id: todo.shopping
data:
  item: "Pick up lemons"
```

Open Toodle-Do and sync. Complete the item there. Check that Home Assistant's open count drops after the next poll (about 30 seconds).

Selection controls **display**, not permission. The credential can read all ordinary lists. Selected notes and tasks may be visible to other Home Assistant users and backups. If edits fail with a read-only credential, buttons may still be visible. Reconfigure the integration to change selected lists.

[Metadata actions, supported fields and upgrades](https://github.com/jaburges/Toodle-Do/blob/main/docs/hosting.md#home-assistant-integration-core-202612-or-later)
