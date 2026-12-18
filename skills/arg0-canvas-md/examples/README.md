# `.canvas.md` examples

The good examples are strict-mode clean: they parse, validate with no errors
or warnings under `--new --strict-overlap`, and use canonical fields.

The bad examples are intentionally defective. They are still small YAML files
that the tolerant parser can inspect, but the validator reports the checks in
this table. Use them as negative fixtures; do not copy them into real work.

| Example | Primary validator result | Check demonstrated |
|---|---|---|
| `bad/duplicate-ids.canvas.md` | error | `duplicate-node-id` |
| `bad/dangling-edge.canvas.md` | error | `dangling-edge` (the parser also reports the dropped reference) |
| `bad/overlapping-nodes.canvas.md` | warning by default; error with `--strict-overlap` or `--new` | `overlap` |
| `bad/missing-required-fields.canvas.md` | error | `missing-node-y`, `malformed-edge` |
| `bad/missing-attachment.canvas.md` | warning | `missing-attachment` |
| `bad/aliases-and-unknown-type.canvas.md` | warnings | `type-alias`, `field-alias`, `unknown-type-fallback` |

Useful commands from the skill directory:

```sh
node scripts/canvas-validate.mjs --new --strict-overlap examples/good/add-node.canvas.md
node scripts/canvas-validate.mjs examples/bad/duplicate-ids.canvas.md
node scripts/canvas-validate.mjs --strict-overlap examples/bad/overlapping-nodes.canvas.md
```

The validator exits `1` for errors and `2` for warnings only. A warning is
still a finding to report; it is not a clean pass.
