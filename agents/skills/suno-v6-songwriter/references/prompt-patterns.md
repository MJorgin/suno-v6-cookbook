# Prompt Patterns

Suno's [v6.1 FAQ](https://help.suno.com/en/articles/15140993) describes closer adherence to detailed prompts, MIDI and bracketed production cues. The wording below is `official-informed`. Exact cue labels and results remain untested.

## Give each field a job

For a new song, summarize the scene in one sentence. Supply separate blocks when the interface offers separate fields. Keep all control settings and editorial notes outside the lyrics.

**Style**

```text
Midtempo indie folk, 92 BPM. A dry upright piano carries the verse.
Brushed drums enter at the chorus. Warm, low alto singing in English,
close to the mic. Add a quiet lower harmony on the final line only.
```

**Exclude styles**, if available

```text
Arena drums, synth leads, long vocal echoes
```

**Lyrics**

```text
[Verse]
We put the chairs up two by two
You left a light above the till

[Chorus - brushed drums enter]
Save me the seat beside the door
[Low harmony joins]
I'm coming back for one song more
```

## Duets

Assign a timbre and language to each singer in the style. Repeat the same role labels at the turns in the lyrics. Put one clear instruction at each transition. See the [Cantonese and English example](chinese-lyrics.md).

```text
[Verse 1 - alto solo]
I kept the ticket from the fair
[Verse 2 - tenor solo]
I still remember what you wore
[Chorus - both voices in unison]
Meet me by the painted horses
When the lights come on once more
```

If both voices enter too early, test one change. Extend the first solo by two lines before changing the voice labels. Check whether the tenor waits for verse two.

## Long songs

Give the last chorus a recognizable anchor, such as the opening two lines and a piano figure. Name one deliberate change, such as adding a harmony. Compare the first and last choruses for intelligibility, timbre and loss of detail. Try Max Mode separately only if available and the extra cost fits the user's budget.

## Exploration and repair

| Symptom | One experiment |
|---|---|
| Every take feels too similar | Raise Variety on the same model, where available |
| A Wild take has one useful idea | Describe that idea explicitly in a new `v6.1` prompt, e.g. a half-time bridge with handclaps |
| The style drifts | Set Variety to 0 if available, or remove one competing genre |
| A chorus cue is ignored | Move the single most important cue immediately above the intended line |
| A named performer is the only direction | Translate the reference into tempo, vocal texture, register and production era |

Use `v6.1-wild` for a melody exploration if available. On Free, try a second `v6-mini` draft with one changed arrangement detail. Do not assume one generation carries audio or context into the next.
