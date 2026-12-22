---
id: glasshouse-score
title: Glasshouse Score
language: en
genre: cinematic-ambient
workflow: studio-video-scoring
model: v6.1
inputs: [video, text]
evidence_tier: official-informed
verified: false
created_at: 2026-12-22
updated_at: 2026-12-22
tags: [studio, video, scoring, sync]
---

## Goal
Score a 24-second greenhouse film. Save the brightest note for the instant a drop falls from the tip of a leaf.

## Model
`v6.1` for making the music in Create. Arrange it to picture in [Studio 2.1](https://suno.com/blog/studio-2-1), available on Premier and Platinum.

## Inputs
Use your own or licensed `glasshouse.mp4` and cleared sound. Import the video into Studio as a timing reference. Example cut points are 00:06 and 00:18. With 4/4 at 80 BPM, one bar is three seconds.

## Style Prompt
Generate the music bed from text first. The video stays on the Studio timeline.

```text
Instrumental cinematic ambient, 80 BPM in 4/4. Eight bars of felt piano and a soft sustained cello. Begin with two bars of low piano. Bring in cello for four bars, then leave a single bright high piano note ringing through the last two bars.
```

## Exclude Styles
Voice, watery sound effects, percussion, dramatic risers.

## Lyrics or Edit Instruction
Use the following as a manual cue sheet. Place the music against the picture, listen with the production audio and move the music if a note misses its cut.

```text
00:00–00:06   Wide shot of glass panes. Low piano, two bars.
00:06–00:18   Camera approaches the leaf. Cello enters, four bars.
00:18–00:24   Drop falls. High note on frame of release, two bars of decay.
```

## Expected Result
At the release frame the high note starts, and you can still hear the recorded drop. The last resonance ends inside the shot.

## Failure Modes
The generated pulse drifts, a musical pickup pushes the cue late, or the high note masks the location recording.

## Next Iteration
Split the final note into its own audio clip and align its attack to the release frame in the video preview. Check the previous join for a click.

## Evidence
Evidence tier: `official-informed`. [Video Tracks in Studio](https://help.suno.com/en/articles/15371713) supports timeline editing and synced preview. The timings are an untested arrangement plan.
