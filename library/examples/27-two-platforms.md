---
id: two-platforms
title: Two Platforms
language: zh-CN
genre: mandopop-ballad
workflow: duet-direction
model: v6.1
inputs: [text]
evidence_tier: official-informed
verified: false
created_at: 2026-12-22
updated_at: 2026-12-22
tags: [duet, mandarin, handoff, unison]
---

## Goal
Tell a story in four alternating solo lines. Make the first shared line feel like the moment the two singers finally see each other.

## Model
`v6.1` for the role changes. [Listening test 3](../../docs/listening-tests.md#3-duet-handoffs) compares the same cues on `v6`.

## Inputs
Original text for two fictional roles. Use the bracketed lines as production cues in Lyrics.

## Style Prompt
```text
Mandarin piano duet, slow 6/8 sway, quiet train-platform scene. A clear female alto calls from one platform. A warm male baritone answers from the other. Alternate solo lines until the two voices meet in unison on the chorus. Piano and cello only.
```

## Exclude Styles
Crowd vocals, echo repeats, solo ad-libs, drums.

## Lyrics or Edit Instruction
```text
[Verse 1 - female solo]
我在三号站台等你
[Verse 2 - male solo]
我在对面挥着手
[Verse 3 - female solo]
你把围巾举高一点
[Verse 4 - male solo]
看见了吗 这条红的
[Chorus - both voices in unison]
隔着两条铁轨
我们同时笑出了声
```

## Expected Result
Four distinct turns in the order alto, baritone, alto, baritone. Listen for both voices on 隔着两条铁轨.

## Failure Modes
One singer keeps the third and fourth lines, a second voice enters too early, or both voices stay separate in the chorus.

## Next Iteration
If the roles blur, replace only the four verse labels with alternating `[Female solo]` and `[Male solo]` cues. Keep the chorus cue.

## Evidence
Evidence tier: `official-informed`. [Suno's production cue notes](https://suno.com/blog/v6-1-and-v6-1-wild-crisper-vocals-more-control-and-bigger-exploration) discuss duets. These cue spellings and handoffs are untested.
