# Contributing to Awesome Suno v6 Cookbook

Thank you for helping improve the cookbook. The project is most useful when contributions are original, testable, safe, and honest about evidence.

## What to contribute

- New workflow recipes or improvements to existing recipes.
- Genre playbooks without named-artist impersonation.
- Original examples with complete YAML frontmatter.
- Documented failure cases and repair attempts.
- Corrections to outdated claims or links.
- Translations, especially Chinese and English improvements.

## What not to contribute

- Commercial song lyrics or close rewrites of copyrighted lyrics.
- Pirated audio, ripped music, unauthorized samples, or private recordings.
- Instructions for cloning a named singer, public figure, or private individual.
- Browser automation, API clients, upload tools, credential collection or runtime dependencies. Keep optional MCP guidance separate from the text-only skill.
- Claims of official partnership, certification, deterministic generation quality, or exact voice reproduction.
- Affiliate links, promotional spam, or generated low-effort list padding.

## Evidence requirements

Use one of the supported labels:

- `official`
- `official-informed`
- `community-tested`
- `working-hypothesis`
- `legacy-v5`

Link product facts to Suno's announcement, help center, release notes or product documentation. State when you checked access or costs.

## Report a listening test

1. Choose a [case](docs/example-index.md) and copy the [blank listening record](docs/listening-tests.md#blank-listening-record) into an issue or pull request. A Free-plan test of one prompt change on `v6-mini` is welcome.
2. Record which settings you could see, which input changed, the number of requests, the outcome of every take and a timestamp for each reported problem. Include unsuccessful and inconclusive attempts.
3. Use aliases for private files. Keep credentials, private links and personal recordings out of the report.
4. Before setting `verified: true` or labeling a case `community-tested`, link the reproducible test in its Evidence section. Documented failures are useful. Planned comparisons stay unverified.

## Adding an example

Use the [case schema](docs/case-schema.md) and add a row to the [example index](docs/example-index.md). Every file in `library/examples/` must include these frontmatter fields.

```yaml
id:
title:
language:
genre:
workflow:
model:
inputs:
evidence_tier:
verified:
created_at:
updated_at:
tags:
```

The body must include: Goal, Model, Inputs, Style Prompt, Exclude Styles, Lyrics or Edit Instruction, Expected Result, Failure Modes, Next Iteration, and Evidence.

## Source-based contributions

For audio, MIDI, image, video, voice memo, sample, isolation or mashup cases, follow the [source guidelines](docs/safety-and-copyright.md).

- state that the source is owned or licensed;
- use fictional file names rather than uploading private media;
- identify timestamps and target layers;
- separate preservation and replacement instructions;
- avoid any workflow that assumes commercial media can be uploaded.

## Writing style

- Prefer copy-ready blocks over abstract advice.
- Keep prompts specific but short enough to test.
- Name one dominant genre per song.
- Use neutral vocal traits instead of named performers.
- Keep Chinese lyrics singable: short lines, natural word order, clear hooks, and deliberate English inserts.
- Do not overstate results; model outputs vary.

## Pull request checklist

- [ ] Relative links resolve.
- [ ] Check counts and headings against the [release checklist](docs/launch-kit.md). Update both READMEs and the card if the totals change.
- [ ] New examples use complete frontmatter and unique kebab-case IDs.
- [ ] Source cases include rights language.
- [ ] No private media, credentials, cookies, or personal data are committed.
- [ ] The change passes `git diff --check`.

Please open an issue first for large structural changes or new content categories.
