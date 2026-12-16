Use a consistent story number in branch names and commit messages. The CLI reads the story to suggest a name, then uses your local Git installation for checkout and commit.

## Generate a name

```sh
shortcut story branch --id 482
# bug/sc-482-fix-the-login-redirect

shortcut story branch --id 482 --prefix hotfix
# hotfix/sc-482-fix-the-login-redirect
```

The default pattern is `<story-type>/sc-<id>-<slug>`. The slug uses lowercase ASCII letters and digits, replaces runs of other characters with a hyphen, and caps the title portion at 50 characters. Changing the prefix leaves the Shortcut story untouched.

For a script, `shortcut story branch --id 482 --json` returns an object with a `branch` field. Omit `--checkout` to print only the suggestion.

## Start work

**Local Git action.** Review your current branch and working tree first. The command creates a new branch from your current commit and switches to it.

```sh
git status --short --branch
shortcut story branch --id 482 --checkout
```

If you already have that branch, use `git switch bug/sc-482-fix-the-login-redirect` with its actual name. If you prefer an existing team convention, keep `sc-482` somewhere in the name for automatic detection.

## Commit staged changes

After editing, stage the files you intend to include. Check the staged diff and then commit.

```sh
git diff --cached
shortcut story commit -m "Preserve the redirect after sign-in"
git log -1 --format=%s
# [sc-482] Preserve the redirect after sign-in
```

The CLI scans the current branch name for `sc-` followed by digits. On a branch without that marker, pass `--id`. It also overrides an inferred ID. Use `--` to forward additional arguments to `git commit`.

```sh
shortcut story commit --id 482 -m "Cover an expired session" -- --signoff
```

These commands create local commits. Push using your normal Git workflow. Neither `--checkout` nor `story commit` becomes a simulation when you add `--dry-run`.

**Related** · [Story updates](https://github.com/MrFrydae/Shortcut-CLI/wiki/Stories) · [Working in linked checkouts](https://github.com/MrFrydae/Shortcut-CLI/wiki/Authentication-and-Projects#subdirectories-and-worktrees)
