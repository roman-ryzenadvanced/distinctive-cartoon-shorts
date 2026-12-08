# Captions and languages (EN / RU, plus how to add one)

The short is one HTML file per episode, and **every language lives in that file**. Two copies of the artwork will drift; one artwork with a caption layer will not.

## The mechanism

```html
<p class="caption"><span lang="en">It works. Nobody is happy.</span><span lang="ru">Работает. Только никто не рад.</span></p>
```

```css
.caption [lang]{display:none}
.stage[data-lang="en"] .caption [lang="en"],
.stage[data-lang="ru"] .caption [lang="ru"]{display:inline}
```

The template reads `?lang=ru` (default `en`, unknown tags fall back to English), sets `stage[data-lang]`, and sets `<html lang>` to match so screen readers, hyphenation and spellcheck follow.

- Play English: `file.html`
- Play Russian: `file.html?lang=ru`
- Freeze a Russian frame: `file.html?lang=ru&t=7.5`
- Fallback check: `file.html?lang=de` must render the English captions, never an empty frame.

Adding a third language: one `<span lang="…">` per caption, one selector line, one entry in `SUPPORTED`. Nothing else changes.

## Typographic rules

| rule | why |
|---|---|
| Russian drops one type step (`5cqw` → `4.6cqw`) and gets `hyphens:auto` | Russian sets 15–25 % longer than English at the same content |
| Never shrink the English to match the Russian | it makes the primary language look apologetic and inconsistent |
| Two lines maximum, per caption | a caption that wraps to three lines at phone size is a missing rewrite |
| Sentence case in both languages | RU typed in caps is a shout, not a look |
| Keep `ё` where it changes the word (всё / все) | it is meaning, not decoration |
| Russian quotes «», em dash with spaces, no space before a comma | these are the visible tells of machine-set RU |
| Numbers and units stay Latin (`3 s`, `12 fps`) unless the series is fully Russified | mixed systems read as a bug |

## Translation rules

1. **Rewrite, don't translate.** The caption is a punchline with a timing budget. A literal line that loses the joke is a bug.
2. **Keep the beat's job, not its words.** Hook = 3–6 words, escalation = the failed attempt named, turn = the rule paying off. If Russian needs different words to do that job, use different words.
3. **Jokes about objects travel; jokes about word sounds do not.** If the gag is a pun, replace it in that language with a gag about the same object and say so in the episode notes.
4. **Same number of lines, similar length.** Compare the two spans side by side at phone size before export; the shorter one usually reveals padding.
5. **On-screen text inside the artwork is content, too.** A sign, a label or a stamp in the drawing must exist as a token-driven SVG `<text>` per language, or must be a word that is identical in both.
6. **One person owns each language.** Two translators on one episode produce two voices; keep a per-language glossary of the recurring object names.
7. **Never leave a language as a machine pass and ship it.** A native read is the last gate item, not a nice-to-have.

## Series continuity

- Fix the language set in the bible ("every episode ships EN + RU").
- Lock recurring names: if the object is "the spoon" in episode 1, it is the same word in episode 9.
- The title-card rule must survive the longest language; test the longest translation first.
- Keep a `captions/` working file per episode with both columns and the changed-vs-previous note. It stays out of the deliverable.

## Quick checks

- [ ] `?lang=` switches captions only — geometry, timing and animation are identical.
- [ ] Unknown `?lang=` falls back to English with no empty frame.
- [ ] No caption exceeds two lines at 390 px wide.
- [ ] Every language reads correctly with the sound off.
- [ ] `?t=` freeze works per language, so per-language frame exports line up.
