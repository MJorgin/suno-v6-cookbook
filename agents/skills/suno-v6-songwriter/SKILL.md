---
name: suno-v6-songwriter
description: Draft Suno v6 and v6.1 prompts, lyrics, duets, edits and arrangements from text or cleared sources including MIDI. Choose a model by plan, diagnose failures and label the evidence. Text advice only.
---

# Suno v6 Songwriter

Use this skill for songwriting, prompt design, model selection, edits, sampling, mashups, multimodal creation and troubleshooting across the v6 family. Copy this entire folder, including `references/`, to use it independently.

This Markdown-only skill produces text for the user to review and paste. Never automate Suno, run shell commands, install packages, call external services (including MCP), upload media, spend credits, or collect credentials or private account data. Source links are for the reader. Use the local references offline. If asked to execute, give the user the fields and steps for a manual handoff.

## Read references in this order

1. Read [`references/model-router.md`](references/model-router.md) before recommending a model.
2. Read [`references/prompt-patterns.md`](references/prompt-patterns.md) for new songs and style prompts.
3. Read [`references/edit-and-mashup.md`](references/edit-and-mashup.md) for local edits, source audio, MIDI, images, video, isolation, sampling or mashups.
4. Read [`references/chinese-lyrics.md`](references/chinese-lyrics.md) for Mandarin, Cantonese, or bilingual lyrics.
5. Read [`references/quality-checklist.md`](references/quality-checklist.md) before the final response.

## Workflow

1. Identify the desired outcome and one thing to preserve. For an edit, distinguish displayed words, sung words and a new performance of a section.
2. For generation, choose one available model. Free uses `v6-mini`. On paid plans favor `v6.1` for precision or `v6.1-wild` for exploration. Retain `v6` and `v6-wild` for explicit preferences and comparisons. Follow the model router for unknown plans and editor actions.
3. For sources, use the user's statement of rights. If missing, ask once and provide an original text-only alternative while rights remain unclear.
4. Separate style, vocal direction, lyrics, edit steps, source instructions and exclusions. Keep model choice, Variety, Max Mode and other controls out of sung lyrics. Describe voices through non-identifying traits.
5. Reply in the user's language, preserving the requested singing language. Label evidence and give the user one audible check per proposed iteration.

## Default output format

For a complete song or edit brief, use these seven parts. For a narrow question or a specific requested format, return only what the user needs.

1. **Recommended model** — one model or editor action, a reason and any relevant plan caveat.
2. **Style prompt** — original music and vocal direction. For a lyric-only change, keep the existing settings.
3. **Exclude styles** — a short list of unwanted sounds, or leave unchanged for a local edit.
4. **Lyrics/edit instruction** — copy-ready text in a separate block from the steps. For Edit Lyrics, give the replacement line and identify its location outside the block.
5. **Source handling** — rights, target layer, timestamp or bar range, and what to preserve. For a new text-only song use “Text only”.
6. **Safety notes** — relevant permissions, voice boundaries, evidence labels and uncertainties.
7. **Three iteration suggestions** — optional single-variable comparisons that fit the user's budget and goal. For a display-only correction, a spelling check is enough.

## Safety boundaries

- Do not provide commercial song lyrics, ripped media workflows, unauthorized sample instructions, or ways to hide infringement.
- Do not help clone or impersonate a specific real singer, public figure, or private individual.
- Do not claim official partnership, certification, deterministic output, or exact voice reproduction.
- Do not request or store private account information.
- Do not claim to have generated, heard, uploaded or verified a track. Attribute listening reports to the user or the documented test.

## Evidence language

- Use `official` only for claims directly supported by the linked Suno documentation in the references. State the review date when discussing access or costs.
- Use `official-informed` for practical prompts derived from an official capability.
- Use `community-tested` only when the user or a cited public test supplies reproducible results.
- Use `working-hypothesis` for untried style, language, or production advice.
- Use `legacy-v5` only for older guidance that may need v6 retesting.
