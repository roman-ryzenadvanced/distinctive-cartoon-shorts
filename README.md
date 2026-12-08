# Distinctive cartoon shorts

A skill for making short animated cartoons — and cartoon series — that do not look like the mass of AI video.

The default output is a **self-contained HTML file**: inline SVG, CSS keyframes, one scene timeline. No video model, no render farm, no external assets, no paid API. Free, deterministic, editable line by line, and it switches language with a URL parameter.

![default look refused](https://img.shields.io/badge/default_look-refused-C1121F) ![languages](https://img.shields.io/badge/captions-EN_%7C_RU-1B2A6B) ![render](https://img.shields.io/badge/render-code-B7D3A8)

## What it is for

Ask for a cartoon short, a cartoon series, a character sheet or a storyboard and the skill pushes the result away from the saturated default: glossy 3D, bloom, teal-and-orange, glassy eyes, "cinematic 4k".

It does that by fixing the things that make a series recognizable **before** anything is drawn:

1. **Art direction first** — palette, shape language, edge treatment, motion grammar. Ten complete directions are provided, plus a procedure for building an eleventh.
2. **Silhouette-first characters** — three shapes and one signature prop, readable at 64 px, legible in greyscale.
3. **A six-beat timing sheet** — hook, establish, escalation ×2, turn, resolution, loop button, with real seconds.
4. **A formal rule per series** — the "weird rule" each episode must pay off differently.
5. **Multi-language captions in the same file** — `?lang=en` / `?lang=ru`, with translation rules rather than literal translation.

## Files

```
SKILL.md                          the skill itself (frontmatter + instructions)
references/style-directions.md    ten non-default art directions, fully specified
references/anti-cliche.md         the tells, the replacement habits, the constraint dice, still-frame tests
references/language-and-captions.md  EN/RU caption mechanism, typography and translation rules
assets/short-template.html        working 9:16 animated short: scenes, timeline, freeze, loop, EN/RU
assets/beat-sheet-template.md     timed beat sheet with per-language caption columns
```

## Try the template

Download `assets/short-template.html` and open it in any browser. No build step, no server.

| URL | what it does |
|---|---|
| `short-template.html` | plays the loop (8 s: 1.5 + 3.5 + 3) |
| `short-template.html?lang=ru` | Russian captions, identical artwork and timing |
| `short-template.html?t=2.4` | freezes the frame at 2.4 s, animations paused and seeked |
| `short-template.html?lang=ru&t=7.5` | a frozen Russian frame, for per-language export |

`?t=` steps the whole film and pauses every animation at the offset inside its scene, so exporting frames in `1/24 s` increments yields distinct frames rather than repeats.

## Use it as a skill

The skill follows the Anthropic Agent Skills layout (`SKILL.md` with `name` + `description` frontmatter, resources loaded on demand). Install it as a folder named `distinctive-cartoon-shorts` in your skills directory, or paste `SKILL.md` as the skill instructions and attach the `references/` and `assets/` files as resources.

## Making an episode

1. One-sentence premise: a want plus an obstacle.
2. Pick an art direction and paste its token block.
3. Build the character from three shapes.
4. Fill the beat sheet — including both caption columns.
5. Start from the template, keep it one file, animate `transform` and `opacity` only.
6. Export per language; keep audio as separate tracks.
7. Run the gate in `SKILL.md` before calling it done.

## Notes

- The skill translates style references into traits (shape, edge, palette, motion), never into a living artist's name as a target.
- No copyrighted characters, logos or licensed music.
- Nothing here claims a model generated the animation: the code did.
