When an update needs an ID, start with the lookup for that particular resource. The same number can refer to different things depending on the flag.

| Resource | Discover | Use the result with |
| --- | --- | --- |
| Person | `shortcut member --list --active` | `--owner`, `--add-owner`, `--requested-by` |
| Team | `shortcut group list` | `--group-id`, or group UUIDs for `iteration create --group-ids` |
| Workflow | `shortcut workflow --list` | `workflow --id` to list states |
| Story state | `shortcut workflow --id 123` | `story create --state` or `story update --state` |
| Custom field | `shortcut custom-field list` | `custom-field get --id` or `--custom-field "Name=Value"` |
| Project | `shortcut project list` | `project stories --id` or `story list --project-id` |

## People and teams

```sh
shortcut member --list --active --role member
shortcut member --id @alex --json
shortcut group list --archived
shortcut group get --id @web
shortcut group stories --id @web --limit 25 --offset 0 --desc
```

The member roles are `admin`, `member`, `owner`, and `observer`. A mention starts with `@`. Member and group lookups also accept UUIDs. For an exact team ID use `shortcut group get --id @web --quiet`.

For the next team story batch keep `--limit 25` and increase `--offset` to 25. Search uses [cursor pagination](https://github.com/MrFrydae/Shortcut-CLI/wiki/Search-and-Pagination) instead.

On v0.0.25, `group list --json` returns the API records including archived entries. Filter the JSON explicitly when building an active-team report.

## Workflow names that occur more than once

```sh
shortcut workflow --list
shortcut workflow --id 123
shortcut story update --id 482 --state 500001 --dry-run
```

If two workflows contain “In Progress”, look up the correct workflow, then pass the numeric **state ID** from its table. For an existing story, `shortcut story get --id 482` shows both IDs.

## Labels, categories, and fields

Labels identify related work. Categories organize objectives. Custom fields hold workspace-defined values on stories.

```sh
shortcut label list --desc
shortcut label stories --id 15
shortcut label epics --id 15
shortcut category list
shortcut category objectives --id 8 --desc
shortcut custom-field list
```

The custom field commands are read-only. Preview setting a value on a story with the field and value names used in your workspace.

```sh
shortcut story update --id 482 --custom-field "Priority=High" --dry-run
```

Repeat `--custom-field` for multiple assignments. Inspect `shortcut story get --id 482 --json` after applying to verify the IDs and resolved name.

## Shortcut projects

```sh
shortcut project list --archived
shortcut project get --id 7
shortcut project stories --id 7 --desc
```

A Shortcut project has a numeric ID. Creating one requires a numeric `--team-id`. Group UUIDs are a different identifier type. For local login and cache paths, see [project registrations](https://github.com/MrFrydae/Shortcut-CLI/wiki/Authentication-and-Projects).

[All workspace commands](https://github.com/MrFrydae/Shortcut-CLI/wiki/Command-Reference#workspace) · [Story guide](https://github.com/MrFrydae/Shortcut-CLI/wiki/Stories)
