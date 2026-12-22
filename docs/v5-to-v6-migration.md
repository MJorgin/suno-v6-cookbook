# Moving a V5, V5.5 or v6 recipe to v6.1

Suno [retired the models before v6](https://help.suno.com/en/articles/13924481). Existing songs remain in your library. The [five current models](https://help.suno.com/en/articles/13924737) include the original v6 family, so September prompts can still serve as comparisons.

## Keep a copy of the original

Save the lyrics, style, exclusions, source permissions and settings, including the model that produced the take. Keep V5-specific methods marked `legacy-v5` until tested again. A model label on an old case describes its intended use at the time.

## Translate the musical intent

Keep the genre, instruments, vocal range, lyric density and arrangement arc. Give one important event a location in the song. Recheck old slider settings in the current interface.

**Starting point**

```text
Late-night folk pop, intimate vocal, guitar, light rhythm, strings.
```

**Style for a new take**

```text
Late-night acoustic folk pop. Close alto over fingerpicked guitar.
Keep the verses bare. Let the chorus breathe between each line.
```

**Lyrics with two events to listen for**

```text
[Verse - guitar alone under the lead]
The porch swing taps the kitchen wall
I leave your coat out in the hall
[Chorus - brushed snare enters]
Leave the hallway light on low
[Final chorus - strings join]
Leave the hallway light on low
```

## Choose the comparison

- For an existing v6 text prompt, generate the same inputs on `v6` and `v6.1`. Keep settings fixed and record both takes from each run. Repeat separately for `v6-wild` and `v6.1-wild` if you care about variety.
- On Free, use `v6-mini` for both runs. Compare one prompt change, such as adding the strings cue. Record this as a cue test.
- If the existing performance matters, start from the recording and use [a lyric edit](../library/workflows/04-lyric-micro-edit.md) or [a section edit](../library/workflows/05-section-replacement.md). Keep the original as a reference.

The new wording is a `working-hypothesis`. Use the [listening log](listening-tests.md) to record whether drums and strings entered on cue, including any misses.
