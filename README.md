# claude-skills

A collection of Claude Code skills by [@IsaacGemal](https://github.com/IsaacGemal).

## Install

```
/plugin marketplace add IsaacGemal/claude-skills
```

## Skills

### `supply-chain-audit`

Checks all repos under `~/` against the latest [Socket.dev](https://socket.dev) supply chain advisory. Run this when you hear about a new npm or PyPI compromise.

Scans `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `bun.lock`, `requirements.txt`, `poetry.lock`, `uv.lock`, and `Pipfile.lock`.

**Usage:**
```
/supply-chain-audit
/supply-chain-audit axios
```

Reports each project as `AFFECTED`, `SAFE`, `UNKNOWN` (no lockfile), or `NOT FOUND`.
