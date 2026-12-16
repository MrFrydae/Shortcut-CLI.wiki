The `template` command works with two kinds of templates. Choose based on what you want to create and where you want to store the definition.

| Goal | Where it lives | Commands |
| --- | --- | --- |
| Give a new story common defaults | A saved Shortcut entity template with a UUID | `template list`, `get`, `create`, `update`, `use`, `delete` |
| Create a set of related records | A local YAML or JSON file | `template validate` and `template run` |
| Update that set over time | A local template plus state mapping aliases to IDs | `template sync` |

## Reuse a workspace story template

```sh
shortcut template list
shortcut template create --name "Browser bug" --story-type bug \
  --description-file bug-report.md --labels "web" --dry-run
```

On `template create`, `--name` names the saved template. `--story-name` sets a default story title inside it. Supply a template UUID from the listing for `get`, `update`, or `use`.

```sh
template_uuid=11111111-2222-4333-8444-555555555555
shortcut template get --id "$template_uuid"
shortcut template use --id "$template_uuid" --name "Fix the login redirect" \
  --estimate 2 --dry-run
```

On `template use`, `--name` is the required title of the **new story**. Overrides such as `--description-file`, `--owner`, and `--state` apply to that story. A preview fetches the template to resolve defaults. To change future defaults, use `template update` on the saved template.

## Try a local file

Save this as `pilot.shortcut.yml`. It creates an epic with a name supplied by the caller.

```yaml
version: 1
vars:
  feature: Passkeys
operations:
  - action: create
    entity: epic
    alias: rollout
    fields:
      name: "Pilot $var(feature)"
      description: "Start with internal volunteers."
```

Run from a registered, authenticated project. The CLI sets up its API client even for local validation.

```sh
shortcut template validate pilot.shortcut.yml
shortcut template run pilot.shortcut.yml --var feature=Passkeys --dry-run
```

`validate` checks structure and references. A preview also resolves fields, which can require workspace lookups. It cannot establish whether a real write will be accepted.

### Apply once or keep editing

- **Fresh resources each time.** Use `template run`. A live run executes all operations anew.
- **Revise the same resources.** Start with [`template sync`](https://github.com/MrFrydae/Shortcut-CLI/wiki/Template-Sync). It cannot infer the IDs created by an earlier `run`.

In human mode a live execution asks for confirmation. `--confirm` skips the prompt. JSON and TOON modes also skip it. Review the file first, especially if it contains explicit updates or deletions.

## Generate instructions for an agent

```sh
shortcut template init --stdout
```

Review the output before running `template init` without `--stdout`. That writes an instruction block to `CLAUDE.md` in the current directory or the directory selected by `--path`.

[Language guide](https://github.com/MrFrydae/Shortcut-CLI/wiki/Template-Language) · [State and safe previews](https://github.com/MrFrydae/Shortcut-CLI/wiki/Template-Sync) · [More examples](https://github.com/MrFrydae/Shortcut-CLI/tree/v0.0.25/examples)
