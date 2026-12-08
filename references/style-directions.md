# Ten art directions that are not the AI default

Each entry is complete on its own: pick one, copy the palette into the token block, and build. The point of a fixed direction is that episode 30 still looks like episode 1 and unlike everyone else's.

> The default look to refuse: glossy 3D render, soft bloom, shallow depth of field, teal-and-orange grade, huge glassy eyes, pastel clay creature, "cinematic 4k", slow floating camera.

---

## 1. Riso misprint
- **Palette:** ink `#1B2A6B`, coral `#F0603C`, paper `#F3E7D3`, accent `#B7D3A8`
- **Shapes:** fat ovals and blunt rectangles, no sharp corners
- **Edge:** every outline drawn twice, offset 1–2 px, second copy at 40 % opacity; halftone dots on fills
- **Motion:** 12 fps stepped; a 1-frame overshoot on every landing
- **Story fit:** small domestic catastrophes, deadpan comedy

## 2. Paper cutout
- **Palette:** kraft `#C8A87C`, oxblood `#6E1F26`, sage `#8FA37E`, cream `#F2EAD9`
- **Shapes:** cut polygons, 3–5 sides, visibly hand-angled
- **Edge:** hard 2 px drop shadow offset down-right; no gradients
- **Motion:** 8 fps; pieces slide on rails, no easing, slight wobble after stopping
- **Story fit:** fables, folk tales, workplace parables

## 3. Chalk on slate
- **Palette:** slate `#22262B`, chalk `#EDE9E0`, dust `#8C8A85`, one alarm red `#D94F36`
- **Shapes:** wobbly circles, sticks, arrows; diagrams rather than drawings
- **Edge:** 3 px rough stroke, ends slightly frayed, speckled fill
- **Motion:** hand-drawn line growth (`stroke-dasharray`), wipes
- **Story fit:** explaining a process, mock-lecture comedy, how-to jokes

## 4. Blueprint / technical
- **Palette:** blueprint `#0F2C4C`, line `#CFE3F2`, stamp `#F2C14E`, shadow `#082033`
- **Shapes:** orthographic boxes, dimension lines, callout circles
- **Edge:** 1 px white strokes, hatching for shading, no soft fills
- **Motion:** parts explode apart and reassemble on a strict grid; instantaneous swaps
- **Story fit:** machines, inventions, instruction-manual humour

## 5. Woodblock flat / ukiyo-e
- **Palette:** indigo `#1F3A5F`, vermilion `#C7402D`, ochre `#D9A441`, cream `#F1E4C9`
- **Shapes:** long horizontal bands, elegant curves, flat overlapping planes
- **Edge:** thick contour lines of varying weight; visible registration offset between colour plates
- **Motion:** panels slide horizontally like scrolls; slow, whole-frame moves
- **Story fit:** journeys, seasons, quiet punchlines

## 6. Brutalist browser
- **Palette:** black `#000000`, white `#FFFFFF`, alarm `#FF3B00` only (plus one grey `#9A9A9A`)
- **Shapes:** letters, cursors, scrollbars, 1 px boxes
- **Edge:** nothing rounded; system monospace only
- **Motion:** instantaneous state swaps, blinking caret, fast marquee
- **Story fit:** internet life, bureaucracy, meta jokes about AI content

## 7. Felt and wool
- **Palette:** mustard `#D89B2A`, moss `#4F6B4A`, plum `#5C3350`, oat `#EADFCB`
- **Shapes:** soft blobs with fuzzy perimeter, button eyes
- **Edge:** dithered 2 px fringe, stitched dashed lines
- **Motion:** 10 fps, squashy with 2-frame settles; objects drift rather than move on arcs
- **Story fit:** cosy slice-of-life, gentle surrealism

## 8. Four-colour 8-bit
- **Palette:** exactly four: `#0B1021`, `#3D5A99`, `#E8C547`, `#E8E6E3`
- **Shapes:** 8 px grid blocks, chunky silhouettes, sprite-like characters
- **Edge:** hard pixel edges only, ordered dithering for shading
- **Motion:** 8 fps, 1-tile-per-frame steps, no sub-pixel positions
- **Story fit:** game logic, quests, escalating rule jokes

## 9. Sumi ink wash
- **Palette:** ink `#1A1A18`, paper `#F4F1E8`, wash `#A8A69C`, vermilion seal `#B5341F`
- **Shapes:** single confident brush strokes, large negative space, one red square stamp
- **Edge:** pressure-varying stroke, bleeding edges
- **Motion:** very slow drifts, one decisive fast stroke per beat; long holds are allowed here only
- **Story fit:** patience, weather, small revelations

## 10. Constructivist poster
- **Palette:** red `#C1121F`, black `#141414`, cream `#EFE6D3`, steel `#5A6B7B`
- **Shapes:** heavy diagonals, circles, bold numerals, stacked type blocks
- **Edge:** flat fills, hard 45° angles, no texture
- **Motion:** rhythmic — everything moves on the same 4-beat count; type slides in as a block
- **Story fit:** slogans, labour, fake propaganda for trivial things

---

## Building an eleventh

Fill the four slots in this order, and pick each one *against* the default look:

1. **Palette:** choose a paper/ground colour first (not white, not black), then two inks, then one accent that only appears at the payoff.
2. **Shape language:** choose the geometry families; write down what is *forbidden* (e.g. "no perfect circles").
3. **Edge:** decide how a line is drawn and whether a fill can be flat.
4. **Motion grammar:** pick an fps feel and one signature move used exactly once per episode.

If the four slots could describe a generic "cute 3D animation", restart at the palette.
