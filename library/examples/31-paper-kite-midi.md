---
id: paper-kite-midi
title: Paper Kite MIDI
language: en
genre: cinematic-ambient
workflow: midi-to-song
model: v6.1
inputs: [midi, text]
evidence_tier: official-informed
verified: false
created_at: 2026-12-22
updated_at: 2026-12-22
tags: [midi, motif, melody, clarinet]
---

## Goal
Turn a four-bar melody into a chamber cue whose little rest in bar two remains audible.

## Model
`v6.1` for melody following. Check your desktop web account for MIDI upload in Create → Simple.

## Inputs
Open [paper-kite.mid](../../assets/paper-kite.mid) and choose **Download raw file** on GitHub. This original four-bar score is included under [CC BY 4.0](../../LICENSE). Suggested credit: “Paper Kite” by MJorgin and the Suno v6 Cookbook contributors, CC BY 4.0. Note any changes if you adapt it.

To enter the same part yourself, use 96 BPM in 4/4, then export bars 1–4 (00:00–00:10). Middle C is MIDI note 60. Each number in parentheses is a duration in quarter-note beats.

```text
1  D4(1) F4(1) A4(2)
2  G4(1) rest(1) E4(1) D4(1)
3  F4(1) A4(1) C5(2)
4  A4(1) E4(1) D4(2)
```

## Style Prompt
Attach the MIDI and use this single description in Simple mode.

```text
Play the attached four-bar MIDI melody on a single warm clarinet at 96 BPM. Open with that phrase alone. Keep the one-beat rest in the second bar. Repeat it over a soft bowed bass and slow felt-piano chords, then let the clarinet carry it out alone. Instrumental cinematic ambient cue, no percussion or vocals.
```

## Exclude Styles
Percussion and vocals are excluded in the description. Leave any additional fields alone for this pass.

## Lyrics or Edit Instruction
Arrangement checklist for your ear, already reflected in the prompt.

```text
Opening: solo clarinet, D–F–A.
Bar 2, beat 2: one silent beat before E–D.
Bar 3: reach the high C.
Bar 4: settle on the long D.
Second pass: keep the same phrase as the chords enter.
```

## Expected Result
A complete phrase has a short gap starting near 00:03.125 from its first downbeat at the requested tempo. Listen relative to the phrase if the tempo changes.

## Failure Modes
A second instrument fills the rest, the clarinet becomes accompaniment, or the model substitutes an unrelated melody after bar two.

## Next Iteration
Keep the MIDI. Shorten the description to the opening three sentences and listen for the gap before restoring the rest of the arrangement.

## Evidence
Evidence tier: `official-informed`. [MIDI in Create](https://help.suno.com/en/articles/14594177) and [v6.1 melody following](https://help.suno.com/en/articles/15140993) are documented. The score is included for comparison. Its performance in Suno is untested.
