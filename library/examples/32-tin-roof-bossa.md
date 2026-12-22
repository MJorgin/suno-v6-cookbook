---
id: tin-roof-bossa
title: Tin Roof Bossa
language: en
genre: bossa-jazz
workflow: wild-to-flagship-refinement
model: v6.1-wild
inputs: [text]
evidence_tier: official-informed
verified: false
created_at: 2026-12-22
updated_at: 2026-12-22
tags: [wild, bossa, timbre, melody]
---

## Goal
Collect two distinct answers to a sung question and carry one musical idea into a tighter arrangement.

## Model
Start on `v6.1-wild`. Use `v6.1` for a separate interpretation of the chosen idea.

## Inputs
Original text. Keep the lyrics fixed and take notes on the first two instrumental responses. No audio reference is needed.

## Style Prompt
```text
Small bossa nova trio, nylon guitar, upright bass and one unexpected lead instrument. Easy syncopation at 112 BPM, soft conversational singing. Leave two bars after each question for an instrumental answer. Let the second answer surprise me.
```

## Exclude Styles
Big-band brass, dense hand percussion, doubled vocals.

## Lyrics or Edit Instruction
```text
[Verse]
Who put the rain on the roof?
[Two-bar instrumental answer]
Who taught the spoons how to dance?
[Two-bar instrumental answer]

[Chorus]
My coffee goes cold in the cup
I leave the window open
The first little tap wakes me up
The second gets me moving
```

## Expected Result
Listen for an identifiable reply after each question. Write down the instrument and whether the reply rises, holds or falls.

## Failure Modes
A full backing band buries the responses, or a vocalist sings the cue. A new instrument alone may hide that the melody stayed the same.

## Next Iteration
Describe just one answer in the new version. For example, if you like a falling flute figure, try this style prompt with the same lyrics. A text description can suggest a contour without reproducing a recording.

```text
Small bossa nova trio, nylon guitar, upright bass and low flute. Easy syncopation at 112 BPM, soft conversational singing. Leave two bars after each question for a flute answer. Let three short notes fall, then hold the last pitch into the next guitar chord.
```

## Evidence
Evidence tier: `official-informed`. [Suno describes greater melodic variety on v6.1-wild](https://help.suno.com/en/articles/13924737). The flute is an illustration, with no auditioned take behind it.
