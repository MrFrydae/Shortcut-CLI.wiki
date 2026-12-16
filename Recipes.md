These examples combine commands from the guides. Use Bash and `jq` for the reports, and replace the sample IDs and mentions with values from your workspace.

- [Prepare a standup](#prepare-a-standup)
- [Find unestimated work](#find-unestimated-work)
- [Inspect linked pull requests](#inspect-linked-pull-requests)
- [Hand a bug to QA](#hand-a-bug-to-qa)
- [Preview a release brief](#preview-a-release-brief)

## Prepare a standup

Start with up to 20 active stories owned by one person. Print the ID, title, and story link for each result. Use the name of an active state from your own workflow.

```bash
set -euo pipefail
shortcut story list --owner @alex --state "In Progress" --limit 20 --json |
  jq -r '.[] | [.id, .name, .app_url] | @tsv'
```

For a quick terminal view without `jq`, use `shortcut story list --owner @alex --format '{id} {name}'`.

## Find unestimated work

Build a list for an epic planning meeting. Match `null` so that a real estimate of zero stays out of the report.

```bash
set -euo pipefail
shortcut story list --epic-id 73 --limit 100 --json |
  jq -r '.[] | select(.estimate == null) | [.id, .story_type, .name] | @tsv'
```

This covers the returned batch. Use [paginated search](https://github.com/MrFrydae/Shortcut-CLI/wiki/Search-and-Pagination) for larger exports. After the team agrees on an estimate, preview it with `shortcut story update --id 482 --estimate 2 --dry-run`.

## Inspect linked pull requests

The story's structured output includes the derived pull request status. Print just the story title and the number of pull requests in each status.

```bash
set -euo pipefail
shortcut story get --id 482 --json |
  jq '{story: .name, by_status: ([.pull_requests[]? | .status] |
       group_by(.) | map({status: .[0], count: length}))}'
```

An empty `by_status` list means the returned story has no linked pull requests. Check `shortcut story history --id 482 --limit 5` for recent changes.

## Hand a bug to QA

Put the reproduction steps in `qa.md`. Preview the description append, attach the screenshots with links, and preview the owner and state change. These are independent operations.

```sh
shortcut story update --id 482 --append-description-file qa.md --dry-run
shortcut story file upload --story-id 482 --embed before.png after.png --dry-run
shortcut story update --id 482 --add-owner @sam \
  --state "Ready for QA" --unless-state "Done,Ready to Deploy" --dry-run
```

Check the current state before applying anything. The guard applies only to the third command. If the handoff is still appropriate, apply one operation at a time and verify the story before retrying any append or upload.

## Preview a release brief

**Preview build only.** Use [the PR build](https://github.com/MrFrydae/Shortcut-CLI/wiki/Upgrading#try-the-preview-without-replacing-your-install) from its checkout. The [release brief file](https://github.com/MrFrydae/Shortcut-CLI/blob/6549276c1808476bcc41690475c1f1a6850a5304/examples/release-brief.shortcut.yml) sets an epic size and writes the epic number into a Markdown document.

```sh
shortcut template validate examples/release-brief.shortcut.yml
shortcut template run examples/release-brief.shortcut.yml --var release=Passkeys --dry-run
```

Check the two requests. The first proposes a medium-sized epic named “Roll out Passkeys”. The second proposes a “Passkeys release brief” document with rollout and rollback questions. On a real run the reference in the text becomes the new epic number. To also show the document in the epic's related documents, [link it explicitly](https://github.com/MrFrydae/Shortcut-CLI/wiki/Documents#link-it-to-the-epic).

For v0.0.25, use [the two-story rollout](https://github.com/MrFrydae/Shortcut-CLI/wiki/Template-Language) and [create the document directly](https://github.com/MrFrydae/Shortcut-CLI/wiki/Documents#create-a-brief).

[More scripting examples](https://github.com/MrFrydae/Shortcut-CLI/wiki/Output-and-Scripting) · [Command reference](https://github.com/MrFrydae/Shortcut-CLI/wiki/Command-Reference)
