> **Preview** · This page covers [PR #74](https://github.com/MrFrydae/Shortcut-CLI/pull/74). The v0.0.25 release lacks `health` and `--size`. Use the [upgrade guide](https://github.com/MrFrydae/Shortcut-CLI/wiki/Upgrading#try-the-preview-without-replacing-your-install) to run the preview build. The examples assume `shortcut` points to that build.

**Size** estimates how much effort an epic takes. **Health** records how delivery is going. A large epic can be on track, and a small epic can be blocked.

## Estimate effort

```sh
shortcut epic create --name "Roll out passkeys" --size medium --dry-run
shortcut epic update --id 73 --size large --dry-run
shortcut epic list --format '{id}  {size}  {name}'
shortcut epic get --id 73 --json
```

Choose `small`, `medium`, `large`, or `xlarge`. The interactive wizard (`epic create -i`) also offers these sizes. A missing size can appear as an empty column.

## Read the latest update and history

Use exactly one numeric target, `--epic-id` or `--objective-id`. History is newest first.

```sh
shortcut health get --epic-id 73
shortcut health history --epic-id 73 --format '{created_at}  {status}  {text}'
shortcut health history --objective-id 12 --json
```

## Report a new risk

```sh
shortcut health create --epic-id 73 --status "At Risk" \
  --text "Waiting for review" --dry-run
```

```text
[dry-run] POST /api/v3/epics/73/health
{
  "status": "At Risk",
  "text": "Waiting for review"
}
```

Use the exact spelling `"On Track"`, `"At Risk"`, `"Off Track"`, or `"No Health"`. The note is optional. Each real `create` adds a history entry. For example, a later recovery to `"On Track"` belongs in a new entry so the history preserves the earlier risk.

## Correct an earlier note

An edit needs the **health record UUID**. Use `get` for the latest entry or `history` to locate an older one. Review the record before editing.

```sh
health_uuid=$(shortcut health get --epic-id 73 --quiet) &&
  if [ -n "$health_uuid" ]; then
    shortcut health update --id "$health_uuid" --text "Review scheduled" --dry-run
  fi
```

Pass `--text`, `--status`, or both. Omitted values stay unchanged. If `get --json` returns a null ID, there is no record to edit. Quiet mode prints nothing in that case. Use `create` for the first entry.

[Plan an epic](https://github.com/MrFrydae/Shortcut-CLI/wiki/Epics-and-Objectives) · [Health flags](https://github.com/MrFrydae/Shortcut-CLI/wiki/Command-Reference#health-preview) · [Shortcut API](https://developer.shortcut.com/api/rest/v3)
