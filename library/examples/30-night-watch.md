---
id: night-watch
title: Night Watch
language: en
genre: acoustic-folk
workflow: long-song-continuity
model: v6.1
inputs: [text]
evidence_tier: official-informed
verified: false
created_at: 2026-12-22
updated_at: 2026-12-22
tags: [long-form, repeated-chorus, vocal, fidelity]
---

## Goal
Use a repeated refrain as a reference point to check clarity at the end of a longer song.

## Model
`v6.1` as the candidate and `v6` as the baseline in [listening test 6](../../docs/listening-tests.md#6-long-song-continuity).

## Inputs
Text only. Use one generation per trial, without extending a short result. The target is four minutes. Record the actual duration.

## Style Prompt
```text
Four-minute acoustic folk song at 72 BPM, 4/4. Leave two bars for each sung line. One close, dry alto, steady fingerpicked guitar, upright bass and a brushed snare. Keep the chorus melody, arrangement and vocal distance the same every time. Let the guitar take the interlude.
```

## Exclude Styles
Choir, key changes, final crescendo, heavy reverb, tempo ramps.

## Lyrics or Edit Instruction
```text
[Intro - four bars of guitar]

[Verse 1]
I took the keys at half past ten
The river wore a coat of tin
The keeper said the lock sticks twice
And showed me how to break the ice

[Chorus]
Keep the little lantern bright
Count the barges through the night
One for timber, two for grain
Three to bring you home again

[Verse 2]
A gull came tapping at the glass
The tide ran backwards through the grass
I heard a chain against the pier
And held my breath so I could hear

[Chorus]
Keep the little lantern bright
Count the barges through the night
One for timber, two for grain
Three to bring you home again

[Interlude - sixteen bars of guitar]

[Verse 3]
At dawn the last boat edged in slow
A yellow sleeve waved from below
I knew the patch beside the seam
The one I sewed at seventeen

[Final chorus]
Keep the little lantern bright
Count the barges through the night
One for timber, two for grain
Three to bring you home again

[Outro - four bars of guitar]
```

## Expected Result
The first and last refrains should be easy to compare. Listen to the consonants in little, barges, timber and grain, and the guitar attacks underneath.

## Failure Modes
The take finishes early, skips a chorus, adds a wall of harmony, or loses detail while the arrangement stays the same.

## Next Iteration
If both models shorten the song, try a longer instrumental interlude in a new comparison. If testing Max Mode later, keep one model fixed and check the extra cost before generating.

## Evidence
Evidence tier: `official-informed`. [Suno reports improved long-song consistency](https://help.suno.com/en/articles/15140993) and [describes Max Mode](https://suno.com/v6.1). This duration and refrain test has no recorded results.
