This guide runs a read-only report on demand. The job counts matching stories without printing their titles or descriptions. It uses the released binary and keeps the token out of persistent project storage.

## Runner requirements

- Provide `SHORTCUT_API_TOKEN` through the CI provider's secret store. On GitHub, add a repository or environment secret of that name to the repository where the workflow will run.
- Ensure the runner has an accessible `HOME` and a registered working directory. A new runner can run `shortcut init` even without a stored token.
- Use `shortcut login` only when you intend to save a token. Ordinary API commands can read the environment directly.

## GitHub Actions example

Save this workflow as `.github/workflows/shortcut-report.yml` on a trusted branch. It runs manually on a Linux x86-64 runner. The install step pins the [v0.0.25 archive](https://github.com/MrFrydae/Shortcut-CLI/releases/tag/v0.0.25) and its published SHA-256 checksum. The secret is available only to the report step.

```yaml
name: Shortcut report

on:
  workflow_dispatch:

permissions: {}

jobs:
  count:
    runs-on: ubuntu-latest
    steps:
      - name: Install Shortcut CLI
        shell: bash
        run: |
          set -euo pipefail
          cd "$RUNNER_TEMP"
          archive=shortcut-v0.0.25-x86_64-unknown-linux-gnu.tar.gz
          url=https://github.com/MrFrydae/Shortcut-CLI/releases/download/v0.0.25
          checksum=24f4d711c75fcb2235cb1a9c324b2bb7c133b8ea5bff4688295d454feae718ad
          curl -fsSL "$url/$archive" -o "$archive"
          printf '%s  %s\n' "$checksum" "$archive" | sha256sum -c -
          mkdir -p shortcut-bin
          tar -xzf "$archive" -C shortcut-bin shortcut
          echo "$RUNNER_TEMP/shortcut-bin" >> "$GITHUB_PATH"

      - name: Count matching stories
        shell: bash
        env:
          SHORTCUT_API_TOKEN: ${{ secrets.SHORTCUT_API_TOKEN }}
        run: |
          set -euo pipefail
          test -n "$SHORTCUT_API_TOKEN"
          shortcut init
          shortcut search stories "login" --page-size 1 --json |
            jq -er '.total | numbers | "Stories matching login: \(.)"'
```

No source checkout is needed for this report. The first page contains the total, so a page size of 1 keeps the response small. Replace `"login"` and its output label with your own query. If you change the version or architecture, update the archive, download URL, and checksum together.

## Persistent runners

Use an isolated home directory per job to keep workspace caches separate. To reuse an existing registration instead, check `shortcut config-dir` before calling `init`. An already initialized directory can make a second `init` fail.

## Before automating a write

1. Test the command against a workspace you control. A dry run may still need authenticated reads.
2. Check how the operation behaves if a job retries. `template run` can duplicate creations. [Template sync](https://github.com/MrFrydae/Shortcut-CLI/wiki/Template-Sync) needs durable state and a single writer per state file.
3. Treat `--json` and `--toon` on template execution as noninteractive. Both bypass the normal confirmation prompt.
4. Avoid logging command arguments, payloads, and token files. Restrict write jobs to trusted inputs.

[Project discovery](https://github.com/MrFrydae/Shortcut-CLI/wiki/Authentication-and-Projects) · [Output contracts](https://github.com/MrFrydae/Shortcut-CLI/wiki/Output-and-Scripting) · [GitHub workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) · [Adding a tool to PATH](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-commands#adding-a-system-path)
