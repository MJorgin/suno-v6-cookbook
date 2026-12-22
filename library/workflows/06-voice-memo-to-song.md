# Voice Memo to Song

## When to use

Use this to turn a hummed melody, sung fragment, phone recording, or rough instrumental idea into a complete arrangement.

## Recommended model

Try `v6.1` for a specific phrase or `v6.1-wild` for different backing arrangements.

## Inputs

- A voice memo that you own or have rights to use
- The timestamp containing the useful idea
- Target genre and language
- Whether to preserve melody, rhythm, lyrics, vocal timbre, or mood
- Desired final structure

## Recipe

1. Confirm that you own or have rights to the recording and that it contains no unauthorized third-party performance.
2. Save the clearest phrase as a separate file. Keep the original recording available for comparison.
3. State the timestamp relative to the file you attach. A trimmed file has a new starting point.
4. Separate source attributes from new production choices.
5. Listen for the same phrase entrance, contour and held notes. Compare a second arrangement only after identifying which detail matters most.

## Copy-ready template

```text
Create an original song from my voice memo. I own or have rights to use this source.

Source:
<file name>, useful timestamp <mm:ss-mm:ss>.

Preserve from the source:
- <melody / rhythm / lyric phrase / emotional mood>

Do not preserve:
- <background noise / uncertain words / rough timing>

Target:
<language>, <genre>, <structure>, <vocal direction>, <instrumentation>.
Build a studio arrangement with a clear lead.
```

## What to preserve

Keep the melodic or rhythmic intent. Leave room noise, distortion and accidental conversation out of the upload.

## Failure signals

- The result merely adds effects to the raw memo.
- Lyrics from an unclear mumble are invented incorrectly.
- The melody disappears under a generic beat.
- Source noise becomes a rhythmic feature.

## Next iteration

If the model invents words, provide the corrected lyrics as plain lines under a section cue. Use brackets for directions. If the performance is hard to hear, try [MIDI to Song](./14-midi-to-song.md) with your own transcription.

## Evidence

`official` — [v6 creation tools](https://suno.com/blog/introducing-v6) and the [current models](https://help.suno.com/en/articles/13924737).

`official-informed` — The template and listening checks are practical suggestions.
