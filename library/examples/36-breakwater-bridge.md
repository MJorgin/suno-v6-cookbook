---
id: breakwater-bridge
title: Breakwater Bridge
language: en
genre: rock-anthem
workflow: section-replacement
model: v6.1
inputs: [audio, text]
evidence_tier: official-informed
verified: false
created_at: 2026-12-22
updated_at: 2026-12-22
tags: [bridge, section, contrast, transitions]
---

## Goal
Make the bridge feel like the band briefly steps outside. Leave space before the final chorus returns.

## Model
`v6.1` for the source arrangement. Use Replace Section if available for the song and plan. Record the actual editor settings.

## Inputs
Start with an owned or licensed rock demo. In this fictional `breakwater` session the song is in D major, 4/4 at 120 BPM. The eight-bar bridge runs from 01:36 to 01:52. Set both boundaries by ear for your song.

## Style Prompt
In the editor, highlight just the bridge. Use the following direction where a replacement prompt is available.

```text
Eight-bar rock bridge in D major, matching the existing singer and 120 BPM pulse. Pull back to palm-muted guitar and bass for six bars. Add a floor tom in bar seven. Leave the last beat of bar eight empty for the return of the full chorus.
```

## Exclude Styles
Avoid a new lead, a key change, an added guitar solo or a ritardando.

## Lyrics or Edit Instruction
Replace the selected lyrics with the following lines. Aim for two bars per line. Listen through both boundaries before choosing a version.

```text
[Bridge]
I wrote the tide marks on my hand
You drew the bridge back to the land
We took the stairs two at a time
And made the last boat by a breath
```

## Expected Result
The bridge fits its 16-second window. The singer finishes breath before the empty beat. The next guitar downstroke lands with the returning chorus.

## Failure Modes
The first consonant clips, the previous cymbal tail vanishes, or the final word spills across the downbeat.

## Next Iteration
Keep the selection. If the last word runs late, shorten only the final line to We caught the boat and compare the chorus entrance.

## Evidence
Evidence tier: `official-informed`. [Suno documents section replacement](https://help.suno.com/en/articles/3271873) and [editor previews](https://help.suno.com/en/articles/6141505). This eight-bar arrangement has not been auditioned.
