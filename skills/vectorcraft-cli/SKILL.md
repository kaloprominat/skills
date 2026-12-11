---
name: vectorcraft-cli
description: "Use when creating, editing, converting, or exporting VectorCraft vector art (`.vectorcraft` files, sprites, icons, illustrations): headless batch work through the vectorcraft-cli command catalog."
---

# VectorCraft CLI

`vectorcraft-cli` drives VectorCraft headlessly. Locate the binary with
`command -v vectorcraft-cli` (Homebrew installs it at `/opt/homebrew/bin/vectorcraft-cli`);
if it is not found, tell the user — do not try to install it. Verified against
vectorcraft-cli 0.25.3; if behavior differs, check `vectorcraft-cli --version`.

## Find the command

The catalog is large; never print it whole. Search ids by keyword, then read the one
entry you need:

```sh
vectorcraft-cli commands | jq -r '.[] | select(.id | test("rect|shape"; "i")) | .id'
vectorcraft-cli commands | jq '.[] | select(.id == "shape.rectangle")'
```

Without jq: `vectorcraft-cli commands | grep -oi '"id": *"[^"]*rect[^"]*"'`.

An entry looks like this (abridged):

```json
{
  "id": "shape.rectangle",
  "params": "{x, y, width, height, onLayer?: layer id|null, radius?: pt, rotation?: deg clockwise about the centre} → {id}"
}
```

`params` lists required params first, optional ones after `?`, and the return shape after `→`.
Coordinates and sizes in params are in pt; raster `--width`/`--height` are in px.

## Run a batch

```sh
vectorcraft-cli run --in art.svg \
  --cmd shape.rectangle --params '{"x":10,"y":10,"width":50,"height":30}' \
  --export art.png
```

Each step prints one JSON result, e.g. `{"command":"shape.rectangle","result":{"id":4},"step":"cmd"}`.
A failed step prints `vectorcraft-cli: step N (<id>): <reason>` on stderr and exits 1;
success exits 0 — check the exit code.

More steps, in order:

- Repeat `--cmd`/`--export` as many times as needed.
- Or pass `--commands steps.json`: a JSON array of `{"command": ID, "params": {...}}`;
  `--commands -` reads the same array from stdin. The steps from `--commands` run at the
  position of that flag, among the other `--cmd`/`--export` steps.

```json
[
  {"command": "file.new", "params": {"width": 400, "height": 400}},
  {"command": "shape.rectangle", "params": {"x": 10, "y": 10, "width": 50, "height": 30}}
]
```

Run the file as a batch:

```sh
vectorcraft-cli run --commands steps.json --export out.png
```

To create a document from scratch, omit `--in` and start with `file.new` (as above).

Raster export size: `--width`/`--height` in pixels, else `--ppi`, else `--scale`,
else the document's own resolution.

## Saving

- `run` leaves the input file untouched unless a `file.save` step is included; a
  `file.save` step overwrites the opened file in place. Otherwise results reach disk
  only through `--export`.
- Native format: `--export out.vectorcraft` writes a new `.vectorcraft` file.

## One-shot operations

- `convert IN OUT` — open and export in one call, same size flags as `run`
- `info FILE` — JSON summary: artboards, object counts by kind, fonts, import warnings
- `thumbnail --size N IN OUT` — PNG preview of the first artboard

Supported formats and all `run`/`convert` flags: `vectorcraft-cli --help`.
