# Lyric Micro-Edit

## When to use

You want the singer to change one word or line in a song you own or have permission to edit. If the performance already sounds right and only the printed words are wrong, use **Edit Displayed Lyrics** in the song details.

## Recommended model

Start with **Edit Lyrics** on the web. Keep the song's original settings for the first pass. If using a plain-language edit with a model picker, try `v6.1`.

## Inputs

- The original recording and the section to change, including which occurrence of a repeated chorus
- The old line and the replacement
- One audible detail to protect, such as the breath before the last word

## Recipe

1. In Library, open the song menu and choose **Edit → Edit Lyrics**. Create opens in Advanced mode with the original lyrics and settings.
2. In **Lyrics**, replace only the target words. Leave the surrounding lines in place. Read the new phrase against the beat before generating.
3. Choose **Edit Lyrics**. The original remains available and Suno generates two alternatives.
4. Compare the old and new line, the next phrase and one untouched section. Listen for a different melody, voice or arrangement even if the words are right.

## Copy-ready template

For **Edit Lyrics**, paste only the replacement lyric at the chosen position. For example, replace “I left the porch light on for you” with this line.

```text
I kept the spare key by the door
```

For a separate plain-language request with the original song attached, try this instruction.

```text
In verse two only, change “I left the porch light on for you”
to “I kept the spare key by the door”.
Keep the pickup, lead vocal and final held note.
Leave the repeated line in the outro as it is.
```

## What to preserve

Keep a copy of the original and compare at the same volume. The edit aims to retain the performance, but the new versions can sound different.

## Failure signals

- The displayed words change while the sung words stay the same.
- A later repetition also changes.
- The new phrase pushes the next line off the beat.

## Next iteration

If one word crowds the beat, try a shorter synonym. If a specific time range needs a new performance, try [Section Replacement](./05-section-replacement.md). See [Lyric Edit Mismatch](../failure-notes/lyric-edit-mismatch.md) for troubleshooting or [Porch Light Edit](../examples/29-porch-light-edit.md) for a single-word test.

## Evidence

`official` — [Edit Lyrics](https://help.suno.com/en/articles/15021953), [Edit Displayed Lyrics](https://suno.com/release-notes/edit-lyrics-are-available-from-within-the-song-page) and [plain-language editing](https://suno.com/v6.1).

`official-informed` — The sample line and listening checks are suggested tests.
