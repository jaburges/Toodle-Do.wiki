[Home](Home) / For people / Bring your lists

Microsoft [announced](https://support.microsoft.com/en-us/planner/to-do-to-planner) that the **Microsoft To Do apps retire June 30, 2027** for personal and work or school accounts. The service and APIs have separate timelines. This isn't a data deletion date. Plan your move while you can compare the originals.

Toodle-Do's importer is **one-way and insert-only**. It doesn't modify your Microsoft account or continuously sync. Attachments stay in the local archive. Review unsupported features, especially recurrence, sharing and assignments, rather than assuming they transferred.

## Try a sample first

Use Python 3.11+ from the [repository root](Human-instructions#start-with-one-device):

```sh
python3 -m migration preview migration/tests/fixtures/example.json
```

This needs no account or server. A missing attachment and unsupported repeat rule are deliberate examples.

## Capture one account

Use a Microsoft public client app registration for the correct account type, enable **Allow public client flows**, and grant only Microsoft Graph **delegated `Tasks.Read`**. No client secret is needed. Get approval before exporting work data. Keep personal and work archives separate.

Run these commands in one POSIX shell. Put the archive directory on encrypted storage outside the repository. Archives, journals and reports contain **plaintext personal data**.

```sh
python3 -m venv migration/.venv
. migration/.venv/bin/activate
python -m pip install -r migration/requirements.txt
export MS_CLIENT_ID='<your public application ID>'
umask 077
P="$HOME/toodle-private"
mkdir -p "$P"
python -m migration capture "$P/personal.json" --account personal > "$P/personal-preview.json"
python -m migration preview "$P/personal.json"
```

Follow Microsoft's sign-in prompt. For work or school use `--account work` and distinct filenames. Avoid editing lists during capture. Compare list, open and completed counts, dates, time zones, steps and attachment warnings. Preserve the original archive.

## Compare, then import

[Back up the destination](Server-care). Supply the server owner token as `TOODLE_TOKEN` in the shell using your secret manager. Compose's `.env` is **not** automatically exported to the importer. Replace the example URL with the server root.

```sh
S=https://tasks.example.org
python -m migration import "$P/personal.json" --server "$S"
```

Without `--apply` this reads the destination but writes nothing to it. Existing IDs are skipped, not overwritten. Matching list names don't merge. Resolve flagged moves and unexpected differences before proceeding.

When satisfied, apply once with a **new** journal, then compare again:

```sh
python -m migration import "$P/personal.json" --server "$S" --apply --journal "$P/run-1.jsonl"
python -m migration import "$P/personal.json" --server "$S"
```

Review `reconciled`, counts, differing fields and extra task IDs. Open the app and sync. Spot-check reminders and recurring tasks. After an interruption, compare first and use a new journal for missing items. Keep every journal.

## If something went wrong

Preview a guarded undo with `python -m migration undo "$P/run-1.jsonl" --server "$S"`. Read the [undo limitations](https://github.com/jaburges/Toodle-Do/blob/main/migration/README.md#undo) before adding `--apply`: it deletes only eligible unchanged creations, and deleted IDs remain reserved. Practice on a disposable server rather than using undo as a reset.
