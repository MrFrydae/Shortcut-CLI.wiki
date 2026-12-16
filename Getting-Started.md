Install `shortcut`, connect the directory you work in, and try a read and a write preview. You'll need a Shortcut account with access to your workspace.

## Install

### Homebrew

```sh
brew tap MrFrydae/tap
brew install shortcut
shortcut --version
```

### Release archive

Choose the archive and its matching `.sha256` file from [v0.0.25](https://github.com/MrFrydae/Shortcut-CLI/releases/tag/v0.0.25). Check your machine with `uname -sm`.

| Platform | Target suffix |
| --- | --- |
| Apple silicon Mac | `aarch64-apple-darwin` |
| Intel Mac | `x86_64-apple-darwin` |
| Linux x86-64 | `x86_64-unknown-linux-gnu` |
| Linux ARM64 | `aarch64-unknown-linux-gnu` |

For example, on an Apple silicon Mac, run this in the directory containing the two downloaded files. Use an empty extraction directory. The last step installs to your own account.

```sh
archive=shortcut-v0.0.25-aarch64-apple-darwin.tar.gz
shasum -a 256 -c "$archive.sha256" &&
  tar -xzf "$archive" &&
  mkdir -p "$HOME/.local/bin" &&
  install -m 755 shortcut "$HOME/.local/bin/shortcut"
```

On Linux use `sha256sum -c "$archive.sha256"` and the matching target. If `~/.local/bin` isn't in your shell's search path, add `export PATH="$HOME/.local/bin:$PATH"` to your shell startup file. Check `command -v shortcut` before switching versions.

### Build from source

With a stable Rust toolchain and Git, install a specific release.

```sh
cargo install --locked --git https://github.com/MrFrydae/Shortcut-CLI.git --tag v0.0.25 shortcut-cli
```

The package is named `shortcut-cli`. The executable is `shortcut`. See [Development](https://github.com/MrFrydae/Shortcut-CLI/wiki/Development) to run a checkout without installing it.

## Connect your project

From the root of your project, register the directory, then authenticate. Generate a token in [Shortcut account settings](https://app.shortcut.com/settings/account/api-tokens) and paste it at the hidden prompt. If `SHORTCUT_API_TOKEN` is set, `login` can save that value without prompting.

```sh
shortcut init
shortcut login
shortcut story list --limit 5
```

Expect a login confirmation with your member name and a table of stories, or a message that there were no matches. If you've already registered the directory, skip `init`. Run `shortcut config-dir` to find the active registration.

## Try the terminal walkthrough

These commands list bugs, generate a branch name, and preview an estimate. Replace `482` with a story ID from the first command.

```sh
shortcut story list --story-type bug --format '{id}  {name}'
shortcut story branch --id 482
shortcut story update --id 482 --estimate 2 --dry-run
```

For a bug titled “Fix the login redirect”, the second command prints `bug/sc-482-fix-the-login-redirect`. It leaves your current branch alone. The third prints the proposed change.

```text
[dry-run] PUT /api/v3/stories/482
{
  "estimate": 2
}
```

To apply it, check the story ID and run the last command again without `--dry-run`. Verify with `shortcut story get --id 482`.

## Explore the CLI

```sh
shortcut --help
shortcut story --help
shortcut story update --help
```

For an interactive creation flow, try `shortcut story create -i` in a terminal. Review the fields before confirming. Epic and iteration creation also support `-i`.

**Next** · [Choose where credentials live](https://github.com/MrFrydae/Shortcut-CLI/wiki/Authentication-and-Projects) · [Set up completion](https://github.com/MrFrydae/Shortcut-CLI/wiki/Shell-Completions) · [Take a story through Git](https://github.com/MrFrydae/Shortcut-CLI/wiki/Git-Integration)
