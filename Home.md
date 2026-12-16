# Shortcut CLI

Find the bug you're working on, turn it into a Git branch, and update its estimate without leaving your terminal.

**[Get started](https://github.com/MrFrydae/Shortcut-CLI/wiki/Getting-Started)** · [Look up a command](https://github.com/MrFrydae/Shortcut-CLI/wiki/Command-Reference) · [Try a recipe](https://github.com/MrFrydae/Shortcut-CLI/wiki/Recipes) · [Fix a problem](https://github.com/MrFrydae/Shortcut-CLI/wiki/Troubleshooting)

[![A terminal lists bug 482, prints its suggested Git branch and previews a two-point estimate. Open the three commands.](https://raw.githubusercontent.com/wiki/MrFrydae/Shortcut-CLI/assets/shortcut-session.png)](https://github.com/MrFrydae/Shortcut-CLI/wiki/Getting-Started#try-the-terminal-walkthrough)

## Where to start

| Your goal | Follow this path |
| --- | --- |
| Set up a laptop | [Install and log in](https://github.com/MrFrydae/Shortcut-CLI/wiki/Getting-Started) → [Connect projects and worktrees](https://github.com/MrFrydae/Shortcut-CLI/wiki/Authentication-and-Projects) → [Enable tab completion](https://github.com/MrFrydae/Shortcut-CLI/wiki/Shell-Completions) |
| Pick up a bug | [Search](https://github.com/MrFrydae/Shortcut-CLI/wiki/Search-and-Pagination) → [Edit a story](https://github.com/MrFrydae/Shortcut-CLI/wiki/Stories) → [Branch and commit](https://github.com/MrFrydae/Shortcut-CLI/wiki/Git-Integration) |
| Hand off a fix | [Add tasks, comments, and links](https://github.com/MrFrydae/Shortcut-CLI/wiki/Tasks-Comments-and-Links) → [Attach screenshots](https://github.com/MrFrydae/Shortcut-CLI/wiki/Files-and-Attachments) |
| Plan a rollout | [Choose a team and state](https://github.com/MrFrydae/Shortcut-CLI/wiki/Workspace-Directory) → [Group work into epics](https://github.com/MrFrydae/Shortcut-CLI/wiki/Epics-and-Objectives) → [Plan an iteration](https://github.com/MrFrydae/Shortcut-CLI/wiki/Iterations) → [Link a document](https://github.com/MrFrydae/Shortcut-CLI/wiki/Documents) |
| Build a report | [Choose an output format](https://github.com/MrFrydae/Shortcut-CLI/wiki/Output-and-Scripting) → [Page through results](https://github.com/MrFrydae/Shortcut-CLI/wiki/Search-and-Pagination) → [Run in CI](https://github.com/MrFrydae/Shortcut-CLI/wiki/CI-and-Automation) |
| Repeat a process | [Choose a template](https://github.com/MrFrydae/Shortcut-CLI/wiki/Templates) → [Write YAML or JSON](https://github.com/MrFrydae/Shortcut-CLI/wiki/Template-Language) → [Keep resources in sync](https://github.com/MrFrydae/Shortcut-CLI/wiki/Template-Sync) |
| Contribute | [Build and test the CLI](https://github.com/MrFrydae/Shortcut-CLI/wiki/Development) · [Explore the repository](https://github.com/MrFrydae/Shortcut-CLI/) · [Read the Shortcut API reference](https://developer.shortcut.com/api/rest/v3) |

## Which version do I have?

These guides cover the [v0.0.25 release](https://github.com/MrFrydae/Shortcut-CLI/releases/tag/v0.0.25). Run `shortcut --version` and use `--help` on the specific command you're about to run. Source builds can share the release's version number.

**Preview** sections cover the changes in [PR #74](https://github.com/MrFrydae/Shortcut-CLI/pull/74), including [health and sizing](https://github.com/MrFrydae/Shortcut-CLI/wiki/Health-and-Sizing). Read the [upgrade guide](https://github.com/MrFrydae/Shortcut-CLI/wiki/Upgrading) before switching a document or template script to that build.

> **Using template sync on v0.0.25?** A dry run can write placeholder IDs into its local state. [Preview against a disposable copy](https://github.com/MrFrydae/Shortcut-CLI/wiki/Template-Sync#preview-safely-on-v0025) to protect existing records.

The examples use fictional IDs. Substitute values from your workspace. Commands labeled `--dry-run` preview the illustrated API writes. Local Git commands and state files have separate effects.
