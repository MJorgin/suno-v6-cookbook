---
id: porch-light-edit
title: Porch Light Edit
language: en
genre: acoustic-folk
workflow: lyric-micro-edit
model: v6.1
inputs: [audio, text]
evidence_tier: official-informed
verified: false
created_at: 2026-12-22
updated_at: 2026-12-22
tags: [edit-lyrics, preservation, stress, acoustics]
---

## Goal
Move a porch light to the hall without moving the emotional landing of the line. Listen for changes beyond the single word.

## Model
`v6.1` is the source song model here. Record the model shown during Edit Lyrics separately, or mark it unknown if hidden.

## Inputs
Choose a Library song you own or have permission to edit. To build a repeatable source, generate the block below with the given style. Pick the first take that sings the line correctly and record its timestamp. [Listening test 5](../../docs/listening-tests.md#5-edit-lyrics) uses that same source for every edit.

## Style Prompt
For the source only. Keep the loaded style unchanged when editing.

```text
Acoustic folk, 84 BPM, solo low lead, thumb-picked guitar and a brushed snare. Hold the last word of each chorus line for two beats.
```

## Exclude Styles
For the source, omit harmony vocals, string sections and key changes. Leave exclusions untouched during the edit.

## Lyrics or Edit Instruction
Source lyrics

```text
[Verse]
The bakery shutters are painted blue
I count the windows up to you
A kettle clicks, a taxi leaves
My coat is dripping at the sleeves

[Chorus]
You left the porch light on for me
I left my wet shoes by the door
The stairs remember both my feet
Like I was here the night before
```

On the web, open the song menu → Edit → Edit Lyrics. In the prefilled Lyrics field, replace **only the first chorus line** with the line below. Leave every other line in place and select Edit Lyrics.

```text
You left the hall light on for me
```

## Expected Result
The new versions sing hall. Compare the pitch movement on light and the next line's guitar pattern against the source.

## Failure Modes
The new word appears only in the displayed text, the singer rushes light, or a new harmony appears on the next line.

## Next Iteration
Compare both new versions before retrying. If a neighboring line changed, start again from the original and log the drift. Never chain one trial into the next.

## Evidence
Evidence tier: `official-informed`. [Suno's Edit Lyrics guide](https://help.suno.com/en/articles/15021953) describes two new versions and possible changes elsewhere. The stress match here is untested.
