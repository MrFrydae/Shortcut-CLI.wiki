A story is a unit of work with a numeric ID. This guide follows bug `482`, “Fix the login redirect”. Substitute a story from your workspace. All API writes below are previews.

## Find and inspect a story

```sh
shortcut story list --limit 10
shortcut story list --story-type bug --owner @alex --state "In Progress"
shortcut story list --epic-id 73 --label "auth" --desc
shortcut story get --id 482
shortcut story history --id 482 --limit 5
```

`list` defaults to 25 rows. It also accepts `--project-id`. For text queries and successive pages, use [search](https://github.com/MrFrydae/Shortcut-CLI/wiki/Search-and-Pagination). The list's label filter is singular, `--label`. Creation and update take `--labels`.

To produce a compact work queue, pick fields supported by `story list`.

```sh
shortcut story list --format '{id}  {story_type}  {workflow_state_id}  {name}'
```

Use `story get --json` for descriptions, owner IDs, pull requests, links, and custom fields. See [story output](https://github.com/MrFrydae/Shortcut-CLI/wiki/Output-and-Scripting#story-json).

## Create a story

For a guided session run `shortcut story create -i`. From a script, supply the name and any known fields.

```sh
shortcut story create --name "Fix the login redirect" --story-type bug \
  --description "After signing in, return to the requested page." \
  --epic-id 73 --estimate 2 --labels "auth,web" --dry-run
```

The accepted types are `feature`, `bug`, and `chore`. Omitting `--state` can trigger a lookup of the default workflow state, even in a preview. Use `shortcut workflow --list` followed by `shortcut workflow --id 123` to find a specific state. A workflow ID and a workflow **state** ID are different.

| What to assign | Example |
| --- | --- |
| Owner or team | `--owner @alex,@sam` and `--group-id @web` |
| Planning period | `--iteration-id 31` |
| Parent story | `--parent-story-id 480` where sub-tasks are enabled |
| Custom values | `--custom-field "Priority=High" --custom-field "Area=Web"` |

Check the [workspace directory](https://github.com/MrFrydae/Shortcut-CLI/wiki/Workspace-Directory) for the values your team uses.

## Update without losing context

```sh
shortcut story update --id 482 --estimate 3 --dry-run
shortcut story update --id 482 --add-owner @sam --dry-run
shortcut story update --id 482 --state "In Progress" \
  --unless-state "Ready to Deploy,Done" --dry-run
```

- `--owner` replaces the full owner list. `--add-owner` preserves existing owners and avoids duplicate IDs. Choose one.
- `--unless-state` checks the current state first. A match skips the update and returns success. JSON includes `skipped: true`, `current_state`, and `reason`. Quiet mode emits no ID on a skip.
- Guards and appends read the current record before writing. Another edit can happen between those requests. Check `story history` if results surprise you.

## Edit a long description

```sh
shortcut story update --id 482 --description-file reproduction.md --dry-run
shortcut story update --id 482 --append-description-file qa.md --dry-run
printf '%s\n' "Verified in Safari" |
  shortcut story update --id 482 --append-description-file - --dry-run
```

Use `--description` or `--description-file` for a replacement. Use `--append-description` or `--append-description-file` to add a paragraph. A single dash reads stdin for either file flag.

## Verify a change

Remove `--dry-run` from the specific operation you intend. Read it back with `shortcut story get --id 482`. For scripts, a successful `story create` or `story update` with `--json` returns the resulting story. Check for a guarded skip first.

For permanent removal, `story delete` requires `--id` and `--confirm`. Check the ID and consider moving the story to a terminal state if its history is still useful.

**Continue** · [Tasks and dependencies](https://github.com/MrFrydae/Shortcut-CLI/wiki/Tasks-Comments-and-Links) · [Git integration](https://github.com/MrFrydae/Shortcut-CLI/wiki/Git-Integration) · [Attachments](https://github.com/MrFrydae/Shortcut-CLI/wiki/Files-and-Attachments)
