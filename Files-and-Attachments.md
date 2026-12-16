Use `file upload` for workspace files and `story file upload` when the story is known. Both accept multiple local paths. Pick one workflow per set of files to avoid duplicate uploads.

## Choose where the files go

| Goal | Command to preview |
| --- | --- |
| Keep a file in the workspace | `shortcut file upload support.pdf --dry-run` |
| Attach it to a story | `shortcut file upload --story-id 482 support.pdf --dry-run` |
| Get snippets for a comment | `shortcut story file upload --story-id 482 --markdown before.png --dry-run` |
| Attach screenshots and append links to the story | `shortcut story file upload --story-id 482 --embed before.png after.png --dry-run` |

The preview shows the multipart requests. Remove `--dry-run` from the chosen command to upload and get real URLs. `--markdown` prints image syntax for images and link syntax for other files. `--embed` needs a story ID and appends to its description.

## Upload a comparison

```sh
shortcut story file upload --story-id 482 --embed \
  "screenshots/before sign-in.png" "screenshots/after sign-in.png" --dry-run
```

Before sending a request, the CLI checks that all paths point to nonempty regular files. It guesses MIME types from extensions and sends batches of up to four files. A five-file upload takes at least two requests. Inspect screenshots for sensitive details before sharing them.

## Use the result in a script

For a real upload, choose a single output mode.

| Flag | Result |
| --- | --- |
| `--quiet` | One file ID per line |
| `--json` or `--toon` | Uploaded file records with generated Markdown when available |
| `--format '{id} {markdown}'` | One custom line per file |
| `--markdown` | Ready-to-paste links |

## Inspect or rename an existing upload

```sh
shortcut file list
shortcut file get --id 84
shortcut file update --id 84 --name "signin-after.png" \
  --description "Return URL after the fix" --dry-run
```

`file update` changes the name or description. `file delete` is a workspace file deletion and requires `--confirm`. To remove a snippet from a story, edit the story description separately.

## Recover from a partial upload

If a later batch or the description edit fails, the error can include IDs and snippets for earlier successful uploads. Inspect those files first. Re-upload only the missing ones. When attachment succeeded and embedding failed, put the snippets in `links.md` and preview an append.

```sh
shortcut story update --id 482 --append-description-file links.md --dry-run
```

[Story descriptions](https://github.com/MrFrydae/Shortcut-CLI/wiki/Stories#edit-a-long-description) · [Comments](https://github.com/MrFrydae/Shortcut-CLI/wiki/Tasks-Comments-and-Links#leave-a-handoff)
