Plan from the outcome down. An **objective** describes a goal. An **epic** groups the work that moves it forward. A **story** is an individual piece of that work. Here the team wants fewer failed sign-ins and plans to roll out passkeys.

## Find the objective

```sh
shortcut objective list
shortcut objective get --id 12
shortcut objective epics --id 12 --desc
```

If no existing objective fits, preview a new one. Choose `"to do"`, `"in progress"`, or `"done"`. Categories are comma-separated names.

```sh
shortcut objective create --name "Reduce failed sign-ins" \
  --categories "Reliability" --state "in progress" --dry-run
```

A preview has no new ID. After a real creation, use the returned number in the epic command. The examples use `12`.

## Set up an epic

```sh
shortcut epic create --name "Roll out passkeys" --objective-ids 12 \
  --deadline "2027-02-01T17:00:00Z" --dry-run
shortcut epic list --desc
shortcut epic get --id 73
```

Use `shortcut epic create -i` for guided creation. Deadlines use RFC 3339 timestamps including a timezone. Epic state names belong to the epic workflow. Use a name or the numeric epic state ID.

| Setting | Create | Update |
| --- | --- | --- |
| State | `--state` | `--epic-state-id` |
| Owners | `--owners` | `--owner` to replace, `--add-owner` to append |
| Followers | `--followers` | `--follower` |
| Objective membership | `--objective-ids` | `--objective-ids` |
| Team assignment | `--group-id` | Unavailable on v0.0.25 |

## Assign and review stories

```sh
shortcut story update --id 482 --epic-id 73 --dry-run
shortcut story list --epic-id 73 --limit 50
shortcut epic update --id 73 --add-owner @alex --unless-state "Done" --dry-run
shortcut epic docs --id 73
```

When changing a list of associations, inspect the current membership and include all IDs you intend to keep. Use [documents](https://github.com/MrFrydae/Shortcut-CLI/wiki/Documents) for durable plans and [epic comments](https://github.com/MrFrydae/Shortcut-CLI/wiki/Tasks-Comments-and-Links#leave-a-handoff) for short updates.

## Finish or archive

```sh
shortcut objective update --id 12 --state done --dry-run
shortcut epic update --id 73 --archived true --dry-run
```

Archiving and completion are separate decisions. Check the target and any remaining stories before applying either. On v0.0.25, `epic list --json` exposes ID and name, and `epic get --json` also includes description and epic state ID.

**Preview** · [Epic sizing and health reports](https://github.com/MrFrydae/Shortcut-CLI/wiki/Health-and-Sizing) add effort estimates and a status timeline in [PR #74](https://github.com/MrFrydae/Shortcut-CLI/pull/74).
