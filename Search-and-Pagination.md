Use `story list` for structured filters such as owner and state. Use `search` for a quoted Shortcut query, separate entity searches, or multiple pages.

## Choose a search

```sh
shortcut story list --owner @alex --story-type bug --limit 10
shortcut search stories "login" --page-size 50 --desc
shortcut search epics "passkeys"
shortcut search iterations "Pilot"
shortcut search objectives "sign-in"
shortcut search documents "release brief"
shortcut search all "login" --json
```

| Scope | What to expect |
| --- | --- |
| `stories`, `epics`, `iterations`, `objectives` | A page of matching records. Use `--desc` for more detail. |
| `milestones` | The older milestone search terminology for objectives. |
| `documents` | A title search. Search documents separately from `all`. |
| `all` | Grouped results. v0.0.25 uses the API's default entity selection. Use explicit searches when you need iterations or objectives. |

Use `--json` on a single-entity search to inspect `data`, `total`, and `next`. Combined search has groups such as `stories.data` and `epics.data` instead of a single top-level array.

## Request the next page

Choose a page size from 1 to 250. The default is 25. Repeat the same query, entity, detail flag, and page size on each request. On v0.0.25 pass the **cursor value** as `--next`. Some responses contain a URL or path with an encoded `next` parameter. Extract that parameter before passing it to the release CLI.

The example below uses Python 3 and the installed `shortcut` binary. It prints a tab-separated report, accepts raw cursors and encoded next-page paths, rejects ambiguous cursors, and stops if the API repeats one. Save it as `search_stories.py` and run it inside your registered project.

```python
import csv
import json
import subprocess
import sys
from urllib.parse import parse_qs, urlsplit

def cursor(value):
    if not value:
        return None
    if value.startswith(("?", "/api/", "api/v3/")) or "://" in value:
        values = parse_qs(urlsplit(value).query, keep_blank_values=True).get("next", [])
        if len(values) != 1:
            raise ValueError("Expected one next parameter")
        value = values[0]
    if not value.strip():
        raise ValueError("Empty cursor")
    return value

query = sys.argv[1] if len(sys.argv) > 1 else "login"
base = ["shortcut", "search", "stories", query, "--page-size", "50", "--json"]
writer = csv.writer(sys.stdout, delimiter="\t", lineterminator="\n")
writer.writerow(["id", "name"])
seen = set()
token = None
while True:
    args = base + (["--next=" + token] if token else [])
    page = json.loads(subprocess.check_output(args))
    for row in page["data"]:
        writer.writerow([row["id"], row["name"]])
    token = cursor(page.get("next"))
    if token is None:
        break
    if token in seen:
        raise RuntimeError("Repeated search cursor")
    seen.add(token)
```

```sh
python3 search_stories.py "login" > login-stories.tsv
```

The script always calls `shortcut`. It never sends credentials to a URL from the search response. Treat exported rows as workspace data.

## Preview build changes

In [PR #74](https://github.com/MrFrydae/Shortcut-CLI/pull/74), `--next` also accepts the API's complete next-page URL or path and extracts its cursor. The CLI enforces the page-size range. `search all` explicitly requests stories, epics, iterations, and objectives. The JSON key for objectives is `milestones`.

```sh
shortcut search all "login" --format '{id}  {name}'
shortcut search documents "pilot" --format '{id}  {title}'
shortcut search stories "login" --quiet
```

Use `--json` if you need the next cursor. Formatted rows and quiet IDs omit pagination metadata.

[Output formats](https://github.com/MrFrydae/Shortcut-CLI/wiki/Output-and-Scripting) · [Automation](https://github.com/MrFrydae/Shortcut-CLI/wiki/CI-and-Automation)
