---
name: supply-chain-audit
description: Check all repos under ~/ against the latest Socket.dev supply chain advisory. Run this when you hear about a new npm/PyPI compromise.
---

# Supply Chain Audit

Fetch the latest Socket.dev security advisory and check whether any local projects under ~/ are exposed. Read-only — no installs, no modifications. Always scans the home directory regardless of cwd.

## Usage

- **Default:** audits the most recent Research advisory from Socket.dev
- **Targeted:** pass a package name as an argument to find a specific advisory (e.g. `axios`)

## Step 1 — Fetch and parse the feed

Run this to get clean plain text of the relevant advisory:

```bash
curl -s https://socket.dev/api/blog/feed.json | python3 -c "
import json, sys
from html.parser import HTMLParser

class StripHTML(HTMLParser):
    def __init__(self):
        super().__init__()
        self.parts = []
    def handle_data(self, data):
        self.parts.append(data)
    def get_text(self):
        return ' '.join(self.parts)

def strip_html(html):
    p = StripHTML()
    p.feed(html)
    return p.get_text()

args = [a for a in sys.argv[1:] if a != '--']
PKG_ARG = args[0] if args else None

try:
    feed = json.load(sys.stdin)
except json.JSONDecodeError as e:
    print(f'Failed to parse feed: {e}')
    sys.exit(1)

items = [i for i in feed.get('items', []) if isinstance(i.get('tags'), list) and 'Research' in i.get('tags', [])]
if PKG_ARG:
    items = [i for i in items if PKG_ARG.lower() in (i.get('title','') + i.get('content_html','')).lower()]

if not items:
    print('No matching Research advisory found on Socket.dev.')
    sys.exit(0)

item = items[0]
print('TITLE:', item.get('title',''))
print('URL:', item.get('url',''))
print('DATE:', item.get('date_published',''))
print()
try:
    print(strip_html(item.get('content_html', '')))
except Exception as e:
    print(f'Failed to parse article HTML: {e}')
    sys.exit(1)
" -- $ARGUMENTS
```

Read the output and extract all advisories. Each advisory needs:
- `ecosystem` (npm / pypi / go)
- `package` name
- `bad_versions[]` — exact compromised versions
- `safe_version` — version to pin to (if stated)

A single article may cover multiple packages — extract all of them.

## Step 2 — Scan lockfiles

For each advisory, run rg against relevant lockfiles under ~/. Exit code 1 means no matches — treat as NOT FOUND, not an error.

**npm:**
```bash
rg --fixed-strings '"<package>"' ~/ \
  --glob '!**/node_modules/**' --glob '!**/.cache/**' --glob '!**/.npm/**' \
  --glob 'package-lock.json' --glob 'yarn.lock' --glob 'pnpm-lock.yaml' --glob 'bun.lock' \
  -l 2>/dev/null
```

**PyPI:**
```bash
rg --fixed-strings '<package>' ~/ \
  --glob '!**/.venv/**' --glob '!**/site-packages/**' \
  --glob 'requirements*.txt' --glob 'poetry.lock' --glob 'uv.lock' --glob 'Pipfile.lock' \
  -l 2>/dev/null
```

## Step 3 — Check versions

For each matched file, run:
```bash
rg --fixed-strings '<package>' <file>
```

Extract the pinned version and compare against `bad_versions[]`.

Lockfile version locations:
- `package-lock.json` / `pnpm-lock.yaml` — explicit, exact
- `yarn.lock` — resolved `version "<pinned>"` under the package stanza, not the range
- `requirements.txt` — check for `==<version>`; flag as UNKNOWN if unpinned
- `poetry.lock` / `uv.lock` — `version = "..."` under the package stanza
- `bun.lock` — `"<package>@<version>"`

## Step 4 — Report

Group results by advisory. Example of the exact output format to use:

```
Advisory: axios (npm) — bad: 1.14.1, 0.30.4 | safe: ≤1.14.0
Source: https://socket.dev/blog/axios-npm-package-compromised

  AFFECTED   ~/projects/my-app/package-lock.json       axios@1.14.1
  SAFE       ~/projects/other-app/package-lock.json    axios@1.7.7
  UNKNOWN    ~/projects/no-lockfile-app/package.json   no lockfile — cannot verify
  NOT FOUND  (12 other projects scanned, package not present)
```

Status definitions:
- `AFFECTED` — version matches bad_versions
- `SAFE` — version does not match bad_versions
- `UNKNOWN` — package referenced but no lockfile; a fresh install could pull the bad version
- `NOT FOUND` — package not present in any scanned lockfile

End with: `Summary: X AFFECTED, X UNKNOWN, X SAFE across X advisories.`
