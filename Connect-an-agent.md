[Home](Home) / For people / Agent settings

Try this first: **“Find open conference tasks in Work. Suggest a packing checklist, but don't change my deadlines or edit anything directly.”**

## Can my agent connect?

Toodle-Do exposes the Model Context Protocol (MCP). For **GrokBot, Duet, Dots, Muse, OpenClaw, Autopilots** or another assistant, check the exact client or adapter for **Streamable HTTP**, support for a Bearer authorization header on every request and network access to your server. These are examples of agents to evaluate, not a list of tested native integrations. A local-only or OAuth-only client needs a compatible adapter.

## Invite one agent

1. [Connect the app](Human-instructions#connect-a-server) to your server as its owner. On Apple open **Profile → General settings → AI agents**. Create a separate named credential per agent, such as “Morning planner”.
2. Choose the least access that works. **Read** can see all ordinary lists. **Suggest** can also submit proposals for review. **Write** can edit directly. Keep the additional deletion and field-definition permissions off unless needed. These are account-wide permissions, not per task or per list.
3. Save the new token when shown. Put it in the client's secret store, never in a prompt, task, URL or public config. Don't give an agent the owner token or a vault recovery code.
4. Select Streamable HTTP, set the URL to `https://tasks.example.org/mcp` with your actual hostname and no trailing slash, and configure `Authorization: Bearer <agent-token>` from the secret store. Use `http://127.0.0.1:8765/mcp` only when the client runs on the same host. Behind a proxy, [configure the allowed host](Docker-and-Hostinger#connect-another-device-over-https).
5. Ask the agent to run `whoami`, then `list_lists`. Confirm its name and role. Share the [AI agent instructions](AI-agent-instructions), which contain no credentials.

## Review a proposal

Give the agent **Suggest** access and try the example above. Open **Review suggestions** in General settings, or **Review Proposals** in MCP Agents. Compare the actual operations with the summary. Approval applies **the entire batch as you**, including any proposed deletions or field definitions. Dismiss unwanted changes and request a smaller proposal. A pending proposal has not edited your lists.

If a task changes before approval, a stale proposal won't apply. Dismiss it, then ask for a fresh proposal based on current tasks. To stop future access, set the agent to **Off** or revoke its token permanently. Changing the owner token alone doesn't revoke agents.

## Proactive reminders

For a simple alert, use [app notifications](Human-instructions#widgets-voice-and-alerts). Connecting an MCP client doesn't keep an AI process awake.

For an automated briefing, schedule a read-only agent on your own system, or configure the server's optional `TOODLE_WEBHOOK_URL` for a trusted HTTPS receiver. The webhook can receive **account-wide task titles and metadata independently of agent permissions**. Leave it unset if you don't want that. Set `TOODLE_TZ`, `TOODLE_DAILY_AT`, `TOODLE_QUIET_START` and `TOODLE_QUIET_END` as appropriate and restart the service. Use one notification route to avoid duplicates.

[Event types and delivery behavior](https://github.com/jaburges/Toodle-Do/blob/main/backend/README.md#scheduler-and-recurrence) · [Agent tool examples](MCP-examples) · [Troubleshooting](Server-care)
