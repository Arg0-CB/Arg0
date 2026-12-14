# Arg0 official skills

`SKILL.md` packages for the Arg0 file formats, usable by any agent that
reads the SKILL.md convention (Claude, Codex, Devin, …).

| Skill | Format |
| --- | --- |
| `arg0-tasks-md` | `.tasks.md` — checkbox task queues with `key: value` metadata, Bot claims, `needs:`/`answer:` turn-taking, `run:` dispatch |
| `arg0-canvas-md` | `.canvas.md` — `## @canvas` YAML whiteboard blocks (nodes, edges, layout) |

## Using a skill outside Arg0

Copy the skill directory into your agent's skills folder — that is all the
install step is.

```bash
git clone https://github.com/Arg0-CB/Arg0.git
cp -r Arg0/skills/arg0-tasks-md ~/.agents/skills/
cp -r Arg0/skills/arg0-canvas-md ~/.agents/skills/
```

Common skill locations:

- Cross-agent standard: `~/.agents/skills/`
- Claude: `~/.claude/skills/`
- Codex: `~/.codex/skills/`
- Devin: `~/.config/devin/skills/`
- Project-local: `<repo>/.agents/skills/` (or your agent's equivalent)

If Arg0 Desktop is installed you do not need this repo — the app bundles
these skills and installs them from **Settings → Skills & Tools**.

## Canonical source

These files are a **published copy — do not edit them here.** The canonical
source lives in the desktop repository at
`arg0_desktop/resources/skills/<name>/`. Changes are made there and synced
to this repo.

The `<!-- arg0-official: <name> v<n> -->` comment near the top of each
`SKILL.md` is the app's bundled-version marker — the desktop update
checker uses it to offer updates. Keep it intact when copying.

## Sync procedure (maintainers)

Run from the `arg0_desktop` repo root whenever the canonical skills change
(before each release that ships updated skills):

```bash
# Replace /path/to/Arg0 with a checkout of this repo.
rsync -a --delete resources/skills/arg0-tasks-md/  /path/to/Arg0/skills/arg0-tasks-md/
rsync -a --delete resources/skills/arg0-canvas-md/ /path/to/Arg0/skills/arg0-canvas-md/

cd /path/to/Arg0
git diff --stat skills/            # review the sync
git add skills/
git commit -m "skills: sync official skills from desktop"
git push
```

Rules:

- Copy the whole skill directory verbatim, assets included — never
  hand-edit the public copy.
- Bump the `v<n>` in the `<!-- arg0-official: -->` marker of the
  *canonical* file when the content changes, so app update checks can
  offer the new version to users who have a copy installed.
- Before publishing, re-check the skill text for internal paths, personal
  information, or descriptions of unimplemented features.
