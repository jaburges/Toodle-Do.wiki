# Toodle-Do

A personal task list you can share with an AI agent **without giving it the last word**. Ask it to turn a note into a checklist, review its proposal on your phone, then approve just that proposal. Or keep everything offline and use the apps on their own.

[Human instructions](Human-instructions) · [AI agent instructions](AI-agent-instructions) · [Moving from Microsoft To Do](Microsoft-To-Do) · [Source code](https://github.com/jaburges/Toodle-Do)

![Toodle-Do on iPhone: Today, reviewing an agent proposal, a checklist and the evening view. Sample data.](https://raw.githubusercontent.com/jaburges/Toodle-Do/main/docs/daybreak.png)

## For people

1. [Run the iPhone, Mac or Windows app](Human-instructions). Try a task, a widget or a reminder. No server is needed for offline use.
2. To sync devices or connect agents, choose **one** server: [Docker or a Hostinger VPS](Docker-and-Hostinger), [Unraid](Unraid) or the [Home Assistant OS add-on](Home-Assistant). Already have one? [Connect Home Assistant with HACS](Home-Assistant#connect-with-hacs) instead of starting another server.
3. [Preview a Microsoft To Do import](Microsoft-To-Do) before moving real data.
4. [Invite an AI agent](Connect-an-agent) and choose what it can do. [Back up and troubleshoot](Server-care) before an upgrade.

## For agents and automation authors

Start with the [agent operating instructions](AI-agent-instructions). They cover permission checks, MCP tool calls, proposals, retries, custom fields and scheduled follow-up. The owner sets up access separately. **Never request an owner token in chat.**

## What is free?

The [Apache-2.0 source](https://github.com/jaburges/Toodle-Do/blob/main/LICENSE) has no Toodle-Do subscription fee. You provide your devices and, if needed, a single-owner server. Hardware, commercial hosting, signing, domains and AI providers can have their own costs. This wiki is documentation, not a hosted account or web dashboard. [Run the public Docker image](Docker-and-Hostinger#run-with-docker) without a GitHub login or source build.
