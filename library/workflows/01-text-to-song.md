# Text-to-Song

## When to use

Use this workflow when you already know the language, genre, emotional arc, and lyric idea, and want a polished first result.

## Recommended model

Try `v6.1` for a specific arrangement or `v6-mini` for a free or quick draft. For a different melody after the hook is settled, try `v6.1-wild`.

## Inputs

- Core emotion in plain language
- Genre, period and production traits without imitating a particular performer
- Vocal direction, language, and tempo
- Original lyrics or a request for original lyrics
- Elements to exclude

## Recipe

1. Write one sentence describing the emotional story.
2. Choose genre, tempo, instrumentation, and production width.
3. Describe the lead voice in terms of range, texture and delivery, such as a bright tenor with a raspy edge.
4. Add section tags before each lyric block.
5. In Advanced mode, keep lyrics and style directions in their own fields. Use the exclusion field where available.
6. Compare the hook, first and last chorus, and any bracketed cue you asked the model to follow.

## Copy-ready template

Use the brief as a whole for a plain-language request or separate the parts for Advanced.

```text
Create an original <language> song.

Creative intent:
The song is about <specific situation>. The emotional arc moves from <starting feeling> to <ending feeling>.

Music direction:
<genre>, <tempo>, <instruments>, <production texture>. Keep the arrangement <sparse/full/cinematic/lo-fi>.

Vocal direction:
<gender-neutral description if needed>, <tone>, <delivery>, <harmony direction>.

Lyrics:
[Verse]
<original line>
<original line>
[Chorus]
<original hook>

Exclude:
- <unwanted instrument>
- <unwanted vocal style>
- <unwanted production effect>
```

## What to preserve

Preserve the story sentence, hook lyric, language, and lead-vocal temperament during later edits.

## Failure signals

- The chorus does not have a memorable repeated phrase.
- The genre changes halfway through the song.
- Dense lyrics are mumbled or sung unnaturally.
- The arrangement follows an excluded reference.

## Next iteration

If a word disappears in the chorus, shorten only that line and try again with the same settings. For a compact draft, see [Kettle Hook](../examples/35-kettle-hook.md).

## Evidence

`official` — [v6 creation tools](https://suno.com/blog/introducing-v6) and the [current models](https://help.suno.com/en/articles/13924737).

`official-informed` — The template and listening checks are practical suggestions.
