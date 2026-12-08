---
name: distinctive-cartoon-shorts
description: Build short animated cartoons and cartoon series that look deliberately unlike the generic AI-video look, rendered as code (self-contained HTML/SVG/CSS) instead of a paid video model. Use when asked to make an animated short, cartoon episode, cartoon series, character sheet or storyboard, or to make AI cartoons/series stand out from the mass of look-alike AI content. Ships English and Russian caption tracks, art-direction tokens, silhouette-first character construction, a six-beat timing sheet, the build, export, and an anti-cliché quality gate.
---

# Distinctive cartoon shorts

Turn one premise into a finished short (15–45 s) that could not be mistaken for a hundred other AI cartoons.

## Non-negotiables

1. **Art direction is chosen before anything is drawn.** A palette and shape language fixed first is what makes a series recognizable. Drawing first reproduces the default look.
2. **The default output is code-rendered vector animation**: one self-contained HTML file with inline SVG and CSS keyframes. No video-generation API, no render farm, no external assets, no downloads. It is free, deterministic and editable line by line.
3. **Every episode obeys one formal rule** (the series' "weird rule") that the story pays off. Without it, episodes are interchangeable.
4. **Specificity beats polish.** A short about one particular absurd thing reads as authored. A short about "a lonely robot" reads as generated.
5. **Every caption exists in all requested languages in the same file**, switched by `?lang=` — not duplicated into per-language copies that drift apart.
6. **Never imply video generation that did not happen.** Say "vector-animated short, rendered from code".

## Step 1 — Brief in one pass

Establish, and if missing assume a default in one line and keep going:
- premise, one sentence (a want + an obstacle), not a theme
- platform/aspect: `9:16` (default), `1:1`, `16:9`
- length: 15 s / 30 s (default) / 45 s
- on-screen language: `en` (default), `ru`, or both at once via `?lang=` — see `references/language-and-captions.md`
- one-off or episode N of a series

Do not interrogate the user with a questionnaire. State the assumptions and proceed.

## Step 2 — Art direction (pick, don't browse)

Choose **one** direction from `references/style-directions.md`, or build one with the same four slots:

| slot | what it fixes |
|---|---|
| palette | 3 inks + 1 accent, as hex, with one colour consciously banned |
| shape language | 2–3 geometry families only (e.g. fat ovals + hard triangles) |
| edge / texture | how lines, fills and edges are treated |
| motion grammar | how things move and at what frame rate feel |

Write it as a token block and quote it everywhere afterwards:

```css
:root{ --ink:#1B2A6B; --coral:#F0603C; --paper:#F3E7D3; --accent:#B7D3A8;
       --cadence:6; --line:2px; }
```

`--cadence` is **steps per second** handed to `steps()`, not fps: 6 gives a 12 fps feel, 4 gives 8 fps, 3 gives 6 fps. Changing it is the fastest legitimate way to change a series' texture.

**Sameness test:** if the description of the look could be posted, unchanged, by a hundred other accounts, change the palette or the shape language — never the story. Glossy 3D, bloom, teal-and-orange grading, huge glassy eyes, "cinematic 4k", pastel clay creatures: all banned defaults, see `references/anti-cliche.md`.

## Step 3 — Characters

Build each character from **exactly three shapes + one signature prop**.

- It must read as a black silhouette at 64 px. If not, simplify until it does.
- One feature is out of proportion on purpose; that is the identity.
- Assign colour by **value contrast** against the background, not hue alone: the character must stay legible in greyscale.
- Across a series, geometry is locked. Only props, wardrobe and one accessory change.

## Step 4 — Six-beat timing sheet

Write the beats as timed lines before animating. Scale the numbers to the chosen length; the ratios are what matter.

| beat | 30 s cut | job |
|---|---|---|
| hook | 0.0–1.5 s | motion or a strange image, before any explanation |
| establish | 1.5–7 s | the character visibly wants one object / door / cake |
| escalation | 7–16 s | two attempts, each failing differently and faster |
| turn | 16–23 s | the series' formal rule pays off |
| resolution | 23–28 s | the want resolves, but not as asked |
| loop button | 28–30 s | last frame echoes the first, so replay is satisfying |

Rules of thumb: no static shot longer than 2 s; every beat changes at least two of position, scale, colour field. Write the captions in every language at this stage, in columns of the same beat sheet, so a mistranslation is caught before it is animated.

## Step 5 — Build

Start from `assets/short-template.html` (a working 9:16 stage, scene timeline, scrub support, loop, EN/RU captions). Keep it one file.

Technical rules:
- `.stage` fixes the aspect ratio; each scene is a `<section class="scene">`, activated by `.is-on`.
- Palette through CSS custom properties only. No hard-coded hex inside scenes.
- Animate `transform` and `opacity` only. Step the feel with `steps(var(--cadence))` at the chosen cadence; use linear easing for anything mechanical.
- Put each animation on the element whose *class* changes when a scene starts, so re-entry restarts it. Do not animate inside `<use>`; duplicate small character groups instead.
- Captions are real text (for legibility and later translation), sized in `cqw` against the stage container.
- Timeline lives in one array (`const D=[...]` seconds per scene) and supports `?t=12.5` to freeze a frame — that is how frames get exported. The freeze pauses and seeks every animation to the offset inside the scene, so stepping `?t=` by `1/24` s yields distinct frames instead of repeats.
- No hotlinked images, fonts or audio. Inline SVG, system or self-hosted fonts only.

### Captions and languages

One caption element per scene, one `<span lang>` per language:

```html
<p class="caption"><span lang="en">Fork. Second attempt.</span><span lang="ru">Вилка. Попытка номер два.</span></p>
```

`.stage[data-lang="…"]` shows exactly one span; `?lang=ru` (or `?lang=en`) sets it, unknown tags fall back to English, and `<html lang>` follows so screen readers and hyphenation agree. Russian sets 15–25 % longer, so it drops a type size and gains `hyphens:auto`; never shrink the English to match. Add a language by adding a span to every caption, one rule to the CSS and its tag to the `SUPPORTED` list — never by duplicating the file. Details and the translation rules are in `references/language-and-captions.md`.

## Step 6 — Export

- **Video:** play the stage at 1× and record it (browser recorder), or step `?t=` in `1/24 s` increments, capture frames, and encode with ffmpeg. Keep a `frames/` folder out of the deliverable.
- **Per language:** export once per `?lang=` value from the same file; the artwork is identical, only the caption layer changes.
- **Voice / music:** add afterwards in an editor; keep audio as separate tracks, never baked into the animation file.
- **Deliver:** the HTML file, the token block (the style bible), the beat sheet with real timings, and one sentence naming what makes this episode different from the last one.

## Step 7 — Gate (fix before delivering)

- [ ] Reads at 64 px silhouette; background removed, still recognizable.
- [ ] Greyscale thumbnail: character still separates from background.
- [ ] Two-colour-only thumbnail still looks intentional.
- [ ] Every scene changes state inside 2 s.
- [ ] No banned default (glossy 3D, bloom, teal/orange, glassy eyes, "cinematic").
- [ ] The formal rule visibly pays off in the turn beat.
- [ ] First and last frame rhyme (loop).
- [ ] Palette contains only tokens; no stray hex.
- [ ] Text is real text, spelled correctly, and readable at 1× on a phone.
- [ ] Every caption exists in every language offered, and each one fits its two lines without shrinking the type.
- [ ] Switching `?lang=` changes no geometry, timing or animation.
- [ ] Nothing copied: no living artist named as a style target, no copyrighted character, logo or audio.

## Series mode

Write a half-page bible before episode 2:
- **title-card rule** (one fixed layout, changing only one element per episode)
- **four recurring motifs** the audience can recognize with the sound off
- **the formal rule** and how it can pay off differently each time
- **episode formula**: "each episode, one household object gets a job" — a machine, not a genre
- **cast:** three shapes each, geometry locked
- **one variation axis per episode**, rolled from the dice in `references/anti-cliche.md` (setting, prop, banned colour, ending type…)
- **continuity list:** what must never change
- **language set:** which languages every episode ships, and who rewrites the jokes in each

Never reuse the previous episode's gag. Reuse the *structure*.

## Guardrails

- Translate style references into traits (shape, edge, palette, motion), never into an artist's name as a target.
- No copyrighted characters, logos, real brand marks or licensed music.
- Don't claim a model generated anything; the code did.
- If a paid video service is genuinely wanted, say what it adds and that this skill does not need it to finish the short.
