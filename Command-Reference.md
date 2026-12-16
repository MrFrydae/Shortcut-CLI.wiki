Start every command with `shortcut`. For example, the `story task get` row becomes `shortcut story task get --story-id 482 --id 91`. Run the same command with `--help` to see types, value names, and defaults.

**Coverage** · 112 commands in v0.0.25, plus four [preview commands](#health-preview). A superscript **¹** marks a flag added in [PR #74](https://github.com/MrFrydae/Shortcut-CLI/pull/74).

[Setup](#setup) · [Stories](#stories) · [Tasks and links](#tasks-and-links) · [Comments](#comments) · [Git](#git) · [Files](#files) · [Search](#search) · [Epics and objectives](#epics-and-objectives) · [Iterations](#iterations) · [Documents](#documents) · [Workspace](#workspace) · [Labels and categories](#labels-and-categories) · [Projects](#projects) · [Templates](#templates) · [Health preview](#health-preview)

## Reading the tables

- The middle column lists required inputs by flag name. Use `--help` for the value expected by each flag. `--confirm` and `-i` are switches. Positional inputs appear as `<FILE>`, `<PATH>`, `<SHELL>` or `<QUERY>`.
- `--id` identifies the record being acted on. Story, epic, objective, iteration, task, link, file, and comment IDs are numbers. Documents, saved templates, custom fields, and health records use UUIDs. Members and groups can use mentions.
- Add `--confirm` only for a live deletion you intend. **`story task delete` takes effect without a confirmation flag.**
- `--desc` also accepts `--descriptions` where available. `-i` is short for `--interactive`. `--checkout` also accepts `-c`.
- Global flags include `--json`, `--toon`, `--quiet` (`-q`), `--format`, `--color`, `--no-color` and `--dry-run`. Support varies by command. See [output behavior](https://github.com/MrFrydae/Shortcut-CLI/wiki/Output-and-Scripting) and [sync preview precautions](https://github.com/MrFrydae/Shortcut-CLI/wiki/Template-Sync#preview-safely-on-v0025).

## Setup

[Guide](https://github.com/MrFrydae/Shortcut-CLI/wiki/Authentication-and-Projects) · `completions` accepts `bash`, `zsh`, `fish`, `powershell`, or `elvish`. See [shell setup](https://github.com/MrFrydae/Shortcut-CLI/wiki/Shell-Completions).

| Command | Required inputs | Additional flags |
| --- | --- | --- |
| `init` | — | — |
| `config-dir` | — | — |
| `login` | — | `--token` |
| `completions` | `<SHELL>` | — |

## Stories

[Guide](https://github.com/MrFrydae/Shortcut-CLI/wiki/Stories) · Use `--story-type` with `feature`, `bug`, or `chore`. Use `--owner` to replace and `--add-owner` to append. For a guarded change, supply a comma-separated list of names to `--unless-state`.

| Command | Required inputs | Additional flags |
| --- | --- | --- |
| `story create` | `--name` or `-i` | `--interactive` `--description` `--story-type` `--owner` `--state` `--epic-id` `--estimate` `--labels` `--group-id` `--iteration-id` `--custom-field` `--parent-story-id` |
| `story update` | `--id` | `--name` `--description` `--description-file` `--append-description` `--append-description-file` `--story-type` `--owner` `--add-owner` `--state` `--epic-id` `--estimate` `--labels` `--iteration-id` `--custom-field` `--parent-story-id` `--unless-state` |
| `story get` | `--id` | — |
| `story list` | — | `--owner` `--state` `--epic-id` `--story-type` `--label` `--project-id` `--limit` `--desc` |
| `story delete` | `--id` `--confirm` | — |
| `story history` | `--id` | `--limit` |

## Tasks and links

[Guide](https://github.com/MrFrydae/Shortcut-CLI/wiki/Tasks-Comments-and-Links)

| Command | Required inputs | Additional flags |
| --- | --- | --- |
| `story task add` | `--story-id --description` | — |
| `story task list` | `--story-id` | — |
| `story task get` | `--story-id --id` | — |
| `story task check` | `--story-id --id` | — |
| `story task uncheck` | `--story-id --id` | — |
| `story task update` | `--story-id --id` | `--description` `--complete` |
| `story task delete` | `--story-id --id` | — |
| `story link create` | `--subject --object --verb` | — |
| `story link list` | `--story-id` | — |
| `story link delete` | `--id` `--confirm` | — |

## Comments

[Guide](https://github.com/MrFrydae/Shortcut-CLI/wiki/Tasks-Comments-and-Links)

| Command | Required inputs | Additional flags |
| --- | --- | --- |
| `epic comment list` | `--epic-id` | — |
| `epic comment add` | `--epic-id` with either `--text` or `--text-file` | — |
| `epic comment get` | `--epic-id --id` | — |
| `epic comment update` | `--epic-id --id --text` | — |
| `epic comment delete` | `--epic-id --id` `--confirm` | — |
| `story comment list` | `--story-id` | — |
| `story comment add` | `--story-id` with either `--text` or `--text-file` | — |
| `story comment get` | `--story-id --id` | — |
| `story comment update` | `--story-id --id --text` | — |
| `story comment delete` | `--story-id --id` `--confirm` | — |
| `story comment react` | `--story-id --comment-id --emoji` | — |
| `story comment unreact` | `--story-id --comment-id --emoji` | — |

## Git

[Guide](https://github.com/MrFrydae/Shortcut-CLI/wiki/Git-Integration)

| Command | Required inputs | Additional flags |
| --- | --- | --- |
| `story branch` | `--id` | `--prefix` `--checkout` |
| `story commit` | `-m` or `--message` | `--id` `-- <git args>` |

## Files

[Guide](https://github.com/MrFrydae/Shortcut-CLI/wiki/Files-and-Attachments) · `--embed` needs a story ID. The story-scoped upload is an alias for `file upload --story-id`.

| Command | Required inputs | Additional flags |
| --- | --- | --- |
| `file upload` | `<PATH>...` | `--story-id` `--markdown` `--embed` |
| `file list` | — | — |
| `file get` | `--id` | — |
| `file update` | `--id` plus name or description | `--name` `--description` |
| `file delete` | `--id` `--confirm` | — |
| `story file upload` | `--story-id <STORY_ID>` and `<PATH>...` | `--markdown` `--embed` |

## Search

[Guide](https://github.com/MrFrydae/Shortcut-CLI/wiki/Search-and-Pagination) · Quote the query. Use `--next` with the raw cursor on v0.0.25. Use `search documents` for a title query. `--desc` has no effect on document search.

| Command | Required inputs | Additional flags |
| --- | --- | --- |
| `search all` | `<QUERY>` | `--page-size` `--next` `--desc` |
| `search stories` | `<QUERY>` | `--page-size` `--next` `--desc` |
| `search epics` | `<QUERY>` | `--page-size` `--next` `--desc` |
| `search iterations` | `<QUERY>` | `--page-size` `--next` `--desc` |
| `search milestones` | `<QUERY>` | `--page-size` `--next` `--desc` |
| `search objectives` | `<QUERY>` | `--page-size` `--next` `--desc` |
| `search documents` | `<QUERY>` | `--page-size` `--next` `--desc` |

## Epics and objectives

[Guide](https://github.com/MrFrydae/Shortcut-CLI/wiki/Epics-and-Objectives) · Epic creation takes `--state`, `--owners`, and `--followers`. Updates use `--epic-state-id`, `--owner`, and `--follower`.

| Command | Required inputs | Additional flags |
| --- | --- | --- |
| `epic list` | — | `--desc` |
| `epic create` | `--name` or `-i` | `--interactive` `--description` `--state` `--deadline` `--size`¹ `--owners` `--group-id` `--labels` `--objective-ids` `--followers` `--requested-by` |
| `epic get` | `--id` | — |
| `epic update` | `--id` | `--name` `--description` `--deadline` `--size`¹ `--archived` `--epic-state-id` `--labels` `--objective-ids` `--owner` `--add-owner` `--follower` `--requested-by` `--unless-state` |
| `epic delete` | `--id` `--confirm` | — |
| `epic docs` | `--id` | — |
| `objective list` | — | `--archived` |
| `objective create` | `--name` | `--description` `--state` `--categories` |
| `objective get` | `--id` | — |
| `objective update` | `--id` | `--name` `--description` `--state` `--archived` `--categories` |
| `objective delete` | `--id` `--confirm` | — |
| `objective epics` | `--id` | `--desc` |

## Iterations

[Guide](https://github.com/MrFrydae/Shortcut-CLI/wiki/Iterations)

| Command | Required inputs | Additional flags |
| --- | --- | --- |
| `iteration list` | — | `--state` |
| `iteration create` | `--name --start-date --end-date` or `-i` | `--interactive` `--description` `--followers` `--labels` `--group-ids` |
| `iteration get` | `--id` | — |
| `iteration update` | `--id` | `--name` `--start-date` `--end-date` `--description` `--followers` `--labels` `--group-ids` |
| `iteration delete` | `--id` `--confirm` | — |
| `iteration stories` | `--id` | `--desc` |

## Documents

[Guide](https://github.com/MrFrydae/Shortcut-CLI/wiki/Documents) · Specify `--content-format markdown` or `--content-format html` for writes. For title-only edits, pass just `--id` and `--title`.

| Command | Required inputs | Additional flags |
| --- | --- | --- |
| `doc list` | — | — |
| `doc create` | `--title` with either `--content` or `--content-file` | `--content-format` |
| `doc get` | `--id` | `--content-format`¹ |
| `doc update` | `--id` plus title or content | `--title` `--content` `--content-file` `--content-format` |
| `doc delete` | `--id` `--confirm` | — |
| `doc link` | `--doc-id --epic-id` | — |
| `doc unlink` | `--doc-id --epic-id` | — |
| `doc epics` | `--id` | — |

## Workspace

[Guide](https://github.com/MrFrydae/Shortcut-CLI/wiki/Workspace-Directory) · Use `member --list` with `--role` or `--active`. Use `workflow --id` to see state names and IDs.

| Command | Required inputs | Additional flags |
| --- | --- | --- |
| `custom-field list` | — | — |
| `custom-field get` | `--id` | — |
| `group list` | — | `--archived` |
| `group create` | `--name --mention-name` | `--description` `--color` `--member-ids` `--workflow-ids` |
| `group get` | `--id` | — |
| `group update` | `--id` | `--name` `--mention-name` `--description` `--archived` `--color` `--member-ids` `--workflow-ids` |
| `group stories` | `--id` | `--limit` `--offset` `--desc` |
| `member` | `--list` or `--id` | `--role` `--active` |
| `workflow` | `--list` or `--id` | — |

## Labels and categories

[Guide](https://github.com/MrFrydae/Shortcut-CLI/wiki/Workspace-Directory)

| Command | Required inputs | Additional flags |
| --- | --- | --- |
| `category list` | — | `--archived` |
| `category create` | `--name` | `--color` `--category-type` `--external-id` |
| `category get` | `--id` | — |
| `category update` | `--id` | `--name` `--color` `--archived` |
| `category delete` | `--id` `--confirm` | — |
| `category milestones` | `--id` | — |
| `category objectives` | `--id` | `--desc` |
| `label list` | — | `--desc` |
| `label create` | `--name` | `--color` `--description` |
| `label get` | `--id` | — |
| `label update` | `--id` | `--name` `--color` `--description` `--archived` |
| `label delete` | `--id` `--confirm` | — |
| `label stories` | `--id` | `--desc` |
| `label epics` | `--id` | `--desc` |

## Projects

[Guide](https://github.com/MrFrydae/Shortcut-CLI/wiki/Workspace-Directory)

| Command | Required inputs | Additional flags |
| --- | --- | --- |
| `project list` | — | `--archived` |
| `project create` | `--name --team-id` | `--description` `--color` `--abbreviation` `--iteration-length` `--external-id` |
| `project get` | `--id` | — |
| `project update` | `--id` | `--name` `--description` `--color` `--abbreviation` `--archived` `--team-id` `--days-to-thermometer` `--show-thermometer` |
| `project delete` | `--id` `--confirm` | — |
| `project stories` | `--id` | `--desc` |

## Templates

[Guide](https://github.com/MrFrydae/Shortcut-CLI/wiki/Templates) · The first six commands work with saved story templates. [File operations](https://github.com/MrFrydae/Shortcut-CLI/wiki/Template-Language) accept YAML or JSON. [Sync](https://github.com/MrFrydae/Shortcut-CLI/wiki/Template-Sync) tracks local state. `template init` writes instructions to `CLAUDE.md` unless you pass `--stdout`.

| Command | Required inputs | Additional flags |
| --- | --- | --- |
| `template list` | — | — |
| `template get` | `--id` | — |
| `template use` | `--id --name` | `--description` `--description-file` `--story-type` `--owner` `--state` `--epic-id` `--estimate` `--labels` `--iteration-id` `--custom-field` |
| `template create` | `--name` | `--story-name` `--description` `--description-file` `--story-type` `--owner` `--state` `--epic-id` `--estimate` `--labels` `--iteration-id` `--custom-field` |
| `template update` | `--id` | `--name` `--story-name` `--description` `--description-file` `--story-type` `--owner` `--state` `--epic-id` `--estimate` `--labels` `--iteration-id` `--custom-field` |
| `template delete` | `--id` `--confirm` | — |
| `template run` | `<FILE>` | `--confirm` `--var` |
| `template sync` | `<FILE>` | `--state` `--confirm` `--prune` `--var` |
| `template validate` | `<FILE>` | — |
| `template init` | — | `--path` `--stdout` |

## Health preview

[Guide](https://github.com/MrFrydae/Shortcut-CLI/wiki/Health-and-Sizing) · Only in the preview build. Choose exactly one numeric target for `get`, `history`, or `create`. Updates use the health record UUID and can send either field or both.

| Command | Required inputs | Additional flags |
| --- | --- | --- |
| `health get` | `--epic-id` or `--objective-id` | — |
| `health history` | `--epic-id` or `--objective-id` | — |
| `health create` | `--status` with either `--epic-id` or `--objective-id` | `--text` |
| `health update` | `--id` with at least one of `--status`, `--text` | — |
