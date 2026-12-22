---
id: last-minibus
title: Last Minibus
language: bilingual-en-yue-Hant-HK
genre: cantopop-electropop
workflow: chinese-singability
model: v6.1
inputs: [text]
evidence_tier: working-hypothesis
verified: false
created_at: 2026-12-22
updated_at: 2026-12-22
tags: [cantonese, english, code-switching, hook]
---

## Goal
Let one singer switch from colloquial Hong Kong Cantonese to a short English answer between bus stops.

## Model
`v6.1` as a first take. Compare the four language changes with `v6` in [listening test 2](../../docs/listening-tests.md#2-cantonese-and-english).

## Inputs
Original lyrics. Paste the Traditional Chinese as written. The English lines belong to the same singer.

## Style Prompt
```text
Cantopop electropop at 104 BPM. Solo dry lead in colloquial Hong Kong Cantonese with short sung English replies. Electric piano stabs, soft kick, rounded synth bass. Leave half a beat before each English line.
```

## Exclude Styles
Backing chant, ad-libs, pitch glitches, spoken dialogue.

## Lyrics or Edit Instruction
```text
[Verse]
尾班小巴得返我
司機問我邊度落
我望住你嗰扇窗
盞燈仲未熄

[Chorus]
我想坐多一個站
One more stop
等我行到樓下
Wait for me
我哋喺街燈下見
```

## Expected Result
Listen for 站 → One, stop → 等, 下 → Wait and me → 我. Each adjoining word should survive the switch. Listen for colloquial 我哋喺 in the last line.

## Failure Modes
The lead changes mid-hook, drops stop, switches to Mandarin after an English line, or translates a reply.

## Next Iteration
Try One more stop twice in place of the two different English answers. Keep the Chinese lines and groove fixed.

## Evidence
Evidence tier: `working-hypothesis`. The line breaks are a testable writing choice. No Cantonese or English listening results have been collected.
