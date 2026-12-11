---
name: vectorcraft-cli
description: Use when creating, editing, converting, or exporting VectorCraft vector art (sprites, icons, illustrations): headless batch work through the vectorcraft-cli command catalog.
---

# VectorCraft CLI

`vectorcraft-cli` drives VectorCraft headlessly: open a file, run catalog commands, export. Every step prints one JSON result. Locate the binary first with `command -v vectorcraft-cli`; it ships with the VectorCraft app.

## Find the command

The catalog holds ~1700 commands; never print it whole. Search ids by keyword, then read the one entry you need:

```sh
vectorcraft-cli commands | jq -r '.[] | select(.id | test("rect|shape"; "i")) | .id'
vectorcraft-cli commands | jq '.[] | select(.id == "shape.rectangle")'
```

`params` is the signature: required params first, optional after `?`, return shape after `→`.

## Run a batch

```sh
vectorcraft-cli run --in art.svg \
  --cmd shape.rectangle --params '{"x":10,"y":10,"width":50,"height":30}' \
  --export art.png
```

Steps run in order. Repeat `--cmd`/`--export`, or feed many steps with `--commands steps.json` — a JSON array of `{"command": ID, "params": {...}}` (or `-` for stdin, interleaved with the other flags). Errors name the failing step. Raster export size: `--width`/`--height` in pixels, else `--ppi`, else `--scale`, else the document's own resolution.

## One-shot operations

- `convert IN OUT` — open and export in one call, same size flags as `run`
- `info FILE` — JSON summary: artboards, object counts by kind, fonts, import warnings
- `thumbnail --size N IN OUT` — PNG preview of the first artboard

## Notes

- Runs headless: no window opens; commands execute in a session without UI.
- Readable and writable formats, and every flag of `run`/`convert`: `vectorcraft-cli --help` — the authoritative list, kept out of this file so it cannot go stale.