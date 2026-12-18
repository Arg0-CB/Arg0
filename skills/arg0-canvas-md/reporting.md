# Reporting `.canvas.md` work

A completion report is evidence, not a claim. Say what changed, what was
validated, what remains unverified, and what pre-existing problems you did not
repair.

## Required report shape

Use this structure for canvas edits:

```markdown
## Canvas edit report

- File: `<path>`
- Board(s): `<board names>`
- Intended change: `<one sentence>`
- Nodes changed: `<ids or none>`
- Edges changed: `<ids or none>`
- Other fields touched: `<fields/ids or none>`
- Validation command: `<exact command>`
- Validation result: exit `<0|1|2>`, `<n>` errors, `<n>` warnings
- Baseline comparison: added `<ids>`, removed `<ids>`, geometry-changed `<ids>`,
  metadata-changed `<ids/keys or none>`, unknown-fields-lost `<none/keys>`
- Inherited warnings not repaired: `<codes + node/edge ids or none>`
- Visual verification: `<performed + method, or not performed>`
- Unverified/uncertain: `<explicit list or none>`
```

For a new file, omit baseline rows that do not apply and state that `--new`
was used.

## Evidence rules

- Quote actual validator counts and relevant node/edge ids. Do not write
  "validation passed" when the exit code was `2` (warnings only).
- If overlap warnings remain, include the count and node ids.
- If `metadataChanged` is nonempty, explain why each changed field was part of
  the request. Otherwise treat it as a possible accidental edit and inspect it.
- If unknown fields were lost, the task is not complete: restore them or stop
  and report the data-loss risk.
- Do not claim the canvas "looks correct" unless you opened/rendered it and
  inspected the result. Parser validation is not visual verification.
- Do not claim references exist because the YAML is syntactically valid; use
  the validator's attachment check or inspect the paths.
- Do not silently repair pre-existing errors. Report them as inherited and
  separate them from mistakes introduced by your edit.

## Minimal-diff evidence

When the user asks whether the edit was minimal, use the baseline comparison
and, when available, a textual diff. The expected answer is specific:

```text
Diff touched only node n-menu (x/y) and added edge e-menu-help.
No other node metadata changed. Unknown fields lost: none.
```

A large diff is not automatically wrong, but it requires explanation. Cosmetic
reformatting is not an acceptable explanation.

## Unverified work disclosure

State limitations plainly. Examples:

- `Visual verification: not performed — no renderer was opened.`
- `Attachment check skipped because --no-attachments was required in this environment.`
- `Rotation makes bounding-box overlap imprecise; visual overlap not verified.`
- `The intended target of edge e-old was ambiguous, so it was left unchanged.`

Never convert an unverified assumption into a definitive statement.

## Repeated-mistake rule

If the same authoring mistake happens twice — yours or another agent's — do
not solve it by adding more prose instructions. Add or improve a validator
check and a regression test when the mistake is mechanically detectable.

Prose is for judgment. Mechanically checkable rules belong in
`scripts/canvas-validate.mjs` through its generated-source workflow.
