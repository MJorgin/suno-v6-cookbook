---
id: key-counter
title: Key Counter
language: zh-CN
genre: mandopop-ballad
workflow: chinese-singability
model: v6.1
inputs: [text]
evidence_tier: official-informed
verified: false
created_at: 2026-12-22
updated_at: 2026-12-22
tags: [mandarin, diction, polyphones, home]
---

## Goal
Test whether a Mandarin singer changes the reading of 行 and 还 as the story moves from a shop to a homecoming.

## Model
`v6.1` for a close reading. Use the same lines on `v6` for [listening test 1](../../docs/listening-tests.md#1-mandarin-pronunciation).

## Inputs
Text only. Keep the pronunciation notes below out of the Lyrics field.

## Style Prompt
```text
Mandopop ballad in standard Mandarin, 76 BPM. One low, clear lead, conversational phrasing, upright piano and a muted electric bass. Give the last word of each line a little space. Lift the melody gently at the chorus.
```

## Exclude Styles
Choir, spoken intro, melisma, doubled lead, long delay.

## Lyrics or Edit Instruction
```text
[Verse]
银行旁边的锁店
门上有一行小字
我问配把钥匙行吗
师傅说还能配一把

[Chorus]
我把旧钥匙还给你
你把新钥匙递给我
你说这回别再敲门
拧两圈就到家了
```

## Expected Result
Listen for the target syllables in 银行 (háng), 一行 (háng), 行吗 (xíng), 还能 (hái) and 还给 (huán). The two occurrences of 还 should sound different.

## Failure Modes
Either 还 takes the other reading, 行 in a counting phrase sounds like xíng, or the lead swallows a target word.

## Next Iteration
After scoring the original, change only the second line to 门上写着一行字. Check whether preceding the phrase with 写着 helps.

## Evidence
Evidence tier: `official-informed`. [Suno describes improved multilingual pronunciation](https://help.suno.com/en/articles/15140993). The five syllables are listening targets for this untested prompt.
