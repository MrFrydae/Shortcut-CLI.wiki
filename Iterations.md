Use an iteration to schedule work for a date range. A story can belong to an iteration and an epic at the same time. The epic tracks scope while the iteration tracks when the team plans to do the work.

## Review the current plan

```sh
shortcut iteration list --state started
shortcut iteration list --state unstarted
shortcut iteration get --id 31
shortcut iteration stories --id 31 --desc
```

States are `started`, `unstarted`, and `done`. The filter is case-insensitive. Several teams can have active iterations. Look up the ID before making changes. `iteration list --state started --quiet` prints only matching IDs.

## Preview a new iteration

```sh
shortcut iteration create --name "Passkeys pilot" \
  --start-date 2027-01-11 --end-date 2027-01-22 \
  --description "Ship to the internal pilot group" --dry-run
```

Creation requires the name and both dates unless you use `shortcut iteration create -i`. Use calendar dates in `YYYY-MM-DD` form. Supply `--group-ids` as comma-separated group UUIDs. Use `--followers` for member mentions or UUIDs and `--labels` for names.

## Move work into the iteration

```sh
shortcut story update --id 482 --iteration-id 31 --unless-state "Done" --dry-run
shortcut iteration update --id 31 --end-date 2027-01-29 --dry-run
```

The first command changes the story's assignment. The second changes the iteration's schedule for the team. After a real move, check `shortcut iteration stories --id 31` or inspect `iteration_id` with `shortcut story get --id 482 --json`.

## Review the previous cycle

```sh
shortcut iteration list --state done
shortcut iteration stories --id 30
```

The stories view is designed for reading. For a machine-readable story record, use `story get --json`. Use [search](https://github.com/MrFrydae/Shortcut-CLI/wiki/Search-and-Pagination) to find an iteration by name.

[Team UUIDs](https://github.com/MrFrydae/Shortcut-CLI/wiki/Workspace-Directory) · [Epics and objectives](https://github.com/MrFrydae/Shortcut-CLI/wiki/Epics-and-Objectives) · [Story updates](https://github.com/MrFrydae/Shortcut-CLI/wiki/Stories)
