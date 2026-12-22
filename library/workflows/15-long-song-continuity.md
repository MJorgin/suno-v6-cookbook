# Long-Song Continuity

## When to use

The first chorus sounds clear, but the last one loses consonants, develops hiss or drifts into a different arrangement.

## Recommended model

Start with `v6.1` in standard mode. Where available, compare **Max Mode** in a second pass if the longer arrangement still drifts. Max uses extra Song credits. Check the displayed cost first.

## Inputs

- A complete original lyric sheet or a section map for an instrumental
- One repeated passage with identical words or a recurring instrumental motif
- A short list of deliberate changes in the last section

## Recipe

1. Choose a recurring phrase and name the instrument or vocal that should carry it each time.
2. Map each new section to one change. For example, introduce bass in verse two and remove drums for the bridge.
3. Generate in standard mode and note the timestamps of the first and final refrain in each version.
4. Compare those passages at similar perceived volume. Note lost consonants, unintended tonal changes and instruments that start masking the lead.
5. For a mode comparison, keep lyrics, prompt, model and Variety fixed. For a model comparison, keep the mode fixed and change only the model. Record all outcomes, including weak ones.

## Copy-ready template

Use as a style brief alongside your full lyrics.

```text
A slow four-minute folk ballad. Warm alto, upright piano and brushed snare.
Verse one starts with piano alone. Bass enters in verse two.
Keep the same close lead, piano rhythm and hook across all three choruses.
The bridge drops to voice and piano. Bring the snare back for the last chorus.
End on a clear repeat of the title with one held piano chord.
```

## What to preserve

Keep the refrain's words, lead vocal and rhythm stable. Treat the duration as a target and record the actual length.

## Failure signals

- The final refrain sounds muffled even at a matched listening level.
- A new lead voice takes over without a cue.
- Extra layers hide the hook or bury the ending.

## Next iteration

Remove one added layer from the last chorus. If the problem is confined to the ending, try [Section Replacement](./05-section-replacement.md). See [Late-Song Drift](../failure-notes/late-song-drift.md) and [Night Watch](../examples/30-night-watch.md).

## Evidence

`official` — Suno describes [long-track fidelity improvements](https://help.suno.com/en/articles/15140993) and [Max Mode costs and uses](https://suno.com/v6.1).

`official-informed` — Comparing repeated refrains is a proposed listening method. A single pair of takes cannot establish a general quality gain.
