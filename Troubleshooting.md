Start in the same directory, terminal, or CI job where the problem occurs. These checks print the executable, version, and project paths without printing the token.

```sh
command -v shortcut
shortcut --version
shortcut config-dir --json
shortcut --help
```

## Setup and access

| Symptom | What to try |
| --- | --- |
| `shortcut: command not found` | Check your shell's `PATH` and [install location](https://github.com/MrFrydae/Shortcut-CLI/wiki/Getting-Started#install). The executable is `shortcut`. |
| “No project registered for this directory” | Change into the registered project or run `shortcut init` in the intended root. An environment token still needs a registered project. |
| “Project already initialized” | Run `shortcut config-dir`. Use `login` to change credentials for that registration. |
| Login does not prompt | Check whether `SHORTCUT_API_TOKEN` is set. A nonblank value takes priority over prompting and can be saved by `login`. |
| Results come from another workspace | Compare `config-dir` in the relevant checkouts. Check the environment override before replacing any saved token. |
| Authentication or permission failure | Confirm which account issued the token and whether it can access the target. If the token is expired or revoked, replace it in the intended location. |
| The project moved | Return to the original directory if available. Inspect [stored configuration](https://github.com/MrFrydae/Shortcut-CLI/wiki/Authentication-and-Projects#recover-a-saved-token) before initializing the new path. |

Check for an environment override without revealing it.

```sh
if [ -n "${SHORTCUT_API_TOKEN:-}" ]; then
  printf '%s\n' 'An environment token is set.'
fi
```

## Commands and identifiers

| Symptom | Likely cause and next step |
| --- | --- |
| Unknown `health` or `--size` | Check the [preview feature list](https://github.com/MrFrydae/Shortcut-CLI/wiki/Upgrading). The released binary and a source build may report the same version. |
| Unexpected `--type` | Use `--story-type` for stories and saved templates. Use `--category-type` for categories. In an STL story, the key is `type`. |
| No output from `member` or `workflow` | Choose `--list` or `--id`. These two commands use flags for lookup. |
| State name is ambiguous | Run `shortcut workflow --list`, then `shortcut workflow --id 123`. Supply the numeric state ID. |
| Owner or team lookup fails | Use `member --list` or `group list`. Use the exact `@mention_name` or UUID. |
| Invalid document UUID | Use the UUID from `doc list`. An epic's numeric ID belongs in `--epic-id`. |
| Story ID cannot be detected from a branch | Check `git branch --show-current`. Include `sc-482` in the branch name or pass `story commit --id 482`. |

## Output and data

- **A JSON parser fails.** Inspect the command's actual stdout without piping. Some commands render tables only. Previews can print a method and route before a body. Check [output shapes](https://github.com/MrFrydae/Shortcut-CLI/wiki/Output-and-Scripting#know-the-shape).
- **A formatted column is blank.** Check the field name and whether that command exposes it. `story list` uses `{story_type}`. A null field renders as an empty string.
- **A search keeps returning the first page.** Preserve the original query and page size. On v0.0.25 extract just the [raw cursor](https://github.com/MrFrydae/Shortcut-CLI/wiki/Search-and-Pagination#request-the-next-page).
- **An HTML or Markdown document looks wrong.** Set `--content-format` explicitly on writes. Inspect the result with `doc get --json` before sending another update.
- **A write succeeded only partly.** Check the returned IDs, story history, and [uploaded files](https://github.com/MrFrydae/Shortcut-CLI/wiki/Files-and-Attachments#recover-from-a-partial-upload) before retrying.

## Templates

If validation fails, check the operation's `action`, `entity`, required fields, and spelling. Declare variables, define aliases before referencing them, and give repeat entries unique keys for sync. Local validation can succeed even when a workspace lookup or API operation later fails.

If a sync preview wrote unexpected IDs, pause further runs. Back up the state file and follow [sync recovery](https://github.com/MrFrydae/Shortcut-CLI/wiki/Template-Sync#resolve-drift-or-a-failed-sync). Starting over with an empty file can create duplicates.

## Report a reproducible problem

[Open an issue](https://github.com/MrFrydae/Shortcut-CLI/issues/new) with the CLI version, install method, operating system, a minimal command, expected behavior, actual behavior, and the exit code. Include a source revision for preview builds. Remove tokens, workspace details, local paths, file URLs, and sensitive content. For template problems, reduce the file to a fictional example that still reproduces the issue.
