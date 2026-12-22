---
id: silent-stairs
title: Silent Stairs
language: en
genre: english-indie-pop
workflow: text-to-song
model: v6.1
inputs: [text]
evidence_tier: official-informed
verified: false
created_at: 2026-12-22
updated_at: 2026-12-22
tags: [production-cues, dynamics, arrangement, drums]
---

## Goal
Move a drum entrance and exit using local cues while the style prompt supplies just the palette.

## Model
`v6.1` for cue following. Use [listening test 4](../../docs/listening-tests.md#4-bracketed-production-cues) to compare models.

## Inputs
Text only. Leave the instrument changes inside Lyrics so you can hear whether the changes line up with the words.

## Style Prompt
```text
Small-room indie pop, 90 BPM, straight eighths. A close, unhurried lead, nylon guitar, electric bass and a dry acoustic drum kit. Short natural room sound.
```

## Exclude Styles
Handclaps, shakers, programmed beats, layered backing vocals.

## Lyrics or Edit Instruction
```text
[Verse - voice and guitar only]
I know the stair that tells on me
The third one from the ground
I take the long way past the rail
And never make a sound

[Chorus - drums enter on the first word]
Wake up, the street is turning blue
The milk truck beat me home to you

[Bridge - drums stop]
Your note is on the kitchen chair
A coffee ring around my name

[Final chorus - drums return on the first word]
Wake up, the street is turning blue
The milk truck beat me home to you
```

## Expected Result
Listen for a bare opening, the first beat on Wake, a drum-free note scene and the return of the kit on the last Wake.

## Failure Modes
A count-in spoils the opening, the beat carries over the bridge, or the band waits a line before entering.

## Next Iteration
Run a separate control with plain `[Verse]`, `[Chorus]`, `[Bridge]`, `[Final chorus]` labels. Any difference is worth logging even if the stripped version wins.

## Evidence
Evidence tier: `official-informed`. [Suno documents stronger bracketed cues](https://help.suno.com/en/articles/15140993). These four timing targets are proposed checks.
