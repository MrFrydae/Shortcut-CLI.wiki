One laptop can work with multiple Shortcut workspaces. A registration maps a local directory to a token and cache. The `project` command manages project records *inside Shortcut*. You can set up local authentication without creating one of those records.

## Choose how to authenticate

| Situation | What to do |
| --- | --- |
| First use on a laptop | Run `shortcut init` at the project root, then `shortcut login`. |
| Renew a saved token | Check `shortcut config-dir`, unset any unintended environment override, then run `shortcut login`. |
| One CI job | Register the checkout, inject `SHORTCUT_API_TOKEN` through the runner, and skip `login`. See [CI and automation](https://github.com/MrFrydae/Shortcut-CLI/wiki/CI-and-Automation). |
| Another workspace | Use a separate registered project and check which environment variables the shell inherited. |

For ordinary API commands a nonblank `SHORTCUT_API_TOKEN` wins over the saved file. For `login` the order is `--token`, the environment variable, then a hidden prompt. A successful login checks the current member with Shortcut and persists the selected token. Prefer the hidden prompt on a laptop so the token stays out of shell history and process arguments.

## Find the current registration

```sh
shortcut config-dir
shortcut config-dir --format '{token_path}'
shortcut config-dir --json
```

Example JSON, with a fictional path hash.

```json
{
  "cache_dir": "/Users/you/.shortcut/projects/0123456789abcdef/cache",
  "config_dir": "/Users/you/.shortcut/projects/0123456789abcdef",
  "token_path": "/Users/you/.shortcut/projects/0123456789abcdef/token"
}
```

Plain output and `--quiet` give the absolute directory path. `--json` and `--toon` expose all three paths. The lookup works offline without opening the token file or creating a registration. Missing registrations produce an error on stderr, status 1, and empty stdout.

### Recover a saved token

```sh
config_dir=$(shortcut config-dir) && ls -la "$config_dir"
```

If a `token` file exists, it holds the token in plain text with Unix mode `0600`. Open it locally in a trusted editor if recovery is necessary. Keep the contents out of screenshots, logs, and version control. A token supplied only through the environment during normal API use leaves no saved token.

The `cache` directory contains lookups such as `member_cache.json`, `workflow_state_cache.json`, and `epic_state_cache.json`. These files help resolve mentions and state names. They are separate from [template sync state](https://github.com/MrFrydae/Shortcut-CLI/wiki/Template-Sync).

## Subdirectories and worktrees

In an ordinary checkout the CLI walks up from your current directory to the nearest registered ancestor. In a linked Git worktree it checks these locations in order.

1. The current directory and its ancestors up to the worktree root.
2. The main checkout and its ancestors.
3. The directories above the linked worktree.

With no existing registration, `init` or `login` inside a linked worktree registers the main checkout. Compare `shortcut config-dir` in both directories before rotating a shared token.

The directory name is a 16-digit hexadecimal FNV-1a hash of the canonical project path. Symlinks resolve to the same registration. Moving a project can change its hash. To recover an earlier registration, check the original location or inspect `~/.shortcut/projects/`. Initializing at a new path creates a fresh directory.

**Related** · [First login](https://github.com/MrFrydae/Shortcut-CLI/wiki/Getting-Started#connect-your-project) · [Troubleshooting](https://github.com/MrFrydae/Shortcut-CLI/wiki/Troubleshooting) · [Workspaces and teams](https://github.com/MrFrydae/Shortcut-CLI/wiki/Workspace-Directory)
