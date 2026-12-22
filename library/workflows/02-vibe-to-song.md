# Vibe-to-Song

## When to use

Use this when you have a mood, scene, visual reference, playlist feeling, or emotional keyword but do not yet have fixed lyrics.

## Recommended model

For a range of melodies, start with `v6.1-wild`. For a tighter brief, try `v6.1`. On Free, use `v6-mini` for both steps.

## Inputs

- A scene or emotional contrast
- One genre and a pair of instruments
- Language preference
- Whether the result should be instrumental, vocal-forward, or humming-led
- A short list of unwanted clichés

## Recipe

1. Describe the scene in motion, such as rain sliding down the windows of a night bus.
2. Name one genre and a production detail, such as a dry room or a long reverb tail.
3. Choose how the energy changes, such as a quiet build followed by a sudden lift.
4. Compare the same brief across takes before changing the mood words.
5. Describe the best detail in one line and use it in a [refinement pass](./03-wild-to-flagship-refinement.md).

## Copy-ready template

```text
Create an original <language or instrumental> mood piece.

Scene:
<place>, <time>, <weather/light>, <character action>.

Feeling:
<emotion> with an undercurrent of <second emotion>.

Music:
<genre>, <tempo range>, <core instruments>, <energy curve>.

Voice:
<instrumental/humming/wordless/full lyrics>, <delivery>.

Explore surprising choices, but keep the result coherent and singable.
Exclude: <cliché or instrument to avoid>.
```

## What to preserve

Preserve the scene, central emotion, and energy curve when moving from wild exploration to flagship refinement.

## Failure signals

- The output is atmospheric but has no song form.
- Too many visual details become random sound effects.
- The result sounds like a generic stock mood track.
- `v6.1-wild` produces a strong texture but unusable structure.

## Next iteration

Keep only one signature texture from the wild result, add a verse/chorus form, and listen for a stronger refrain. If you prefer ingredient controls, try [Spin](./18-spin-exploration.md).

## Evidence

`official` — [v6 creation tools](https://suno.com/blog/introducing-v6) and the [current models](https://help.suno.com/en/articles/13924737).

`official-informed` — The template and listening checks are practical suggestions.
