# vectorcraft-skill

An agent skill for driving VectorCraft vector graphics through `vectorcraft-cli` —
headless, from the shell, with one JSON result per step.

## Why a skill instead of the MCP server

VectorCraft ships an MCP server (`vectorcraft-cli mcp`). Connecting through an MCP client
that registers every advertised tool — DeepSeek Harness's `@deepseek-ai/dsh-mcp-client`
does, with no tool filtering — puts all 34 schemas in every request: ~46 KB, roughly
10–14k tokens, paid in every session and after every compaction — even when no graphics
work happens.

This skill routes the same capability through the CLI instead:

- The skill catalog line costs ~100 tokens while the skill is idle.
- The skill body arrives as a tool result at the end of history, so the request prefix —
  and any provider-side prefix/KV cache — stays intact.
- Work happens through `bash`, which small local models handle more reliably than large
  specialized tool sets.

The CLI covers the same command catalog as the MCP server: `commands` (search the catalog),
`run` (open → commands → export, batch), `convert`, `info`, `thumbnail`.

## Requirements

- macOS with VectorCraft installed. `vectorcraft-cli` ships with the app and lands at
  `/opt/homebrew/bin/vectorcraft-cli` under Homebrew; verified against vectorcraft-cli
  0.25.3.
- `jq` for catalog filtering (the skill also documents a `grep` fallback).

## Install

Copy `skills/vectorcraft-cli/` into the skill directory of your agent:

- DeepSeek Harness: `.agents/skills/` (project) or `~/.agents/skills/` (user scope)
- Claude Code: `.claude/skills/`

or install from this GitHub repository with your agent's skill installer.

## Verified

Smoke-tested on 2026-12-11: SVG open, `shape.rectangle` command, PNG export
(`run --in art.svg --cmd … --export art.png`), `convert`, create-from-scratch via
`file.new`, and native `.vectorcraft` export — all headless. `run` leaves input files
untouched unless a `file.save` step is included.
