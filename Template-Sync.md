Use `template sync` when you expect to revise the same set of Shortcut records. Start with sync on the first application. A previous `template run` leaves no mapping for sync to reuse.

> **Important for v0.0.25** · A sync dry run can save placeholder IDs or replace real IDs in a state file. Keep previews away from your live state. [PR #74](https://github.com/MrFrydae/Shortcut-CLI/pull/74) fixes this behavior.

## What gets tracked

A real sync writes `<template>.state.json` by default. For example, `rollout.shortcut.yml` gets `rollout.shortcut.yml.state.json`. A custom `--state` path lets you manage the location explicitly.

| Template change | Next sync |
| --- | --- |
| New `create` alias | Create the resource and remember its ID. |
| Same alias, revised fields | Send an update to the saved ID. A sync can submit an update even when field values look unchanged. |
| New repeat `key` | Create a new entry under that alias. |
| Existing repeat `key` | Update that entry's saved ID. |
| Removed alias or key | Report an orphan. `--prune` requests deletion of the orphan. |
| Explicit `update` or `delete` | Execute the specified operation again. |
| `comment`, `link`, `unlink`, `check`, `uncheck` | Track the action and its position in the operation list. Reordering can change which actions are skipped. |

Give every create an `alias`. Give every repeat entry and inline task a unique string `key` within its list. Changing an alias or key changes identity. To rename a story, edit `name` and keep its key.

## Preview safely on v0.0.25

Use the [rollout example](https://github.com/MrFrydae/Shortcut-CLI/wiki/Template-Language#create-an-epic-and-two-stories). From the directory containing the file, run this Bash block. It copies any real state to a fresh temporary directory, previews against the disposable copy, and removes that copy on exit.

```bash
(
  set -euo pipefail
  template=rollout.shortcut.yml
  state="$template.state.json"
  scratch=$(mktemp -d)
  trap 'rm -rf "$scratch"' EXIT
  if [ -f "$state" ]; then
    cp "$state" "$scratch/preview.json"
  fi
  shortcut template sync "$template" --state "$scratch/preview.json" --dry-run
)
```

If your live sync uses `--state`, change the `state=` assignment to its exact path. Match any `--var` overrides in the preview and live invocation. New records have synthetic IDs. On the release build, later references to existing resources can also display placeholders in the preview.

## Apply and verify

**Live write.** After reviewing the target workspace, template, and state path, run this in human-readable mode. The prompt shows the planned actions.

```sh
shortcut template sync rollout.shortcut.yml
```

Inspect the saved alias mapping after the run. The following command needs `jq`.

```sh
jq '.resources | keys' rollout.shortcut.yml.state.json
```

Read a resulting record back with `epic get` or `story get`. Keep the state file with the project in durable, access-controlled storage. Use a separate file per workspace and avoid two jobs updating the same file at once.

## Resolve drift or a failed sync

1. Stop writers and back up the current state before attempting recovery.
2. Compare saved IDs with the actual records. If a release dry run wrote placeholder IDs, restore a known-good state copy and confirm its targets.
3. Check for partial success. Sync saves progress incrementally. Losing the file and starting fresh can create duplicates.
4. Preview against a copy before applying again. If you intend to prune, include `--prune` in that isolated preview and inspect every orphan.

`--prune` can delete live resources. It is separate from explicit delete operations in the template. A preview file is never a substitute for the state created by an actual sync.

## Preview build behavior

The build in [PR #74](https://github.com/MrFrydae/Shortcut-CLI/pull/74) keeps dry-run changes in memory. It reuses stored IDs when previewing updates, and it leaves both new and existing state paths untouched. For the released CLI, keep using the disposable-copy procedure above.

[Template language](https://github.com/MrFrydae/Shortcut-CLI/wiki/Template-Language) · [CI practices](https://github.com/MrFrydae/Shortcut-CLI/wiki/CI-and-Automation) · [Troubleshooting](https://github.com/MrFrydae/Shortcut-CLI/wiki/Troubleshooting)
