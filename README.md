# skills

The skills that lived here have moved to [arkaydeus/ork-skills](https://github.com/arkaydeus/ork-skills). This repository no longer holds any skills.

## Moved

`motion`, `bun-testing`, `unslop` and `website-audit` now live in [arkaydeus/ork-skills](https://github.com/arkaydeus/ork-skills):

```bash
npx skills add arkaydeus/ork-skills --skill motion
npx skills add arkaydeus/ork-skills --skill bun-testing
npx skills add arkaydeus/ork-skills --skill unslop
npx skills add arkaydeus/ork-skills --skill website-audit
```

`npx skills add arkaydeus/skills --skill motion` no longer works. A copy already installed from this repository keeps working; add it again from ork-skills to pick up later changes.

## motion: old names

Before the move, the eleven `motion-*` skills became one skill, `motion`. Installs that still have the old names should remove them:

```bash
npx skills remove motion-studio
npx skills remove motion-render
npx skills remove motion-prompt
npx skills remove motion-maths
npx skills remove motion-principles
npx skills remove motion-engines
npx skills remove motion-sound
npx skills remove motion-critique
npx skills remove motion-export
npx skills remove motion-harness
npx skills remove motion-pricing
```

Then add `motion` from ork-skills with the command above.

| Old skill | Now, inside `motion` |
| --- | --- |
| `motion-studio` | `SKILL.md` (entry) |
| `motion-render` | `references/render.md` |
| `motion-prompt` | `references/brief.md` |
| `motion-maths` | `references/maths.md` |
| `motion-principles` | `references/principles.md` |
| `motion-engines` | `references/engines.md` |
| `motion-sound` | `references/sound.md` |
| `motion-critique` | `references/critique.md` |
| `motion-export` | `references/export.md` |
| `motion-harness` | `references/harness.md` |
| `motion-pricing` | `references/pricing.md` |
