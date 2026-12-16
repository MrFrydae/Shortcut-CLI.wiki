Use a **task** for a checklist item, a **comment** for a handoff, and a **link** for a relationship between two stories. The examples below use story `482`. Child records have their own IDs.

## Build a checklist

```sh
shortcut story task add --story-id 482 \
  --description "Reproduce the redirect" \
  --description "Verify the return URL in Safari" --dry-run
shortcut story task list --story-id 482
```

Each `--description` produces a separate request. After a real run, look up the created task IDs before editing. If only some requests succeeded, add just the remaining items.

```sh
shortcut story task get --story-id 482 --id 91
shortcut story task check --story-id 482 --id 91 --dry-run
shortcut story task uncheck --story-id 482 --id 91 --dry-run
shortcut story task update --story-id 482 --id 91 \
  --description "Verify in Safari and Firefox" --complete false --dry-run
```

**Deletion warning** · `story task delete` accepts `--story-id` and `--id` and executes without `--confirm`. To correct a mistaken check mark, use `uncheck`.

## Leave a handoff

For a short note, use `--text`. For Markdown prepared in an editor, choose `--text-file`.

```sh
shortcut story comment add --story-id 482 --text "Ready for QA" --dry-run
shortcut story comment add --story-id 482 --text-file handoff.md --dry-run
shortcut story comment list --story-id 482
shortcut story comment get --story-id 482 --id 27
shortcut story comment update --story-id 482 --id 27 --text "QA passed" --dry-run
```

To acknowledge comment `27`, use `--comment-id` with a named emoji. The reverse operation uses the same argument names.

```sh
shortcut story comment react --story-id 482 --comment-id 27 --emoji thumbsup --dry-run
shortcut story comment unreact --story-id 482 --comment-id 27 --emoji thumbsup --dry-run
```

Epic comments use `--epic-id`. A real comment deletion on either entity requires `--confirm`.

```sh
shortcut epic comment list --epic-id 73
shortcut epic comment add --epic-id 73 --text "QA sign-off received" --dry-run
```

## Record a dependency

Read the flags as a sentence. “482 blocks 483” makes `482` the subject and `483` the object.

```sh
shortcut story link create --subject 482 --verb blocks --object 483 --dry-run
shortcut story link list --story-id 482
```

| Verb | Meaning |
| --- | --- |
| `blocks` | The subject must be resolved before the object can proceed. |
| `blocked-by` | The CLI swaps subject and object and sends a `blocks` relationship. |
| `duplicates` | The subject duplicates the object. |
| `relates-to` | The records share context without a dependency. |

To remove the relationship, use `story link delete` with the **link ID** from the listing and `--confirm`. This removes the link and keeps the stories.

[Story guide](https://github.com/MrFrydae/Shortcut-CLI/wiki/Stories) · [Epic planning](https://github.com/MrFrydae/Shortcut-CLI/wiki/Epics-and-Objectives) · [All flags](https://github.com/MrFrydae/Shortcut-CLI/wiki/Command-Reference#tasks-and-links)
