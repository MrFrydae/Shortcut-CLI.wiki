Shortcut Template Language (STL) describes ordered operations in `.shortcut.yml` or `.shortcut.json` files. A template can use the result of one operation as input to the next. See [Templates](https://github.com/MrFrydae/Shortcut-CLI/wiki/Templates) for the difference between STL and a saved workspace template.

## Create an epic and two stories

Save this as `rollout.shortcut.yml`. Replace `500001` with a valid numeric state ID from `shortcut workflow --id` in your workspace. The same file works with [sync](https://github.com/MrFrydae/Shortcut-CLI/wiki/Template-Sync) because the creates have aliases and the repeat entries have stable keys.

```yaml
version: 1
meta:
  description: Pilot work for a feature rollout
vars:
  feature: Passkeys
  state_id: 500001
operations:
  - action: create
    entity: epic
    alias: rollout
    fields:
      name: "Pilot $var(feature)"
  - action: create
    entity: story
    alias: work
    fields:
      epic_id: "$ref(rollout)"
      state: "$var(state_id)"
      type: feature
    repeat:
      - key: pilot
        name: "Enable $var(feature) for volunteers"
        estimate: 3
      - key: recovery
        name: "Test account recovery"
        type: chore
        estimate: 2
```

```sh
shortcut template validate rollout.shortcut.yml
shortcut template run rollout.shortcut.yml --var feature=Passkeys --dry-run
```

Expect three proposed operations. Each story receives the epic's ID. The second story overrides the shared `type`. In a preview that ID is a placeholder. A real run uses the ID returned by Shortcut.

## File structure

| Key | Meaning |
| --- | --- |
| `version` | Required integer `1` |
| `meta` | Optional `description` and `author` for readers |
| `vars` | Named values available to `$var(...)` |
| `operations` | Ordered records containing `action` and `entity`, optionally `alias`, `id`, `fields`, `repeat`, or `on_error` |
| `on_error` | Stop by default. Set `continue` at document or operation level to continue after failures. |

Variables start with a letter and can contain letters, digits, and underscores. Aliases also allow hyphens. Aliases must be unique. Put the producing operation before anything that references it.

## Values and references

| Expression | Result |
| --- | --- |
| `$var(feature)` | The declared value. Repeat `--var key=value` for multiple overrides. |
| `$ref(rollout)` | The ID of the earlier epic |
| `$ref(rollout.name)` | A field from the returned object, when available |
| `$ref(work.0)` | The first result ID of the repeat block |
| `$ref(work.1.name)` | A field from the second result |

A whole-value expression preserves the resolved type. Inline substitution produces text. CLI overrides arrive as strings, so declare numeric values in the file when the API requires numbers. Use single quotes around a shell heredoc delimiter to prevent the shell from interpreting `$var` and `$ref`.

Preview placeholders contain fewer fields than real responses. Prefer ID references when you want to preview the full chain. Repeat positions start at zero. For long-lived sync plans, individual aliases are easier to reference reliably than positions in a list that might change.

## Actions and fields

| Action | Typical use |
| --- | --- |
| `create` | Create a story, epic, iteration, label, objective, milestone, category, group, document, project, or task. |
| `update`, `delete` | Set `id` to the target ID or a prior reference. Check support for that entity first. |
| `comment` | Target `story` or `epic` by `id` and supply `text` or `text_file` in `fields`. |
| `link`, `unlink` | Use `story_link`. Creating a link takes `subject_id`, `object_id`, and `verb`. Unlinking uses the link ID. |
| `check`, `uncheck` | Target a `task` by ID with the parent `story_id` in the fields. |

Most creates require `name`. Iterations also require `start_date` and `end_date`. Tasks need `description`. Shared `fields` apply to every repeat entry, and the entry wins for duplicate keys. A workspace can require more fields than local validation checks.

Inside a story definition use `type`, `state`, `owner` or `owners`, `epic_id`, `iteration_id`, `estimate`, and `parent_story_id` as needed. The CLI translates these to API fields. Supply relative `text_file` and `content_file` paths from the process's working directory.

## Small JSON equivalent

```json
{
  "version": 1,
  "operations": [
    {
      "action": "create",
      "entity": "epic",
      "alias": "rollout",
      "fields": { "name": "Pilot Passkeys" }
    }
  ]
}
```

## Validation and editor support

Use [the STL specification](https://github.com/MrFrydae/Shortcut-CLI/blob/v0.0.25/STL_SPEC.md) for the field lists and [the schema](https://github.com/MrFrydae/Shortcut-CLI/blob/v0.0.25/stl-schema.json) for editor assistance. The released schema can flag partial shared fields in a repeat block even when the entries supply the rest. [The preview schema](https://github.com/MrFrydae/Shortcut-CLI/blob/6549276c1808476bcc41690475c1f1a6850a5304/stl-schema.json) accounts for that pattern and an optional top-level `$schema`.

Run `template validate` before any write, then preview the requests. A validation pass alone cannot check every workspace lookup or predict a server response. Keep track of earlier successes if an operation fails. The CLI does not roll back completed operations.

[Safe sync previews](https://github.com/MrFrydae/Shortcut-CLI/wiki/Template-Sync#preview-safely-on-v0025) · [Preview document and size fields](https://github.com/MrFrydae/Shortcut-CLI/wiki/Upgrading)
