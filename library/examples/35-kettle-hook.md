---
id: kettle-hook
title: Kettle Hook
language: zh-CN
genre: lofi-bedroom
workflow: text-to-song
model: v6-mini
inputs: [text]
evidence_tier: working-hypothesis
verified: false
created_at: 2026-12-22
updated_at: 2026-12-22
tags: [mini, mandarin, hook, kitchen]
---

## Goal
Draft a short Mandarin hook around the sound of breakfast next door. Decide which last line you can still sing after the track ends.

## Model
`v6-mini` for a draft on any plan. The [model list](https://help.suno.com/en/articles/13924737) covers access.

## Inputs
Original text only. Sing both versions aloud before spending credits. Change one line between takes.

## Style Prompt
```text
Mandarin bedroom pop, 88 BPM. One sleepy close vocal over a plucked muted guitar and a soft kick. A small rising three-note hook on 水开了. Leave a beat of silence before the final line.
```

## Exclude Styles
Busy drums, backing vocals, spoken interludes, kettle sound effects.

## Lyrics or Edit Instruction
```text
[Verse]
隔壁又在煎蛋
香味钻过门缝
我把闹钟按停
等你敲第二声

[Chorus]
水开了 水开了
杯子并排放好了
水开了 水开了
你怎么还没来呢
```

## Expected Result
Try humming 水开了 once from memory. Listen for a brief gap before the last question.

## Failure Modes
The singer turns the repeated line into speech, adds a kettle whistle, or stretches the last question across two phrases.

## Next Iteration
Swap only the last line for 你是不是睡过了. Both have seven syllables. Compare whether the change from impatience to a playful guess comes through.

## Evidence
Evidence tier: `working-hypothesis`. This is an untested songwriting exercise. The model access note above is independent of the hook's effectiveness.
