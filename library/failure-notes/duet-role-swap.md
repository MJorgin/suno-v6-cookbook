# Duet Role Swap

## Symptom
The first singer takes both verses, or the second singer starts harmonizing before the intended answer.

## Likely cause
The two parts have similar descriptions, or the arrangement asks for harmony throughout while the verse cues request solo voices.

## Conservative repair
Remove the global harmony request. Put one cue before each solo, such as `[Verse 1 - alto solo]` and `[Verse 2 - tenor solo]`. Listen for the first word sung by each voice. Keep the language, key and words unchanged.

## Exploratory repair
Test a full verse per singer before trying line-by-line call and response. Add one shared phrase only after the handoff is clear. See [Duet Direction](../workflows/13-duet-direction.md) for an original lyric and the limits of production cues.
