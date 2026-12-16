The main guides describe [v0.0.25](https://github.com/MrFrydae/Shortcut-CLI/releases/tag/v0.0.25). The changes below are specific to the [preview in PR #74](https://github.com/MrFrydae/Shortcut-CLI/pull/74). Use `--help` to check the actual executable, especially if you have both Cargo and Homebrew installations.

## Upgrade the installed release

```sh
brew update
brew upgrade shortcut
command -v shortcut
shortcut --version
```

For archive installs, download and verify the [matching new release](https://github.com/MrFrydae/Shortcut-CLI/releases/latest). For source builds, use the version tag or commit you intend. Recreate [shell completions](https://github.com/MrFrydae/Shortcut-CLI/wiki/Shell-Completions) after changing versions.

## What changes in the preview

| Area | v0.0.25 | Preview build |
| --- | --- | --- |
| Epic effort | No size option | `epic create` and `update` accept `--size`. The wizard also offers it. |
| Health | No health command | [Get, create, update, and list health history](https://github.com/MrFrydae/Shortcut-CLI/wiki/Health-and-Sizing) for epics and objectives. |
| Epic output | Smaller JSON objects for list and get | Full records for get, create, and update. List returns the API's slim records. |
| Document writes | An omitted format is left to the server | Content defaults to Markdown. Use `--content-format html` for HTML. |
| Document reads | No `--content-format` on get | Request Markdown or HTML and select `{content_markdown}` or `{content_html}`. |
| Document previews | Older previews can show `/docs` and a POST for linking | Preview paths use `/api/v3/documents` and the link request uses PUT. |
| Search | Raw cursor, default entity selection for combined search | Accept raw cursors, paths, or next-page URLs. Explicitly request stories, epics, iterations, and objectives. Page size is checked locally. |
| Search output | Use JSON for structured results | `--quiet` and `--format` also work for search rows. |
| Templates | Use direct document commands for reliable title and format handling | Epic `size` and document `content_format` fields are supported. Document `name` maps to the API title. |
| Sync preview | Can write synthetic IDs to local state | No state-file writes during previews. Existing update IDs are preserved. |

## Try the preview without replacing your install

Clone into a fresh directory and build the reviewed revision. Run the binary by path to avoid accidentally testing another version.

```sh
git clone https://github.com/MrFrydae/Shortcut-CLI.git shortcut-preview
cd shortcut-preview
git fetch origin refs/pull/74/head
git checkout --detach 6549276c1808476bcc41690475c1f1a6850a5304
cargo build --locked
./target/debug/shortcut health --help
./target/debug/shortcut epic create --help
```

To run the wiki's preview commands as written, prepend the build directory to `PATH` in this terminal session.

```sh
export PATH="$PWD/target/debug:$PATH"
command -v shortcut
shortcut health --help
```

Use [normal project setup](https://github.com/MrFrydae/Shortcut-CLI/wiki/Authentication-and-Projects) before running API commands in a new checkout. Close the shell to drop the temporary path change. See [Development](https://github.com/MrFrydae/Shortcut-CLI/wiki/Development) for prerequisites.

## Before switching an automation

1. Make content formats explicit. Existing HTML senders should pass `--content-format html`. In a preview template set `content_format: html`.
2. Check JSON filters against both versions. In particular, make sure scripts can accept additional epic fields and combined search groups.
3. Back up sync state and verify the saved IDs. The fix prevents future preview writes. It cannot reconstruct IDs already replaced by an older preview.
4. Exercise the change on a read-only query or an isolated preview before enabling writes.

[Documents](https://github.com/MrFrydae/Shortcut-CLI/wiki/Documents) · [Search](https://github.com/MrFrydae/Shortcut-CLI/wiki/Search-and-Pagination) · [Template sync](https://github.com/MrFrydae/Shortcut-CLI/wiki/Template-Sync)
