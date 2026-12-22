# Sample Riff to Beat

## When to use

Use this to build a new beat or arrangement around an owned riff, loop, melodic fragment, percussion pattern, or other cleared audio source.

## Recommended model

Start with `v6.1` to describe exactly where a riff belongs. For a looser interpretation of the same phrase, try `v6.1-wild`.

## Inputs

- Cleared source audio
- Timestamp of the riff
- Whether to preserve pitch, rhythm, timbre, or groove
- Target genre and tempo
- Rules for drums, bass, and harmony

## Recipe

1. Use only audio you own, created, or have permission to sample and transform.
2. Isolate the best timestamp and describe it in words.
3. State whether the source should remain recognizable or act as a hidden texture.
4. Give the source one job, such as carrying the hook or answering the bass.
5. Ask for original drums, bass and supporting parts. Listen for whether the kick and the riff land on the same beat after each repeat.

## Copy-ready template

```text
Build an original beat around my cleared source audio. I own or have rights to use this sample.

Source:
<file name>, timestamp <mm:ss-mm:ss>.
Element to use: <riff / bass note / percussion / texture>.
Recognition level: <clearly featured / partially transformed / hidden texture>.

New production:
<genre>, <tempo>, <drums>, <bass>, <harmony>, <structure>.

Preserve the source's <pitch/rhythm/timbre/groove>.
Create original surrounding parts and do not imitate any named song or artist.
```

## What to preserve

Preserve one source feature with intent. If pitch, rhythm, and timbre are all forced to remain, the new beat may have little room to develop.

## Failure signals

- The output sounds like a copy of a known track.
- The sample is buried under unrelated drums.
- Timing changes make the groove unstable.
- The model treats background noise as part of the riff.

## Next iteration

If timing slips, move the source boundary to the first attack and keep the tempo fixed. If another part competes with the riff, try [Isolate and Rebuild](./09-isolate-and-rebuild.md).

## Evidence

`official` — [v6 creation tools](https://suno.com/blog/introducing-v6) and the [current models](https://help.suno.com/en/articles/13924737).

`official-informed` — The template and listening checks are practical suggestions.
