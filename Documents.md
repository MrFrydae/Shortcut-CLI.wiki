A document has a UUID. An epic has a numeric ID. Creating a document and linking it to an epic are separate operations. This example publishes a Markdown brief and links it to epic `73`.

## Find a document before creating one

```sh
shortcut search documents "Passkeys"
shortcut doc list
shortcut epic docs --id 73
```

Document search uses the title. If a brief already exists, copy its UUID and skip to [editing](#edit-the-title-or-body).

## Create a brief

Save a file called `brief.md` in your current directory. Start small.

```markdown
# Passkeys pilot

Pilot group — internal volunteers

- Verify sign-in on a second device.
- Record recovery failures.
- Decide whether to expand the pilot.
```

Preview the request. On v0.0.25, explicitly pass `--content-format markdown` so the API receives your intended format. For inline text, use `--content` in place of `--content-file`.

```sh
shortcut doc create --title "Passkeys pilot" --content-file brief.md \
  --content-format markdown --dry-run
```

**Live write.** Once you've checked the title and content, run the next command once to create the document and capture its UUID.

```sh
doc_uuid=$(shortcut doc create --title "Passkeys pilot" \
  --content-file brief.md --content-format markdown --quiet) &&
  printf '%s\n' "$doc_uuid"
```

Reuse that variable in the same shell. When working with an existing document, set `doc_uuid` to the UUID you found earlier.

## Link it to the epic

```sh
shortcut doc link --doc-id "$doc_uuid" --epic-id 73 --dry-run
```

Apply the link by rerunning just that command without `--dry-run`. Verify the association from either side.

```sh
shortcut doc epics --id "$doc_uuid"
shortcut epic docs --id 73
```

Use `doc unlink --doc-id "$doc_uuid" --epic-id 73` to remove the association and keep both records. `doc delete` removes the document itself and requires `--confirm`.

## Edit the title or body

```sh
shortcut doc get --id "$doc_uuid" --json
shortcut doc update --id "$doc_uuid" --title "Passkeys pilot report" --dry-run
shortcut doc update --id "$doc_uuid" --content-file report.md \
  --content-format markdown --dry-run
```

For HTML input, set `--content-format html`. Omit the content flags when renaming. Use `jq` to inspect the returned `content_markdown` or `content_html` field when present.

## Preview build changes

[PR #74](https://github.com/MrFrydae/Shortcut-CLI/pull/74) makes Markdown the explicit default for reads and writes. It also fixes the preview paths to use `/api/v3/documents` and shows `PUT` for linking. The older preview can display `/docs` and `POST` for that link.

In this build, `--content-format` selects the API representation and `--format` selects what the CLI prints.

```sh
shortcut doc get --id "$doc_uuid" --format '{content_markdown}'
shortcut doc get --id "$doc_uuid" --content-format html --format '{content_html}'
```

[Upgrade notes](https://github.com/MrFrydae/Shortcut-CLI/wiki/Upgrading) · [Release brief template](https://github.com/MrFrydae/Shortcut-CLI/wiki/Recipes#preview-a-release-brief)
