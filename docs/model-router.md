# Which Suno model should I use?

[中文速查](../README.zh-CN.md#如何选模型) · [Model changes](what-is-new-in-v6.md) · [Listening tests](listening-tests.md)

**Free plan** — Start with `v6-mini`. Try a short verse and chorus, listen for one problem, then revise that part. You can stay on mini for the whole song.

**Pro, Premier or Platinum** — Start with `v6.1` for a written arrangement or `v6.1-wild` for melodic alternatives. The original v6 pair is still available. Check the model picker on Create. Tools such as Studio have separate access rules.

Model access and positioning are [documented by Suno](https://help.suno.com/en/articles/13924737), checked 2026-12-22. The starting points below are cookbook recommendations (`official-informed`).

| Model | Reach for it when… | First thing to check |
|---|---|---|
| `v6.1` | You have a melody, specific production cues or two vocal parts | Did the second voice enter on the right line? |
| `v6.1-wild` | You want alternative hooks, unusual textures or a niche genre | Which melody is worth repeating? |
| `v6-mini` | You want a fast sketch or are on Free | Does the chorus fit into one breath per line? |
| `v6` | You are revisiting a September recipe or comparing versions | Can you hear the same problem on both versions? |
| `v6-wild` | You want a reference point for an older Wild experiment | How much do the melodies vary across takes? |

## Start with the task

| Goal | First move | Listen or look for |
|---|---|---|
| Finish a song from your own lyrics | [Text to song](../library/workflows/01-text-to-song.md) on `v6.1` | The hook survives the final chorus |
| Find an unfamiliar sound | [Explore then refine](../library/workflows/03-wild-to-flagship-refinement.md) on `v6.1-wild` | Pick one feature you can describe in words |
| Improve Chinese phrasing | [Chinese lyrics](chinese-lyrics.md) on `v6.1` | A polyphonic character, line ending or language switch |
| Alternate two voices | [Duet direction](../library/workflows/13-duet-direction.md) on `v6.1` | Each voice sings its own line before joining |
| Develop a memo or score | [Voice memo](../library/workflows/06-voice-memo-to-song.md) or [MIDI](../library/workflows/14-midi-to-song.md) on `v6.1` | The motif, rhythm and first downbeat |
| Interpret a photo or video | [Visual inspiration](../library/workflows/07-image-or-video-to-music.md) on `v6.1-wild` | The music follows the intended mood |
| Rebuild a part or combine sources | [Isolation](../library/workflows/09-isolate-and-rebuild.md) or [mashup](../library/workflows/10-owned-source-mashup.md) on `v6.1` | Each source has one clear job |
| Fix a drifting arrangement | [Failure diagnosis](../library/workflows/12-failure-diagnosis.md) on the same model | Change one cue or setting at a time |

A model change creates another opportunity for variation. Rewriting a Wild prompt on the standard model does **not** transfer its melody. If you need a specific take, keep that audio and start the edit from it.

## When a tool matters more than the model

| What needs changing? | Where to start | What happens |
|---|---|---|
| Words people hear | [Edit Lyrics](https://help.suno.com/en/articles/15021953) on web | Revise the lyrics in Advanced. Compare two new versions with the original, including neighboring lines. |
| Sound of one region | [Replace Section](https://help.suno.com/en/articles/6141505) in the editor, where available | Select the region, preview alternatives and listen across both joins. |
| Text people read | [Edit Displayed Lyrics](https://suno.com/release-notes/edit-lyrics-are-available-from-within-the-song-page) | Correct the displayed words. The recording stays the same. |
| Timing against a picture cut | [Studio video scoring](../library/workflows/16-studio-video-scoring.md) | Line up picture and music on the timeline in Studio 2.1. |
| A video for a finished song | [Visuals](../library/workflows/17-song-to-visuals.md) | Plan scenes around an existing track. |
| A new direction on mobile | [Spin](../library/workflows/18-spin-exploration.md) | Explore variations using controls instead of drafting a text prompt. |

## Control a variable before switching models

- **Variety** affects how far the style can move from your prompt. Try 0 for a reference take, then increase only Variety. A setting of 0 does not make the audio deterministic.
- **Max Mode** uses more credits. For long songs, covers, style transfer or vocal continuity, try a standard pass first. If you test Max, keep the model and lyrics fixed.
- **Cost**. Suno lists 10 credits for a standard v6.1 generation of two songs. Images, video and Max can increase the cost. Speed alone does not establish a per-song discount for mini. Check the displayed cost before generating.

See [Suno’s v6.1 controls and pricing FAQ](https://suno.com/v6.1) and [v6 FAQ](https://help.suno.com/en/articles/13924481). For a model comparison, leave both controls unchanged and use the [six listening protocols](listening-tests.md).
