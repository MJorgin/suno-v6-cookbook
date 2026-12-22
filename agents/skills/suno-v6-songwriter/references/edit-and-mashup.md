# Edits and Source Material

## Choose the operation

These Suno references were checked on 2026-12-22. Follow the controls visible for the current song and plan. The skill prepares text only.

| User wants to change | Route | What to check |
|---|---|---|
| The words shown on the song page | [Edit Displayed Lyrics](https://suno.com/release-notes/edit-lyrics-are-available-from-within-the-song-page) | Audio stays the same. Check spelling and line breaks. |
| Words the singer performs | Web [Edit Lyrics](https://help.suno.com/en/articles/15021953) | The original is retained. Compare two new versions for changes elsewhere in the music. |
| The performance, arrangement or transition in a selected span | [Replace Section in Song Editor](https://help.suno.com/en/articles/6141505), where available on [paid plans](https://suno.com/tools/lyrics-generator) | Preview both edges and check the lead voice before committing. |

## Edit Lyrics

From Library, open the song menu → Edit → Edit Lyrics. In Create's Advanced mode, find the intended occurrence in the populated Lyrics field. Change only that text, leaving the rest of the lyric sheet and settings in place. Select Edit Lyrics. The user should listen for rhythm, nearby words and vocal tone in both versions.

For an original draft, suppose verse two ends with “We left the light on by the stairs”. To change the image, provide only the line to paste over it.

```text
We left the kettle on the stove
```

If a repeated line changes in the wrong place, identify the verse and surrounding words before trying another take. A simple natural-language instruction is also possible in [v6.1](https://suno.com/v6.1) where offered. Keep such instructions outside the Lyrics field.

## Replace Section

Choose the exact region first. Keep the replacement words separate from any production direction. A prompt for the selected region could read as follows.

```text
Rebuild the second chorus with a lighter drum pattern. Keep the same lead
voice, chord movement and words. Leave a breath before the bridge.
```

## Cleared sources

Use only material the user owns or has permission to use, including the underlying composition and any recordings. Confirm consent for private voices. If unclear, offer an original text-only song. Never request account secrets, commercial recordings or a real person's vocal likeness.

**Voice memo or source audio**

```text
Use the rising melody in my original voice memo from 00:12 to 00:20
as the chorus hook. Replace the rough accompaniment with warm piano
and brushed drums. Leave out the room noises.
```

**MIDI**

Suno's [Create MIDI guide](https://help.suno.com/en/articles/14594177) documents desktop web, Create → Simple and a .mid or .midi attachment on Pro and Premier. Check the actual attachment options on other plans. MIDI contains performance instructions, so specify the sound. On Free, offer a verbal sketch of the melody without promising note matching.

```text
Use bars 1–4 of my original MIDI as the main motif. Play it on muted
trumpet with a loose swing. Leave the rests open. Add upright bass
under the repeat and keep the ending instrumental.
```

Compare the first attack, a rest and the final note against the source. These are listening targets. Exact timing is uncertain.

**Image or video**

```text
Use my dusk footage for pacing. Start with still piano chords, introduce
a soft bass pulse as the train moves, and end on one sustained chord.
Keep it instrumental.
```

Visual inspiration may cost extra credits. For exact cuts, provide a cue sheet and advise the user to verify sync on a timeline.

## Sample, isolate or mash up

- For a sample, identify a time range and one musical function, such as the bass rhythm.
- For isolation, specify the target layer. Listen for bleed during gaps before rebuilding.
- For a mashup, give each source one job. Keep the lead motif from A and the drum feel from B. Write original supporting parts.
- If unwanted details carry over, narrow the range first. Change one priority per trial. With a model picker, favor `v6.1` for a controlled rebuild and `v6.1-wild` for a new interpretation.

Source examples are `official-informed` proposals based on Suno's [v6 capabilities](https://help.suno.com/en/articles/13924481) and [v6.1 updates](https://help.suno.com/en/articles/15140993). Their specific results have not been tested.
