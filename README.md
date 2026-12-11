# vectorcraft-skill

An agent skill for driving VectorCraft vector graphics through
`vectorcraft-cli` — headless, from the shell, with one JSON result per step.

## Why a skill instead of the MCP server

VectorCraft ships an MCP server (`vectorcraft-cli mcp`). Connecting it through DSH's
`@deepseek-ai/dsh-mcp-client` registers all 34 tools on every request: ~46 KB of schemas,
roughly 10–14k tokens, paid in every session and after every compaction — even when no
graphics work happens. The client has no tool filtering.

This skill routes the same capability through the CLI instead:

- The skill catalog line costs ~100 tokens while the skill is idle.
- The skill body arrives as a tool result at the end of history, so the request prefix —
  and any provider-side prefix/KV cache — stays intact.
- Work happens through `bash`, which small local models handle more reliably than large
  specialized tool sets.

The CLI covers the same command catalogue as the MCP server: `commands` (search the
catalogue), `run` (open → commands → export, batch), `convert`, `info`, `thumbnail`.

## Requirements

- macOS with VectorCraft installed (`vectorcraft-cli` lands in `/opt/homebrew/bin` via the
  app; verified against vectorcraft-cli 0.25.3).
- `jq` for catalogue filtering.

## Install

Copy `skills/vectorcraft-cli/` into the skill directory of your project (`.agents/skills/`)
or your user scope (`~/.agents/skills/`), or install from this GitHub repository with your
agent's skill installer.

## Layout

```
skills/vectorcraft-cli/SKILL.md   the skill itself
```

## Verified

Smoke-tested on 2026-12-11: SVG open, `shape.rectangle` command, PNG export
(`run --in art.svg --cmd … --export art.png`) and `convert`, both headless.