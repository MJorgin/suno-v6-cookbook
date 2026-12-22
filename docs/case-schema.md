# Case Schema

Every file in [the example library](../library/examples/) uses Markdown with YAML frontmatter.
The model identifies the music model the recipe was written for. The verification flag records whether
someone has documented a listening test of the recipe.

## Required Frontmatter

```yaml
---
id: kebab-case-unique-id
title: Human-readable title
language: zh-CN
genre: mandopop-ballad
workflow: text-to-song
model: v6.1
inputs: [text]
evidence_tier: working-hypothesis
verified: false
created_at: 2026-12-22
updated_at: 2026-12-22
tags: [urban, ballad]
---
```

## Field Rules

| Field | Allowed value |
|---|---|
| `id` | Unique lowercase kebab-case identifier |
| `title` | Short human-readable title |
| `language` | Sung language, or prompt language for instrumentals. Use a language tag such as `en`, `zh-CN` or `yue-Hant-HK`. The cookbook also accepts local labels such as `bilingual-en-zh-CN` and `bilingual-en-yue-Hant-HK`. |
| `genre` | Prefer a slug in [the genre library](../library/genres/). Existing descriptive slugs such as `gospel-soul` remain valid. |
| `workflow` | Filename from [the workflow index](./edit-and-mashup-workflows.md) without the numeric prefix or extension, e.g. `duet-direction`. |
| `model` | One of `v6.1`, `v6.1-wild`, `v6`, `v6-wild`, `v6-mini`. The older route label `v6-mini+then-v6` remains valid for compatibility. |
| `inputs` | A nonempty YAML list drawn from `text`, `audio`, `midi`, `image`, `video`, `voice-memo`, `owned-song-a`, `owned-song-b`. Include sources used in an editor or on the timeline. |
| `evidence_tier` | `official`, `official-informed`, `community-tested`, `working-hypothesis`, or `legacy-v5` |
| `verified` | YAML boolean. Start with `false`. Set `true` only when the Evidence section links to a documented test of this specific recipe. |
| `created_at` | `YYYY-MM-DD` |
| `updated_at` | `YYYY-MM-DD` |
| `tags` | Lowercase kebab-case tags when practical |

## Required Body Sections

Every example includes these headings:

1. `## Goal`
2. `## Model`
3. `## Inputs`
4. `## Style Prompt`
5. `## Exclude Styles`
6. `## Lyrics or Edit Instruction`
7. `## Expected Result`
8. `## Failure Modes`
9. `## Next Iteration`
10. `## Evidence`

For instrumental or source-edit cases, the lyric section may contain structure
cues or a source instruction instead of sung lyrics. It still keeps the same
heading so the collection remains machine-readable.

## Version and evidence rules

- For new multi-step recipes, give the first music model in `model` and name any later models or editors under **Model**. If an editor hides the model, say so. Keep the source song's model separate. September cases 20 and 23 record the main model after a mini diction check.
- Keep older cases on their original model. To compare a new one, record both settings in a [listening test](./listening-tests.md) or create a new case with a unique ID.
- A product announcement can support a capability. Use `official-informed` for a recipe derived from it and `working-hypothesis` for an untested technique. Cite the relevant capability under **Evidence**.
- A `community-tested` case needs a reproducible record including the date, model, settings, inputs, actual outcomes and failure cases. A completed test can document a failure. Record what happened separately from **Expected Result**.
- For a source-based experiment, state what you own or have permission to use and describe the file, part or time range needed. Keep private media and account details out of public test records.
