Pick the output mode for the next consumer. Human-readable tables are useful at the terminal. Scripts are easier to maintain when they consume a known JSON shape or one ID per line.

## Choose a mode

| Flag | Use it for | Example |
| --- | --- | --- |
| Default | Read a summary | `shortcut story get --id 482` |
| `--json` | A script or `jq` filter | `shortcut story get --id 482 --json` |
| `--toon` | Compact structured text | `shortcut story list --limit 3 --toon` |
| `--quiet`, `-q` | Capture identifiers | `shortcut story list --epic-id 73 --quiet` |
| `--format` | Custom columns | `shortcut story list --format '{id} {name}'` |
| `--no-color` | Plain terminal output | `shortcut story list --no-color` |

The parser chooses JSON before TOON, quiet, custom formatting, and human output, in that order. `NO_COLOR` or `--no-color` disables color. `--color` can force terminal color where supported. On commands that set a resource color, check the command's own help for the value to supply.

Global flags are parsed across the CLI, but individual handlers control what they print. For example, v0.0.25 `workflow --list` and `iteration stories` produce text. A request preview can print a method, path, and body even when you pass `--json`.

## Know the shape

| Command with `--json` | Result | Example `jq` expression |
| --- | --- | --- |
| `story get --id 482` | One story | `.name` |
| `story list --limit 10` | An array of stories | `.[] \| .id` |
| `search stories "login"` | A page with metadata | `.data[] \| .name` |
| `search all "login"` | Groups of pages | `.stories.data[]?` |
| `member --list --active` | Member array | `.[] \| .mention_name` |
| `config-dir` | One object with local paths | `.cache_dir` |

## Story JSON

`story get`, `create`, `update`, and `list` provide structured story records in JSON and TOON. The list uses the API's smaller story representation. A few fields are tailored for scripts.

- `labels` contains label names. `label_details` keeps the original objects.
- `pull_requests[].status` is `merged`, `closed`, `draft`, or `open`.
- `custom_fields[]` includes `field_id`, `value_id`, `value`, and the resolved `field_name` when available.
- Optional values can be `null`. Collections can be empty. A guarded update that skipped work returns a separate object with `skipped: true`.

```sh
shortcut story get --id 482 --json |
  jq '{id, name, estimate, labels, prs: [.pull_requests[]? | .status]}'
```

## Build a small report

This Bash script lists up to 50 bugs as tab-separated rows. `pipefail` makes the script fail if the CLI fails, even if `jq` receives an empty stream.

```bash
set -euo pipefail
shortcut story list --story-type bug --limit 50 --json |
  jq -r '.[] | [.id, .name, (.estimate // "unestimated")] | @tsv'
```

Use [pagination](https://github.com/MrFrydae/Shortcut-CLI/wiki/Search-and-Pagination) to collect successive search pages. A `--limit` on `story list` controls displayed records and doesn't walk search cursors.

## Format a line

```sh
shortcut story list --format '{id}  {name}  [{story_type}]'
shortcut config-dir --format '{cache_dir}'
```

A missing or null field renders as an empty string. `story list` makes `id`, `name`, `story_type`, and `workflow_state_id` available to `--format`. Switch to `--json` and `jq` for other story properties. Dot notation works on nested records exposed by a command, such as `{stats.num_stories_total}` on the [preview epic list](https://github.com/MrFrydae/Shortcut-CLI/wiki/Health-and-Sizing).

## Protect scripts from partial work

Check the exit code before trusting stdout. A failed batch may already have created records. If a request timed out, confirm the result in Shortcut before retrying. Keep stderr separate from JSON and treat exported story names, descriptions, and attachment URLs as workspace data.

[CI setup](https://github.com/MrFrydae/Shortcut-CLI/wiki/CI-and-Automation) · [Reports and recipes](https://github.com/MrFrydae/Shortcut-CLI/wiki/Recipes) · [Error recovery](https://github.com/MrFrydae/Shortcut-CLI/wiki/Troubleshooting)
