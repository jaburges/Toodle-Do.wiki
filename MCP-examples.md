[Home](Home) / [AI agent instructions](AI-agent-instructions) / MCP examples

These are **MCP tool arguments**, not REST bodies or whole JSON-RPC messages. Substitute actual IDs, versions and unique operation keys. The examples assume a list with ID `work` and a task with ID `brief`. Run `whoami` and `list_lists` with `{}` first.

## Find an open task

`search_tasks`:

```json
{"listId":"work","query":"launch brief","done":false}
```

Use `get_record` with `{"collection":"tasks","id":"brief"}` to inspect the match. The collections are `tasks`, `lists` and `fields`. Ask before acting on multiple matches.

## Suggest a change for approval

`propose_changes` (assuming the task is at version 2):

```json
{
  "summary": "Prioritize the launch brief without moving its deadline",
  "changes": {
    "operations": [
      {"collection":"tasks","action":"patch","id":"brief","version":2,"data":{"priority":"high"}}
    ]
  },
  "idempotencyKey": "example-proposal-01"
}
```

The server previews 1–50 ordered operations without committing them. Keep proposals small and related. Return the proposal ID; only the owner can approve or dismiss. Check `list_proposals` with `{}` for your pending submissions.

## Create and complete directly

With **Write** access and an explicit request, call `create_task`:

```json
{
  "listId": "work",
  "title": "Pack for the conference",
  "priority": "high",
  "tags": ["travel"],
  "steps": [{"title":"Charge headphones"},{"title":"Pack badge"}],
  "idempotencyKey": "example-pack-01"
}
```

For an existing task, `update_task` can set `done` to `true` to complete or `false` to reopen. This example acts on the **brief**, not the packing task:

```json
{"id":"brief","version":3,"changes":{"done":true},"idempotencyKey":"example-complete-01"}
```

For scheduling, an example `changes` object is `{"dueAt":null,"dueDate":"2027-05-12","remindAt":"2027-05-11T09:00:00-07:00"}`. This clears a previous timed deadline and sets an all-day deadline plus a separate reminder. Priority is `low`, `normal`, `high` or `urgent`; `starred` is separate.

## Attach provider references

Use `list_fields` before introducing a new definition. An existing text field can store a Google Workspace calendar ID, Monday item ID or GitHub reference. With the extra field-definition grant use `create_field` or `update_field` only if needed. For `set_custom_field`, pass `taskId`, `version`, `fieldId`, a string `value` and `idempotencyKey`. A null value removes that entry.

For structured metadata, `put_link` preserves other links:

```json
{
  "taskId":"brief",
  "version":4,
  "link":{
    "provider":"Outlook","account":"Work","containerId":"calendar-1",
    "objectType":"event","objectId":"event-9"
  },
  "idempotencyKey":"example-outlook-01"
}
```

A reference **does not** create a calendar appointment, update an issue or authorize a third-party connection. Never store secrets in task data. `remove_link` uses the same five-part identity. Use `put_step` and `remove_step` for checklist entries.

## Lists and deletion

`create_list` and `update_list` manage names, icons and colors. `delete_record` requires `collection`, `id`, `version`, `idempotencyKey`, Write access and the deletion grant. Only empty lists and unused definitions can be deleted. Deletion reserves the ID and has no undelete. For “finished”, complete the task instead.

[Tool definitions](https://github.com/jaburges/Toodle-Do/blob/main/backend/toodle/tools.py) · [Transport and schema](https://github.com/jaburges/Toodle-Do/blob/main/docs/api.md)
